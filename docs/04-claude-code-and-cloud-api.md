# 04. Claude Code 终端接入与企业级合规替代方案

对于开发者而言，使用 Claude 的核心场景往往是在本地终端运行 **Claude Code** 进行跨文件重构与 Agent 编程。相比网页端，命令行环境更容易发生“浏览器走了代理，但终端直连暴露国内真实 IP”的事故。

本章分为两部分：**个人订阅号安全接入 Claude Code 实操**，以及**免养号、零封号焦虑的企业级合规云接口方案**。

---

## 一、个人订阅号安全运行 Claude Code（Windows / macOS / Linux）

> [!NOTE]
> **前置条件**：Claude Free 免费版不包含 Claude Code 权限，需先升级至 **Pro（`$20/月`）**、**Max（`$100/月`）** 或 **Ultra（`$200/月`）**，或使用按量付费的 Anthropic Console API Key。

### 1. 为什么终端最容易漏真实 IP？
操作系统里的「系统代理（System Proxy）」本质上只对遵循系统代理协议的浏览器生效。终端里的 Node.js、cURL 或原生二进制进程默认会**无视系统代理、直接通过本地物理网卡发包**，瞬间把你的中国大陆家庭/办公宽带 IP 暴露给 `api.anthropic.com`。

### 2. 双重保险接入法（TUN 模式 + 终端环境变量）

1. **第一重保险（必选）**：按照 [`02-本地设备防泄漏指南`](./02-env-isolation.md) 开启代理客户端的 **TUN 虚拟网卡模式（`strict-route: true`）**，并在规则集中确保 `anthropic.com`、`claude.ai`、`claude.com`、`statsigapi.net`、`sentry.io` 全部指向同一颗独享落地节点。
2. **第二重保险（推荐显式声明）**：在启动 `claude` 前，为当前终端会话显式配置本地代理端口（假设 Mihomo `mixed-port` 为 `7890`）：

**Windows PowerShell：**
```powershell
# 设置当前终端会话走本地 Mihomo 混合端口
$env:HTTP_PROXY = "http://127.0.0.1:7890"
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:NO_PROXY = "localhost,127.0.0.1"

# 【关键步骤】启动 Claude Code 前，先验证终端实际出口 IP 是否为你的独享落地 IP！
curl.exe -4 -s https://ipinfo.io/json
```

**macOS / Linux (zsh / bash)：**
```bash
# 设置当前终端会话代理环境变量
export HTTP_PROXY="http://127.0.0.1:7890"
export HTTPS_PROXY="http://127.0.0.1:7890"
export NO_PROXY="localhost,127.0.0.1"

# 【关键步骤】验证终端出口国家与 IP 类型无误后再运行 claude
curl -4 -s https://ipinfo.io/json
```

3. **确认终端打印出的 `ip` 和 `country` 与独立浏览器中完全一致后**，再执行 `claude` 完成 OAuth 授权登录（注意：点击终端弹出的授权链接时，务必复制到你配置好的**独立 Chrome Profile** 中打开授权，切勿让系统默认弹出平时刷国内网站的浏览器！）。

### 3. Claude Code 防风控注意事项
- **共享配额池**：网页端 `claude.ai` 与终端 `Claude Code` 共享你账号的 5 小时滚动窗口与周总配额；
- **拒绝逆向反代与提取凭证**：严禁将个人 Pro/Max/Ultra 订阅的 OAuth Token 提取出来挂载到第三方开源反代池、多人共享网关或非官方并发套壳工具中使用——这是 Anthropic 重点打击的违规行为，极易触发秒封。

---

## 二、不想折腾养号与防封？企业级合规替代方案对比

即使将住宅 IP、TUN 防泄漏和 App Store 内购做到极致，个人直连账号在底层逻辑上依然面临 Anthropic 随机抽检 [Persona 实体证件认证](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) 的残余概率。

如果你的核心诉求是**稳定调用 Claude 最新模型写代码、跑工作流或处理业务数据**，并非执着于使用 `claude.ai` 网页版聊天界面，强烈建议评估以下省心替代路径：

| 替代方案 | 计费模式 | 是否支持原生 Claude Code | 风控与稳定性评价 | 适用人群 |
| :--- | :--- | :--- | :--- | :--- |
| **AWS Bedrock（亚马逊云海外区）** | 按 Token 用量后付费 | ✅ **原生支持**（官方内置集成） | **极稳（企业级 SLA）**，无个人网页号封号烦恼 | 有海外云账号/外币信用卡的开发者与技术团队 |
| **Google Cloud Vertex AI** | 按 Token 用量后付费（新号常有赠金） | ✅ **原生支持**（官方内置集成） | **极稳（企业级 SLA）**，依托 GCP 权限体系 | 熟悉 Google Cloud 生态的开发者与团队 |
| **合规多模型 AI IDE / 聚合路由（如 OpenRouter 等）** | 订阅制或按量充值 | 部分支持自定义 `ANTHROPIC_BASE_URL` | **省心**，无需维护独立住宅 IP 与海外 SIM 卡 | 不想折腾底层网络工程的个人开发者 |

### 在 Claude Code 中原生切换至 AWS Bedrock / Vertex AI 示例

Claude Code 官方原生内置了对云厂商托管接口的支持，配置后无需登录 `claude.ai` 个人号即可直接使用：

```bash
# 方式 A：通过 AWS Bedrock 驱动 Claude Code（以美西 us-west-2 为例）
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION="us-west-2"
# 配合 aws configure 配置好的 IAM 凭证即可直接启动 claude

# 方式 B：通过 Google Cloud Vertex AI 驱动 Claude Code
export CLAUDE_CODE_USE_VERTEX=1
export CLOUD_ML_REGION="us-east5"
export ANTHROPIC_VERTEX_PROJECT_ID="your-gcp-project-id"
# 配合 gcloud auth application-default login 即可直接启动 claude
```
