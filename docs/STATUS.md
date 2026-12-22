# 当前状态（uwe5622-ng）

> 最后更新：2026-12-22 14:00 CST (+0800)（改本页前用 `date` 核对）。
> 现行结论以 [`DECISIONS.md`](DECISIONS.md) 的 `active` 行为准；本页只做索引。

## 分支 / 版本

- 仓库：`LinuxMint-User/uwe5622-ng`，分支 `main`，已推送；驱动适配基线 commit `04702f2`（7.4 适配），其后为文档规范化提交（不记录 HEAD 哈希，避免提交自引用）。
- 四个模块（名称固定）：`uwe5622_bsp_sdio`、`sprdwl_ng`、`sprdbt_tty`、`sunxi_addr`。
- 已验证内核：`7.3.10`、`7.4`、`7.2.13`、`6.18.0`；7.3.10 于 2026-12-22 在自编 7.3.10 内核上冷启动 smoke 全部通过（4 模块自动加载、WiFi 16 BSS、蓝牙 inquiry 41 设备、无 Oops/HCI timeout）；7.4 同日以新模块冷启动 smoke 全部通过（WiFi 13 BSS、蓝牙 inquiry 35 设备）。
- 板子当前默认启动项为 `LABEL 74`（7.4.0，2026-12-22 验证后已从 7.3.10 换回；7.3.10 的 Image/dtb/模块仍保留在板子上，当前 extlinux 不再列出）；恢复前备份 `/boot/extlinux/extlinux.conf.pre-7.3.10` 保留。
- 支持方式：树外构建、零内核补丁；新内核断点集中在 `compat.h`（详见 [`porting.md`](porting.md)）。

## 里程碑

| 阶段 | 状态 |
|---|---|
| 6.18.0 适配与上板冒烟 | 完成 |
| 7.2.13 适配与上板冒烟 | 完成 |
| 7.4 适配（4 类 API 断点）与上板冒烟 | 完成（2026-12-21：4 模块加载、WiFi 扫描 16 BSS、蓝牙 inquiry 79 设备、无 Oops/HCI tx timeout） |
| 7.3 兼容层（cookie 按值、`wcn_filp_open`）+ connect/roam 状态修复 | 完成（2026-12-22：7.4 编译 PASS；上板 smoke 全通过，WiFi 13 BSS、蓝牙 inquiry 35 设备） |
| 7.3.10 编译与上板验证 | 完成（2026-12-22：7.3.10 + 7.4 编译矩阵均 PASS；自编 7.3.10 上板 smoke 全通过，WiFi 16 BSS、蓝牙 inquiry 41 设备） |
| 文档规范化（本规范） | 完成（2026-12-21） |

## 当前主线

1. 当前没有进行中的功能开发；维护目标是让树外驱动持续跟主线内核编译与上板。
2. 换内核流程：读 [`porting.md`](porting.md) → 检查 API 断点 → 改 `compat.h` 等 → `./scripts/build-matrix.sh <树...>` → 上板部署 → `sudo ~/smoke.sh`。
3. 已知未做：长期稳定性 / WiFi 断流重连 / 休眠唤醒；遗留的厂商 `KERNEL_VERSION` 判断清理（低优先）。

## 关键否证（勿重试）

- W-005：曾判断“改 ini 不能改变 LMP 特性”，实测被推翻——改 `feature_set` 第 2 字节可去掉 park 位。
- W-009：曾用 motorcomm 内核补丁处理 LED，现已改为主线 PHY LED 框架（dtb `leds` 子节点），内核补丁已删。
- 7.4 不需要重编内核镜像或加内核补丁；不要用 `tar -C /` 解模块包。

## 下一步

1. 后续内核版本按 `docs/porting.md` 执行，并把新断点补进该文档与 `docs/DECISIONS.md`。
2. 如需在 Fedora IoT 镜像（6.19 内核）上使用，另开内核版本适配与板上验证。
3. 冷启动验收（待做）：
   - [ ] 新会话仅凭本仓库 `AGENTS.md` 接手并完成一次编译矩阵回归。
