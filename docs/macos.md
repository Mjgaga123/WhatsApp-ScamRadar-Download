# 🍎 macOS 安装与使用步骤（Apple Silicon · v5.2.1）

## 系统要求
- **芯片**：Apple Silicon（M1 / M2 / M3 / M4 系列）
- **系统**：macOS 13 (Ventura) 及以上
- **前提**：电脑上已安装并登录官方 **WhatsApp Desktop**（手机 WhatsApp 聊天记录已同步到电脑）
- **零额外依赖**：安装包已内置全部所需离线组件，**无需安装 Python、无需安装 Xcode、无需使用终端**。

---

## 3 步快速上手

### 第 1 步：下载并安装
1. 下载 [`WhatsApp-ScamRadar-v5.2.1-macOS-arm64.dmg`](../downloads/mac/WhatsApp-ScamRadar-v5.2.1-macOS-arm64.dmg)。
2. *(可选安全校验)* 核对文件 SHA-256 与 [`downloads/SHA256SUMS.txt`](../downloads/SHA256SUMS.txt) 一致：
   ```bash
   shasum -a 256 ~/Downloads/WhatsApp-ScamRadar-v5.2.1-macOS-arm64.dmg
   ```
3. 双击 `.dmg` 文件，把 **`WhatsApp-ScamRadar.app`** 拖入右侧 **`Applications（应用程序）`**。

### 第 2 步：首次打开放行（免费公益版无苹果商业公证签名）
首次双击 **`WhatsApp-ScamRadar.app`** 时，macOS 可能会提示“无法打开，因为无法验证开发者”或“来自身份不明的开发者”：
1. 点击弹窗中的 **好（OK）** / **取消（Cancel）**；
2. 打开 **`System Settings（系统设置）`** → **`Privacy & Security（隐私与安全性）`**；
3. 向下滚动到「安全性」区域，找到关于 `WhatsApp-ScamRadar` 的提示，点击 **`Open Anyway（仍要打开）`** 并输入开机密码确认即可（以后再打开都不会再拦截）。

> 如果习惯用终端，也可执行一句解除隔离属性后双击打开：
> ```bash
> xattr -cr /Applications/WhatsApp-ScamRadar.app
> open /Applications/WhatsApp-ScamRadar.app
> ```

### 第 3 步：极简 2 步拖拽授权 → 自动排查并开启守护
由于 WhatsApp 本地数据位于系统隐私目录，首次运行需由你亲手授予一次只读访问权限：
1. 在自动弹出的白色引导页中，点击 **「🔓 一键打开授权窗口并定位图标」**，系统会同时打开 **`System Settings（系统设置）→ Full Disk Access（完全磁盘访问权限）`** 并在 **`Finder（访达）`** 中高亮选中 **`WhatsApp-ScamRadar.app`**；
2. **把高亮的 `WhatsApp-ScamRadar.app` 图标直接拖进左侧权限列表并打开开关**（或点左下角 `+` 从 `Applications（应用程序）` 中勾选它）；
3. 授权生效后，页面自动亮出你本机当前活跃 WhatsApp 的真实头像，走完 5 步全盘核查 → 先揭晓定性结论 → 自动展开完整白底报告！

---

## 日常后台静默守护配置（配完即可关网页）
1. 切到控制台第二个页签 **「⚙️ 通知与功能开关配置」**；
2. 填入你的手机推送渠道（支持 iPhone Bark 或微信/企微/飞书/钉钉 Webhook）；
3. 保持默认的 **「仅危险红线推送」** 降噪模式开启，按需开启 **「亲友紧急联动」** 与 **「防漏监提醒」**；
4. 点击 **「✅ 一键开启开机后台守护」** 后直接关闭网页即可，日常由后台静默值守。

> 提示：后台守护受电脑开机/休眠状态、系统权限与客户端升级等因素影响，不构成 24 小时永不漏报的商业担保；遇到资金往来请始终独立核实。

---

## 彻底卸载
1. 先在控制台点击 **「⏹️ 关闭后台自启」**；
2. 将 `/Applications/WhatsApp-ScamRadar.app` 移入废纸篓；
3. *(可选)* 删除 `~/Library/Application Support/WhatsApp-ScamRadar/` 即可清空全部本地数据。
