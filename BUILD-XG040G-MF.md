# 为 Nokia XG-040G-MF 编译固件（GitHub Actions）

本仓库是 [`destan19/ponwrt-fcm`](https://github.com/destan19/ponwrt-fcm) 的 fork：PonWrt（Airoha PON 栈）
+ FanchmWrt 的 FCM（fwxd/fwx 加速与主题）。目标机型 Nokia XG-040G-MF（AN7583 + EN7572）。

## 触发编译

Actions → **Build Nokia XG-040G-MF** → Run workflow。

| 输入 | 说明 |
|---|---|
| `device` | `nokia_xg-040g-mf-ubi`（KERNEL_IN_UBI，默认，官方发布同款）/ `nokia_xg-040g-mf` / `both` |
| `with_agh` | 是否带 AdGuard Home（默认 `true`；关掉则退回纯 dnsmasq，省约 25 分钟编译与 40MB 空间） |
| `make_release` | 勾选后把产物发布成本仓库的预发布 release |

也会在以下路径被 push 到 `ponwrt26.10` 时自动跑：`.github/workflows/build-xg040g-mf.yml`、
`configs/**`、`target/linux/airoha/**`、`package/fcm/**`、`package/agh-local/**`。

编译配置 = `configs/an7583.config` + `configs/release.config`（后者补 conntrack-bridge / nft-offload /
tproxy / wireguard / cake / bbr 等）。

## 产物

Actions 运行的 artifact `xg040g-mf-*`，里面是 `bin/targets/airoha/an7583/` 下的：

- `*-squashfs-sysupgrade.itb` — 系统升级镜像
- `*-initramfs-recovery.itb` — recovery（变砖救援用）
- `*-bl31-uboot.fip` — BL31 + U-Boot（只在需要刷引导时用）
- `profiles.json`、`config.buildinfo`、`sha256sums`

## AdGuard Home（`with_agh`，默认开）

由本地包 `package/agh-local` 落地，只装数据文件，AGH 本体来自 `packages` feed（v1.0.0，Go 1.27.4 源码编译）。

**DNS 链路**：

```
客户端 --:53--> AdGuard Home（过滤 + 缓存）
                    |
                    +--:5354--> dnsmasq（DHCP、.lan/PTR 本地解析）
                                    |
                                    +--> 上游 DNS（WAN 下发）
```

所以 `dnsmasq` 的监听端口被改到 **5354**（`/etc/uci-defaults/90-agh-dns-port` 首次启动时写入），
DHCP 不受影响。预置配置是 `/etc/adguardhome/adguardhome.yaml`，由 AdGuardHome v1.0.0 自己生成
（`schema_version: 35`），已改的三处：上游指向 `127.0.0.1:5354`、查询日志只留内存（不写 NAND）、
界面语言 `zh-cn`。

**首次登录**：浏览器打开 `http://<路由器IP>:3000`
账号 `admin`，密码 `AdGuard123` —— **登录后立刻改掉**（该密码写死在固件里）。

**注意**：

- 默认过滤规则是 AdGuard DNS filter（`adguardteam.github.io`），国内可能拉不动。拉不动不影响启动，
  只是没规则；换成可达的源即可（如 `https://adrules.top/rules/adblockfull.txt`）。
- AGH 若起不来，全网络 DNS 会一起挂（它是唯一出口）。救援：

  ```sh
  uci set adguardhome.config.enabled='0'; uci commit adguardhome
  uci set dhcp.@dnsmasq[0].port='53'; uci commit dhcp
  reboot
  ```

- 与 fwx 的 appfilter 不冲突：fwx 只解析 DNS **查询**、靠 TLS SNI / HTTP Host 做流内识别，不看 DNS
  应答，所以 AGH 无论怎么改 DNS 都不影响应用识别（详见仓库外的 DPI 评估记录）。
- 编译代价：Go 工具链 + AGH 本体约多 20–30 分钟；固件多约 40MB（NAND 256MB，够）。
  不需要就在触发时把 `with_agh` 取消勾选，配置会退回纯 dnsmasq。

## 刷机前置（务必）

**先备份 `bosa` 与 `ri` 两个 UBI 卷**，每台机器唯一（光模块校准 / 身份数据），丢了光口起不来：

```sh
# 设备上有 root 后
cat /dev/ubi0_$(ubinfo -a | awk '/^Volume ID/{print $3; exit}') > /dev/null   # 确认卷号后按名备份
ubinfo -a                       # 找到 bosa / ri 的 volume id
dd if=/dev/ubi0_<id> of=/tmp/bosa.bin bs=256k
dd if=/dev/ubi0_<id> of=/tmp/ri.bin   bs=256k
```

再 `scp` 出来存档。

## AdGuard Home（开关 `with_agh`，默认开）

`package/agh-local/` 是一个纯数据包（`PKGARCH:=all`，不编译任何东西），依赖 `+adguardhome +dnsmasq`：

- `/etc/adguardhome/adguardhome.yaml` — 预置配置（schema_version 35，`dns.port: 53`）
- `/etc/uci-defaults/90-agh-dns-port` — 首次启动把 dnsmasq 让到 **5354**，并置 `adguardhome.config.enabled=1`

DNS 链路：

```
客户端 --:53--> AdGuard Home（过滤 + 缓存）--:5354--> dnsmasq（DHCP 与 .lan/PTR）--> PPPoE/PON 上游
```

`local_ptr_upstreams` 也指向 `127.0.0.1:5354`，所以内网反解仍由 dnsmasq 负责，不会被 AGH 的私有网段拦截规则吞掉。

**首次使用**：yaml 里 `users: []`，AGH 启动后在 `http://<网关IP>:3000` 弹设置向导，自己创建管理员账号。
在此之前 53 端口不提供解析（此时 dnsmasq 在 5354，可直接用 `dig @网关 -p 5354` 验证链路）。

`adguardhome` 包版本是 feeds 里的 **1.0.0**（源码编译，Go 工具链，CI 多 20~30 分钟）；要更新版本只能换包或手动替换二进制。

体积与内存（512MB RAM 机型）：二进制约 25–35MB，RSS 80–150MB；开查询日志会到 200MB+。家庭场景下建议查询日志限 24h 或关闭——日志写在 NAND 上。

## 已知取舍

- **PPE 硬卸载 vs 软件加速**：本固件的转发加速走 Airoha PPE/FOE；再叠 FCM 的 `shortcut-fe` 或
  `tc-bpf`(dae) 会互相抢流，只留一套。
- **DPI 与硬卸载**：fwx 的 appfilter 挂 netfilter，`flow_offloading_hw=1` 时新连接仍能识别并拦截
  （ClientHello 早于 flowtable 建表），但硬转后的字节统计会丢、事后加规则要等流老化。要全量审计就把
  硬件卸载关掉，代价是双核 A53 纯软转只有 600Mbps–1Gbps。
- **DNS 与 DPI 不冲突**：fwx 只解析 DNS **查询**（`dpi_dns_proto()` 里 `if (flags & 0x8000) return -1`，
  QR=1 的应答直接丢弃），也没有 IP→域名反查表，识别靠流内 SNI/Host/特征串。AGH 接管 DNS 不影响它。

- **FanchmWrt 的 `package/fcm/fullconenat{,-nft}`、`shortcut-fe` 未合入**：主树
  `package/network/utils/fullconenat*` 已提供同名包，重复定义会冲突；`shortcut-fe` 需要额外的
  内核 hook，且与 PPE offload 打架，故不带。
- 首次跑要下载全部源码（30–60 min）并把它存进 cache；后续命中 cache 后主要耗时是编译本身
  （含 Rust 主机工具链 —— `airoha-ponctl` / `airoha-pond` 是 Rust 包）。

## 同步上游

- PonWrt：`target/linux/airoha` 跟随 [`pbs05/ponwrt`](https://github.com/pbs05/ponwrt) master
  （2026-11-16 f6977f2 已同步：新增 FiberHome AN4475-G2、mt7916 CPU affinity、762/928/999 补丁，
  刷新 PPE/PON 补丁组）。
- FanchmWrt：`package/fcm` 的 fwx/fwxd 代码与 `fanchmwrt-26.11` 逐文件一致（仅版本标记
  `fwxd/files/fwx_release` 不同，本仓为 26.10 snapshot）；`fanchmwrt-packages` feed 在编译时由
  `feeds.conf.default` 拉取最新。
- 其余目录（`target/linux/generic` 等）基线随 openwrt main 演进，不与 PonWrt 强同步，以免内核
  补丁配套错位。
