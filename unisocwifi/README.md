# unisocwifi

> WiFi 协议栈源码，编译为 `sprdwl_ng.ko`（cfg80211 驱动）。

## 关键文件

| 名称 | 内容 |
|---|---|
| `cfg80211.c` / `cfg80211.h` | cfg80211_ops 与回调实现（7.4 断点适配处之一） |
| `main.c` | net_device_ops 与 ioctl 入口（7.4 `ndo_siocdevprivate` 适配处） |
| `cmdevt.c` / `cmdevt.h` | 命令事件与 remain_chan/mgmt_tx cookie 传递（7.4 改为按值） |
| `Makefile` / `Kconfig` | 树外模块构建配置 |

## 注意

- 新内核 API 差异优先收进根目录 `../compat.h`，不要按版本复制整函数。
- 7.3/7.4 断点与处理方式见 `../docs/porting.md`。
