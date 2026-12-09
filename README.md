# WhatsApp-ScamRadar · 官方下载与安装指南 (v3.5.0)

> **100% 本地只读、隐私优先的 WhatsApp 防诈骗实时哨兵与排查工具**  
> **双击启动即出带真实头像与聊天原图的《深度诈骗排查报告》→ 右侧随时向 AI 深挖细节或一键打包给外部顶尖大模型复核 → 配完手机推送即可关闭网页甩手托管！**

> ⚠️ **安全声明**：本仓库为 **WhatsApp-ScamRadar 官方唯一公开下载发布页**（仅发布官方打包安装包与纯数据特征词库，**不包含闭源核心源码**）。请务必核对下方 `SHA-256` 校验值，切勿下载安装任何来路不明的第三方修改版或“破解版”。

---

## 一、各操作系统下载与适配状态（macOS / Windows / Linux）

| 操作系统 | 当前状态 | 安装包 / 下载直链 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **🍎 macOS（Apple Silicon · M1/M2/M3/M4）** | **✅ 已正式发布（v3.5.0）** | [**⬇️ 点击下载 `WhatsApp-ScamRadar-v3.5.0-macOS-arm64.dmg` (4.9 MB)**](https://github.com/Mjgaga123/WhatsApp-ScamRadar-Download/raw/main/downloads/mac/WhatsApp-ScamRadar-v3.5.0-macOS-arm64.dmg) | [查看 macOS 安装与权限指引](docs/macos.md) |
| **🍎 macOS（Intel 芯片）** | 🟡 规划构建中 | 即将补充 Intel 原生构建包 | [查看 macOS 说明](docs/macos.md) |
| **🪟 Windows 10 / 11** | 🚧 专项适配开发中 | 敬请期待（正在适配 Windows 版 WhatsApp 数据库与本地 OCR） | [查看 Windows 适配进度说明](docs/windows.md) |
| **🐧 Linux** | ℹ️ 暂不支持本地直读 | WhatsApp 官方无原生 Linux 桌面客户端 | [查看 Linux 说明与替代方案](docs/linux.md) |

- **官方文件校验值（SHA-256）**：详见 [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt)
  - `WhatsApp-ScamRadar-v3.5.0-macOS-arm64.dmg`：`68e6a42ab27fa935693b987a41e38738dbf8e36972cc90fc1ed4354eab2624ef`

---

## 二、两种安装方式（macOS）

### 方式 1：普通用户 3 步双击安装（免终端、免装 Python/Xcode）
1. 点击上方链接下载 **`WhatsApp-ScamRadar-v3.5.0-macOS-arm64.dmg`**；
2. 双击打开 `.dmg`，将 **`WhatsApp-ScamRadar.app`** 拖进右侧 **`Applications（应用程序）`** 文件夹；
3. 打开 **`Applications（应用程序）`** 双击图标运行，首次按提示放行安全验证并授予 `Full Disk Access（完全磁盘访问权限）` 后，浏览器会自动弹出白底 **《深度诈骗排查报告》**！
   - 完整图文步骤与常见问题见 👉 **[`docs/macos.md`](docs/macos.md)**

### 方式 2：把下面这句话直接发给你的 AI 助手一键安装（适合使用 Antigravity / Cursor / Claude Code 等 AI 工具的用户）
直接复制下面整段发给你的 AI：

```text
请帮我从官方公开下载仓库 https://github.com/Mjgaga123/WhatsApp-ScamRadar-Download 安装并启动最新版 WhatsApp-ScamRadar（macOS Apple Silicon）：
1. 下载 downloads/mac/WhatsApp-ScamRadar-v3.5.0-macOS-arm64.dmg，并对照 downloads/SHA256SUMS.txt 核验 SHA-256 一致；
2. 挂载 .dmg 将 WhatsApp-ScamRadar.app 复制到 /Applications/，清除隔离属性后启动它；
3. 如果需要我在 macOS 系统设置里开启「完全磁盘访问权限」，请一步步指引我操作，启动后帮我打开本地排查控制台 http://127.0.0.1:8766。
```

---

## 三、核心产品亮点（v3.5.0）

1. **🔎 安装第一步直出确定性《深度诈骗排查报告》**
   - 告别冰冷的“综合评分”，直接给出清晰定性结论、涉案团伙关系图谱与分章节铁证。
   - **内置离线多模态图片鉴伪（Apple Vision OCR，0 字节上传云端）**：自动抓出美东冬/夏令时穿帮、持仓单乘法算术穿帮（`股数 × 现价 ≠ 市值`）、不同群友同电量 P 图模板、以及所谓“刚拍的”生活照往年年份/过期广告牌穿帮。
   - **全章节聊天原图画廊**：每条铁证直接嵌入聊天/群内原图，支持全屏灯箱放大核对。
2. **🛡️ 全域锁定与自动纳管 + 真实头像多团伙分簇**
   - 自动串联私聊引流人、聊天带出人、拉进的高危群及群核心管理员，展示真实头像并全员自动列入 2 秒级监控。
   - 覆盖 **情感杀猪盘 + 假投资/克隆券商**、**骗色 / 裸聊敲诈**、**兼职刷单垫资**、**冒充公检法远程控屏**、**盗号/窃取私钥** 五大类型，不同团伙自动分离定性。
3. **💬 右侧 AI 细节深挖抽屉 + 📦 一键打包外部顶尖大模型复核**
   - 随时点击每条铁证下方按钮呼出右侧抽屉，支持纯本地离线问答 + 聊天记录实时反查，也可在网页内按需接入 DeepSeek / Gemini / OpenAI 兼容 / 本机离线 Ollama。
   - 支持**一键导出完整 `.zip` 证据包 / 单文件 `.md` / 一键复制精简提示词**（默认自动隐私打码），直接发给 ChatGPT / Gemini / Claude / DeepSeek / 豆包做二次深度复核或留证报警。
4. **🔕 知情周旋降噪开关 + 🔍 强制常驻定期防潜伏轮查**
   - 默认开启「知情周旋 · 仅危险红线推送」：常规中低危信号静默留档不打扰，仅踩到转账/USDT/安装包/山寨域名/裸聊敲诈/屏幕共享/群管理员私聊等红线才推 iPhone Bark / 微信 / 桌面强提醒。
   - 强制常驻 **每日 / 每 3 天 / 每周定期防潜伏轮查**：针对初期纯聊日常或白名单联系人后台静默抽查，一旦后期露马脚立刻自动提拔监控并报警。

---

## 四、隐私安全承诺与免责声明

- **100% 纯只读隔离**：仅只读拷贝本机 WhatsApp 数据库副本进行分析，绝不操作 WhatsApp 软件界面、绝不发送任何消息、绝不锁库。
- **数据完全留在你自己电脑**：所有配置、聊天快照、缓存与日志均保存在本机 `~/Library/Application Support/WhatsApp-ScamRadar/`，默认纯离线运行（0 字节外发，0 字节图片上传云端）。
- **紧急报警与免责提示**：
  - 如您已经发生资金转账、泄露敏感证件/银行卡密码或遭受裸聊/隐私敲诈，**切勿抱有任何侥幸心理继续转一分钱**（切勿轻信“解冻费/个人所得税/封口费”），请立刻保存聊天记录、转账凭证及本工具导出的证据包，第一时间拨打全国反诈专线 **96110** 或 **110**（海外请联系当地警方）报案。
  - 本工具及分析报告仅供个人设备合法防骗参考，不构成法律意义上的司法鉴定或投资建议；严禁用于未经授权读取他人通信数据。详见 [`DISCLAIMER.md`](DISCLAIMER.md)。
