# 为 Nokia XG-040G-MF 编译固件（GitHub Actions）

本仓库是 [`destan19/ponwrt-fcm`](https://github.com/destan19/ponwrt-fcm) 的 fork：PonWrt（Airoha PON 栈）
+ FanchmWrt 的 FCM（fwxd/fwx 加速与主题）。目标机型 Nokia XG-040G-MF（AN7583 + EN7572）。

## 触发编译

Actions → **Build Nokia XG-040G-MF** → Run workflow。

| 输入 | 说明 |
|---|---|
| `device` | `nokia_xg-040g-mf-ubi`（KERNEL_IN_UBI，默认，官方发布同款）/ `nokia_xg-040g-mf` / `both` |
| `make_release` | 勾选后把产物发布成本仓库的预发布 release |

也会在以下路径被 push 到 `ponwrt26.10` 时自动跑：`.github/workflows/build-xg040g-mf.yml`、
`configs/**`、`target/linux/airoha/**`、`package/fcm/**`。

编译配置 = `configs/an7583.config` + `configs/release.config`（后者补 conntrack-bridge / nft-offload /
tproxy / wireguard / cake / bbr 等）。

## 产物

Actions 运行的 artifact `xg040g-mf-*`，里面是 `bin/targets/airoha/an7583/` 下的：

- `*-squashfs-sysupgrade.itb` — 系统升级镜像
- `*-initramfs-recovery.itb` — recovery（变砖救援用）
- `*-bl31-uboot.fip` — BL31 + U-Boot（只在需要刷引导时用）
- `profiles.json`、`config.buildinfo`、`sha256sums`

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

## 已知取舍

- **PPE 硬卸载 vs 软件加速**：本固件的转发加速走 Airoha PPE/FOE；再叠 FCM 的 `shortcut-fe` 或
  `tc-bpf`(dae) 会互相抢流，只留一套。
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
