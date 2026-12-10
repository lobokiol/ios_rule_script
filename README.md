# ios_rule_script

适用于 **Shadowrocket（小火箭）** 的移动端优化配置文件，重点针对 **Gemini 稳定登录使用、YouTube / TikTok 流畅播放、减少移动网络下频繁切换节点** 进行了规则与策略组调优。

## 远程配置地址

在 Shadowrocket「配置」中添加或更新远程配置：

```text
https://raw.githubusercontent.com/lobokiol/ios_rule_script/main/ios_rule_script.conf
```

## 核心特性

### 1. 稳定不乱切节点
* 核心地区策略组（`🇯🇵 日本优选`、`🇺🇸 美国流媒体`、`🇸🇬 新加坡节点`、`🇭🇰 香港节点`、`🇨🇳 台湾节点`、`🇺🇸 美国节点`、`🇬🇧 英国节点`）均采用 `fallback`（故障转移）模式，检测间隔 `interval=3600`（1 小时）。只要当前节点可用就不会因延迟波动频繁切换，仅在断线时自动切换备用节点。
* `🛡️ 自动兜底` 移除了 `🌐 全球直连`，避免手机在 Wi-Fi / 5G 切换瞬间出现直连泄漏。
* `♻️ ALL` 自动排除 `剩余流量`、`距离下次重置`、`套餐到期` 等信息节点。

### 2. AI 与 Google 分流
* **`✨ Gemini`（默认 `🇯🇵 日本优选`）**：统一托管 Gemini App / 网页版核心域名（`gemini.google.com`、`proactivebackend-pa.googleapis.com`、`robinfrontend-pa.googleapis.com` 等）、Google 登录态（`accounts.google.com`、`oauth2.googleapis.com`）及 `Google.list` 全家桶，避免登录态与业务 IP 跨区触发风控。
* **`🤖️ 人工智能`（默认 `🇺🇸 美国流媒体`）**：服务 ChatGPT、Claude 及风控检测域名，筛选美国流媒体/原生/解锁节点并自动排除 `0.01x` 低倍率节点。

### 3. 视频与流媒体播放优化
* **禁用 IPv6 与 QUIC**：全局关闭 `ipv6`，并在 `[Rule]` 顶部拦截 `UDP 443`（QUIC），强制 YouTube / TikTok 等应用走更稳定的 TCP 连接。
* **`📹 YouTube`（默认 `🇸🇬 新加坡节点`）**：覆盖 YouTube / YouTube Music 及常用流媒体域名。
* **`🎵 TikTok`（默认 `🇯🇵 日本优选`）**：在 `TikTok.list` 基础上补充移动端 API 与 CDN 域名（`tiktokv.com`、`tiktokv.us`、`tiktokcdn-us.com`、`byteoversea.com` 等）。

### 4. 常用直连与游戏优化
* **微软登录直连**：`login.live.com`、`login.microsoftonline.com`、`msauth.net` 等 15 个微软认证域名强制直连。
* **Steam 精细分流**：商店与下载 CDN（`steampowered.com`、`steamcontent.com`、`steamstatic.com` 等）走直连，登录与社区（`steamserver.net`、`steamcommunity.com`）走代理。

## 手机端使用提示

1. 小火箭首页 **全局路由** 请选择 **「配置」**。
2. 更新远程配置后，若之前曾在不支持地区打开过 Gemini，请**彻底划掉 Gemini App 后台后重新打开**（或先用 Safari 无痕模式验证 `gemini.google.com`）。
