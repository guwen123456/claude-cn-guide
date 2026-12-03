# 贡献指南（Contributing Guide）

感谢你关注并参与维护 `claude-cn-guide`！由于 Anthropic 的风控策略、客户端分流域名、海外卡段与订阅政策会动态调整，非常欢迎社区成员共同完善这份指南。

## 欢迎提交的内容

1. **分流规则更新（`configs/claude-ruleset.yaml`）**：发现 Claude Web、Desktop、iOS App 或 Claude Code 新增的鉴权、遥测（Telemetry）或静态资源域名。
2. **实测经验反馈**：
   - 海外实体 SIM 卡漫游收码的最新资费、保号规则变化；
   - App Store / Google Play 内购或申诉退款的最新实测流程；
   - Windows / macOS / Linux 下运行 Claude Code 的终端环境排错经验；
   - 合规云平台（AWS Bedrock / Google Cloud Vertex AI 等）接入实践。
3. **勘误与排版优化**：修正过时信息、失效链接、错别字或配置语法问题。

## 严禁提交的内容（零容忍）

为保持本项目的客观、中立与纯粹，以下内容将被直接关闭并标记为 Spam：

- **任何带返利链接（AFF）的机场、VPS、虚拟卡、接码平台推广**；
- **账号合租、拼车、代充、成品号买卖或海外真机托管的商业引流与联系方式（微信号、TG 群等）**；
- **包含真实服务器 IP、密码、私钥或个人隐私信息的配置文件**。

## 提交流程

1. Fork 本仓库并新建分支（例如 `docs/update-sim-guide` 或 `feat/update-domains`）。
2. 确保脱敏所有个人配置参数（统一使用 `example.com` 或文档保留网段 `198.51.100.x` 演示）。
3. 提交 Pull Request，并在描述中简要说明修改背景与验证时间（如 `2026-12 实测`）。
