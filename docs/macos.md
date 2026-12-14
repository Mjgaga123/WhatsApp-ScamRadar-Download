# 🍎 macOS 安装与使用指南（Apple Silicon M1/M2/M3/M4 · v5.2.0）

## 系统要求
- **芯片**：Apple Silicon（M1 / M2 / M3 / M4 系列；Intel 芯片独立版本将在后续发布）
- **系统**：macOS 13 (Ventura) 及以上
- **前提**：电脑上已安装并登录官方 **WhatsApp Desktop**（支持手机 WhatsApp 同步聊天记录到电脑）
- **零额外依赖**：安装包已内置全部运行环境、`5.1底座 + lab.4.2` 反诈引擎、离线 Apple Vision OCR 鉴伪引擎、离线语音/PDF 体检引擎与 WebKit 超清案例长图渲染引擎，**无需安装 Python、无需安装 Xcode、无需使用终端**。

---

## 安装步骤（3 步上手）

### 第 1 步：下载并安装
1. 下载 [`WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg`](../downloads/mac/WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg)。
2. *(可选安全校验)* 核对文件 SHA-256 与 [`downloads/SHA256SUMS.txt`](../downloads/SHA256SUMS.txt) 一致：
   ```bash
   shasum -a 256 ~/Downloads/WhatsApp-ScamRadar-v5.2.0-macOS-arm64.dmg
   ```
3. 双击 `.dmg` 文件，把 **`WhatsApp-ScamRadar.app`** 拖入 **`Applications（应用程序）`**。

### 第 2 步：首次打开放行（未接入 Apple 公证签名前的一次性操作）
首次双击 **`WhatsApp-ScamRadar.app`** 时，macOS 可能会提示“无法打开，因为无法验证开发者”或“来自身份不明的开发者”：
1. 点击弹窗中的 **好（OK）** / **取消（Cancel）**；
2. 打开 **`System Settings（系统设置）`** → **`Privacy & Security（隐私与安全性）`**；
3. 向下滚动到「安全性」区域，找到关于 `WhatsApp-ScamRadar` 的拦截提示，点击 **`Open Anyway（仍要打开）`** 并输入开机密码确认即可（以后再打开都不会再拦截）。

> 如果你习惯用终端，也可以执行一句解除隔离属性后双击打开：
> ```bash
> xattr -cr /Applications/WhatsApp-ScamRadar.app
> open /Applications/WhatsApp-ScamRadar.app
> ```

### 第 3 步：极简 2 步授予只读权限并自动开始体检
由于 WhatsApp 本地数据存放在系统受保护目录 `~/Library/Group Containers/group.net.whatsapp.WhatsApp.shared/`，首次启动若尚无读取权限，界面会自动弹出极简白色授权引导页：
1. 点击蓝色按钮 **「🔓 一键打开授权窗口并定位图标」**，系统会自动同时打开 **`System Settings（系统设置）→ Full Disk Access（完全磁盘访问权限）`** 并在 **`Finder（访达）`** 中高亮选中 **`WhatsApp-ScamRadar.app`**；
2. **把高亮的 `WhatsApp-ScamRadar.app` 图标直接拖进左侧权限列表并打开开关**（或点左下角 `+` 从 `Applications（应用程序）` 中选择它）；
3. 无需任何额外操作——网页会自动感应到授权通过，亮出你当前活跃 WhatsApp 的真实头像，自动走完 5 步深度核查 → 揭晓定性结论 → 展开完整白底排查报告与原图铁证！

---

## 日常“甩手托管”推荐配置
1. 切到控制台第二个页签 **「⚙️ 通知与功能开关配置」**；
2. 填入 **iPhone Bark 推送链接**（App Store 免费搜索 `Bark` 安装复制即可）或微信 Server酱/PushPlus；
3. 保持默认的 **「知情周旋 · 仅危险红线推送」** 开启（不打扰日常观察，只在真正危险时响警报）；
4. 开启 **「防漏监提醒」** 并点击 **「✅ 一键开启开机后台守护」**（由于前台应用与后台守护共用同一个 `.app`，刚才授权一次即可永久生效）；
5. **直接关闭网页即可！** 之后你平时只用手机聊 WhatsApp，Mac 在后台每 2 秒自动静默守护 + 每天定期防潜伏轮查，一旦遇险秒级推到你手机锁屏。

---

## 数据存放与彻底卸载
- **所有用户数据位置**：`~/Library/Application Support/WhatsApp-ScamRadar/`（包含你的本地配置 `config.json`、加密权限保存的 `.env`、只读副本与日志，绝不污染软件本体）。
- **彻底卸载**：
  1. 在控制台点击 **「⏹️ 关闭后台自启」**；
  2. 将 `/Applications/WhatsApp-ScamRadar.app` 移入废纸篓；
  3. *(可选)* 删除 `~/Library/Application Support/WhatsApp-ScamRadar/` 即可不留任何痕迹。
