# OPENEXTRA 联网引导器

**Windows x64 · 1.1.0**　可免登录检查官方签名版本并下载安装更新组件。完整产品、各活动插件与素材保持私有。此工具不能独立运行报纸机。

[下载 OPENEXTRA-Online.exe](https://github.com/legithubhh/Extra-Releases/releases/download/online-1.1.0/OPENEXTRA-Online.exe) · [查看发布说明](https://github.com/legithubhh/Extra-Releases/releases/latest)

## 选择更新方式

- 已接入更新服务的工作站，请在管理员的「文创插件」页展开「系统更新与软件授权」，点击「检查更新」，确认范围后选择「一键更新」。1.0.0 组件匹配时自动使用 3,657 字节的差量。更新完成后再次检查版本。
- 单独使用旧引导器时，下载新版 EXE，核对摘要后打开。需要 64 位 Windows 10 或 11 及 .NET Framework 4.8。无需 Git 或 GitHub 登录。
- 差量 ZIP 由兼容的工作站自动还原，无法单独运行。此版只更新联网组件。未接入更新服务的旧工作站请先联系维护人员，不要用新机安装程序覆盖原站。
- 在下载目录的 PowerShell 运行 `Get-FileHash .\OPENEXTRA-Online.exe -Algorithm SHA256`，与下表比对。此版本未使用 Authenticode 签名。若摘要不符或系统提示风险，请停止运行。
- 此工具访问 GitHub 查询和下载公开文件，设备授权留在工作站本地。GitHub 自动生成的源码归档仅包含公开说明。

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| OPENEXTRA-Online.exe | 18,432 | `db8cb7c94aaad7dec6b5f9f947c287dbc55b3f6e0089ff1a0c98299697da3353` |
| OPENEXTRA-Delta-1.1.0.zip | 3,657 | `6e54722d3502faa6b711d5472526b8c4d7c1d6fb10a916352bf2be73f7a802d9` |

## 使用许可

© 2026 李世荣。允许个人免费使用原版引导器进行非商业用途的版本查询与下载。商业使用须事先另行签署许可协议。公开下载不授予源代码、商标、修改或再分发许可。其他产品的许可范围以其发布时随附的条款为准。

商业授权与问题反馈请联系 [liugrybrp@163.com](mailto:liugrybrp@163.com)。反馈时请注明系统版本和报错内容，并移除个人信息。

