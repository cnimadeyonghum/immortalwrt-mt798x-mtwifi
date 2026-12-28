# 磊科 N60 ImmortalWrt 精简固件（237 padavanonly 6.6 内核）

- 目标设备：**Netcore N60**（`netcore_n60`，MT7986A，256M RAM / 128M SPI-NAND，AX6000，无 USB）
- 上游源码：`https://github.com/padavanonly/immortalwrt-mt798x-6.6`，分支 `openwrt-24.10-6.6`（237 padavanonly 6.6 内核，MTK 闭源私有无线驱动）
- 取向：**精简**——保留 MTK 硬件加速与全锥 NAT，不装占内存的代理 / Docker / 下载工具 / 网盘 / Samba / 自动挂载 / QoS 统计插件。

## 目录结构

```
.
├── defconfig/
│   └── n60-6.6.config                 # N60 专用精简编译配置
├── files/
│   └── etc/uci-defaults/
│       └── 99-n60-66-accel-fullcone  # 首启默认开启 hnat 加速 + fullcone
└── .github/
    └── workflows/
        └── build-n60-6.6.yml          # GitHub Actions 云编译流水线
```

## 已启用的能力

**硬件加速（必须保留）**
- `kmod-mediatek_hnat`：MediaTek HNAT 硬件 NAT 加速
- `kmod-warp`：MTK WARP v2 网络卸载
- `kmod-nf-flow` / `kmod-ipt-offload`：流表 / 硬件流转发
- `luci-app-turboacc-mtk`：Turbo ACC 管理界面（默认 FastPath = MediaTek hnat）

**全锥形 NAT**
- `kmod-ipt-fullconenat`、`iptables-mod-fullconenat`、`ip6tables-mod-fullconenat`
- 防火墙默认 `fullcone=1`、流转发软硬件开启；turboacc `fullcone=2`

**闭源私有无线**
- `kmod-mt_wifi`（MTK 私有 AP 驱动，非开源 mt76）、`mtwifi-cfg`、`luci-app-mtwifi-cfg`、`wifi-dats`、`wireless-regdb`

**基础系统 / 轻量网络**
- nano、htop、tcpdump、wget-ssl、ca-certificates、ethtool、ipset、BBR、TUN、zram-swap、SFTP、UPnP、定时重启、网页终端(ttyd)、组播代理(omcproxy / msd_lite)

## 未安装（按需可在 defconfig 追加）

- 代理客户端：OpenClash / PassWall / SSR Plus / HomeProxy / Nikki / SmartDNS / MosDNS / AdGuardHome
- 存储与下载：blockd / automount / kmod-fs-autofs4 / kmod-ata-core / Samba / Aria2 / qBittorrent / Transmission / OpenList
- QoS / 统计：eQoS-mtk / wrbwmon / nlbwmon / SQM
- Docker、VPN 组网、网盘等重型插件

> N60 无 USB，请勿加入 `kmod-usb3`、`automount`、`kmod-fs-autofs4` 等 USB 存储包；Pro 版（N60 Pro）的 USB 包不能照搬到普通 N60。

## 编译与下载

1. Actions 页面选择 **Build ImmortalWrt N60 6.6 (237)** → Run workflow（推送到 `openwrt-24.10-6.6` 也会自动触发）。
2. 编译约 1.5～3 小时，完成后在 Artifacts 下载 `immortalwrt-netcore-n60-6.6`。
3. 产物：`sysupgrade.itb`（系统内升级）、`-recovery.itb`（首刷 / 救砖）、`preloader.bin`、`bl31-uboot.fip`（非必要不单独刷）。

## 刷机与验证

- 首次刷写用 `recovery.itb`（breed/U-Boot 界面），之后在 LuCI「系统升级」用 `sysupgrade.itb`；刷机前备份 mtd 分区。
- 验证加速：Turbo Acc（MTK）页面 FastPath 应为 `MediaTek hnat`；命令行 `lsmod | grep -E "mtkhnat|warp|FULLCONENAT"`。
- 验证全锥 NAT：`uci get turboacc.config.fullcone` 应为 `2`，`uci get firewall.@defaults[0].fullcone` 应为 `1`。

## 与另一套固件的区别

- 另一套基于 `immortalwrt-mt798x-mtwifi` 仓库；本套基于 `immortalwrt-mt798x-6.6`（237 6.6 内核），二者镜像不互刷。
