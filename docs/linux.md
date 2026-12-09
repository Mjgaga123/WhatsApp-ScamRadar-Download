# 🐧 Linux 平台说明

## 为什么 Linux 暂不支持本地桌面直读监控？
WhatsApp 官方目前**没有提供原生 Linux 桌面客户端**（Linux 用户通常通过 Chrome / Firefox 浏览器访问 WhatsApp Web，或使用第三方网页套壳客户端）。

由于缺少官方桌面端本地 SQLite 数据库，WhatsApp-ScamRadar 现阶段的“纯只读隔离本地数据库监控”架构无法在 Linux 上直接开箱运行。

---

## Linux 用户的后续规划与可行方案
1. **后续版本规划（离线导出包分析模式）**：
   - 计划在后续大版本中支持“导入手机 WhatsApp 导出的聊天 `.zip` 压缩包”，让 Linux / Windows / 仅用手机的用户也能在本地一键产出同样的多维度铁证排查报告、离线图片鉴伪与外部大模型证据打包。
2. **现阶段替代方案**：
   - 如果你有闲置的 macOS 设备（如 Mac mini / MacBook），只需在该 Mac 上登录同一 WhatsApp 账号运行 `WhatsApp-ScamRadar`，开启手机 Bark 或微信/企微/飞书/钉钉推送后，你在 Linux 网页版和手机上聊的所有内容都会被同步实时守护。
