# tty-sdio

> 蓝牙 H4 TTY 传输层源码，编译为 `sprdbt_tty.ko`（设备 `/dev/ttyBT0`）；由用户态 `hciattach_opi` 拉起。

## 目录 / 文件

| 名称 | 内容 |
|---|---|
| `tty.c` / `tty.h` | H4 传输主逻辑 |
| `rfkill.c` / `rfkill.h` | 蓝牙 rfkill 与电源状态联动 |
| `alignment.c` | 对齐辅助 |
| `lpm.c` / `lpm.h`、`woble.c`、`dump.c` / `dump.h` | 低功耗、BLE、抓包调试辅助 |
| `Makefile` / `Kconfig` | 树外模块构建配置 |

## 注意

- 修改蓝牙相关代码时注意 `rfkill block bluetooth` 会让 `smoke.sh` inquiry 项预期失败。
- 传输层问题优先结合 `dmesg` 与 `docs/porting.md` 的版本断点排查。
