[返回仓库首页](README.md)

# ChatGPT 下载失败复盘：从商店的两秒报错查到文件夹权限

2026 年 12 月 14 日，我远程帮家人重装 ChatGPT。电脑是 Windows 11 家庭中文版 21H2，系统内部版本 `22000.675`。之前这台电脑装过 ChatGPT，后来遇到更新问题，我卸载了应用，打算从官网重新下载。

这篇记录按当时的排查顺序写。想直接核对自己的电脑，可以从[日志](#logs)开始。文中的命令按复现需要整理，日志只摘录了与故障有关的字段。

## 1. 商店能打开了，为什么还下载不了？

从官网下载后，安装流程转到了 Microsoft Store。开始时连商店都打不开。我用 `Win + R` 运行了 `wsreset.exe`，仍然遇到报错。关闭代理后终于能看到应用页面，但一点击下载，大约两秒就失败了。

我当时把这两件事混在了一起。后来才发现，能加载详情页只说明页面访问恢复了。接下来最有用的动作，是**再点一次下载，记下报错时间**，用它去找对应的系统日志。

<a id="winget"></a>

## 2. 换命令行安装，又遇到另一个错误

我试过用 WinGet 从 `msstore` 源安装，也更新、重置过源。更新源显示「完成」，安装时仍然提示：

```text
0x8a150044 : The rest source endpoint is not found.
```

这个错误发生在访问商店源端点时。回看记录，WinGet 命令里的商品 ID 和后来商店日志里的商品 ID 也不同，所以我把这两次失败分开看。最终成功的是商店页面上的「重试」。

## 3. Windows Update 已经运行，问题还在

我一度以为必须先升级 Windows。系统检查确实发现了一些问题，SFC 提示有文件无法修复，DISM 返回 `0x800f081f`。当时的目标是装回应用，我决定先查这次下载具体卡在哪一步。

在开始菜单搜索 **Windows PowerShell**，右键选择「以管理员身份运行」。后面的命令都在同一个窗口里分段执行。

```powershell
Get-Service -Name wuauserv
```

当时我用 `Start-Service -Name wuauserv -PassThru` 启动了服务，看到 `Running` 后回商店重试，仍然失败。之前这台电脑处理过 `DataStore` 的权限问题，这次复查也没看到原来的拒绝规则。

<a id="logs"></a>

## 4. 把两份日志按秒对齐

先看应用包部署记录。我查了最近半小时的警告和错误：

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-AppXDeploymentServer/Operational'
    StartTime = (Get-Date).AddMinutes(-30)
    Level = 1,2,3
} -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

PowerShell 提示「找不到任何与指定的选择条件匹配的事件」。这只说明这个时间段里没有符合筛选条件的部署事件。于是我往前查下载阶段。

**商店记录**

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-Store/Operational' -MaxEvents 10 |
    Format-List TimeCreated,Id,Message
```

```text
19:43:04  Downloading => Error
          System.UnauthorizedAccessException
```

**Windows Update 记录**

```powershell
$log = Join-Path $env:TEMP 'ChatGPT-Update.log'
Get-WindowsUpdateLog -LogPath $log
Select-String -Path $log -Pattern '80070005' |
    Select-Object -Last 15 -ExpandProperty Line
```

```text
19:43:03  Agent            *FAILED* [80070005] ... fileutil.cpp
19:43:03  DownloadManager  *FAILED* [80070005] Error occurred while downloading update ...
```

更新组件先报文件操作失败，一秒后商店报拒绝访问。我开始检查更新组件下载文件时要用到的目录。其他更新也可能产生相同错误，复查时要对照自己刚才点击下载的时间和任务记录。

<a id="check"></a>

## 5. 两个相邻的目录，权限却不同

```powershell
$root = Join-Path $env:windir 'SoftwareDistribution'
$download = Join-Path $root 'Download'
icacls (Join-Path $root 'DataStore')
icacls $download
```

| 目录 | 在这台电脑上的结果 |
| --- | --- |
| `DataStore`（更新数据） | 没有发现之前的 Everyone 拒绝项 |
| `Download`（下载缓存） | 第一行多了 `Everyone:(N)`，后面仍有 SYSTEM 等账户的允许项 |

再把拒绝规则单独列出来，确认规则的对象和来源：

```powershell
(Get-Acl -LiteralPath $download).Access |
    Where-Object { $_.AccessControlType -eq 'Deny' } |
    Format-Table IdentityReference,FileSystemRights,IsInherited,InheritanceFlags,PropagationFlags
```

`IsInherited` 为 `False` 表示规则直接设置在当前目录上。即使列表里还有允许访问的条目，显式拒绝也可能阻止写入。至于是谁、哪个工具或哪条策略加上了这项限制，这次没有查明。

<a id="repair"></a>

## 6. 备份权限，只处理确认过的拒绝项

> [!WARNING]
> 仅适用于个人管理的电脑，并且下载日志与上面的现象一致，`Download` 显示 `Everyone:(N)`，拒绝列表中只有这一条显式规则，继承及传播标志均为 `None`。结果不同、来源不明且可能受组织策略管理，或命令报错时，请停下。不要给 Everyone 添加完全控制权限。

**先备份。** 下面的命令只保存该目录的访问控制列表（ACL）。先切换到父目录，让备份中的相对路径与恢复命令对应。记下输出的备份路径。

```powershell
$root = Join-Path $env:windir 'SoftwareDistribution'
$download = Join-Path $root 'Download'
$backup = Join-Path $env:TEMP ("Download-{0}.acl" -f (Get-Date -Format 'yyyyMMdd-HHmmss'))
Push-Location -LiteralPath $root -ErrorAction Stop
try {
    icacls.exe Download /save $backup
    if ($LASTEXITCODE -ne 0 -or !(Test-Path -LiteralPath $backup)) {
        throw '备份失败，请停止操作'
    }
    Write-Output $backup
} finally {
    Pop-Location
}
```

**确认备份成功后再执行。** `*S-1-1-0` 是 Everyone 的数字标识。`/remove:d` 会删除该对象在指定目录上的拒绝项，所以要先确认只有目标规则。这里没有加递归参数。

```powershell
icacls.exe $download /remove:d '*S-1-1-0'
icacls.exe $download
```

当时输出为「已成功处理 1 个文件；处理 0 个文件时失败」。重新查看权限，`Everyone:(N)` 消失了，原有继承的允许项还在。

## 7. 回到同一个商店页面重试

这次下载进度开始增长，随后完成安装。我打开 ChatGPT，核对了版本，确认是当时的最新版。整个过程没有升级或重装 Windows。

当时看到下载量只有 700 多 MB，我还担心装到了旧版。判断版本时，直接看安装后的版本信息更可靠。至于原先的模型可用性问题，这次安装结果只能验证客户端下载和启动成功。

<details>
<summary>需要撤销这次权限修改时，如何恢复？</summary>

在原来的管理员 PowerShell 窗口里执行下面的命令。若窗口已经关闭，先把 `$backup` 设为刚才记下的备份文件完整路径。恢复会把该目录的访问权限还原到备份时的状态，包括原来的拒绝项，下载问题也可能随之重现。

```powershell
$root = Join-Path $env:windir 'SoftwareDistribution'
icacls.exe $root /restore $backup
icacls.exe (Join-Path $root 'Download')
```

</details>

## 参考资料

- [微软文档：icacls 的保存、移除和恢复参数](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/icacls)
- [微软文档：Get-WindowsUpdateLog](https://learn.microsoft.com/en-us/powershell/module/windowsupdate/get-windowsupdatelog)
- [微软文档：Get-WinEvent](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.diagnostics/get-winevent)
