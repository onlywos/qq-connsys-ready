> **Warning:** This repository contains personalized fixes and tuning made specifically for my own Oppo A12 and my own setup. It is not a general release. Using it on another device or setup may break things, including boot failures. Use at your own risk; no support or guarantee is provided.

# QQ Connsys Ready

KernelSU module for the Oppo A12 custom kernel (branch `ksu` of
[qq-kernel-oppo-a12](https://github.com/onlywos/qq-kernel-oppo-a12)).

The grafted Realme connectivity driver needs
`vendor.connsys.driver.ready=yes` before Wi-Fi, hotspot, and Bluetooth
come up. `service.sh` sets that property at the services stage.

Install: zip `module.prop` and `service.sh` at the zip root, then
install the zip from the KernelSU app.
