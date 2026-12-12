# MiSub 规则模板仓库

存放用于 MiSub 内置渲染引擎的规则模板。

## 链式代理模板（工作与 AI 精简版 · 家宽链式 + 国家中转）

- 模板文件：`mihomo-residential-chain.yaml`
- GitHub Raw 链接：
  `https://raw.githubusercontent.com/yy1105384898/misub-templates/main/mihomo-residential-chain.yaml`
- jsDelivr 加速链接（若 MiSub 拉取 GitHub Raw 超时可用）：
  `https://cdn.jsdelivr.net/gh/yy1105384898/misub-templates@main/mihomo-residential-chain.yaml`

### 出口分组

- **`🔗 前置中转-家宽落地`**（本机 → `🔗 前置中转` → 家宽/住宅落地）：适合直连慢的家宽/静态住宅节点，由中转提速。
- **`🏠 直连家宽`**（本机 → 家宽/住宅落地，**不经过中转**）：适合本身直连就快的家宽节点。
- **`♻️ 自动选择`**（`url-test`）：从全部非家宽/住宅的中转节点中自动测速选最快。
- **国家/地区纯中转组**（均自动排除家宽/住宅与落地副本，`url-test` 同地区内自动测速选最快）：`🇭🇰 香港中转`、`🇯🇵 日本中转`、`🇸🇬 新加坡中转`、`🇺🇸 美国中转`、`🇹🇼 台湾中转`、`🇰🇷 韩国中转`、`🇪🇺 欧洲中转`；另有 **`🌍 其他地区`** 兜底收纳土耳其、越南、菲律宾、印度等冷门地区节点。

### 分流策略组一览

- **`🤖 AI 服务`**（默认 `🔗 前置中转-家宽落地`）：OpenAI / Claude / Gemini / Antigravity（反重力）/ Grok / Perplexity / Cursor / Copilot
- **`🔍 Google 服务`**（默认 `🔗 前置中转-家宽落地`）：Google 搜索 / Gmail / Drive / Cloud
- **`📹 油管视频`**（默认 `🇸🇬 新加坡中转`）：YouTube
- **`🐱 代码开发`**（默认 `🇯🇵 日本中转`）：GitHub / Docker / Cloudflare / Vercel / npm / PyPI / StackOverflow
- **`Ⓜ️ 微软服务`**（默认 `🇭🇰 香港中转`）：Microsoft / OneDrive（可切 `DIRECT`）
- **`🍎 苹果服务`**（默认 `DIRECT`）：Apple 海外服务（美区 ID / TestFlight / Apple Intelligence 等可切地区或家宽；国区 CDN 走 `🇨🇳 国内直连`）
- **`📲 电报消息`**（默认 `🇭🇰 香港中转`）：Telegram
- **`🇨🇳 国内直连`**（默认 `DIRECT`）：国内域名/IP 及 Apple 国内 CDN
- **`🐟 漏网之鱼`**（默认 `🚀 节点选择`）：其他所有海外站点
- **`🌐 DNS 出口`**（默认 `🔗 前置中转-家宽落地`，仅国外分组，不含 `DIRECT`）：专供国外 DoH 解析。

### 更新日志

- **2026-12-12**：`🚀 节点选择` 开启 `include-all-proxies: true`（排除 `🔗 落地|` 副本），支持直接手选全部单节点。
- **2026-12-12（`499363d`）**：新增 `🇰🇷 韩国中转`（`url-test`）与 `🌍 其他地区` 兜底分组，自动收纳土耳其、越南、菲律宾、印度等冷门地区中转节点。
- **2026-12-11（`61661d5`）**：统一海外分流组前 4 项顺序为 `♻️ 自动选择` → `🚀 节点选择` → `DIRECT` → `REJECT`；国内、微软、苹果分组保持 `DIRECT` → `REJECT` 在前。
- **2026-12-11（`6675603` / `26b781e`）**：新增全局 `♻️ 自动选择`（`url-test` 排除家宽/落地副本）并置于策略组列表首位。
- **2026-12-11（`ae1e9d6` / `70e4600`）**：链式落地组规范命名为 `🔗 前置中转-家宽落地`，`🌐 DNS 出口` 加入 `🚀 节点选择` 与 `♻️ 自动选择`。
- **2026-12-11（`72c3706` ~ `7b410b7`）**：新增 6 个国家/地区 `url-test` 中转组、苹果服务分组、Antigravity AI 域名及常用直连/PT 规则。
- **2026-12-11（`e73b0be` / `91e3711`）**：初始化家宽链式代理与工作/AI 精简分流模板（`🔗 前置中转-家宽落地` + `🏠 直连家宽` + 纯国外 `🌐 DNS 出口`）。
