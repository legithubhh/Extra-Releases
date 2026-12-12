# OPENEXTRA 联网引导器

**当前仅提供 Windows x64 联网引导器 1.0.0。** 正式产品、插件及增量升级包尚未开放。引导器可以检查发布状态，不能单独运行报纸机。

[下载 OPENEXTRA-Online.exe](https://github.com/legithubhh/Extra-Releases/releases/download/online-1.0.0/OPENEXTRA-Online.exe) · [查看发布说明](https://github.com/legithubhh/Extra-Releases/releases/latest)

## 使用方法

1. 在 Windows 10 或 11 的 64 位电脑上下载上方 EXE。需要 .NET Framework 4.8，无需登录 GitHub、安装 Git 或填写令牌。
2. 在下载目录打开 PowerShell，运行 `Get-FileHash .\OPENEXTRA-Online.exe -Algorithm SHA256`，与下方摘要逐位比对。此版本未使用 Windows Authenticode 签名。若摘要不一致或系统报告风险，请停止运行。
3. 双击引导器。它通过 HTTPS 读取本仓库的发布说明，在本地核验版本清单的 RSA-SHA256 签名。提示“现仅提供引导器”即检查成功。正式包未开放时，两个下载按钮均不可用。
4. 点击“检查版本”可重新查询。遇到网络错误，请稍后再试或访问发布说明。请勿向他人提供密码或访问令牌。

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| OPENEXTRA-Online.exe | 17,920 | `cbefa2e42e4320b864f601dd2c3903dfaa09eb3faae6e9581c7d0a118ffec5eb` |

请只下载上方 EXE。GitHub 自动生成的 ZIP 和 TAR 压缩包仅包含本页说明。引导器不会自动安装程序、修改现有工作站或上传作品。

## 使用许可

© 2026 李世荣。允许个人免费使用原版引导器进行非商业用途的版本查询与下载。商业使用须事先另行签署许可协议。公开下载不授予源代码、商标、修改或再分发许可。其他产品的许可范围以其发布时随附的条款为准。

商业授权与问题反馈请联系 [liugrybrp@163.com](mailto:liugrybrp@163.com)。反馈时请注明系统版本和报错内容，并移除个人信息。

