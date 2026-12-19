# OPENEXTRA 联网引导器 1.1.1

适用于 64 位 Windows 10 或 11，需要 .NET Framework 4.8。无需登录 GitHub。引导器用于检查官方版本和下载更新组件，无法独立运行报纸机。

[下载 OPENEXTRA-Online.exe](https://github.com/legithubhh/Extra-Releases/releases/download/online-1.1.1/OPENEXTRA-Online.exe) · [查看发布记录](https://github.com/legithubhh/Extra-Releases/releases)

## 本次更新

- 同一份发布说明中出现多行签名清单时，引导器会停止验证和下载。
- 保存目录已有同名文件时，引导器会根据签名清单核对长度和 SHA-256。文件一致时可直接使用。不一致时会保留原文件，请另选目录下载。

## 如何更新

已接入更新服务的工作站，在管理员的「文创插件」页展开「系统更新与软件授权」，点击「检查更新」。确认范围后选择「一键更新」，完成后再次检查版本。已安装的 1.1.0 组件与基包摘要一致时，可使用 7,708 字节的差量更新。1.0.0 使用完整联网组件。差量 ZIP 由工作站自动还原，无法单独运行。

单独使用引导器时，请下载 EXE。在下载目录打开 PowerShell，运行 `Get-FileHash .\OPENEXTRA-Online.exe -Algorithm SHA256` 并与下表核对，一致后再运行。本版使用签名清单，EXE 未做 Authenticode 签名。摘要不符或系统提示风险时，请停止运行。

本次只更新联网组件。完整产品、活动插件和素材未公开。未接入更新服务的旧工作站请联系维护人员。检查和下载通过 GitHub 完成，设备授权保留在本机。

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| OPENEXTRA-Online.exe | 19,456 | `a49f4023b46abec548a9ba4c8546852fe53de3c4f886e9250e3639f92c993218` |
| OPENEXTRA-Delta-1.1.1.zip | 7,708 | `73b1ad180d917b80cb123366c0131f59cb9e4bb5e6645c310b31413deb1a1e11` |

## 使用许可

© 2026 李世荣。允许个人免费使用原版引导器进行非商业用途的版本查询与下载。商业使用须事先另行签署许可协议。公开下载不授予源代码、商标、修改或再分发许可。其他产品的许可范围以其发布时随附的条款为准。

商业授权与问题反馈请联系 [liugrybrp@163.com](mailto:liugrybrp@163.com)。反馈时请注明系统版本和报错内容，并移除个人信息。
