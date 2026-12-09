# WhatsApp-ScamRadar · 官方下载与安装指南 (v5.0.0)

> **100% 本地只读、隐私优先的 WhatsApp 防诈骗实时哨兵与家庭守护工具**  
> **双击启动即出带真实头像与聊天原图的《深度诈骗排查报告》→ 实时美股行情打假 & 仙股收割雷达 → 离线语音转写 / PDF 假牌照体检 / 假 APP 与 TestFlight 收网拦截 / 官方持牌监管库一键直链核查 → 「亲友守门人」资金红线隐私联动报警 → 一键输出 1:1 网页排版超清案例长图或一键信息打包给外部大模型深度分析！**

> ⚠️ **安全声明**：本仓库为 **WhatsApp-ScamRadar 官方唯一公开下载发布页**（仅发布官方打包安装包与纯数据特征词库，**不包含闭源核心源码**）。请务必核对下方 `SHA-256` 校验值，切勿下载安装任何来路不明的第三方修改版或“破解版”。

---

## 一、各操作系统下载与适配状态（macOS / Windows / Linux）

| 操作系统 | 当前状态 | 安装包 / 下载直链 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **🍎 macOS（Apple Silicon · M1/M2/M3/M4）** | **✅ 已正式发布（v5.0.0）** | [**⬇️ 点击下载 `WhatsApp-ScamRadar-v5.0.0-macOS-arm64.dmg` (4.4 MB)**](https://github.com/Mjgaga123/WhatsApp-ScamRadar-Download/raw/main/downloads/mac/WhatsApp-ScamRadar-v5.0.0-macOS-arm64.dmg) | [查看 macOS 安装与权限指引](docs/macos.md) |
| **🍎 macOS（Intel 芯片）** | 🟡 规划构建中 | 即将补充 Intel 原生构建包 | [查看 macOS 说明](docs/macos.md) |
| **🪟 Windows 10 / 11** | 🚧 专项适配开发中 | 敬请期待（正在适配 Windows 版 WhatsApp 数据库与本地 OCR） | [查看 Windows 适配进度说明](docs/windows.md) |
| **🐧 Linux** | ℹ️ 暂不支持本地直读 | WhatsApp 官方无原生 Linux 桌面客户端 | [查看 Linux 说明与替代方案](docs/linux.md) |

- **官方文件校验值（SHA-256）**：详见 [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt)
  - `WhatsApp-ScamRadar-v5.0.0-macOS-arm64.dmg`：`6a4272a7d1b00b42deb41f1539246f36b4aedd8bc52fcc50a547a1221363135e`

---

## 二、两种安装方式（macOS）

### 方式 1：普通用户 3 步双击安装（免终端、免装 Python/Xcode）
1. 点击上方链接下载 **`WhatsApp-ScamRadar-v5.0.0-macOS-arm64.dmg`**；
2. 双击打开 `.dmg`，将 **`WhatsApp-ScamRadar.app`** 拖进右侧 **`Applications（应用程序）`** 文件夹；
3. 打开 **`Applications（应用程序）`** 双击图标运行，首次按提示放行安全验证并授予 `Full Disk Access（完全磁盘访问权限）` 后，浏览器会自动弹出白底 **《深度诈骗排查报告》**！
   - 完整图文步骤与常见问题见 👉 **[`docs/macos.md`](docs/macos.md)**

### 方式 2：把下面这句话直接发给你的 AI 助手一键安装（适合使用 Antigravity / Cursor / Claude Code 等 AI 工具的用户）
直接复制下面整段发给你的 AI：

```text
请帮我从官方公开下载仓库 https://github.com/Mjgaga123/WhatsApp-ScamRadar-Download 安装并启动最新版 WhatsApp-ScamRadar（macOS Apple Silicon）：
1. 下载 downloads/mac/WhatsApp-ScamRadar-v5.0.0-macOS-arm64.dmg，并对照 downloads/SHA256SUMS.txt 核验 SHA-256 一致；
2. 挂载 .dmg 将 WhatsApp-ScamRadar.app 复制到 /Applications/，清除隔离属性后启动它；
3. 如果需要我在 macOS 系统设置里开启「完全磁盘访问权限」，请一步步指引我操作，启动后帮我打开本地排查控制台 http://127.0.0.1:8766。
```

---

## 三、核心产品亮点（v5.0.0 阶段成果）

1. **👨‍👩‍👧 亲友守门人（紧急联系人）红线联动报警（v5.0 新增）**
   - 可绑定家人/子女/伴侣的 Bark 或微信 Webhook 通道，平时日常聊天**绝不打扰也不转发聊天原文与对方姓名**；**仅当触发资金/安全级极高危红线**（转账/USDT/假 APP 安装包/TestFlight/语音催入金/假 PDF 敲诈函/远程控屏/裸聊敲诈/小盘仙股收割）时，向紧急联系人推送脱敏红警提醒第一时间致电核实。
2. **📈 实时美股行情联动验真 & 仙股收割雷达（v5.0 新增 · 独立开关）**
   - 免 API Key 接入免费公开美股实时/历史行情接口（**仅传股票代码，0 字节图片或聊天外发**），自动抓出持仓截图现价越界、战绩表周日/休市日凭空交易、历史卖出价超出真实最高价；并自动区分“正规大盘养信任诱饵（静默留档）”与“低流动性小盘仙股砸盘收割（2 秒红警）”。
3. **🛡️ 堵死收网期 3 大文字监控死角（v5.0 新增 · 0 字节上传云端）**
   - **🎙️ 离线语音转文字反诈**：本机原生离线转写高危 WhatsApp 语音消息，专防骗子“改发语音催入金绕开文字留痕”。
   - **📄 PDF 假牌照/假合同离线深扫 & 假 APP/TestFlight 专项红警**：原生 `PDFKit` 离线体检 PDF 抓假监管牌照、假保本协议、账户冻结/缴税敲诈函与内嵌钱包；同步强拦截 `TestFlight`、企业描述文件（`.mobileconfig`）、`.apk/.ipa/.dmg` 及远控下载链接。
   - **🏛️ 套牌机构一键官方持牌监管库直链核查**：报告自动提供 **FINRA BrokerCheck / SEC IAPD / 香港证监会 SFC / 中国证监会** 一键核验入口，用“官方登记域名一致铁律”击穿套牌老牌券商话术。
4. **🖼️ 一键输出 1:1 网页排版超清案例分享长图 + 📦 一键信息打包给外部大模型深度分析**
   - 100% 本机离线渲染 2K 超清长图（默认开启公开分享匿名化，安全发朋友圈/小红书助人避坑）；支持一键打包 `.zip` / `.md`（含原图与专业反诈提示词）直接拖进豆包、DeepSeek、ChatGPT、Gemini 做零配置云端二次复核。
5. **🔎 确定性《深度诈骗排查报告》+ 离线图片鉴伪 + 真实头像多团伙分簇 + 强制定期防潜伏轮查**
   - 内置 Apple Vision 离线视觉鉴伪（时区穿帮、高精度持仓乘法算术穿帮、券商小数位漏零、跨人同电量模板、旧照年份穿帮），五大诈骗类型独立分簇，强制常驻按天/每 3 天/按周防潜伏轮查与每 6 小时特征库热更新。

---

## 四、隐私安全承诺与免责声明

- **100% 纯只读隔离**：仅只读拷贝本机 WhatsApp 数据库副本进行分析，绝不操作 WhatsApp 软件界面、绝不发送任何消息、绝不锁库。
- **数据完全留在你自己电脑**：所有配置、聊天快照、缓存与日志均保存在本机 `~/Library/Application Support/WhatsApp-ScamRadar/`，默认纯离线运行（0 字节外发，0 字节图片上传云端）。
- **紧急报警与免责提示**：
  - 如您已经发生资金转账、泄露敏感证件/银行卡密码或遭受裸聊/隐私敲诈，**切勿抱有任何侥幸心理继续转一分钱**（切勿轻信“解冻费/个人所得税/封口费”），请立刻保存聊天记录、转账凭证及本工具导出的证据包，第一时间拨打全国反诈专线 **96110** 或 **110**（海外请联系当地警方）报案。
  - 本工具及分析报告仅供个人设备合法防骗参考，不构成法律意义上的司法鉴定或投资建议；严禁用于未经授权读取他人通信数据。详见 [`DISCLAIMER.md`](DISCLAIMER.md)。
