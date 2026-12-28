<p align="center">
  <img src="https://github.com/kwrum1/ly-route/releases/download/v1.1.3/gateway-overview.png" alt="Ly Route 总览" width="100%">
</p>

<h1 align="center">Ly Route 出口网关 1.1.3 正式版</h1>

<p align="center">
面向 x86-64 与 ARM64 设备的企业出口网关<br>
多线接入 · 分流策略 · 域名/应用分流 · NAT · DNS 策略 · 流控安全 · 代理出口<br>
当前基线：<strong>Linux 7.3.8 + VPP 26.10</strong>（main / sx 同基线）
</p>

<p align="center">
  <a href="https://github.com/kwrum1/ly-route/releases/tag/v1.1.3">下载发行版</a> ·
  <a href="https://github.com/kwrum1/ly-route/releases/download/v1.1.3/RELEASE-NOTES.md">发布说明</a> ·
  <a href="https://github.com/kwrum1/ly-route/releases/download/v1.1.3/SHA256SUMS">校验和</a>
</p>

---

## 下载

| 线路 | 安装 ISO | 在线升级包 |
|---|---|---|
| main | [ly-route-gateway-gui-installer-main-1.1.3.iso](https://github.com/kwrum1/ly-route/releases/download/v1.1.3/ly-route-gateway-gui-installer-main-1.1.3.iso) | [ly-route-main-1.1.3.tar.zst](https://github.com/kwrum1/ly-route/releases/download/v1.1.3/ly-route-main-1.1.3.tar.zst) |

x86-64 安装镜像支持 BIOS / UEFI。安装后浏览器访问 `https://<管理地址>/`，使用 `admin` 登录并按提示修改密码。

本次发布 main 线 1.1.3，回移 VPP 26.10 运行时补丁（ACL 打印缓冲泄漏、ABF 接口删除 detach、DHCPv6-PD 无前缀回复过滤、启动等待优化及 adaptive RX 前置修复），并把更新后的 VPP 库与插件随升级包下发；同时保留 1.1.2 的 SX shoes 更新、pre-NAT 插件重编译修复与 1.1.1 启动/DHCPv4 优化。沿用 7.3.8 / VPP 26.10 数据面基线，sx 线保持独立发布节奏。

## 界面

![总览](https://github.com/kwrum1/ly-route/releases/download/v1.1.3/gateway-overview.png)

| 网卡设置 | 分流策略 |
|---|---|
| ![网卡设置](https://github.com/kwrum1/ly-route/releases/download/v1.1.3/gateway-interfaces.png) | ![分流策略](https://github.com/kwrum1/ly-route/releases/download/v1.1.3/gateway-routing.png) |

| DNS 策略 | 系统状态 |
|---|---|
| ![DNS 策略](https://github.com/kwrum1/ly-route/releases/download/v1.1.3/gateway-dns.png) | ![系统状态](https://github.com/kwrum1/ly-route/releases/download/v1.1.3/gateway-runtime.png) |

## 仓库边界

本仓库仅发布发行产物、截图与说明，不发布产品源码；源码与 CI 位于内部仓库。
