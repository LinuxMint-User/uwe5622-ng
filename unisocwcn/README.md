# unisocwcn

> 展锐 WCN 公共 BSP 层（SDIO/PCIe/SIPC 传输、固件、平台适配、电源/休眠等）；Orange Pi Zero 3 只使用 SDIO 路径，其余总线默认不编译。

## 目录 / 文件

| 名称 | 内容 |
|---|---|
| `sdio/` | SDIO 传输与固件下载（`uwe5622_bsp_sdio.ko` 主体） |
| `platform/` | 平台差异集中处（板级适配） |
| `include/`、`boot/`、`fw/`、`gnss/`、`log/`、`pcie/`、`sipc/`、`sleep/` | 公共头文件、启动/固件/日志/其他总线与休眠支持 |

## 注意

- 平台差异优先改 `platform/`，不要在业务代码里散落板级判断。
- 非 SDIO 路径默认不编译，不要顺手修改；保持零内核补丁与 `request_firmware()` 加载方式。
