# 🍎 macOS 安装与「1 分钟防骗体检」步骤（Apple Silicon · v5.2.0）

## 系统要求
- **芯片**：Apple Silicon（M1 / M2 / M3 / M4 系列）
- **系统**：macOS 13 (Ventura) 及以上
- **前提**：电脑上已安装并登录官方 **WhatsApp Desktop**（手机 WhatsApp 聊天记录已同步到电脑）
- **零额外依赖**：安装包已内置全部运行环境、离线图片鉴伪引擎、离线语音/PDF 体检引擎与超清案例长图渲染引擎，**无需安装 Python、无需安装 Xcode、无需使用终端**。

---

## 3 步完成一次「1 分钟防骗深度体检」

### 第 1 步：下载并安装
1. 下载 [`WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg`](../downloads/mac/WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg)。
2. *(可选安全校验)* 核对文件 SHA-256 与 [`downloads/SHA256SUMS.txt`](../downloads/SHA256SUMS.txt) 一致：
   ```bash
   shasum -a 256 ~/Downloads/WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg
   ```
3. 双击 `.dmg` 文件，把 **`WhatsApp-ScamRadar.app`** 拖入右侧 **`Applications（应用程序）`**。

### 第 2 步：首次打开放行（免费公益版未购买苹果商业公证签名）
首次双击 **`WhatsApp-ScamRadar.app`** 时，macOS 可能会提示“无法打开，因为无法验证开发者”或“来自身份不明的开发者”：
1. 点击弹窗中的 **好（OK）** / **取消（Cancel）**；
2. 打开 **`System Settings（系统设置）`** → **`Privacy & Security（隐私与安全性）`**；
3. 向下滚动到「安全性」区域，找到关于 `WhatsApp-ScamRadar` 的提示，点击 **`Open Anyway（仍要打开）`** 并输入开机密码确认即可（以后再打开都不会再拦截）。

> 如果习惯用终端，也可执行一句解除隔离属性后双击打开：
> ```bash
> xattr -cr /Applications/WhatsApp-ScamRadar.app
> open /Applications/WhatsApp-ScamRadar.app
> ```

### 第 3 步：极简 2 步授予只读权限 → 自动出体检报告
由于 WhatsApp 本地数据位于系统隐私目录 `~/Library/Group Containers/group.net.whatsapp.WhatsApp.shared/`，首次运行需由你亲手授予一次只读访问权限：
1. 在自动弹出的白色引导页中，点击 **「🔓 一键打开授权窗口并定位图标」**，系统会同时打开 **`System Settings（系统设置）→ Full Disk Access（完全磁盘访问权限）`** 并在 **`Finder（访达）`** 中高亮选中 **`WhatsApp-ScamRadar.app`**；
2. **把高亮的 `WhatsApp-ScamRadar.app` 图标直接拖进左侧权限列表并打开开关**（或点左下角 `+` 从 `Applications（应用程序）` 中勾选它）；
3. 授权生效后，页面自动亮出你本机当前活跃 WhatsApp 的真实头像，走完 5 步深度核查 → 先揭晓清晰定性结论 → 自动展开带头像图谱与聊天原图铁证的完整白底体检报告！

---

## 看完体检报告后，你还可以做什么？
- **🖼️ 一键输出匿名案例长图**：自动打码隐去真实身份后导出 1:1 超清长图，方便发给亲友或发到小红书/朋友圈帮更多人避坑；
- **📦 一键打包给外部大模型二次复核**：把脱敏后的证据包 `.zip` / `.md` 直接发给豆包、DeepSeek、ChatGPT、Gemini，听听最强云端大模型的独立第二意见；
- **⚙️ 可选辅助提醒（非必需）**：如果你打算继续观察一段时间，也可在第二个页签按需配置 iPhone Bark / 微信推送与防漏监提醒（注意：受电脑休眠、权限变动或软件升级影响，任何本地工具都不承诺“24 小时绝对不漏报”，遇到资金往来请始终以自己的核实为准）。

---

## 数据存放与彻底卸载
- **所有本地数据位置**：`~/Library/Application Support/WhatsApp-ScamRadar/`（包含本地快照、缓存与配置，100% 留在你自己的电脑）。
- **彻底卸载**：
  1. 如曾开启可选后台守护，先在控制台点击 **「⏹️ 关闭后台自启」**；
  2. 将 `/Applications/WhatsApp-ScamRadar.app` 移入废纸篓；
  3. *(可选)* 删除 `~/Library/Application Support/WhatsApp-ScamRadar/` 即可完全清空不留痕迹。
