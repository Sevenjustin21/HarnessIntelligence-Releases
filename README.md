# Harness Intelligence

HI 是面向 Windows Codex Desktop 用户的本地辅助应用，用于查看 Skills、任务运行线索与用量，并提供 API 等值金额估算。0.3.0 已移除旧 Harness 照看流程；新的工程指导管理功能尚未交付。

最新公开预览版本为 **0.3.0**。[下载 Windows x64 安装包](https://github.com/Sevenjustin21/HarnessIntelligence-Releases/releases/download/v0.3.0/Harness.Intelligence_0.3.0_x64-setup.exe) · [发行说明与校验文件](https://github.com/Sevenjustin21/HarnessIntelligence-Releases/releases/tag/v0.3.0)。

这个仓库用于安装包、更新文件、使用说明和问题反馈。HI 自有源码目前保持私有；个人和企业可按随发行附带的二进制许可免费使用 HI，并可在保留版权说明和第三方声明的条件下原样转发完整安装包。修改后再分发、另行出售该软件或使用 HI 品牌作背书须另获许可。第三方组件依各自许可证提供许可文本及相应源码获取地址，其权利不受上述 HI 自有部分条款限制。

当前发行提供 Windows x64 安装包。已实测 Windows 11 x64 且已有可用 Microsoft WebView2 Runtime 的场景。Windows 10 和完全缺失 WebView2 时的联网补装尚未完成实机验证，详情见对应发行说明。HI 安装版提供“设置 → 高级与关于 → 检查更新”，由用户决定何时下载和安装；开发构建或未登记的独立副本显示实际路径，通过重新编译更新。本版没有 Windows 发布者证书，可能出现“未知发布者”或 SmartScreen 提示，请核对官方来源与校验文件。

以 0.3.0 为例，在下载目录打开 PowerShell（命令行），运行以下命令。其他版本请替换文件名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Harness.Intelligence_0.3.0_x64-setup.exe'
```

将输出的 `Hash` 与同一官方发行页 `SHA256SUMS.txt` 中**同名安装包**的 64 位十六进制值比对（不区分大小写）。不一致请停止安装，重新从官方发行页下载。

反馈问题时请提供应用版本、Windows 版本、复现步骤和经过检查的截图。请勿提交账户密钥、登录文件、完整对话或私人项目代码。
