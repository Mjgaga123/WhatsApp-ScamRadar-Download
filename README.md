# WhatsApp-ScamRadar · 官方下载与安装指南 (v5.2.0)

> **100% 本地只读、隐私优先的 WhatsApp 防诈骗实时哨兵与家庭守护工具**  
> **双击打开自动定位本机活跃 WhatsApp 账号头像 → 4 阶段权威深度核查与定性结论揭晓 → 融合 5.1 底座 + lab.4.2 跨消息上下文反诈引擎 → 实时美股行情打假 & 仙股收割雷达 → 离线语音转写 / PDF 假牌照体检 / 假 APP 与 TestFlight 拦截 → 「亲友守门人」红线联动与「防漏监」断监提醒 → 一键输出 1:1 超清案例长图或外部大模型证据包！**

> ⚠️ **安全声明**：本仓库为 **WhatsApp-ScamRadar 官方唯一公开下载发布页**（仅发布官方打包安装包与纯数据特征词库，**不包含闭源核心源码**）。请务必核对下方 `SHA-256` 校验值，切勿下载安装任何来路不明的第三方修改版或“破解版”。

---

## 一、各操作系统下载与适配状态（macOS / Windows / Linux）

| 操作系统 | 当前状态 | 安装包 / 下载直链 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **🍎 macOS（Apple Silicon · M1/M2/M3/M4）** | **✅ 已正式发布（v5.2.0）** | [**⬇️ 点击下载 `WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg` (4.6 MB)**](https://github.com/Mjgaga123/WhatsApp-ScamRadar-Download/raw/main/downloads/mac/WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg) | [查看 macOS 安装与权限指引](docs/macos.md) |
| **🍎 macOS（Intel 芯片）** | 🟡 规划构建中 | 即将补充 Intel 原生构建包 | [查看 macOS 说明](docs/macos.md) |
| **🪟 Windows 10 / 11** | 🚧 专项适配开发中 | 敬请期待（正在适配 Windows 版 WhatsApp 数据库与本地 OCR） | [查看 Windows 适配进度说明](docs/windows.md) |
| **🐧 Linux** | ℹ️ 暂不支持本地直读 | WhatsApp 官方无原生 Linux 桌面客户端 | [查看 Linux 说明与替代方案](docs/linux.md) |

- **官方文件校验值（SHA-256）**：详见 [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt)
  - `WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg`：`ed06a998a0f1f7f17e757a88feadff234ebff5ed69f84db3c69a902c76d2d452`

---

## 二、两种安装方式（macOS）

### 方式 1：普通用户 3 步双击安装（免终端、免装 Python/Xcode）
1. 点击上方链接下载 **`WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg`**；
2. 双击打开 `.dmg`，将 **`WhatsApp-ScamRadar.app`** 拖进右侧 **`Applications（应用程序）`** 文件夹；
3. 打开 **`Applications（应用程序）`** 双击图标运行，首次按界面极简 2 步引导放行 `Full Disk Access（完全磁盘访问权限）` 后，系统自动感应放行并进入 **本机 WhatsApp 账号联动 → 5 步深度核查 → 定性结论揭晓 → 完整白底防诈报告**！
   - 完整图文步骤与常见问题见 👉 **[`docs/macos.md`](docs/macos.md)**

### 方式 2：把下面这句话直接发给你的 AI 助手一键安装（适合使用 Antigravity / Cursor / Claude Code 等 AI 工具的用户）
直接复制下面整段发给你的 AI：

```text
请帮我从官方公开下载仓库 https://github.com/Mjgaga123/WhatsApp-ScamRadar-Download 安装并启动最新版 WhatsApp-ScamRadar（macOS Apple Silicon）：
1. 下载 downloads/mac/WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg，并对照 downloads/SHA256SUMS.txt 核验 SHA-256 一致；
2. 挂载 .dmg 将 WhatsApp-ScamRadar.app 复制到 /Applications/，清除隔离属性后启动它；
3. 如果需要我在 macOS 系统设置里开启「完全磁盘访问权限」，请一步步指引我把 WhatsApp-ScamRadar.app 拖入放行，启动后打开 http://127.0.0.1:8766/?launch=1。
```

---

## 三、核心产品亮点（v5.2.0 升级成果）

1. **🧠 全新融合 `5.1底座 + lab.4.2` 跨消息上下文反诈引擎（v5.2 新增）**
   - 覆盖换号催款、代付/垫付、解冻费/释放费预付、验证码索取、隐蔽投资诱导与跨句拼接套路，并内置反诈科普/提醒语境过滤，高检出率同时显著降低误报；支持 300 条分页断点续扫与前缀游标确认，杜绝漏消息。
2. **🛡️ 4 阶段权威启动核查 + 本机活跃 WhatsApp 账号头像核验（v5.2 新增）**
   - 双击启动秒开页面：**① 自动定位本机活跃 WhatsApp 数据库并亮出你的真实头像与脱敏尾号 → ② 5 步沉稳全盘实时核查（带 3 格实时指标与真实耗时） → ③ 翡翠绿「深度防诈排查报告已签发」停顿确认 → ④ 核心定性结论揭晓屏（支持悬停细读）→ 自动展开完整白底报告**。
   - **极简 2 步授权**：缺权限时支持一键同时打开系统权限页与 `Finder（访达）` 自动高亮软件图标，把图标拖进权限列表拨开开关即可自动开扫，全程零路径、零终端。
3. **🩺 防漏监看门狗 & 监控状态提醒（v5.2 新增）**
   - 后台自动监测读库健康度：连续 30 秒无法读取 WhatsApp 新消息（如权限变动或软件掉线）立即发 macOS 桌面横幅 + iPhone Bark 提醒，恢复读取自动通知，并支持可选「每天定时确认没掉线」。
4. **👨‍👩‍👧 亲友守门人红线联动 + 📈 实时美股行情打假 & 仙股雷达 + 🎙️ 语音/PDF/假 APP 死角防线**
   - 亲友通道平时绝不打扰不传原文，仅触发资金/安全红线时推送脱敏红警；免 API Key 公开美股行情核验（仅传股票代码，0 字节图片与聊天外发）；原生离线语音转文字与 PDF 假牌照体检；一键直达 FINRA / SEC / 香港证监会 SFC / 中国证监会核验。
5. **🖼️ 一键输出 1:1 网页排版超清案例分享长图 + 📦 一键打包给外部大模型 + 💬 AI 细节追问**
   - 100% 本地离线渲染 2K 超清匿名化分享长图；一键打包 `.zip` / `.md` 直接发给豆包、DeepSeek、ChatGPT、Gemini 复核；右侧 AI 追问抽屉升级支持实时日期与跨日聊天检索。

---

## 四、隐私安全承诺与免责声明

- **100% 纯只读隔离**：仅只读拷贝本机 WhatsApp 数据库副本进行分析，绝不操作 WhatsApp 软件界面、绝不发送任何消息、绝不锁库。
- **数据完全留在你自己电脑**：所有配置、聊天快照、缓存与日志均保存在本机 `~/Library/Application Support/WhatsApp-ScamRadar/`，默认纯离线运行（0 字节外发，0 字节图片上传云端）。
- **紧急报警与免责提示**：
  - 如您已经发生资金转账、泄露敏感证件/银行卡密码或遭受裸聊/隐私敲诈，**切勿抱有任何侥幸心理继续转一分钱**（切勿轻信“解冻费/个人所得税/封口费”），请立刻保存聊天记录、转账凭证及本工具导出的证据包，第一时间拨打全国反诈专线 **96110** 或 **110**（海外请联系当地警方）报案。
  - 本工具及分析报告仅供个人设备合法防骗参考，不构成法律意义上的司法鉴定或投资建议；严禁用于未经授权读取他人通信数据。详见 [`DISCLAIMER.md`](DISCLAIMER.md)。
