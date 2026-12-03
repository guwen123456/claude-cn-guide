# Claude 国内全链路使用与防封开源指南（2026 版）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Whitepaper](https://img.shields.io/badge/Whitepaper-RFC%20%26%20FTA%20Modeling-8A2BE2.svg)](./docs/00-architecture-whitepaper.md)
[![Updated](https://img.shields.io/badge/Last%20Updated-2026--12-brightgreen.svg)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)](./CONTRIBUTING.md)

> 一份面向中国大陆用户与开发者的 **Claude（Web / App / Claude Code）** 架构研究与实战工程手册：上篇基于 IETF RFC、JA4、EMV 3DS2 与故障树分析（FTA）构建**全栈风控状态机与零泄漏验收白皮书**；下篇提供 `dialer-proxy` 链式网络、TUN 防漏隔离、实体卡与 App Store 订阅、终端 `Claude Code` 接入、海外物理真机托管避坑及企业云迁移指南。

> [!TIP]
> **📘 新增收录（学术综述 / 架构白皮书篇）**：[**《跨区域高风控 AI SaaS 的全栈检测机制、环境隔离架构与长期可用性工程研究》**](./docs/00-architecture-whitepaper.md)
> 从公开协议标准（BGP/ASN、Happy Eyeballs、ECS、WebRTC ICE、TLS JA4、SPF/DKIM/DMARC、Stripe Radar、StoreKit 2、WebAuthn Level 3）出发，完整推导 **6 层风控贝叶斯图融合模型、5 项抓包级零泄漏验收矩阵、支付清算故障树最小割集（MCS）、2026–2028 硬件信任根硬边界及多模型平滑迁移决策矩阵**。

---

## ⚠️ 核心前提与合规声明

在开始任何配置前，请务必明确以下客观事实：

1. **官方地区限制**：根据 [Anthropic 官方支持地区政策](https://www.anthropic.com/legal/supported-regions)，**中国大陆、中国香港、中国澳门**均不在服务支持范围内。使用香港或澳门节点访问会直接报错或触发高危风控。
2. **风控与身份核验常态化**：通过代理访问属于绕过地区限制行为，随时可能触发系统风控、封禁，或弹出 [Persona 实体证件与真人活体核验](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)。
3. **工程目标与止损原则**：市面上不存在“100% 绝对不封号”的个人直连方案。本项目的核心目标是通过 **网络链式隔离 + 本地环境纯净 + 低风控支付闭环** 将封号概率压至最低，并通过 **按月订阅 + 本地数据留档 + App Store 售后机制** 做好资金与数字资产的兜底止损。

> **开源纯净承诺**：本仓库**不推荐任何特定机场/VPS/卡商，不含任何返利推广链接（AFF），不接任何合租代充广告**。所有配置模板均采用标准脱敏参数。

---

## 🧭 一张图看懂：你该选择哪套方案？

不同用户的技术背景、预算与使用场景差异巨大，请先通过下方决策树定位最适合你的路径：

```mermaid
flowchart TD
    Start["国内使用 Claude 核心诉求"] --> Q1{"是否必须用 claude.ai 网页端或个人包月订阅？"}
    Q1 -->|"否：核心为写代码或 API 调用"| Cloud["企业级合规方案：AWS Bedrock / Google Vertex AI (原生支持 Claude Code)"]
    Q1 -->|"是：需要官方 Web / App 及包月 Claude Code"| Q2{"技术动手能力与预算倾向？"}
    Q2 -->|"愿花 30 分钟按模板配置，追求高性价比与自主权"| Chain["黄金主力方案：前置中转 + 独享静态住宅链式代理 + TUN 防漏 + App Store 内购"]
    Q2 -->|"完全不想管网络，考虑高价海外物理真机托管"| Hosted["谨慎评估：先看《05-海外真机托管避坑与灵魂五问》，严防一卡多充连坐"]
```

### 五大主流接入方案全景对比

| 方案类型 | 月均成本（不含订阅费） | IP 纯净度 | 封号风险 | 账号/资产掌控权 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **普通机场共享节点** | `¥15–¥50` | 极低（万人共用、频繁跳 IP） | **极高** | 高 | 仅适合查公开资料，**切勿注册或登录付费主力号** |
| **自建常规机房 VPS** | `$4–$10` | 中（`Hosting` 数据中心段） | **中高** | 高 | 需挑冷门小众机房，AWS/GCP 等大厂段极易被标红 |
| **中转 + 独享静态住宅/双 ISP（主推）** | `¥50–¥150` | **高（`ISP` 原生/住宅属性）** | **低** | **100% 自主掌控** | **国内个人长期重度使用与付费订阅的首选平衡点** |
| **海外物理真机 + 当地家宽代充托管** | `¥500–¥1,000`（另需数千元购机） | 极高（若真独享家宽） | **视上游而定（有一卡多充连坐风险）** | **极低（受制于人）** | 仅适合预算充裕且严格核实过上游独享条件的极少数场景 |
| **AWS Bedrock / Google Vertex AI** | 按 Token 实付（`$0` 固定月租） | 不挑本地代理 IP | **极低（企业合规）** | **100% 自主掌控** | **纯粹用 Claude Code 写代码或业务集成的最稳方案** |

---

## 🏗️ 个人主力号防封系统架构（五维风控闭环）

Anthropic 的风控系统并非只看单一 IP，而是对 **网络出口属性、DNS/IPv6 泄漏、浏览器与系统指纹、邮箱与手机号信誉、支付渠道权重** 五个维度进行交叉校验。

本项目推荐的标准落地架构如下：

```mermaid
flowchart LR
    A["国内本地设备 (Win / Mac / iOS)"] --> B["Mihomo TUN 模式 (禁 IPv6 + 防 DNS 泄漏)"]
    B --> C["前置高速中转 (专线节点 / 优化 VPS)"]
    C -->|"dialer-proxy 链式转发"| D["独享纯净落地 (美/日/新 静态住宅或双 ISP)"]
    D --> E["隔离环境 (独立 Chrome Profile / 终端代理)"]
    E --> F["Claude Web / iOS App / Claude Code"]
```

---

## 🚀 从零到一：六步核心实操速览

> 每一环节的完整命令、截图级排查标准与避坑细节已拆分至 [`docs/`](./docs) 目录，点击各节标题链接即可查看深度手册。

### 第一步：搭建链式独享落地网络（👉 [详见 `docs/01-network-and-vps.md`](./docs/01-network-and-vps.md)）
1. **严格避开港澳节点**：优先固定选择 **美国（美西优先）、日本或新加坡**。
2. **验明落地 IP 质量**：选购标注 `ISP / 原生静态住宅` 的独享 Socks5 或双 ISP VPS（自建 VPS 需用 `VLESS + Reality` / `Hysteria2` 并在服务端禁用 IPv6）。上线前通过 [ipinfo.io](https://ipinfo.io)（确认 `asn.type: isp`）与 [scamalytics.com](https://scamalytics.com)（确认欺诈分 `< 20`）检测。
3. **配置 `dialer-proxy` 链式分流**：解决直连海外住宅 IP 晚高峰丢包问题，且只让 Claude 流量走独享 IP：
   - **已有现成机场订阅**：直接使用 [`configs/verge-merge-template.yaml`](./configs/verge-merge-template.yaml) 作为 Clash Verge Rev / Mihomo Party 的全局 `Merge` 扩展配置，更新订阅不丢失；
   - **独立完整配置**：参考 [`configs/mihomo-claude-chain.yaml`](./configs/mihomo-claude-chain.yaml) 与规则集 [`configs/claude-ruleset.yaml`](./configs/claude-ruleset.yaml)。

```yaml
# 核心链式转发逻辑示意（完整防漏配置请使用 configs/ 目录下的模板）
proxies:
  - name: "前置-高速中转线路"
    type: hysteria2
    server: transit.example.com
    port: 443
    password: "your_password"

  - name: "落地-美西独享住宅ISP"
    type: socks5
    server: 198.51.100.10
    port: 1080
    username: "user"
    password: "pass"
    dialer-proxy: "前置-高速中转线路"
```

### 第二步：本地防泄漏与浏览器隔离（👉 [详见 `docs/02-env-isolation.md`](./docs/02-env-isolation.md)）
- **开启 TUN 严格路由 + 禁用 IPv6**：在客户端开启 `TUN 模式`（`strict-route: true`），配置 `ipv6: false` 并在系统网卡层关闭 IPv6，使用 `fake-ip` 确保海外域名远程解析。
- **建立专属 Chrome Profile**：单独新建不装杂乱插件、不登国内网站的 Chrome 个人资料，首选语言设为 `English (United States)`，访问 `browserleaks.com` 与 `ipleak.net` 确认无 IPv6、WebRTC 与国内 DNS 泄漏。
- **养成断网保护习惯**：先开代理确认连通再开网页/终端；用完先关网页/终端再关代理，**严禁开着 Claude 页面热切节点**。

### 第三步：高信誉注册与新号养号（👉 [详见 `docs/03-register-and-subscribe.md`](./docs/03-register-and-subscribe.md)）
- **邮箱选择**：使用老牌活跃的 `Gmail`、`Outlook`、`ProtonMail` 或海外后缀自定义域名邮箱，**严禁使用 QQ / 163 等国内邮箱或临时邮箱**。
- **手机号验证**：Claude 拦截 Google Voice 等虚拟 VoIP 号。长期主力号强烈建议自备一张支持大陆漫游免费收短信的海外实体 SIM 卡（如英国 **giffgaff**、美国 **Ultra Mobile PayGo**、新西兰 **Skinny**），一卡一号避免接码平台二次放号连坐。
- **1–3 天轻度养号**：注册成功后不要第 1 分钟立刻绑卡猛刷，保持同一独享 IP 正常轻度对话 1–3 天度过新号高敏期。

### 第四步：低风控订阅 Pro / Max / Ultra（👉 [详见 `docs/03-register-and-subscribe.md`](./docs/03-register-and-subscribe.md)）
- **2026 个人档位**：`Free`（`$0`，不含 Claude Code）、`Pro`（`$20/月`，含基础 Claude Code）、`Max`（原 Max 5x，`$100/月`）、`Ultra`（原 Max 20x，`$200/月`）。**一律按月付，切勿买年付！**
- **最稳支付路径（美区/日区 App Store 内购）**：注册免税州美区 Apple ID -> 正规渠道购入官方 Apple Gift Card 充值余额 -> iPhone 挂同一个美西独享节点登录 Claude iOS App 完成内购。既彻底绕开网页端 Stripe 严苛的卡段风控，万一误封还能通过苹果 `reportaproblem.apple.com` 申请退款止损。
- **高危预警**：网页端 Stripe 绑卡若连续 2 次被拒请**立即停手**，反复换虚拟卡重试会直接触发反欺诈封号。

### 第五步：Claude Code 终端接入与企业云替代（👉 [详见 `docs/04-claude-code-and-cloud-api.md`](./docs/04-claude-code-and-cloud-api.md)）
- 终端运行 `claude` 前，开启 TUN 模式并显式声明 `HTTP_PROXY` / `HTTPS_PROXY`，先执行 `curl -4 https://ipinfo.io/json` 验证终端出口确实为独享住宅 IP 后再启动。
- 若不想维护个人号，可在 Claude Code 中设置 `CLAUDE_CODE_USE_BEDROCK=1` 或 `CLAUDE_CODE_USE_VERTEX=1`，直接对接 **AWS Bedrock** 或 **Google Cloud Vertex AI** 企业级合规接口。

### 第六步：死守 5 条防封红线 & 识别“海外真机托管”暗坑（👉 [详见 `docs/05-anti-ban-and-hosted-evaluation.md`](./docs/05-anti-ban-and-hosted-evaluation.md)）
- **5 条红线**：不跨区漂移、不合租借号、不跑逆向反代/并发脚本、不反复试错 Stripe 支付、核心资产本地留档且坚持月付。
- **高价“海外物理 Mac mini + 当地卡代充”避坑**：重点拆解了此类方案背后的 **“一卡多充连坐封号”、“多机共用家宽伪独享”、“硬件与账号双重失控”、“跨国远程桌面延迟”** 四大隐患，并附带签约前必问的**尽调灵魂五问**。

---

## 📂 仓库目录结构

```text
claude-cn-guide/
├── README.md                                  # 项目总览、选型决策树与六步速查指南
├── LICENSE                                    # MIT 开源许可证
├── CONTRIBUTING.md                            # 社区贡献规范与反垃圾推广（Zero-Spam）准则
├── configs/                                   # 开箱即用的代理与分流配置模板
│   ├── claude-ruleset.yaml                    # Claude & Anthropic 全系域名分流规则集 (Rule Provider)
│   ├── mihomo-claude-chain.yaml               # Mihomo 独立完整参考配置 (TUN + 防 IPv6/DNS 泄漏 + 链式落地)
│   └── verge-merge-template.yaml              # Clash Verge Rev / Mihomo Party 订阅无损合并覆写模板
└── docs/                                      # 架构白皮书与分模块深度实操手册
    ├── 00-architecture-whitepaper.md          # 【白皮书】六层风控建模、抓包级零泄漏验收、支付 FTA 与硬边界研究
    ├── 01-network-and-vps.md                  # 网络架构、禁区说明、IP 纯净度检测与 VPS 链式配置
    ├── 02-env-isolation.md                    # Windows / macOS / iOS 本地 TUN 防漏与浏览器指纹隔离
    ├── 03-register-and-subscribe.md           # 海外邮箱、漫游实体 SIM 卡对比、养号 SOP 与 App Store 订阅
    ├── 04-claude-code-and-cloud-api.md        # Claude Code 终端安全接入与 AWS Bedrock / Vertex AI 替代方案
    └── 05-anti-ban-and-hosted-evaluation.md   # 防封五条红线、Persona 核验止损与“海外物理真机托管”深度评估
```

---

## 🤝 参与贡献

风控规则与支付环境处于持续演进中，欢迎提交 Issue 或 Pull Request 补充最新实测经验或完善分流域名！提交前请先阅读 [《贡献指南（CONTRIBUTING.md）》](./CONTRIBUTING.md)。
