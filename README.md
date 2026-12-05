# Ly Route 出口网关 1.8.2

Ly Route 是面向 x86-64 与 ARM64 设备的企业出口网关，提供多线接入、
策略路由、域名分流、NAT、DNS 策略、流量控制、代理出口、事务化应用、
在线升级和健康巡检。

## 当前发行版

- 最新版本：**1.8.2**
- 三条线路：
  - `main`：xray
  - `sx`：SX / shoes `0.3.8+g2304968c4df0`
  - `mihomo`：xray + mihomo core
- 发行资产：3 个安装 ISO + 3 个升级包 + `SHA256SUMS`

## 下载

请从 [Releases](https://github.com/kwrum1/ly-route/releases) 下载对应线路的制品。

| 线路 | 安装 ISO | 升级包 |
|---|---|---|
| main（xray） | `ly-route-gateway-gui-installer-main-1.8.2.iso` | `ly-route-main-1.8.2.tar.zst` |
| sx（SX） | `ly-route-gateway-gui-installer-sx-1.8.2.iso` | `ly-route-sx-1.8.2.tar.zst` |
| mihomo | `ly-route-gateway-gui-installer-mihomo-1.8.2.iso` | `ly-route-mihomo-1.8.2.tar.zst` |

## 功能

| 领域 | 能力 |
|---|---|
| 网络接入 | 多 WAN、PPPoE / DHCP / 静态 IP、链路聚合、WAN 群组（主备 / 权重 / 五元组 / 带宽 / 连接数） |
| 内网 | LAN 线路、DHCP 地址池、静态分配、IPv6 与路由通告 |
| 分流 | 策略路由（源 / 目的地址、端口、协议、域名组）、按顺序匹配、默认策略 |
| 域名分流 | 域名组与策略绑定，解析结果自动跟随策略出口，不限于内置域名库 |
| NAT | 端口映射、一对一静态 NAT、全锥型 NAT |
| DNS | 多解析上游与上游组、按域名 / 源 IP 指定线路、代理解析、域名拉黑 |
| 代理 | 代理出口、节点与订阅、节点组与低延迟选路；main 线 xray，SX 线 shoes，mihomo 线附带 mihomo core |
| 流控 | 按规则限速与阻断，支持上行 / 下行 / 双向 |
| 运维 | 事务化应用、配置导出 / 导入 / 快照、在线升级、组件健康、温度保护 |
| 安装 | x86-64 GUI 安装 ISO；ARM64 Armbian Bookworm 安装包 |

## 安装

**x86-64**：下载对应线路的 `ly-route-gateway-gui-installer-<line>-1.8.2.iso`，
制作 U 盘启动安装。

**ARM64**（已安装 Armbian Bookworm）：使用对应构建渠道的 ARM64 安装包，
按包内 `install.sh` 提示安装。本页当前发行资产为 x86-64 三线路 ISO 与升级包。

安装完成后用浏览器访问 `https://<管理地址>/`，使用 `admin` 登录并立即修改密码。

## 升级

在网关 Web 界面进入升级页面，上传对应线路的
`ly-route-<line>-1.8.2.tar.zst`，确认版本与校验和后执行升级。

升级前建议导出配置和快照。升级完成后检查：

```bash
/usr/lib/ly-route/ly-route-control --version
curl -ks https://127.0.0.1/api/v1/health
```

## 校验

下载 `SHA256SUMS` 后执行：

```bash
sha256sum -c SHA256SUMS
```

## 1.8.2 主要修复

- 产品 manifest 按线路生效：main=xray，sx=无 xray，mihomo=xray+mihomo core。
- DPDK 端口漂移时保留产品自有端口，避免端口被错误回收。
- SX 安装镜像不再携带 xray 二进制、systemd unit 和 enable link。
- 安装 ISO 嵌入对应 1.8.2 升级包 payload，使 manifest、静态 edge、
  artifact 元数据与升级包一致。
- 三线路发布 CI：线路 tag 识别、基础 ISO 命名、xorriso SORRY/32 容错、
  发布清理和一次性三线路构建。

## 分发说明

本仓库**只托管可公开分发的发行产物**（安装镜像、升级包、校验和），
**不托管 Ly Route 控制平面源码**。Ly Route 控制平面为商业闭源组件；
发行包中的第三方开源组件遵循各自许可证。

源码不在本仓库发布。任何控制平面源码、密钥、内部配置或未公开的
构建脚本都不应提交到本仓库；仓库 CI 门禁会拒绝此类文件。

## 源码与门禁

- Ly Route 控制平面源码为商业闭源，不在此仓库托管。
- 如确需托管可公开的开源组件，统一放在 `open-source/` 目录，并保留对应
  的 `LICENSE` / `NOTICE`。
- CI 门禁只允许发行说明文件和 `open-source/` 下的内容；控制平面路径、
  密钥、内部配置、二进制和未公开构建脚本都会被拒绝。
