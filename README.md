# QQ Connsys Ready

KernelSU module for the Oppo A12 custom kernel (branch `ksu` of
[qq-kernel-oppo-a12](https://github.com/onlywos/qq-kernel-oppo-a12)).

The grafted Realme connectivity driver needs
`vendor.connsys.driver.ready=yes` before Wi-Fi, hotspot, and Bluetooth
come up. `service.sh` sets that property at the services stage.

Install: zip `module.prop` and `service.sh` at the zip root, then
install the zip from the KernelSU app.
