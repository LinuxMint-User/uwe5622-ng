# addr_mgt

> MAC 地址管理模块源码，编译为 `sunxi_addr.ko`；从设备树 `serial-number` 派生每板唯一 MAC。

## 目录 / 文件

| 名称 | 内容 |
|---|---|
| `sunxi-addr.c` | 地址管理逻辑（读 DT/派生 MAC/导出符号） |
| `sha256.c` | 哈希辅助 |
| `Makefile` / `Kconfig` | 树外模块构建配置 |

## 注意

- 模块名 `sunxi_addr` 保持不变；不要在其它目录重复实现 MAC 派生。
- 依赖设备树里的 `addr-mgt` 节点（见 `orangepi-zero-3-dtb-neo` 仓库）。
