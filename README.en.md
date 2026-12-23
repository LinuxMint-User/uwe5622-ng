> Working rules: [`AGENTS.md`](AGENTS.md); documentation index: [`docs/README.md`](docs/README.md); current status: [`docs/STATUS.md`](docs/STATUS.md) (project docs are in Chinese).
>
> 中文版：[README.md](README.md)

Out-of-tree WiFi + Bluetooth driver for the Unisoc UWE5622 / AW859A wireless chip, targeting mainline Linux kernels.

Currently validated mainly on the Orange Pi Zero 3 (Allwinner H618, SDIO), with four modules:

| Module | Purpose |
|---|---|
| `uwe5622_bsp_sdio` | SDIO transport and firmware download (marlin3) |
| `sprdwl_ng` | WiFi (cfg80211) |
| `sprdbt_tty` | Bluetooth H4 transport |
| `sunxi_addr` | MAC address management (formerly `sunxi-addr`) |

## Status

| Kernel | Result |
|---|---|
| `7.4` | Current tested target; 2026-12-22 cold boot auto-loaded the new modules, WiFi scan found 13 BSSes, Bluetooth inquiry found 35 devices, dmesg had no Oops/WARNING/BUG/HCI tx timeout — all passed |
| `7.3.10` | 2026-12-22 self-built 7.3.10 kernel (reusing the 7.4 dtb) cold-booted on the board, auto-loaded the modules, WiFi scan found 16 BSSes, Bluetooth inquiry found 41 devices, dmesg had no Oops/WARNING/BUG/HCI tx timeout — all passed |
| `7.2.13` | Build, module loading, WiFi scan, and Bluetooth inquiry all passed (2026-12-21 baseline) |
| `6.18.0` (LTS) | Same as above |

- 2026-12-22: merged the connect/roam state fixes (`sprdwl_cfg80211_connect()` /
  `sprdwl_report_connection()` state rollback and BSS reference handling, plus
  `cmdevt.c` event length validation). Local 7.4 build passed and the 7.4 board smoke test
  passed; the 7.3 compatibility layer was also cold-boot smoke-tested on the self-built
  7.3.10 kernel (all passed).
- **Zero kernel patches**: everything is built out-of-tree; no kernel source changes and no
  kernel image rebuild needed.
- New-kernel API differences are handled in `compat.h` wherever possible (type aliases/macros
  smooth over signatures instead of duplicating whole functions per version). Legacy vendor
  version checks remain scattered in the code base and have not been cleaned up yet.
- Platform differences live in `unisocwcn/platform/`; the rest of the code is board-agnostic.

## Differences from the Armbian version

Armbian also maintains the same driver. It originally lived in
[armbian/uwe5622](https://github.com/armbian/uwe5622), and on 2026-12-20 was consolidated into
the new [armbian/drivers/uwe5622](https://github.com/armbian/drivers/tree/main/uwe5622) repository;
the old repository is archived. The migration preserved full git history, and the migrated
`uwe5622/` code still corresponds to `42f2b31` with no functional changes as of 2026-12-23.

The table below is kept as a historical comparison (against the pre-migration
`armbian/uwe5622`, commit `42f2b31`, 2026-12-10). Both trees share the same origin
(Armbian started from `uwe5622-allwinner-v6.3.patch`, this repository from the Orange Pi 6.1
vendor tree); 119 of 213 files are byte-identical, with about 3.7k lines of substantive
difference (1.8%). The differences are in engineering approach, not driver functionality:

| | Armbian | This repository |
|---|---|---|
| Focus | Coverage: multiple boards in Armbian build system, Allwinner + Rockchip, 6.1 ~ 7.1 | Depth: single-board testing, `6.18.0` / `7.2.13` / `7.3.10` / `7.4` |
| Verification | CI compile only | On-board WiFi association, Bluetooth inquiry, cold boot |
| 7.x API adaptation | Whole functions duplicated per version (`#if` forks) | `compat.h` smooths signatures with type aliases; one implementation |
| `KERNEL_VERSION` checks | 312 | 214 (including uncleaned vendor leftovers) |
| MAC address | No `addr_mgt` equivalent | `addr_mgt/` derives per-board MAC from DT `serial-number` |
| Firmware loading | Keeps `filp_open`, adds `wcn_fs.h` for 7.3 kthread root change | Uses `request_firmware()` |
| Bluetooth park-link | Archived kernel patch only, not applied in current tree | Zero kernel patches, one-byte ini change |
| DKMS | Deprecated `CLEAN=`; installs only 3 modules | Installs all 4 modules; `MAKE[0]` explicitly clears `CROSS_COMPILE` |
| Firmware directory | Prefers `/lib/firmware/uwe5622/` | `/lib/firmware/` |

There is no new driver divergence after the Armbian migration so far; a new comparison will be
added when substantive changes appear on the Armbian side.

Which one to choose:

- Armbian distro users, Rockchip boards, or older kernels → use `uwe5622` in `armbian/drivers`.
- Own distro, MAC management, zero kernel patches, and tested evidence on
  6.18 / 7.2.13 / 7.3.10 / 7.4 → use this repository.

The two target different systems and there are no plans to merge them; see
[docs/DECISIONS.md](docs/DECISIONS.md) W-025 for the Armbian repository migration record.

## Dependencies

1. **Kernel headers tree**: `/lib/modules/$(uname -r)/build` must be available (distro-style
   headers are enough; a full source tree is not required).
2. **Device tree**: board-level nodes are required (WiFi power and pwrseq, `addr-mgt`, etc.);
   see [orangepi-zero-3-dtb-neo](https://github.com/LinuxMint-User/orangepi-zero-3-dtb-neo).
3. **Firmware**: `/lib/firmware/wcnmodem.bin` and related files; on Arch Linux ARM these are
   provided by `uwe5622-firmware`.
4. **One Bluetooth setting**: change the second byte of `feature_set` in
   `/lib/firmware/bt_configure_pskey.ini` to `0xFE`. Without this, the chip advertises the
   park capability, `Write_Default_Link_Policy` returns `0x12`, `hci_init3` aborts, and
   `hci0` stays in `HCI_SETUP`. Changing the ini is enough; no kernel patch is needed.

Bring up Bluetooth with `hciattach_opi`:

```sh
hciattach_opi -n -s 1500000 /dev/ttyBT0 sprd &
```

## Building

### Cross-compilation (development machine)

```sh
make KDIR=/path/to/linux-7.2.13 \
     ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
```

The `.ko` outputs land in each module subdirectory. `BUILDROOT` / `BUILDSRC` can override
paths: Kbuild does not accept module paths containing spaces, so the top-level Makefile first
mirrors the source to a space-free `BUILDSRC` directory before building.

### Build matrix

Build against multiple kernels at once to make sure changes to `compat.h` do not regress on
any supported version:

```sh
./scripts/build-matrix.sh                       # defaults to 6.18 and 7.2.13 under BUILDROOT
./scripts/build-matrix.sh /path/A /path/B       # explicit kernel build trees
```

Each tree is cleaned before building; the script prints PASS/FAIL plus module sizes and
vermagic. Exit code is 1 if any build fails; failure logs are kept at
`/tmp/uwe5622-matrix-<tree-name>.log`.

### Native build (target machine, DKMS)

```sh
sudo ./scripts/dkms-setup.sh /path/to/linux-7.2.13.tar.xz /path/to/uwe5622-ng.tar.gz
```

The script extracts the kernel source, runs `olddefconfig` + `modules_prepare`, fixes the
`build` symlink, extracts the driver source, then runs `dkms add/build/install`. If already
registered with DKMS:

```sh
sudo dkms build   -m uwe5622-ng -v 7.2.13 -k 7.2.13
sudo dkms install -m uwe5622-ng -v 7.2.13 -k 7.2.13 --force
sudo depmod -a 7.2.13
```

## Deployment and verification

```sh
sudo ./scripts/install.sh   # verify vermagic and non-empty files, atomic replace, depmod
sudo ./scripts/smoke.sh     # module / WiFi scan / Bluetooth / dmesg checks
```

`smoke.sh` prints PASS/FAIL per item; all four checks passing means success.

## Layout

```
compat.h         single entry point for version differences
Makefile         out-of-tree build entry (module directories built separately)
Kconfig          in-module configuration options
dkms.conf        DKMS description
unisocwcn/       core, SDIO transport, firmware download (platform/ lives here)
unisocwifi/      WiFi
tty-sdio/        Bluetooth transport
addr_mgt/        MAC address management
scripts/         build, deploy, and verification scripts
docs/            documentation (kernel porting checklist)
```

## Porting to a new kernel

Follow the checklist in [docs/porting.md](docs/porting.md) item by item when moving to a newer
mainline kernel.

## Known limitations

- Only the SDIO path has been tested. PCIe / USB / GNSS code is kept in the tree but excluded
  from builds by default.
- Only validated on the Orange Pi Zero 3 (`6.18.0` / `7.2.13` / `7.3.10` / `7.4` have been
  tested on board); other boards and kernel versions need independent confirmation.
- Still depends on closed-source firmware (`wcnmodem.bin`, etc.), which is not distributed in
  this repository.

## License

GPL-2.0, see [LICENSE](LICENSE). The code originates from the Allwinner / Unisoc vendor driver
and matches the kernel module interface.
