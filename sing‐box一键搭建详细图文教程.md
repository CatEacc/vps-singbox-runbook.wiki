# sing-box 一键搭建详细图文教程（256M 小鸡 + Hy2 端口跳跃实战）

> 官网图文版与更多排障文章：https://cateacc.github.io/posts/singbox-beginner-guide/

本教程手把手带你在一台 256MB / 512MB 低配 VPS 上，5 分钟部署出仅占 ~20MB 内存、同时支持 **VLESS-REALITY** 与 **Hysteria 2 端口跳跃** 的生产级节点，并整理了一线真实踩坑。

## 一、256M / 512M 小鸡准备与 SSH 登录

1. **系统推荐**：优先选 **Debian 12**（占用内存最小，装完系统仅 ~90MB），避免装带宝塔或图形界面的镜像。
2. **登录 VPS**：在 Windows `cmd` 或 macOS 终端运行：
   ```bash
   ssh root@你的VPS_IP
   ```
3. **内存保命**：脚本会自动帮你配置 1GB Swap 气囊（如宿主机允许）与按物理内存分档的 TCP 缓冲区，防止高并发直接触发 Linux OOM Killer 杀进程。

## 二、执行一键安装与配置双协议

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-singbox-runbook/main/singbox.sh)
```

![sing-box 交互菜单实拍](https://raw.githubusercontent.com/CatEacc/vps-singbox-runbook/main/docs/singbox_menu.png)

推荐组合：**同时部署 VLESS-REALITY（443 TCP）+ Hysteria 2（UDP 端口跳跃）**：
- **平时日常稳态**：用 **VLESS-REALITY**，抗检测强、免域名证书、不受运营商 UDP 限速影响；
- **晚高峰高丢包 / 下载大文件**：切到 **Hysteria 2**，靠 Brutal 固定速率补偿和 QUIC 0-RTT 在 15%~20% 丢包环境下把 4K 视频拉满。

## 三、一线实战踩坑与避坑铁律（实机总结）

### 1. `sing-box v1.11+ / v1.14+` 新版路由必加 `resolve`
新版 sing-box 的 `{"action": "sniff"}` 只提取域名不做 DNS 解析。如果在直连路由的 `ip_is_private` 或 `geoip-cn` 规则前没显式加上 `{"action": "resolve", "strategy": "ipv4_only"}`，域名形式的回国流量和私网探测会直接绕过拦截规则。我们的脚本已自动写入，手改配置时务必保留。

### 2. Hysteria 2 带宽参数别乱填、别忘配端口跳跃
- **带宽按真实宽带如实填写**：把 Brutal 上下行填得比自己实际物理宽带还大，会疯狂发废包塞满路由器队列，反而把自己和同网室友全卡死。
- **端口跳跃反单端口 QoS**：脚本自动用 `nftables` 把 `20000-50000` UDP 转发到 Hy2 主端口，客户端每隔几十秒自动换端口，避免被运营商按“单 UDP 端口长时间大流量”限速。
- **进程防崩溃**：确保 systemd 服务配置了 `Restart=always`，防止异常退出后不自启。

### 3. 拥塞控制实测：选 `BBRv1 + fq`，别盲目换 BBRv3
在跨境公网 VPS（晚高峰丢包 5%~10%）实测中，Linux 主线自带的 **`BBRv1 + fq`** 重传更积极、吞吐量高于 BBRv3（BBRv3 为了强调与 CUBIC 公平共存，遇丢包更保守，反而拉低跨境单流极限速度）。

### 4. 客户端导入与测速避坑
- **推荐客户端**：Windows / macOS 用 **FlClash**、**Clash Party** 或 **v2rayN**；iOS 用 **Shadowrocket**；Android 用 **v2rayNG** 或 FlClash。
- **测速铁律**：FlClash / Clash Party 桌面端务必开启 **「统一延迟」**；Shadowrocket 测自建直连节点用 **TCP**，测中转节点用 **Connect**（详见 [测速与延迟真相](https://cateacc.github.io/posts/latency-and-speedtest/)）。
- **最后验收**：打开 [100 分网络防泄漏在线自检](https://cateacc.github.io/check.html)，确保出口 IP、DNS、WebRTC 和时区无泄露。