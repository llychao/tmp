# AGENTS.md

## 项目用途

这个仓库用于临时文件递送。用户需要下载图片合集、ZIP 等文件时，优先使用本仓库的 GitHub Release 附件，而不是在聊天中逐张发送图片、依赖资料库预览页或第三方临时网盘。

## 发布与下载

- 使用简洁的日期/主题标签，例如 `wallpapers-YYYYMMDD`；同一批次可追加独立命名的附件。不把大型 ZIP 提交到 Git 历史，仅上传至 GitHub Release。
- 用户点名发布后直接执行；仅操作 `llychao/tmp`。如果通过已有授权环境使用 GitHub Token，绝不在输出、日志、代码或附件中暴露 Token。
- 上传前检查 ZIP 可解压、文件数量、字节大小与 SHA-256
- 将验证通过的 `https://github.com/llychao/tmp/releases/download/<tag>/<filename>` 直链发给用户，不在聊天中重复发送大图或压缩包。
- 不擅自删除、覆盖旧 Release/Tag 或无关附件；不修改其他仓库。如果遇到访问限制、发布失败或校验不一致，如实报告并修复，不能宣称发布成功。
