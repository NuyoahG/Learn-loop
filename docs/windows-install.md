## LearnLoop 0.1.3 Windows 桌面版

在 **Assets** 下载 `LearnLoop-Setup-0.1.3-x64.exe`，适用于 64 位 Windows。安装包约 223.3 MiB，比 0.1.2 小 23.2%。运行环境和 SQLite 随安装包提供。

1. 双击安装包，按向导选择安装目录。
2. 安装后按 Windows 键，搜索 **LearnLoop** 并打开。首次使用请注册一个本地账号，再导入自己的 PDF 或 Word 资料。
3. 要使用 AI 问答、出题或小栗聊天，请联网并在「个人中心 → 模型设置」保存自己的 DeepSeek API Key。

首次启动会创建空白资料库。安装包不含发布者的账号、资料、笔记、学习记录或 API Key。已安装的用户可关闭 LearnLoop 后沿用原来的安装目录升级。安装到与 Windows 用户资料相同的盘时，数据位于 `%LOCALAPPDATA%\LearnLoop`。安装到另一块盘时，数据位于程序旁边、目录名以 `-data` 结尾的文件夹。

本次从最终安装包解出程序，验证了启动、空白资料库、PDF 和 Word 解析，以及重启后笔记保留。安装包当前未做数字签名。

### 下载校验

在 PowerShell 中切换到下载目录，然后运行：

```powershell
Get-FileHash -Algorithm SHA256 .\LearnLoop-Setup-0.1.3-x64.exe
```

预期 SHA-256 为 `F31E6A2458B80AF52F8703E7E000A38BA6CF1B87E90A9AEB33754596F25793B9`。
