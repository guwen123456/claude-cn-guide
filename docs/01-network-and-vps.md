# 01. 网络架构与独享落地环境搭建

Claude 的风控并非单一检查“能否连上外网”，而是综合评估 **IP 归属地、ASN 运营商类型（机房 Hosting vs 运营商 ISP）、历史欺诈分、同 IP 并发账号数以及路由稳定性**。对于中国大陆用户，最稳妥的网络设计是 **“高速前置中转 + 独享纯净落地 IP”** 的链式架构。

---

## 一、地区选择：为什么必须避开香港与澳门？

根据 [Anthropic 官方支持地区政策](https://www.anthropic.com/legal/supported-regions)，**中国大陆、中国香港、中国澳门**均不在服务支持范围内。

许多国内用户（尤其是华南、广东地区用户）习惯连接延迟最低的香港节点，但使用香港或澳门 IP 访问 `claude.ai` 或 `Claude Code` 会导致：
1. 直接弹出 `App unavailable in your region` 地区拦截提示；
2. 已登录账号瞬间被标记“跨入不支持地区”，极易触发秒封或强制身份核验。

### 推荐目标地区优先级

| 推荐地区 | 延迟表现（配合中转） | 支付/App Store 生态成熟度 | 综合推荐度 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| **美国（美西优先，如洛杉矶/圣何塞/俄勒冈）** | 良好（140–180ms） | 极高（美区 Apple ID 礼品卡最易购得，免税州友好） | ⭐⭐⭐⭐⭐ | 长期主力号与 Claude Code 首选 |
| **日本（东京/大阪）** | 极佳（50–90ms） | 高（日区 Apple ID 礼品卡渠道成熟） | ⭐⭐⭐⭐☆ | 追求低延迟交互的优选，注意挑选非滥用段 |
| **新加坡** | 极佳（60–100ms） | 中高 | ⭐⭐⭐⭐☆ | 适合华南地区中转，需避开热门云厂商机房段 |
| **英国 / 台湾** | 一般至极佳 | 中 | ⭐⭐⭐☆☆ | 英国适合搭配 giffgaff 实体卡同区对齐 |

---

## 二、三种网络出口方案对比

| 方案类型 | 月均成本参考 | 延迟与带宽 | IP 纯净度 | 封号风险 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **普通机场共享节点** | `¥15–¥50` | 极佳 | 极低（千人共用、频繁跳 IP） | **极高** | 仅适合浏览公开网页，**严禁用于注册或登录付费主力号** |
| **自建常规机房 VPS** | `$4–$10` | 良好 | 中（ASN 多为 `Hosting` 数据中心段） | **中高** | 需挑选冷门小众机房；AWS / GCP / 阿里云海外等大厂段极易被标红 |
| **前置中转 + 独享静态住宅/双 ISP** | `¥50–¥150` | 极佳 | **高（`ISP` 原生/住宅属性，一人独享）** | **低** | **国内长期重度使用、Pro/Max/Ultra 付费订阅首选** |

---

## 三、落地 IP 选购与三维质量验明

无论购买静态独享住宅代理（Socks5 / HTTP）还是自建双 ISP 属性 VPS，配置完成后**先不要打开 Claude**，务必在隔离浏览器中依次访问以下三个检测站验明正身：

1. **[ipinfo.io](https://ipinfo.io)**（核心看 ASN 类型与归属地）
   - 检查 `country` 是否为目标支持国家；
   - 查看 `asn.type` 与 `privacy` 字段：最理想状态为 **`isp`**（家庭宽带/本土运营商），且 `vpn / proxy / tor / hosting` 均为 `false`。如果显示 `hosting`，说明属于数据中心机房段，权重次之。
2. **[scamalytics.com](https://scamalytics.com)**（核心看欺诈评分 Fraud Score）
   - 输入落地 IP 查询欺诈分：**尽量低于 `20`（绿色 Low Risk）**；若高于 `50`，说明该 IP 曾被黑产、爬虫或群控大量滥用，建议直接更换。
3. **[ping0.cc](https://ping0.cc)**（辅助参考原生/广播属性）
   - 优先选择 **原生 IP**（注册局分配国与实际使用国一致），避免“广播 IP”导致不同风控数据库识别出错误的国家归属（例如部分广播 IP 被识别回中国香港或欧洲）。

---

## 四、自建落地 VPS 安全加固要点

如果你选择自购双 ISP VPS 搭建落地节点（而非直接购买现成 Socks5 静态住宅代理），请在服务器端做好以下两步：

### 1. 选用抗识别传输协议
优先部署 **VLESS + XTLS-Reality** 或 **Hysteria2** 协议，避免使用早已特征明显的裸 Shadowsocks、早期 VMess 或未加 TLS 伪装的明文代理协议。

### 2. 在 VPS 服务端禁用不匹配的 IPv6 出口
许多海外 VPS 默认附带 IPv6 地址，但其 IPv6 往往是机房广播段，甚至归属地与 IPv4 不一致。一旦访问支持双栈的 Cloudflare / Anthropic 节点，默认优先走 IPv6 就会导致归属地异常。

可在 Linux VPS 上执行以下命令临时及永久关闭 IPv6（以 Ubuntu / Debian 为例）：

```bash
# 写入 sysctl 配置禁用 IPv6
cat << 'EOF' | sudo tee /etc/sysctl.d/99-disable-ipv6.conf
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
EOF

# 立即生效
sudo sysctl --system
```

---

## 五、链式代理（`dialer-proxy`）实操配置

海外原生住宅 IP 或冷门双 ISP VPS 通常没有针对中国大陆三网优化的回国路由（如 CN2 GIA / CMIN2 / 9929），如果从国内直接连接，晚高峰往往丢包率高达 30% 以上甚至完全断流。

**标准解法**：利用 Mihomo（Clash Meta）内核的 `dialer-proxy` 特性，将你手头现有的高速节点作为**前置中转跳板**，在海外机房内部高速握手你的**独享住宅落地节点**。

```mermaid
flowchart LR
    A["国内本地设备"] -->|"加密隧道 (抗晚高峰丢包)"| B["前置中转节点 (高速机场 / 专线 VPS)"]
    B -->|"dialer-proxy 海外内网级转发"| C["独享静态住宅 / 双 ISP 落地 IP"]
    C -->|"纯净原生 IP 访问"| D["Anthropic / Claude 服务集群"]
```

### 快速上手步骤

1. 下载支持 Mihomo 内核的主流桌面客户端（如 **Clash Verge Rev**、**Mihomo Party** 或 **FlClash**）。
2. 根据你的使用习惯选择本仓库 `configs/` 目录下的模板：
   - **已有现成机场订阅（推荐）**：复制 [`configs/verge-merge-template.yaml`](../configs/verge-merge-template.yaml)，在客户端新建全局 `Merge（合并扩展配置）`，填入你的独享 Socks5/VPS 信息即可，后续更新机场订阅不会丢失配置。
   - **从零自建独立配置**：参考 [`configs/mihomo-claude-chain.yaml`](../configs/mihomo-claude-chain.yaml) 修改节点信息后导入。
3. **验证分流是否生效**：
   - 打开客户端的「连接（Connections）」面板，访问 `https://claude.ai`；
   - 确认所有 `claude.ai`、`anthropic.com`、`statsigapi.net`、`sentry.io` 请求显示的规则链路均为你的 `独享静态住宅` 节点，而非普通共享节点或 `DIRECT`。
