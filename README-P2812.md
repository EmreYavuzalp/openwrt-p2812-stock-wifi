# ZyXEL P-2812HNU-F1 OpenWrt 25.12 Build

Open-source OpenWrt 25.12 (`lantiq/xrx200`) customization for **ZyXEL P-2812HNU-F1**.

## Features

- **Preserves stock `mrd_cert1` / `mrd_cert2` & `config` partitions:** UBI partition is shrunk (`0x560000`–`0x6ec0000`) in `vr9_zyxel_p-2812hnu-f1.dts` so stock ZyXEL MRD partitions remain intact (`compat_version 3.0`).
- **Automatic stock WiFi SSID/PSK import (`95-p2812-mrd-import`):**
  - Scans both `mrd_cert1` and `mrd_cert2` (LZMA-compressed XML in TLV tag `0x60`).
  - Sets `P2812-OpenWrt_<last4>` as the default SSID and imports the stock WPA2-PSK passphrase from the device's MRD.
- **RT3062 WiFi bringup (`rc.local` PCI rescan + `50-p2812-wifi-bringup`):** Reliable first-boot WiFi bringup. Note: `RT3062.eeprom` is **not** included in this repository for licensing reasons; extract `/lib/firmware/RT3062.eeprom` (512 bytes) from your stock ZyXEL firmware and place it at `files/lib/firmware/RT3062.eeprom` in your OpenWrt build tree before running `make` (or copy it to `/lib/firmware/RT3062.eeprom` on the router).
- **Stock `mtd0` MAC & Serial Number recovery (`fix-mac`):**
  - Before erasing `mtd0` in U-Boot, you can read ZyXEL's stock MRD block at `0x1feb8` (`nand read 0x81000000 0x0 0x40000; md.b 0x8101feb8 0x80`) and write `ethaddr` (MAC) and `serial#` to U-Boot env.
  - Also includes `/usr/bin/fix-mac <AA:BB:CC:DD:EE:FF>` for manual MAC recovery (`LAN=+0`, `WAN/dsl0=+1`, `WiFi=+4`).
- **Argon theme (`package/luci-theme-argon`):** MIT-licensed LuCI Argon theme.

## Flashing

Flash from U-Boot over UART + TFTP (`u-boot.asc` -> `u-boot.ltq.lzma.nandtpl` -> `initramfs` -> `sysupgrade -n -F`). **Never run `nand erase.chip`** if you want to keep stock `mrd_cert1`/`mrd_cert2`.
