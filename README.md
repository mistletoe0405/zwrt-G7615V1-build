# zwrt-G7615V1-build

ZTE ZXHN **G7615 V1**（ZX279132 + Syzygy U-Boot 2025.01-m6.16 双 UBI）的 ZWRT 固件云编译仓库。

与 `mistletoe0405/zwrt-sg350h-build`（STAR SG350H）完全独立：两个仓库各自一套 workflow 与 defconfig，互不触发。

## 产物命名

```
ZWRT-R<yy.mm.dd>_G7615-squashfs-sysupgrade.bin
ZWRT-R<yy.mm.dd>_G7615-initramfs.itb
```

界面「固件版本」显示 `ZWRT R<yy.mm.dd>`（源码 `include/version.mk` 的 `VERSION_NUMBER` 由 workflow 注入，`VERSION_DIST` 默认已是 ZWRT）。

## 底座与内容

- 底座：`fxfall/ZWRT` @ `a73ee058fc781bc52e2872eb00ca7b637c405c75`（2026-12-23 14:34）。
  想回退已验证基线就把 `ZWRT_REF` 改回 `44bd6145ddebf6e445fcff20ab23efc170bd88e0`；想跟最新就填 `next`。
- 内容：设备默认包（`kmod-mt7915e` / `kmod-mt7916-firmware` / `wpad-openssl` / `zte-wlan-caldata` / prplmesh）+ ZMesh 七符号。
- 不包含：prism / zte-iptv / zte-audit / fwupdate / lumen；也不包含 12-24 的 NPU/CCI 超频提交。

## 触发

- Actions 页面手动 **Run workflow**（可改 ref / jobs）；
- 或推送改动到 `configs/`、`.github/workflows/build-zwrt-g7615.yml`、`trigger.txt`。

## 刷机前提

- 机器必须已刷 **Syzygy U-Boot**；原厂 OEM U-Boot + `CI_UBIPART=kernel2` 布局与本镜像不兼容。
- 镜像结构：12 MiB FIT kernel + 104 MiB rootfs UBI + 125 MiB rootfs_data UBI。
- **先用 initramfs `.itb` 在 U-Boot 里 RAM 启动验证，不写 flash**；确认网口/PON 正常再 sysupgrade。
- 刷前备份 `env` / `kernel` / `rootfs` / `rootfs_data`，全程不断电。

## 本仓历史

同底座的 G7615 镜像刷入后曾不启动，本仓独立出来后便于隔离变量（不再与 SG350H 共用一条流水线）。
