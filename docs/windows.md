# 🪟 Windows 10 / 11 平台适配说明（开发中）

## 当前状态
**Windows 独立安装包（`.exe`）目前处于专项适配开发阶段，尚未正式发布。**

我们坚持**不发布无法正常运行或体验缩水的半成品**，因此公开下载页仅上线已经过充分实测的 macOS 版本，Windows 版本将在完成以下专项适配与真机验证后正式上架本仓库的 `downloads/win/` 目录：

1. **Windows 版 WhatsApp Desktop 存储适配**：
   - Windows 微软商店版 WhatsApp Desktop（UWP / WebView2 架构）的本地存储路径与表结构不同于 macOS 的 `ChatStorage.sqlite`，需要独立开发只读快照解析器并确保不锁定原进程文件。
2. **Windows 本地离线 OCR 引擎替换**：
   - macOS 版本内置了零依赖的 Apple Vision 离线视觉鉴伪；Windows 版本将切换为 **Windows 原生 OCR / 本地离线轻量化 OCR 引擎**，同样坚持 0 字节图片上传云端。
3. **Windows 原生桌面通知与开机常驻**：
   - 适配 Windows 10/11 原生 Toast 通知弹窗 + 开机任务计划后台静默守护，并完整保留 iPhone Bark 与微信/企微/飞书/钉钉跨平台手机推送。

---

## 为什么现在建议 Windows 用户先关注本仓库？
- 本仓库一旦发布 Windows `v3.x` 正式版 `.exe` 安装包，会第一时间同步更新首页下载表与 `downloads/SHA256SUMS.txt`。
- 如果你手头同时有 Mac 和 Windows，目前只需在 Mac 上登录同一个 WhatsApp 账号挂在后台，就能实时保护你手机与 Windows 上收到的所有聊天消息，并把危险预警推送到你的手机。
