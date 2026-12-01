# TCA-01 汽车电子数据检验分析实训平台

这里提供 Windows x64 教学机的公开更新。从 v0.2.5 起，每个版本公开精简更新包、签名、更新清单和 SHA-256 校验文件。精简包内含主程序、EDR、TBox、VDR 教学样本、车辆模型和离线教学资源。[查看最新版本](https://github.com/BroilFish/FuyangShixun-Releases/releases/latest) · [查看全部版本](https://github.com/BroilFish/FuyangShixun-Releases/releases)

| 教学机情况 | 操作 |
| --- | --- |
| 已安装 0.2.3 或更新版本 | 联网启动 TCA-01，在登录页点击「立即更新」。应用使用本机已有的 WebView2，下载并校验精简包后自动安装并返回登录页。点击「稍后」可继续使用当前版本，断网也可登录。 |
| 首次安装、缺少 WebView2 或使用 U 盘部署 | 向教学管理员领取完整离线安装包，双击安装。完整包内含 WebView2 离线运行时。 |
| 已安装 0.2.2 | 向教学管理员领取完整包，关闭应用后在原 Windows 用户下运行安装向导。名册、记住的账号和本地案例沿用原目录。 |

要手动核对下载的更新包，可在下载目录里运行以下 PowerShell 命令，将结果与同一版本的 `SHA256SUMS.txt` 比对。

```powershell
Get-FileHash -Algorithm SHA256 .\TCA-01_0.2.5_x64-update.exe
```
