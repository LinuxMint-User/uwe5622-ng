# AGENTS.md（uwe5622-ng）

> 本文件只规定“怎么在这个仓库里工作”。总规则见 `../AGENTS.md`（工作区）与 `../../AGENTS.md`（顶层）；背景见 `README.md` 与 `docs/STATUS.md`。

## 新会话第一步（不要跳过）

0. 跑 `date '+%F %T %Z (%z)'`、`git status --short`、`git log --oneline -5`。
1. 按顺序读：`docs/STATUS.md` → `docs/DECISIONS.md` 的 `active` 行 → `docs/porting.md`（换内核时必读）→ `docs/PIPELINE.md`。
2. 向用户复述三句话：**现在做到哪、卡在哪、下一步建议**；改文件前等用户确认，纯只读提问直接回答。

## 与用户协作

- “讨论/先看看/想想”只分析不改动；“执行/继续/开工”再动手。
- 引用用户要求用原话；回复简短；一次只给一条可复制命令。
- 删除/覆盖驱动源码、固件/ini、已发布分支前先列清单并征得同意；不扩大范围。

## 危险操作清单

| 类别 | 例子 | 谁执行 |
|---|---|---|
| 危险：板子实机 | `scripts/install.sh`、`scripts/smoke.sh`（会 `modprobe`/`rfkill`/`hciattach`）、改 `/lib/firmware/`、改 `/boot/extlinux`、板子 `sudo`/`reboot` | 用户执行或先问 |
| 危险：外部与不可逆 | `git push`、改写已推送历史、删除固件/ini 文件、`make clean` 误删用源码 | 用户执行或先问 |
| 危险：依赖与外网 | 安装内核 headers/工具链、下载固件或上游源码 | 用户执行或先问 |
| 安全：仓库内与本地构建 | 读文件、改仓库内代码/文档、本地交叉编译（并发取 `nproc - 2`，至少 1）、`scripts/build-matrix.sh`（使用已有本地树）、本地校验、本地 git commit、追加 journal、`/tmp` 临时文件并清理 | AI 可直接执行并报告 |

## 硬规则

- 模块名保持不变：`uwe5622_bsp_sdio`、`sprdwl_ng`、`sprdbt_tty`、`sunxi_addr`；保持树外构建、零内核补丁。
- 新内核 API 差异优先收进 `compat.h`（用类型别名/宏抹平签名，函数只写一份），禁止按版本复制整函数。
- 平台差异集中在 `unisocwcn/platform/`；非 SDIO 路径（PCIe/SIPC）默认不编译，不要顺手改动。
- 换内核先按 `docs/porting.md` 的顺序查断点 → 改 `compat.h`/必要调用点 → `scripts/build-matrix.sh` → 上板 `scripts/smoke.sh`。
- 本地编译并发取 `nproc - 2`（至少 1），留 2 个核心给其他进程；结束后确认无后台残留 make/脚本；中断后先清理再继续。
- 含空格的路径不能直接给 Kbuild `M=`；使用 `BUILDSRC` 或把内核树放 `~/.cache/uwe5622-build/`。
- 禁止 `tar -C /` 解模块包（会破坏板子 `/lib -> usr/lib` 软链接）；模块包只解到 `/lib/modules/<ver>`。
- 结论/验证状态按 `docs/RECORDING.md` 记录；未经实机确认只写“已改，待验证”。

## 常见坑

- 蓝牙默认被用户用 `rfkill block bluetooth` 关闭以减少干扰；此时 `smoke.sh` 的蓝牙项 FAIL 属预期，先确认 `rfkill list`，不要当成驱动回归。
- 板子家目录已有 `/home/echan/smoke.sh`；不要重复上传新的 smoke 脚本。
- 7.4 断点：`ndo_do_ioctl`→`ndo_siocdevprivate`；`add_key`/`del_key` 的 `bool`→`nl80211_key_type`；`remain_on_channel`/`mgmt_tx` 的 `cookie` 改为按值传。
- `btnxpuart` 与本驱动无关；板子上的 `hciattach_opi` 负责拉起蓝牙。
- `armbian/uwe5622` 已于 2026-12-20 归档，不要再把它当作活跃上游；本仓库 README 保留历史对比。

## 提交与记录

- 每完成一个可验证步骤提交一次；前缀 `docs:` / `fix:` / `chore:` / `refactor:`。
- 新结论进 `docs/DECISIONS.md`、状态/里程碑变化重写 `docs/STATUS.md`、关键实验追加 `docs/journal/YYYY-MM.md`。
- 文档索引只维护 `docs/README.md`；不要把工作区/DT 仓库改动混进本仓库提交。

## 交付格式

中文、简短；结论 + 证据；不确定标明；改完给一条命令。
