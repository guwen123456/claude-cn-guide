# 02. 本地设备防泄漏与环境隔离指南

很多用户明明买了昂贵的独享静态住宅 IP，账号依然在几天内被封。排查下来，80% 的原因出在**本地环境“穿帮”**：DNS 解析暴露了国内运营商地址、IPv6 绕过代理直连、浏览器插件污染、WebRTC 泄露局域网/公网 IP，或者在代理未连稳时刷新了网页。

本章提供 Windows、macOS 与 iOS 端的标准化防泄漏加固清单。

---

## 一、开启 TUN 模式并彻底阻断 DNS / IPv6 泄漏

普通的「系统代理（System Proxy）」只修改操作系统的 HTTP/HTTPS 环境变量，很容易漏掉 UDP 流量、底层 DNS 请求以及命令行工具（如 `Claude Code`）。

### 1. 客户端必开配置（Windows / macOS）
- **启用 TUN 虚拟网卡模式**：在 Clash Verge Rev / Mihomo Party 中打开 `TUN 模式`（首次开启需授予管理员 / root 权限安装虚拟网卡服务），网络栈推荐设为 `Mixed`（兼顾 TCP 性能与 UDP 兼容性）。
- **启用严格路由（`strict-route: true`）**：防止网络闪断或 Wi-Fi 切换瞬间流量从物理网卡逃逸。
- **使用 Fake-IP + 远程加密 DNS**：确保 `enhanced-mode: fake-ip` 开启，且海外域名走 `https://cloudflare-dns.com/dns-query` 等远程 DoH，避免本地运营商 DNS 抢答。
- **双重禁用 IPv6**：
  1. 在代理配置顶层与 `dns` 模块中均设置 `ipv6: false`；
  2. 在系统网卡属性中取消勾选 `Internet 协议版本 6 (TCP/IPv6)`（Windows 控制面板 -> 网络连接 -> 右键当前网卡属性；macOS 系统设置 -> 网络 -> TCP/IP -> 配置 IPv6 设为「仅本地链接」）。

### 2. 防泄漏上线前必测网站
在准备登录 Claude 的浏览器中依次打开以下网站，全部达标后再访问官网：
- **[browserleaks.com/ip](https://browserleaks.com/ip)**：确认仅显示你的海外独享 IPv4，**IPv6 一栏必须为空或未检测到**。
- **[browserleaks.com/webrtc](https://browserleaks.com/webrtc)**：确认 `Public IP Address` 不含任何中国大陆公网 IP。
- **[ipleak.net](https://ipleak.net)** 或 **[dnsleaktest.com](https://www.dnsleaktest.com)**：运行 Extended Test，确认检测出的所有 DNS 服务器均位于海外（如 Cloudflare / Google 海外节点），**绝对不能出现中国电信/联通/移动的省市级 DNS**。

---

## 二、独立浏览器环境与指纹对齐

切勿在平时刷国内网站、挂满国内购物/翻译/篡改猴脚本的主力浏览器窗口中直接登录 Claude！

### 方案 A：独立 Chrome / Edge Profile（轻量零成本，推荐个人单号使用）
1. 点击 Chrome 右上角头像 -> **添加新个人资料（Add Profile）**，选择「在不登录账号的情况下继续」，命名为 `Claude-US`（或对应地区）。
2. **语言对齐**：进入该 Profile 的 `设置 -> 语言`，将 **English (United States)** 移至最顶部，并移除 `中文（简体）`（避免请求头发送 `Accept-Language: zh-CN` 与原生美国家宽画像冲突）。
3. **WebRTC 防护**：在 `chrome://flags/#enable-webrtc-hide-local-ips-with-mdns` 保持开启，或安装开源轻量的 `WebRTC Leak Shield` 扩展（除此之外**不要安装任何来路不明的免费 VPN 插件、网页总结插件或破解脚本**）。
4. **专窗专用**：这个独立 Profile 只用于访问 Claude 及关联的海外邮箱，绝不同时登录百度、微博、淘宝、微信网页版等国内站点。

### 方案 B：指纹浏览器（适合管理多账号或系统时区不便改动的用户）
如果你的电脑本地业务要求系统时区必须保持 `UTC+8（北京时间）`，而前端 JS 检测 `Intl.DateTimeFormat().resolvedOptions().timeZone` 与美西 IP（`America/Los_Angeles`，`UTC-8`）存在 16 小时时差，也可以选用干净的指纹浏览器（如 AdsPower /比特浏览器等免费单环境额度）：
- 将环境配置为固定 User-Agent，开启 **基于 IP 自动匹配时区、语言与地理位置**；
- 在指纹浏览器内直接绑定你的独享 Socks5 落地（或走本地链式代理端口），实现与宿主系统的彻底隔离。

---

## 三、移动端（iPhone / iPad）安全使用要点

如果需要在 iOS 端使用官方 **Claude App**（尤其是为了走 App Store 内购订阅）：

1. **代理工具配置**：使用 Shadowrocket / Stash / Loon / Surge 配置与电脑端**完全相同的一颗独享落地 IP**（同样支持链式代理 Relay / Detour 指向同一台静态住宅节点），切忌电脑挂美国节点、手机挂日本共享节点同时登录同一个号！
2. **开启全局按需连接 / 断网保护**：在代理 App 中开启「断开时阻止流量」或「按需连接（On Demand）」，防止手机锁屏唤醒瞬间直连发送心跳包。
3. **App 下载归属**：确保使用外区（如美区/日区）Apple ID 从 App Store 官方下载正版 Claude App。

---

## 四、日常操作的断网保护（Kill Switch）习惯

- **先后顺序铁律**：
  - **开机使用**：先启动代理客户端 -> 确认 TUN 开启且节点延迟正常 -> 再打开独立浏览器 Profile 或终端 `Claude Code`。
  - **结束使用**：先彻底关闭 Claude 网页标签页和终端会话 -> 再切换或关闭代理客户端。
- **严禁热切节点**：在 Claude 页面处于打开状态（后台存在长连接与定时遥测上报）时，**绝对不要在代理面板里手动点选切换其他国家节点**。哪怕只有一次请求携带了香港或中国大陆本地 IP，账号都会立刻被风控引擎打上高危标记。
