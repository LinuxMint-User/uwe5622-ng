# scripts

> 驱动构建、安装与上板冒烟脚本；本目录脚本均入库。

## 目录 / 文件

| 名称 | 作用 | 运行位置 |
|---|---|---|
| `build-matrix.sh` | 对多个内核构建树依次编译 4 个模块并汇总 PASS/FAIL | 开发机 |
| `dkms-build.sh` / `dkms-setup.sh` | DKMS 构建/安装辅助 | 板子（危险） |
| `install.sh` | 模块安装辅助 | 板子（危险） |
| `fix-hosttools.sh` | 修正 host 工具/环境辅助 | 开发机/板子（先看内容再跑） |
| `smoke.sh` | 上板冒烟：模块、WiFi 扫描、蓝牙 inquiry、dmesg 检查 | 板子 root（危险） |

## 使用

```bash
# 开发机：编译矩阵（内核树放无空格 cache 路径）
./scripts/build-matrix.sh ~/.cache/uwe5622-build/linux-7.4

# 板子：冒烟（家目录已有 smoke.sh，不要重复上传）
sudo /home/echan/smoke.sh
```

## 注意

- `smoke.sh` 的蓝牙项依赖 `rfkill` 未 block；用户平时关闭蓝牙时该 FAIL 属预期。
- `install.sh` / DKMS / 装模块属于板子系统改动，需用户执行或确认。
