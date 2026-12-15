# 在微软商店下载 ChatGPT，点两秒就报错怎么办？

**Windows 11 · Microsoft Store · `0x80070005`（拒绝访问）**

我卸载了原来的 ChatGPT，准备重新装一遍。商店好不容易能打开了，点「下载」却只等了两秒就报错。最后，我在 Windows 更新的下载目录上找到了一条拒绝访问的权限规则。备份并移除这条规则后，回到商店重试，进度条终于动了，安装也顺利完成。

**[阅读完整复盘：从商店报错到安装成功](TROUBLESHOOTING.md)** · [查看修复条件与回滚步骤](TROUBLESHOOTING.md#repair)

## 先看你遇到的是哪一步

| 现象 | 我当时查到的线索 | 下一步 |
| --- | --- | --- |
| 商店页面打不开 | 关闭代理后能打开页面 | 先确认商店能加载应用详情 |
| WinGet 提示 `0x8a150044` | `msstore` 源端点查询失败 | [查看这条支线](TROUBLESHOOTING.md#winget) |
| 商店点下载后立刻失败 | 商店与更新日志相隔一秒，都指向拒绝访问 | [对照两份日志](TROUBLESHOOTING.md#logs) |
| 更新服务已运行，下载仍失败 | `DataStore` 看起来正常，`Download` 有 `Everyone:(N)` | [核对目录权限](TROUBLESHOOTING.md#check) |

## 一条命令，先看下载目录

在 Windows PowerShell 中运行下面的只读命令：

```powershell
icacls "$env:windir\SoftwareDistribution\Download"
```

我当时在第一行看到了：

```text
C:\Windows\SoftwareDistribution\Download Everyone:(N)
```

> [!IMPORTANT]
> `0x80070005` 只能说明访问被拒绝。请结合失败时间、下载日志和实际权限判断。没有这条规则，或规则来自上级目录时，请停在检查步骤。公司或学校管理的设备请联系管理员。

这次我最容易误判的地方，是看到 Windows Update 服务已经在运行，就以为下载目录也能正常写入。**服务状态和文件夹权限要分开看。**
