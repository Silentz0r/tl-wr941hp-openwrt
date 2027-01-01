# TP-Link TL-WR941HP v1 — Custom OpenWrt Image

GitHub Actions pipeline that builds a trimmed **OpenWrt 25.12.7** firmware image (`ath79/generic`, profile `tplink_tl-wr941hp-v1`) with the **Vantage v1.5.2** LuCI theme and dashboard embedded in SquashFS.

## Hardware Target

- **Model:** TP-Link TL-WR941HP **v1** (`Ver: 1.0` on bottom label)
- **SoC:** Qualcomm Atheros TP9343 (750 MHz, 1 core)
- **Flash / RAM:** 8 MB / 64 MB
- **Image size limit:** 7360 KiB (`7,536,640` bytes)

> Do **not** flash these images onto a TL-WR941HP v2 device.

## Package Selection

Because `luci`, `luci-light`, and `luci-ssl` depend on `luci-proto-ppp` and `luci-proto-ipv6`, this build replaces the LuCI meta-packages with their required individual components.

- **Removed (Level 1):** `ppp`, `ppp-mod-pppoe`, `odhcp6c`, `odhcpd-ipv6only` (plus `luci-proto-ppp`, `luci-proto-ipv6`, `luci-app-package-manager`, `luci-app-attendedsysupgrade`, `owut`, `luci-theme-bootstrap`).
- **Replaced (Level 2):** `wpad-basic-mbedtls` → `hostapd-basic-mbedtls` (default, WPA2/WPA3) or `hostapd-mini` (WPA2 only, smaller).
- **Added:** `luci-mod-admin-full`, `luci-app-firewall`, `rpcd-mod-rrdns`, `uhttpd`, `uhttpd-mod-ubus`, `px5g-mbedtls`, `luci-theme-vantage`, `luci-app-vantage`, `luci-app-vantage-traffic`.

## Manual Build

Run the **Build OpenWrt Image** workflow from GitHub Actions (`workflow_dispatch`). Optional inputs:

- `openwrt_version` (default: `25.12.7`)
- `vantage_version` (default: `1.5.2`)
- `wifi_package` (`hostapd-basic-mbedtls` or `hostapd-mini`)

## Safe Two-Step Flashing

1. **First flash (from TP-Link stock web UI):** Connect over Ethernet and flash the official stock OpenWrt `25.12.7` `factory.bin` image first to verify boot and enable Failsafe recovery.
2. **Second flash (from OpenWrt LuCI or SSH):** Upload the custom `squashfs-sysupgrade.bin` from this workflow's artifact with **Keep settings** unchecked.

Verify SHA-256 checksums against `sha256sums` before flashing.
