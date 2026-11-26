# 客户端导入与 client.json 使用指南

## 1. 客户端适配

本仓库自带经过官方 `sing-box v1.14.4 check -c` 零警告校验的 [`client.json`](https://github.com/CatEacc/vps-singbox-runbook/blob/main/client.json)，可直接用于：

- **iOS / macOS**：sing-box 官方客户端（SFI / SFM）
- **Android**：sing-box 官方客户端（SFA）
- **Windows / Linux**：sing-box 核心命令行或支持 sing-box v1.14+ 内核的图形客户端

## 2. 核心设计亮点

- **零弃用语法**：完全采用 `v1.14` 新版路由动作（`sniff` / `hijack-dns` / `reject` / `route`）、typed DNS 对象与 `.srs` 二进制规则集。
- **Fake-IP 零泄露 DNS**：国内域名走阿里 DoH，海外走 Fake-IP + Cloudflare DoH，`strategy: ipv4_only` 避免脏 IPv6 污染住宅出口画像。
- **`detour` 链式中转家宽**：将家宽落地节点的 `detour` 指向前置优化机，精准让 AI（ChatGPT / Claude / Gemini）与流媒体走住宅 IP。

## 3. 常见客户端排查

- **v2rayNG 测 Hysteria 2 显示 `-1 ms`**：列表默认 TCPing，UDP 协议必拒，直接连或执行「测试全部配置真实连接」。
- **Hysteria 2 几秒后断流**：确认客户端已填端口跳跃 `mport=20000-50000`。
- **配置修改后自检**：修改 `client.json` 后可运行 `sing-box check -c client.json`，无任何报错即合法。
