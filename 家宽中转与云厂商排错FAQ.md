# 家宽中转与云厂商排错 FAQ

## 1. Hysteria 2 单进程原生直通海外家宽

与传统 Xray + 独立 Hysteria 2 需要走本地 SOCKS5 桥接不同，`sing-box` 单进程内即可直接通过路由将 Hysteria 2 入站流量送往后端家宽的 `Shadowsocks-2022` 出站，**省去第二个进程与重复加载规则集，立省上百 MB 内存**，非常适合 256M/512M 极小内存前置机。

## 2. 甲骨文（Oracle Cloud）ARM / AWS 放行端口

- **架构支持**：本脚本原生支持 `amd64` 与 `arm64`（`aarch64`），甲骨文 ARM 机可直接运行。
- **端口放行**：
  1. 云控制台安全组 / VCN Security List 放行入站 TCP `443`（或自选端口），若用 Hysteria 2 另放行 UDP `8443` 与 `20000-50000`。
  2. 甲骨文官方 Ubuntu/Debian 镜像默认自带 `iptables` 的 `REJECT` 规则，需放行对应入站端口或清理镜像自带阻断规则。

## 3. 为什么默认封禁出站 TCP 25？会影响正常发邮件吗？

- **不会**。日常网页邮箱、手机/电脑邮件客户端全部走 `443`、`465`、`587`、`993` 等加密端口；`TCP 25` 仅用于明文 SMTP 投递，默认在主机层（`nftables` `smtp_guard`）与 `sing-box` 路由层（`{"port": [25], "action": "reject"}`）双保险拦截，防止垃圾邮件滥用连坐封机。

## 4. 常用运维命令

```bash
# 校验配置合法性
sing-box check -c /etc/sing-box/config.json

# 查看运行状态与实时日志
systemctl status sing-box --no-pager
journalctl -u sing-box -f --no-pager

# 只读导出本机所有节点链接与 Hy2 证书指纹
bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-singbox-runbook/main/singbox.sh) 5
```
