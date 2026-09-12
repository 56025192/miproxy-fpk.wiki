# TUN 模式说明

## 什么是 TUN

TUN 是 Linux 内核提供的**虚拟网卡**能力。MiProxy 通过创建虚拟网卡，将代理能力从「应用层」提升到「网络层」。

### 普通代理 vs TUN 模式

| | 普通代理模式 | TUN 模式 |
|---|---|---|
| 配置方式 | 浏览器/系统手动设置代理 | 开启后自动接管，无需逐设备配置 |
| 适用范围 | 需要设置代理的应用 | 所有应用，包括不支持代理的 |
| 权限需求 | 普通权限 | root 权限 |
| 局域网共享 | 需要每台设备配置 | 开启后自动共享 |

### 工作原理

```
普通代理模式：
  应用 → 系统代理设置 → 7890 端口 → mihomo → 代理服务器

TUN 模式：
  所有流量 → miproxy 虚拟网卡 → mihomo → 代理服务器
```

## MiProxy 的 TUN 配置

MiProxy v2.6.39 采用以下 TUN 参数：

| 参数 | 值 | 说明 |
|------|-----|------|
| stack | mixed | tcp 用系统栈，udp 用 gvisor，体验均衡 |
| auto-route | true | 自动设置全局路由 |
| auto-redirect | true | 自动配置 iptables 重定向流量 |
| auto-detect-interface | true | 自动选择出口网卡 |
| strict-route | true | 防止 DNS 泄露 |
| dns-hijack | any:53 + tcp://any:53 | 劫持 DNS 请求 |
| gso | true | 通用分段卸载，提升吞吐 |
| mtu | 1500 | 标准以太网 MTU |
| device | miproxy | 虚拟网卡名称 |

## 验证 TUN 是否正常运行

### 1. 检查虚拟网卡

```bash
ip link show miproxy
```

正常情况下会看到类似输出：
```
5: miproxy: <POINTOPOINT,MULTICAST,NOARP,UP,LOWER_UP> ...
```

### 2. 检查 DNS 是否走代理

访问以下任一网站测试：
- [https://ipleak.net](https://ipleak.net) — 显示你的出口 IP 和 DNS
- [https://dnsleaktest.com](https://dnsleaktest.com) — DNS 泄露测试

如果 DNS 服务器显示为代理服务器所在地区，说明 TUN 正常。

### 3. 查看路由表

```bash
ip route | grep miproxy
```

## 常见问题

**Q: 开启 TUN 后局域网其他设备可以用吗？**

A: 可以。TUN 模式下 NAS 本身成为代理网关，局域网设备无需任何配置即可使用代理（需要开启 `allow-lan`）。

**Q: TUN 会影响 NAS 本机的网络吗？**

A: 会。NAS 本机访问网络时也会走代理。如果只需要局域网共享而不需要 NAS 本机走代理，可以使用普通代理模式。

**Q: 开启 TUN 后某些应用无法联网？**

A: 可能是规则导致的。检查 proxy-groups 配置，或切换到 DIRECT 直连模式测试。

**Q: 如何关闭 TUN？**

A: 需要卸载后重新安装，在向导中选择关闭 TUN。
