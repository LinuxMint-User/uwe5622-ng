# PIPELINE（uwe5622-ng）

## 分层归因

- **层 1（源码/兼容层）**：业务源码 + `compat.h`（内核版本 API 别名）+ `unisocwcn/platform/`（平台差异）。
- **层 2（构建产物）**：`make KDIR=... ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-` → 4 个 `.ko`（落各模块子目录，vermagic 必须为 `KDIR` 的版本）。
- **层 3（部署/运行）**：模块包解到 `/lib/modules/<ver>`（DKMS 走 `updates/dkms/`）→ `depmod` → `modprobe` 4 模块 → 固件/ini → `hciattach_opi`。
- 归因三问：① 产物/项存在？② 运行证据触发？③ 产物与输入一致？三问都为“是”仍卡，再沿调用链查“谁应该调它”，最后才判层 2/3。

## 模块版本与交付

- 四个模块名固定：`uwe5622_bsp_sdio`、`sprdwl_ng`、`sprdbt_tty`、`sunxi_addr`。
- 每次交付模块必须与目标内核 vermagic 一致（用 `modinfo -F vermagic *.ko` 核对）；不混装不同内核版本产物。
- 模块包只解到 `/lib/modules/<ver>`；不得 `tar -C /`（会破坏 `/lib -> usr/lib` 软链接）。
- 不修改内核源码、不重编内核镜像（保持零内核补丁）。

## 固定命令

```bash
# 交叉编译单内核（开发机；并发 = nproc - 2，至少 1，留 2 核给其他进程）
JOBS=$(( $(nproc) - 2 )); [ "$JOBS" -lt 1 ] && JOBS=1
make KDIR=~/.cache/uwe5622-build/linux-7.4 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j"$JOBS"

# 多内核编译矩阵
./scripts/build-matrix.sh ~/.cache/uwe5622-build/linux-7.4

# 本地语法/配置自检
bash -n scripts/*.sh

# 板子上冒烟（危险操作，由用户执行；蓝牙被 rfkill block 时蓝牙项预期 FAIL）
sudo /home/echan/smoke.sh
```

## 交付校验

- 编译后核对 4 个模块均生成且 `modinfo` vermagic 与目标内核一致。
- 上板后核对 `lsmod` 4 模块、`dmesg` 无 Oops/WARNING/BUG、无 HCI tx timeout；WiFi 扫描与（未 rfkill block 时）蓝牙 inquiry 通过。
- 每次换内核把新断点写入 `docs/porting.md` 与 `docs/DECISIONS.md`。
