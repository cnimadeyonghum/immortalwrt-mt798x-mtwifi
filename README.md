# 磊科 N60  ImmortalWrt（mt798x-mtwifi）GitHub Action 云编译

- 上游源码：https://github.com/padavanonly/immortalwrt-mt798x-mtwifi
- 目标设备：**Netcore N60**（`netcore_n60`，MT7986A，256M RAM / 128M SPI-NAND，AX6000，无 USB）
- 固件特性：**MediaTek 硬件加速（hnat / WARP / 流转发）+ 全锥形 NAT（fullcone）+ 闭源 MTK 私有无线驱动**
- 源码分支：`openwrt-24.10-6.6`（内核 6.6，闭源 MT79xx 无线驱动）
- 无线硬件：2.4G **MT7975N**、5G **MT7975PN**（MT7986AV 内置基带，AX6000）

## 目录结构

```
.
├── defconfig/
│   └── n60.config          # N60 专用编译配置（只编译 netcore_n60）
├── files/
│   └── etc/uci-defaults/
│       └── 99-n60-accel-fullcone   # 首次启动默认开启 hnat 加速 + fullcone
└── .github/
    └── workflows/
        └── build-n60.yml   # GitHub Actions 云编译流水线
```

## 一、在 GitHub 上准备仓库

1. 浏览器打开上游仓库右上角 **Fork**，把 `padavanonly/immortalwrt-mt798x-mtwifi` 复制到自己账号下；
   也可以直接新建一个空仓库，把下面这几个文件按相同目录结构放进去（Action 会自行 clone 上游源码）。
2. 把本目录里的三个文件提交到你的仓库 `openwrt-24.10-6.6` 分支：
   - `defconfig/n60.config`
   - `files/etc/uci-defaults/99-n60-accel-fullcone`
   - `.github/workflows/build-n60.yml`

> 说明：Action 第一步是 `git clone` 上游源码到 `openwrt/`，再把仓库内的 `defconfig/n60.config` 复制成 `.config`、把 `files/` 并入固件，因此你的仓库只需保留配置与工作流，不需要把完整源码推上去。

## 二、触发云编译

1. 进入自己仓库的 **Actions** 标签页；若首次出现提示，点击 **I understand my workflows, go ahead and enable them**。
2. 左侧选择 **Build ImmortalWrt N60**，点击 **Run workflow** 手动触发；
   （推送到 `openwrt-24.10-6.6` 分支也会自动触发一次。）
3. 编译约需 1.5～3 小时，Runner 为 `ubuntu-22.04`，并发任务 `nproc`，失败会自动回退到单线程 `V=s` 重编以便排错。

## 三、下载固件

编译完成后，在该次运行页面底部 **Artifacts** 下载 `immortalwrt-netcore-n60`，压缩包内通常包含：

| 文件 | 用途 |
|---|---|
| `...-netcore_n60-squashfs-sysupgrade.itb`（`sysupgrade.itb`） | 已刷过 OpenWrt/ImmortalWrt 后，系统内升级用 |
| `...-netcore_n60-recovery.itb`（initramfs） |  breed/Uboot 下首次刷机或救急用的临时镜像 |
| `bl31-uboot.fip` | ATF+U-Boot 引导（一般不用单独刷，除非引导损坏） |
| `preloader.bin` | 预加载器（一般不用单独刷） |

> N60 为 SPI-NAND、`KERNEL_IN_UBI=1`，首次刷机请按 N60 对应的 U-Boot/breed 教程进入刷机界面写入 `recovery.itb` 或工厂镜像；之后在 LuCI「系统升级」里用 `sysupgrade.itb` 升级。**跨大版本升级前务必备份配置。**

## 四、刷机后验证

进入 LuCI（默认 `192.168.6.1`，用户 `root`，无密码）：

### 1) 硬件加速
- 进入 **Turbo Acc（MTK）** 页面，FastPath 应显示为 `MediaTek hnat`，IPv4/IPv6 hnat 已勾选。
- 命令行校验：
  ```sh
  lsmod | grep -E "mtkhnat|warp|offload"
  # 流转发条目应在连接跟踪表中命中
  conntrack -L | grep -E "fast|offload" | head
  ```

### 2) 全锥形 NAT
- **Turbo Acc（MTK）** 页面「全锥形 NAT」选择 **Fullcone**（配置项 `fullcone=2`）。
- **防火墙** 高级设置里「全锥形 NAT / Fullcone NAT」开启、软件流转发开启、硬件流转发开启。
- 命令行校验：
  ```sh
  uci get turboacc.config.fullcone
  uci get firewall.@defaults[0].fullcone
  lsmod | grep FULLCONENAT
  ```
  外网/对称网络下可用 NAT 类型测试（如 `n1.cmd.lat` 类 STUN 工具）确认是否为 Full Cone。

## 五、配置项与软件包对照（defconfig 内已启用）

**硬件加速相关**
- `kmod-mediatek_hnat`：MediaTek hnat 内核加速
- `kmod-warp`：MTK WARP v2 网络卸载
- `kmod-nf-flow`、`kmod-ipt-offload`：流表/硬件流转发
- `luci-app-turboacc-mtk` + 中文语言包：加速管理界面
- `CONFIG_PACKAGE_TURBOACC_INCLUDE_FLOW_OFFLOADING=y`：纳入流转发支持

**全锥形 NAT 相关**
- `kmod-ipt-fullconenat`：FULLCONENAT 内核模块
- `iptables-mod-fullconenat` / `ip6tables-mod-fullconenat`：iptables/ip6tables 扩展
- `CONFIG_NF_CONNTRACK_EVENTS=y`、`CONFIG_NF_CONNTRACK_CHAIN_EVENTS=y`：conntrack 事件（fullcone 依赖）
- 防火墙默认 `fullcone=1`，turboacc 默认 `fullcone=2`

**闭源无线相关（MTK 私有驱动）**
- `kmod-mt_wifi`：MTK 私有 AP 无线驱动（非开源 mt76 驱动），含 7975/7976 ram code 与 EEPROM
- `kmod-mt7915e`、`mt7986-firmware`、`mt7986-wo-firmware`：设备定义自带的无线固件/校准包
- `mtwifi-cfg` + `luci-app-mtwifi-cfg`（中文）：MTK 无线参数/功率管理界面
- `wifi-dats`、`wireless-regdb`：校准数据与地区信道规范
- `MTK_FIRST_IF_IPAILNA=y`：PA/LNA 类型为 iPAiLNA（对应 N60 板载射频）
- `MTK_MT7986_NEW_FW=y`：使用新版闭源 MCU 固件
- `MTK_TPC_SUPPORT`、`MTK_TXBF_SUPPORT`、`MTK_ANTENNA_CONTROL_SUPPORT`：发射功率控制、波束成形、天线控制

### 关于"高功率"需要注意
- 这套闭源驱动**没有独立的"高功率固件"编译开关**；仓库里的 `mt7975-ipailna-high-power.config` 与普通 AX6000 配置的无线选项基本一致，差异仅在 `NEW_FW`。
- 实际发射功率由 **Factory 分区 EEPROM 功率表 + 板载 PA/LNA 硬件**决定，固件不能越过 EEPROM 表提高功率。
- 7975/7976 由驱动**运行时从 SKU 寄存器自动识别**（`mt7986.c`），`MTK_WIFI_ADIE_TYPE` 仅为说明性字符串、不参与编译选择，N60 无需手动改成 7975。
- 刷机后如需调整功率/信道/地区，在 **mtwifi-cfg（MTK 无线配置）** 或无线设置里操作；超出法规 EIRP 上限有合规与稳定性风险，请按当地规范设置。

## 六、常见问题

- **Action 报缺包 / 编译中断**：确认 `feeds update -a && feeds install -a` 成功；MT7986 闭源固件包随源码 `package/mtk` 提供，无需额外 feeds。
- **镜像里没有 N60 文件**：检查 `.config` 中是否为
  `CONFIG_TARGET_DEVICE_mediatek_filogic_DEVICE_netcore_n60=y`，且 `TARGET_MULTI_PROFILE` 未带出其他型号。
- **想加插件（PassWall / SSR+ / Docker 等）**：在 `defconfig/n60.config` 追加对应 `CONFIG_PACKAGE_...=y`，或编译后在软件包列表里离线安装；N60 仅 256M 内存，不建议装重型代理常驻。
- **刷机变砖**：使用 `recovery.itb` 配合 N60 对应的串口/U-Boot 救砖流程；`fip`/`preloader` 非必要不要刷写。
