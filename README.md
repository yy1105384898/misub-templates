# MiSub 规则模板仓库

存放用于 MiSub 内置渲染引擎的规则模板。

## 链式代理模板（中转不含家宽/住宅 → 落地仅含家宽/住宅）

- 模板文件：`mihomo-residential-chain.yaml`
- GitHub Raw 链接：
  `https://raw.githubusercontent.com/yy1105384898/misub-templates/main/mihomo-residential-chain.yaml`
- jsDelivr 加速链接（若 MiSub 拉取 GitHub Raw 超时可用）：
  `https://cdn.jsdelivr.net/gh/yy1105384898/misub-templates@main/mihomo-residential-chain.yaml`

### MiSub 配置步骤

1. 确保系统设置中转换引擎为 **内置渲染引擎**。
2. 在 **我的订阅组 → 编辑订阅组** 中，同时勾选你的 **中转订阅/节点** 和 **家宽/住宅落地节点**。
3. 规则模板模式选 **自定义规则模板 URL**，填入上方 `.yaml` 链接并保存。

### 客户端使用（仅 Mihomo / Clash Meta 内核）

1. 导入 MiSub 订阅链接（若客户端未自动识别为 Meta，在订阅链接末尾拼接 `&meta=true`）。
2. 在客户端策略组中依次选择：
   - **`🚀 中转节点`**：选择中转机（已自动排除含「家宽」「住宅」的节点）。
   - **`🏠 家宽落地`**：选择家宽/住宅落地机（仅显示含「家宽」「住宅」的落地节点，已自动绑定 `dialer-proxy` 走中转）。
   - **`🚀 节点选择`** 或 **`🤖 AI 服务`**：选择 **`🏠 家宽落地`**。
