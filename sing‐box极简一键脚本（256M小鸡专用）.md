# sing-box 极简一键脚本（256M 小鸡专用）

> 官网完整版与更多深度科普：https://cateacc.github.io/posts/singbox-script/

## 一、核心特点

- **极致轻量（~20MB 内存）**：无面板单二进制常驻，256MB / 512MB 低配 VPS、LXC 与 NAT 小鸡长期稳跑不 OOM。
- **原生零弃用语法**：全面适配 sing-box v1.14+ 新版路由动作（显式配置 `sniff` + `resolve`），告别老脚本升级报错。
- **双协议主力共存**：一键部署 **VLESS-REALITY Vision**（日常稳态主力）+ **Hysteria 2**（自动配好 `20000-50000` nftables 端口跳跃 + Salamander 混淆 + `pinSHA256`）。
- **出厂安全与防滥用**：双层默认封禁出站 `TCP 25`（SMTP）与 BT 下载，防止垃圾邮件投诉或版权警告导致封机。
- **全端一键导出**：直接生成通用分享链接、二维码、Clash/Mihomo YAML 与 Loon 原生配置，兼容 FlClash、Clash Party、Shadowrocket、v2rayN。

> **免折腾提示**：如果只是为了稳定跑 Claude / ChatGPT / TikTok，可以直接看 [LooriHost 原生双 ISP 住宅家宽](https://cateacc.github.io/residential.html)（美国 AT&T / Verizon & 台湾 HiNet + DMIT CN2 GIA 双线主备），私信 [@yuanshenSHBot](https://t.me/yuanshenSHBot) 获取实时体检与方案。

## 二、一键安装命令

交互菜单版（含 7 大部署与管理模式）：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-singbox-runbook/main/singbox.sh)
```

![sing-box 交互菜单](https://raw.githubusercontent.com/CatEacc/vps-singbox-runbook/main/docs/singbox_menu.png)

一行无交互极速部署 REALITY：

```bash
AUTO_YES=1 MODE=1 PORT=443 bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-singbox-runbook/main/singbox.sh)
```

## 三、常用管理命令与路径

| 用途 | 命令 / 路径 |
| --- | --- |
| 再次呼出管理菜单 | 重新执行上方一键命令即可 |
| 查看运行状态 | `systemctl status sing-box` |
| 查看实时日志 | `journalctl -u sing-box -f -n 50` |
| 重启内核 | `systemctl restart sing-box` |
| 核心配置路径 | `/etc/sing-box/config.json` |

## 四、装完连不上？30 秒自查

1. **云厂商防火墙安全组**：确保控制台放行 TCP 端口；开启 Hysteria 2 端口跳跃时，需同步放行对应 UDP 端口范围（默认 `20000-50000`）。
2. **排查地区性 UDP 干扰**：部分省份宽带（如福建等）或校园网会对海外 UDP 做严厉 QoS，导致 Hy2 延迟正常但频繁断流——此时直接切回同机部署的 **VLESS-REALITY** 节点。
3. **更新客户端版本**：请把 FlClash / Clash Party / Shadowrocket / v2rayN 升级到支持 sing-box v1.14 与 Hy2 的最新版。
4. **防泄漏自检**：连通后打开 https://cateacc.github.io/check.html 跑一遍，确认出口 IP、DNS、WebRTC 与时区一致。