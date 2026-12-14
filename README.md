# FooPulse

在 Windows 任务栏里查看 Codex 的任务状态。窗口最小化后也能跟进任务，单击状态就能回到对应会话。

**[下载 FooPulse.exe](https://github.com/chasecow030-collab/FooPulse/releases/latest/download/FooPulse.exe)** · [版本记录与校验值](https://github.com/chasecow030-collab/FooPulse/releases)

## 开始使用

1. 准备好 Windows 版 Codex 和 .NET Framework 4.8。
2. 在发布页的 **Assets** 中下载 `FooPulse.exe`，核对文件后直接运行，无需安装。GitHub 自动生成的 Source code 压缩包只包含本仓库的文档。
3. 打开 Codex 并开始任务。FooPulse 会在主屏幕底部任务栏的空白区域显示状态。

| 想做什么 | 操作 |
| --- | --- |
| 返回会话 | 单击任务名称、状态或动态符号 |
| 切换任务 | 单击任务数字展开列表，将鼠标停在目标任务上 |
| 查看命令 | 将鼠标停在正在运行的命令上，查看可用的完整内容 |
| 继续跟进 | 移到任务上，单击回复箭头。Enter 提交，Shift + Enter 换行 |
| 调整外观 | 单击托盘图标，设置字体、主题、背景、圆角、宽度和流光速度 |
| 临时隐藏 | 右键状态条，选择「暂停显示」 |

## 下载校验与升级

v2.7.0 尚未使用 Windows 代码签名。可在下载目录中用 PowerShell 计算校验值，与同一版本发布页上的 SHA-256 逐位比对。校验值用于检查文件一致性，不能验证发布者身份。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\FooPulse.exe
```

v2.7.0 需要手动升级。先保存未发送的回复草稿，从托盘退出 FooPulse，再替换程序并重新运行。退出 FooPulse 不会中断 Codex 任务，外观设置保留在本机。

## 隐私与兼容性

- FooPulse 是独立开发的第三方工具。它通过 Windows 辅助功能和本机 Codex 事件记录读取状态。同步状态时不会向外发送会话内容。主动发送回复时，工具调用本机 Codex 的消息队列。
- 任务名称和命令参数可能包含敏感信息。共享屏幕前建议暂停显示。请勿在回复框中输入密码或密钥。
- Codex 版本、日志写入延迟和任务栏布局可能影响显示。窗口最小化时，部分短暂动作或命令详情可能无法完整还原。跳转与跟进分别依赖系统的 Codex 链接关联和本机 Codex 的队列支持。

本仓库提供程序下载和使用说明。内嵌的思源宋体遵循 [SIL Open Font License 1.1](SourceHanSerif-LICENSE.txt)。
