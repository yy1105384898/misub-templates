# MiSub 规则模板仓库

存放用于 MiSub 内置渲染引擎的规则模板。

## 链式代理模板（工作与 AI 精简版 · 三模式切换）

- 模板文件：`mihomo-residential-chain.yaml`
- GitHub Raw 链接：
  `https://raw.githubusercontent.com/yy1105384898/misub-templates/main/mihomo-residential-chain.yaml`
- jsDelivr 加速链接（若 MiSub 拉取 GitHub Raw 超时可用）：
  `https://cdn.jsdelivr.net/gh/yy1105384898/misub-templates@main/mihomo-residential-chain.yaml`

### 三种出口模式

- **`🔗 链式家宽`**（本机 → `🔗 前置中转` → 家宽/住宅落地）：适合直连慢的家宽/静态住宅节点，由中转提速。
- **`🏠 直连家宽`**（本机 → 家宽/住宅落地，**不经过中转**）：适合本身直连就快的家宽节点。
- **`🚀 仅走中转`**（本机 → 普通中转节点，**不经过家宽/住宅**）：适合日常高速上网、拉代码与看油管。

### 分流策略组一览

- **`🤖 AI 服务`**（默认 `🔗 链式家宽`）：OpenAI / Claude / Gemini / Antigravity / Grok / Perplexity / Cursor / Copilot
- **`🔍 Google 服务`**（默认 `🔗 链式家宽`）：Google 搜索 / Gmail / Drive / Cloud
- **`📹 油管视频`**（默认 `🚀 仅走中转`）：YouTube（独立分组，避免视频流量耗尽家宽）
- **`🐱 代码开发`**（默认 `🚀 仅走中转`）：GitHub / Docker / Cloudflare / Vercel / npm / PyPI / StackOverflow
- **`Ⓜ️ 微软服务`**（默认 `🚀 仅走中转`）：Microsoft / OneDrive（可切 `DIRECT`）
- **`📲 电报消息`**（默认 `🚀 仅走中转`）：Telegram
- **`🇨🇳 国内直连`**（默认 `DIRECT`）：国内域名/IP 及 Apple 国内 CDN
- **`🐟 漏网之鱼`**（默认 `🚀 节点选择`）：其他所有海外站点
- **`🌐 DNS 出口`**（默认 `🔗 链式家宽`，备选 `🚀 仅走中转` / `🏠 直连家宽`，不含 `DIRECT`）：专供国外 DoH 解析，保持 DNS 出口地区与落地一致。
