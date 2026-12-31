> **Warning:** This repository contains a personalized fix made specifically
> for my own Oppo A12 and my own setup. It is not a general release. Using
> it on another device or setup may break things, including boot failures.
> Use at your own risk; no support or guarantee is provided. Back up your
> current boot image and know how to disable/remove modules from recovery
> before installing anything.

# QQ Connsys Ready

A tiny root module (v1.0, module id `qq_connsys`) that makes Wi-Fi,
hotspot, and Bluetooth come up automatically after boot on my Oppo A12
running a GSI (Generic System Image — a generic Android system image that runs on top of the phone's vendor software) with my custom kernel. It does exactly one thing: at the
late-start service stage of every boot it runs

```sh
/system/bin/setprop vendor.connsys.driver.ready yes
```

That is the whole module — `module.prop` plus a two-line `service.sh`.
There is no overlay, no `system/` folder, no binary, and no settings UI.

> **Do you still need this module?** On current builds of my custom
> kernel, **no**. Since the kernel build nicknamed TUNE15 (the stable build where this fix moved into the kernel itself; see the kernel repo), the same `setprop` line
> is planted inside KernelSU itself (in the `KERNEL_SU_RC` init script,
> triggered `on nonencrypted`), and that line is present in both the
> `ksu` and `ksu-tuning` branches of
> [qq-kernel-oppo-a12](https://github.com/onlywos/qq-kernel-oppo-a12).
> With those kernels Wi-Fi auto-starts with this module disabled
> (phone-confirmed over two reboots). This module is still needed when
> your kernel/root setup does **not** contain that line — see
> [When you still need it](#when-you-still-need-it-and-when-you-dont).

## The problem

My custom kernel for the Oppo A12 (MediaTek MT6765) does not use Oppo's
stock connectivity kernel modules. The stock vendor `.ko` files cannot
load on it (symbol CRC / `module_layout` mismatch, proven by testing),
so the kernel instead carries a grafted Realme MT6765 connectivity
driver built directly into the kernel image: Wi-Fi, Bluetooth, GPS, and
FM radio ("connsys" in MediaTek terms).

The vendor side, however, still behaves as if the stock modules were in
charge. Vendor init scripts and services wait for the Android property

```
vendor.connsys.driver.ready
```

to become `yes` before bringing the connectivity stack up (on stock,
that flag is raised as part of the normal `wmt_loader` / module-loading
sequence; for example `init.wmt_drv.rc` insmods the Bluetooth/Wi-Fi/GPS/FM
modules when the property turns `yes`). With the built-in grafted driver
nothing in the boot sequence raises the flag, so after every reboot:

- `getprop vendor.connsys.driver.ready` stays `no`,
- Wi-Fi never turns on by itself (toggling it manually does not fix it),
- hotspot and Bluetooth are dead the same way,
- `wmt_launcher` keeps polling for a driver that, from its point of
  view, never became ready.

Several other ways of raising the flag were tried on the phone and
failed: `setprop` lines added to vendor `init_connectivity.rc` (on
`boot` and on `sys.boot_completed=1`), an `exec` root service, a
late-start init service, a clean rc file, `/system/etc/init/qq_connsys.rc`
(the file was gone after reboot), and a kernel thread calling setprop
every 10 seconds. Running `/vendor/bin/wmt_loader` manually rebooted
the phone into recovery — do not do that. What worked reliably was
setting the property from a root module's `service.sh`, which is what
this module does; later the same line was moved into the kernel's
KernelSU init script (TUNE15), which is why this module is now mostly
a fallback.

## Tested setup

This module was made for, and only phone-tested on, one specific setup:

| Part | Tested value |
|---|---|
| Device | Oppo A12, 3 GB RAM / 32 GB storage, MediaTek MT6765 |
| ROM | LineageOS 19.1 GSI (Android 12L) |
| Vendor | Stock Oppo A71 vendor (not downgraded) |
| Kernel | My custom kernel, [qq-kernel-oppo-a12](https://github.com/onlywos/qq-kernel-oppo-a12), with the grafted built-in Realme connectivity driver |
| Root | KernelSU (regular, v0.9.5 / 11872, manual hooks); also reinstalled and confirmed working under BakaSU after migrating modules to plain directories (2026-12-31) |

Not supported / not tested:

- Any other device, SoC, vendor, or ROM. On a stock Oppo ROM/kernel the
  property is managed by the stock sequence and this module is pointless.
- Kernels using the stock vendor connectivity `.ko` modules — different
  boot sequence, not what this was built for.
- Root setups whose module scripts never run at boot. Concretely,
  KernelSU Next (legacy) builds tested on this phone never auto-triggered
  `ksud` from init, so module `service.sh` scripts (including this one)
  simply never executed and Wi-Fi stayed off. The module cannot fix a
  root solution that does not run it.
- Magisk and APatch: the zip follows the standard module format
  (`module.prop` + `service.sh` at the zip root, no `customize.sh`), so
  it should install there, but the phone-confirmed runs on record are
  KernelSU and BakaSU. Treat other root solutions as untested.

## When you still need it, and when you don't

**You do NOT need this module if** you run a current `ksu` or
`ksu-tuning` branch build of
[qq-kernel-oppo-a12](https://github.com/onlywos/qq-kernel-oppo-a12)
(TUNE15 or later). Those kernels raise
`vendor.connsys.driver.ready=yes` themselves from KernelSU's init
script at the `nonencrypted` stage. Installing this module anyway is
harmless (it sets the same property to the same value, slightly later),
but it does nothing extra.

**You DO still need it if** your setup has the grafted built-in
connectivity driver but nothing raising the flag, for example:

- the `full-source` branch of the kernel (no KernelSU/root code built
  in, so no planted setprop line) combined with a separate root
  solution that runs module scripts;
- an older kernel build from before TUNE15;
- an alternative root setup where the planted line is not active or
  this module was not carried over — during the BakaSU root test builds
  Wi-Fi stayed off while this module was absent; reinstalling this
  module (v1.0) brought Wi-Fi auto-start back, phone-confirmed
  2026-12-31.

Rule of thumb: reboot, then check
`getprop vendor.connsys.driver.ready`. If it already says `yes` and
Wi-Fi came up on its own, you don't need this module. If it says `no`
and Wi-Fi is dead, this module (or the kernel-planted line) is the fix —
provided your root solution actually runs module service scripts.

## How it works

The entire payload is `service.sh`:

```sh
#!/system/bin/sh
/system/bin/setprop vendor.connsys.driver.ready yes
```

- **Boot stage:** `service.sh` is the standard late-start service hook
  of Magisk/KernelSU-style modules. The root solution runs it once per
  boot, after the post-fs-data stage, in a root shell. That timing is
  what made this work where vendor rc edits and other placements did
  not: by then the property service and the vendor connectivity services
  are up and watching the flag, so flipping it to `yes` lets them
  proceed with bringing Wi-Fi/hotspot/Bluetooth up.
- **One shot, no retries:** the script sets the property once and exits.
  There is no loop, no sleep, no logging, and no check of the result.
  On the tested setup one set at the service stage was enough, every
  boot.
- **Runtime only:** `vendor.connsys.driver.ready` is a normal runtime
  property, not a `persist.*` property. Nothing is written to disk; the
  value resets on reboot and the script sets it again on the next boot.
  Removing the module therefore fully removes the effect after one
  reboot.

### What it changes

- Sets exactly one Android property, `vendor.connsys.driver.ready`, to
  `yes`, once per boot, at the late-start service stage.

### What it does not touch

- No files are overlaid or modified: there is no `system/` or `vendor/`
  folder in the module, so **no metamodule / magic-mount is required**
  on KernelSU/APatch-style setups — script-only modules run without one.
- It does not load or unload kernel modules, start/stop HALs, edit
  vendor rc files, change SELinux policy, or touch Wi-Fi/Bluetooth
  configuration, MAC addresses, or saved networks.
- It does not fix a Wi-Fi HAL (Hardware Abstraction Layer, the vendor service Android talks to) that is already stuck (see
  [Troubleshooting](#troubleshooting)); it only raises the readiness
  flag the stack is waiting for.

## Requirements

- The tested setup above (Oppo A12 + GSI + A71 vendor + custom kernel
  with the grafted built-in connectivity driver), or a setup close
  enough that you understand the risk.
- A working root solution that runs module `service.sh` scripts at boot:
  KernelSU (regular v0.9.5 on this phone) or BakaSU are phone-confirmed;
  Magisk/APatch use the same module format but are untested for this
  module. No metamodule is needed because the module has no overlay.
- A backup of your current boot image and a known way to disable/remove
  modules if something goes wrong (manager app, or deleting the module
  folder from recovery). The module itself is trivial, but on this
  phone a bad boot state is expensive to recover from, so keep your
  rollback ready anyway.

## Install

There is no build step and no installer script; the module zip is just
the two files at the zip root.

1. Get the module zip. Either use a packaged
   `QQ-ConnsysReady-v1.0.zip`, or make one yourself from this repo:
   zip `module.prop` and `service.sh` so both sit at the **root** of
   the zip (not inside a folder). See
   [Packaging](#packaging-from-source).
2. Open your root manager app (KernelSU / BakaSU / Magisk / APatch),
   go to the Modules tab, and install the zip from storage.
3. Make sure the module **QQ Connsys Ready** (`qq_connsys`, v1.0) shows
   as enabled. If the toggle looks greyed/pending right after install,
   that is the manager staging the module for the next boot — reboot.
4. Reboot the phone.

## Verify

After the reboot, without touching the Wi-Fi toggle:

1. Wi-Fi should turn on by itself and reconnect to a saved network.
   Hotspot and Bluetooth should also be usable.
2. Property check (terminal app or `adb shell`):

   ```
   getprop vendor.connsys.driver.ready
   ```

   Expected output:

   ```
   yes
   ```

If the property says `no`, the script did not run — check that the
module is enabled, that your root solution actually executes module
service scripts at boot (the KernelSU Next legacy builds tested here
did not), and reboot once more after enabling.

## Uninstall / rollback

- Disable or remove **QQ Connsys Ready** in the root manager app, then
  reboot. Because the property is runtime-only, nothing of the module
  remains active after that reboot.
- Manual removal (e.g. from recovery or a root shell): delete the
  module folder (`/data/adb/modules/qq_connsys` on plain-directory
  setups) and reboot.
- Note: on a TUNE15-or-later `ksu`/`ksu-tuning` kernel, removing this
  module changes nothing — the kernel raises the flag itself. On a
  setup that still needs the module, removing it brings back the
  original symptom: Wi-Fi/hotspot/Bluetooth dead after reboot and
  `vendor.connsys.driver.ready=no`. That is the expected rollback
  state, not new damage.

## Packaging from source

This repo contains only three files — `README.md`, `module.prop`, and
`service.sh`. There is no `build.sh`, no CI workflow, and nothing to
compile. To package the installable zip:

```sh
zip QQ-ConnsysReady-v1.0.zip module.prop service.sh
```

Both files must be at the zip root. `module.prop` currently reads:

```
id=qq_connsys
name=QQ Connsys Ready
version=v1.0
versionCode=1
author=QQ
description=Set vendor.connsys.driver.ready=yes for built-in connectivity driver
```

## Troubleshooting

- **Property is `yes` but Wi-Fi still won't come up.** Observed on this
  phone when the Wi-Fi HAL got stuck in AP (hotspot) mode after late
  manual intervention: hotspot/Bluetooth worked, station Wi-Fi refused.
  Restarting the HAL fixed it that time:
  `setprop ctl.restart vendor.wifi_hal_legacy`, then enable Wi-Fi
  (`svc wifi enable` if needed). This module does not do that for you.
- **Property is `no` after reboot.** The module is disabled, not yet
  staged (reboot once after installing/enabling), or your root solution
  is not running module service scripts at boot. The last case was
  phone-observed with KernelSU Next legacy builds; no module-side change
  can fix it.
- **Everything works without the module.** You are probably on a
  TUNE15-or-later `ksu`/`ksu-tuning` kernel that plants the setprop
  line itself. Leave the module disabled/removed.
- **Do not** run `/vendor/bin/wmt_loader` manually to "kick" the
  driver — on this phone that rebooted straight into recovery.

## Known limitations

- Single-device, single-setup fix. The property name and value are
  MediaTek connsys specifics of this vendor/kernel combination; other
  devices may use a different flag or none at all.
- One-shot script: no retries, no logging, no self-check. If the
  service stage ever runs before the vendor services are ready to see
  the flag on some other setup, there is no second attempt.
- Depends entirely on the root solution executing `service.sh` at boot;
  proven on KernelSU regular and BakaSU on this phone, unproven on
  Magisk/APatch, and known not to run under the tested KernelSU Next
  legacy builds (their `ksud` was never auto-triggered).
- Hotspot/Bluetooth recovery is part of the original symptom and the
  old module description, but the TUNE15 confirmation on record
  explicitly verified Wi-Fi auto-on and `prop=yes` over two reboots;
  hotspot/Bluetooth were not separately re-reported in that check.
- Superseded on current kernels: since TUNE15 the fix lives in the
  kernel's KernelSU init script, so this repo is kept as the fallback
  for `full-source`/older/alternative-root setups, not as the primary
  path.

## Related repositories

- [onlywos/qq-kernel-oppo-a12](https://github.com/onlywos/qq-kernel-oppo-a12)
  — the custom kernel this module belongs to. Branches: `full-source`
  (default; no root code, still needs this module or equivalent),
  `ksu` (KernelSU, includes the planted connsys setprop line since
  TUNE15), and `ksu-tuning` (KernelSU plus CPU/GPU frequency, network,
  memory and storage changes; also includes the line). Branch names
  ending in `-tuning` are explained in that repo's README.
- [onlywos/qq-tuning](https://github.com/onlywos/qq-tuning) — companion
  script module (named "QQ Tuning") that applies boot-time memory
  (compressed swap), CPU scheduler, storage and charging settings on
  top of that kernel.
- [onlywos/qq-gatekeeper-tee](https://github.com/onlywos/qq-gatekeeper-tee)
  — fingerprint gatekeeper/TEE (Trusted Execution Environment) fix for
  the same phone and GSI.
- [onlywos/qq-recovery-oppo-a12](https://github.com/onlywos/qq-recovery-oppo-a12)
  — custom TWRP-based recovery for the same phone.

## Credits

- QQ — module and the kernel work it belongs to.
- The connectivity driver grafted into the kernel comes from Realme
  MT6765 sources; the kernel base and other grafts are credited in the
  [kernel repository](https://github.com/onlywos/qq-kernel-oppo-a12).

No license file is included in this repository; all rights reserved by
default. It is published for reference and for my own setup — if you
use it, you do so at your own risk.
