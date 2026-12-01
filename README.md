# TCA-01 汽车电子数据检验分析实训平台

面向 Windows x64 教学机的公开安装包。安装包内含 EDR、TBox、VDR 教学样本、车辆模型和离线教学资源。[下载最新版本](https://github.com/BroilFish/FuyangShixun-Releases/releases/latest) · [查看全部版本](https://github.com/BroilFish/FuyangShixun-Releases/releases)

| 教学机情况 | 操作 |
| --- | --- |
| 首次安装或使用 U 盘部署 | 在版本页的 Assets 中下载以 `-setup.exe` 结尾的完整包，双击安装。包内自带 WebView2 离线运行时。 |
| 已安装 0.2.2 | 关闭程序，在原来的 Windows 用户下运行 0.2.3 或更高版本的完整包，按向导升级。名册、记住的账号和本地案例沿用原目录。 |
| 已安装 0.2.3 或更新版本 | 开机启动应用，在登录页发现新版本时点击「立即更新」。程序下载签名精简包，通过校验后安装并返回登录页。点击「稍后」即可继续使用当前版本，断网也可登录。 |

每个版本的更新说明和 `SHA256SUMS.txt` 随公开 Release 提供。要核对下载的完整安装包，可在下载目录里用 PowerShell 执行下列命令，将输出与同一版本校验文件中的对应行比较。

```powershell
Get-FileHash -Algorithm SHA256 .\TCA-01_0.2.3_x64-setup.exe
```
