# 结论台账（uwe5622-ng）

> 只看 `active` 行；历史行不改写，只改状态。`状态` 只管生命周期，验证程度看 `类型`。
> 列：ID | 日期 | 主题 | 结论（≤120 字） | 类型（事实/推断/决定） | 证据 | 状态 | 取代

| ID | 日期 | 主题 | 结论 | 类型 | 证据 | 状态 | 取代 |
|---|---|---|---|---|---|---|---|
| W-001 | 2026-12-21 | 工程取向 | 差异集中化：版本 API 在 `compat.h`、平台差异在 `unisocwcn/platform/`，非 SDIO 路径默认不编译，优先零内核补丁 | 决定 | `README.md`；`docs/porting.md` | active | — |
| W-002 | 2026-12-21 | 模块与构建 | 模块名固定为 `uwe5622_bsp_sdio` / `sprdwl_ng` / `sprdbt_tty` / `sunxi_addr`；`.ko` 落各子目录；含空格路径由 `BUILDSRC` 镜像后编译 | 决定 | `README.md` 构建章节；顶层 `Makefile` | active | — |
| W-003 | 2026-12-21 | 7.4 适配 | Linux 7.4 有 4 类 API 断点：`ndo_siocdevprivate`、key type 枚举、`remain_on_channel`/`mgmt_tx` cookie 按值；已收口 `compat.h` 并编译通过 | 事实 | commit `04702f2`；`docs/porting.md` 断点清单 | superseded | W-019 |
| W-004 | 2026-12-21 | 蓝牙初始化根因 | `Write_Default_Link_Policy`(0x000d) 因 park 能力返回 0x12，`hci_init3` 中止，`hci0` 停在 `HCI_SETUP` | 事实 | `README.md` 依赖 4；冻结 `计划.md` §9.6 | active | — |
| W-005 | 2026-12-21 | ini 理论结论 | 曾判断“改 `bt_configure_pskey.ini` 不能改变芯片上报的 LMP 特性” | 事实 | 冻结 `计划.md` §9.6 | refuted | W-006 |
| W-006 | 2026-12-21 | 蓝牙零补丁方案 | 把 ini 的 `feature_set` 第 2 字节由 `0xFF` 改 `0xFE` 后 park 位清除，`hci0` 正常 powered；零内核补丁方案生效 | 事实 | `README.md` 依赖 4；2026-10-29 实测（冻结 `计划.md` §9.6） | active | — |
| W-007 | 2026-12-21 | 蓝牙备选补丁 | 内核补丁 `board/6.18-bt-link-policy-park.patch` 仅作备选保留，当前不部署；不替代 ini 方案 | 决定 | 冻结 `计划.md` §9.6；`../../board/README.md` | active | — |
| W-008 | 2026-12-21 | 以太网 LED | 以太网 LED 改走主线 PHY LED 框架（设备树 `leds` 子节点），删除 motorcomm 内核补丁 | 事实 | 冻结 `计划.md` 以太网 LED 段；`../UPSTREAM.md` | active | — |
| W-009 | 2026-12-21 | 旧 LED 方案 | 曾用 motorcomm 内核补丁写 LED 寄存器，因改走主线 PHY LED 框架而废弃 | 事实 | 冻结 `计划.md` 以太网 LED 段 | superseded | W-008 |
| W-010 | 2026-12-21 | 固件加载 | 固件加载用 `request_firmware()`，不改回 `filp_open`/`wcn_fs.h` | 决定 | `README.md` 与 Armbian 对比表 | active | — |
| W-011 | 2026-12-21 | MAC 地址 | `addr_mgt/` 编译 `sunxi_addr` 模块，从设备树 `serial-number` 派生每板唯一 MAC | 事实 | `addr_mgt/sunxi-addr.c`；`README.md` | active | — |
| W-012 | 2026-12-21 | DKMS 打包 | DKMS 3.x 忽略 `DEST_MODULE_LOCATION`；4 个模块装到 `updates/dkms/`；`MAKE[0]` 置空 `CROSS_COMPILE` | 事实 | `dkms.conf`；冻结 `计划.md` §10.4 | active | — |
| W-013 | 2026-12-21 | 7.4 其它变动 | 核对 7.4 cfg80211/蓝牙头文件其它变化（如 `probe_client`→`probe_peer`、`cfg80211_find_ie` 参数枚举），本驱动未使用，无需适配 | 事实 | 2026-12-21 源码比对 | active | — |
| W-014 | 2026-12-21 | 构建环境 | 内核树放无空格 `~/.cache/uwe5622-build/`，编译并发 ≤ `-j10`；中断后清理后台残留 | 决定 | 用户要求（2026-12-21）；冻结 `计划.md` §9.1 | superseded | W-018 |
| W-015 | 2026-12-21 | 模块部署路径 | 模块包只解到 `/lib/modules/<ver>`；禁止 `tar -C /`（会破坏 `/lib -> usr/lib` 软链接） | 事实 | 冻结 `计划.md` §10.4 事故记录 | active | — |
| W-016 | 2026-12-21 | 7.4 上板结果 | 板子 7.4.0 冷启动 4 模块自动加载；WiFi 扫 16 BSS；蓝牙 unblock 后 inquiry 79 设备；dmesg 无 Oops/HCI timeout | 事实 | 2026-12-21 用户实机 `smoke.sh` 输出 | active | — |
| W-017 | 2026-12-21 | Armbian 仓库状态 | `armbian/uwe5622` 已于 2026-12-20T17:17:47Z 归档（archived），README 无说明；不再作为活跃上游，对比表仅作历史参考 | 事实 | GitHub API `repos/armbian/uwe5622`（2026-12-21 查询） | superseded | W-025 |
| W-018 | 2026-12-21 | 构建并发 | 编译并发取 `nproc - 2`（至少 1），留 2 个核心给其他进程，不写死 `-j10`；内核树仍放无空格 `~/.cache/uwe5622-build/` | 决定 | 用户修正（2026-12-21） | active | — |
| W-019 | 2026-12-22 | 7.3/7.4 断点归属 | cookie 按值始于 7.3（7.2.13 仍为 `u64 *`）；`rx_addr` 自 7.2 起存在且本驱动忽略；7.4 专属为 `ndo_siocdevprivate` 与 key type 枚举 | 事实 | 7.2.13 tar、Linux v7.3、7.4 缓存树 `cfg80211.h` 比对 | active | — |
| W-020 | 2026-12-22 | 7.3 filp_open 兼容 | 7.3 起 kthread 不再共享 init 的 `fs_struct`，`compat.h` 增 `wcn_filp_open()`（`>= 7.3` 用 `scoped_with_init_fs()`），替换驱动内 `filp_open()` | 决定 | `misuzu/uwe5622-nixos` `linux-7.3-compat.patch`（commit `186ca80`）；7.4 编译 PASS；7.3.10 编译与上板验证见 W-024 | active | — |
| W-021 | 2026-12-22 | connect/roam 状态修复 | 合入 connect/roam 状态修复（移植自 armbian/uwe5622 `d07ad7b..9f150cd`）：修复 roam 后卡 `CONNECTING`，加强 connect 参数、事件长度与 BSS 引用校验 | 事实 | `misuzu/uwe5622-nixos` `armbian-connect-roam-state.patch`（`186ca80`）；7.4 本地编译 PASS | superseded | W-022 |
| W-022 | 2026-12-22 | 7.4 上板结果（新改动） | 7.3 兼容层 + connect/roam 修复的 7.4 新模块冷启动上板 smoke 全通过：4 模块自动加载、WiFi 13 BSS、蓝牙 inquiry 35 设备、dmesg 无 Oops/WARNING/BUG/无 HCI tx timeout | 事实 | 2026-12-22 用户实机 `smoke.sh` 输出；模块 md5 `5cbef986/06fb7390/9af0f42f/1045bc60` | active | — |
| W-023 | 2026-12-22 | 7.3.10 编译验证 | 下载 kernel.org `linux-7.3.10.tar.xz`（sha256 `42d0e97a…`）解压并以 7.4 `.config` `olddefconfig` + `modules_prepare`；驱动在 7.3.10 与 7.4 编译矩阵均 PASS（vermagic 7.3.10 / 7.4.0） | 事实 | 2026-12-22 构建日志 `/tmp/uwe5622-7310-prepare.log`；`scripts/build-matrix.sh` 输出；7.3 未上板 | superseded | W-024 |
| W-024 | 2026-12-22 | 7.3.10 上板结果 | 自编 7.3.10 内核（Image + 2957 模块 + 复用 7.4 dtb）在板子上冷启动：4 模块自动加载、WiFi 扫描 16 BSS、蓝牙 inquiry 41 设备、dmesg 无 Oops/WARNING/BUG/无 HCI tx timeout，全部通过 | 事实 | 2026-12-22 用户实机 `smoke.sh` 输出；验证时板端 extlinux `LABEL 7310` 置顶，备份 `/boot/extlinux/extlinux.conf.pre-7.3.10`（验证后已换回 `LABEL 74`） | active | — |
| W-025 | 2026-12-23 | Armbian 驱动迁移 | `armbian/uwe5622` 于 2026-12-20 随 `armbian/build` PR #11979 整合迁入新仓库 `armbian/drivers` 的 `uwe5622/`；旧仓归档属仓库合并；迁移保留完整历史（`Original-commit` 指向 `42f2b31`），迁移后该目录代码尚无功能变化；旧仓 PR #41 仍 open 待重提 | 事实 | GitHub API `repos/armbian/drivers`、`contents/uwe5622`、commit `ab2cb98`（2026-12-23 查询）；`armbian/build` PR #11979 | active | — |
