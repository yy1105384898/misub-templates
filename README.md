# MiSub 规则模板仓库

存放用于 MiSub 内置渲染引擎的规则模板。

## 链式代理模板（支持链式家宽 / 直连家宽 / 仅走中转三模式切换）

- 模板文件：`mihomo-residential-chain.yaml`
- GitHub Raw 链接：
  `https://raw.githubusercontent.com/yy1105384898/misub-templates/main/mihomo-residential-chain.yaml`
- jsDelivr 加速链接（若 MiSub 拉取 GitHub Raw 超时可用）：
  `https://cdn.jsdelivr.net/gh/yy1105384898/misub-templates@main/mihomo-residential-chain.yaml`

### 客户端使用（Mihomo / Clash Meta 内核）

订阅提供 3 种可独立切换与分流混用的出口模式：

- **`🔗 链式家宽`**（本机 → `🔗 前置中转` → 家宽/住宅落地）：适合直连慢的家宽/静态住宅节点，由中转提速。
- **`🏠 直连家宽`**（本机 → 家宽/住宅落地，**不经过中转**）：适合本身直连速度就快的家宽节点，或用于直连/链式测速对比。
- **`🚀 仅走中转`**（本机 → 普通中转节点，**不经过家宽/住宅**）：适合日常高速上网、大流量下载。

常用分流组（`🚀 节点选择`、`🤖 AI 服务`、`🎬 流媒体`、`📲 电报消息`、`🐟 漏网之鱼`）均可各自独立选择上述三种模式。
