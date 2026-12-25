# TWRP 3.7.0_9.0 for Samsung Galaxy W (GT-I8150 / ancora)

Build instructions and local manifest for porting TWRP **3.7.0_9-0** (Android 9 /
OmniROM `twrp-9.0` manifest) to the Samsung Galaxy W **GT-I8150** (codename
`ancora`), running the **3.4.107** msm7x30 kernel.

This file was written by DeepSeek, with small edits by me.

## Device

| | |
| --- | --- |
| Model | Samsung Galaxy W GT-I8150 |
| Codename | ancora |
| SoC | Qualcomm Snapdragon MSM8255T (msm7x30) |
| CPU | Single-core 1.4 GHz Scorpion (similar to the Cortex-A8) |
| RAM | 512 MB |
| Display | 480 x 800 |
| Recovery partition | 7,864,320 bytes (7.5 MiB) |
| Stock Android | 2.3.6 |

## What's in this repo

- `README.md` — these instructions.
- `local_manifests/ancora.xml` — repo local manifest that adds the device tree,
  vendor blobs and kernel, and overrides the upstream TWRP, `system/core` and
  `system/sepolicy` projects with the ancora forks on branch `twrp-9.0`.

## Source repositories

| Path in tree | Repository | Branch |
| --- | --- | --- |
| `device/samsung/ancora` | `ImmortalChanger/android_device_samsung_ancora` | `twrp-9.0` |
| `vendor/samsung/ancora` | `ImmortalChanger/android_vendor_samsung_ancora` | `cm-12.0` |
| `kernel/samsung/msm7x30-common` | `ImmortalChanger/samsung-kernel-msm7x30` | `twrp-9.0` |
| `bootable/recovery` | `ImmortalChanger/android_bootable_recovery` | `twrp-9.0` |
| `system/core` | `ImmortalChanger/android_system_core_old` | `twrp-9.0` |
| `system/sepolicy` | `ImmortalChanger/android_system_sepolicy` | `twrp-9.0` |

Everything else comes from the TWRP minimal manifest:
`https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git`,
branch `twrp-9.0` (Android 9, OmniROM `android-9.0` trees).

Upstream bases:

- device tree — `arco/android_device_samsung_ancora` (`cm-12.0`)
- vendor blobs — `arco/android_vendor_samsung_ancora`
- kernel — `arco/samsung-kernel-msm7x30` (`cm-12.0`)
- recovery — `TeamWin/android_bootable_recovery` (`android-9.0`)
- `system/core` — `omnirom/android_system_core_old` (`android-9.0`)
- `system/sepolicy` — `omnirom/android_system_sepolicy` (`android-9.0`)
- sepolicy base — `TeamHackDroid/android_device_samsung_ancora` (`twrp`)

## Requirements

- Linux x86_64 host
- `repo` (from `git-repo`), `git`
- **Python 2.7** — the Android 9 build system is Python 2 only and will not build
  with Python 3. Make sure `python` resolves to a Python 2.7 interpreter, or
  prepend a directory containing a `python` symlink/shim to `PATH` before
  building.
- The JDK and ARM cross-toolchain are checked into the tree
  (`prebuilts/jdk`, `prebuilts/gcc/.../arm-linux-androideabi-4.9`); no separate
  toolchain download is needed.
- About 50 GB of disk for a full checkout including `out/` and `.repo/`
  (a `--depth=1` sync reduces the `.repo` part considerably).

## Building

```bash
mkdir ancora-twrp9
cd ancora-twrp9

repo init -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-9.0

# Add the ancora projects / overrides
mkdir -p .repo/local_manifests
cp /path/to/ancora-twrp9-build/local_manifests/ancora.xml .repo/local_manifests/

repo sync -j$(nproc)
```

Then:

```bash
export ALLOW_MISSING_DEPENDENCIES=true
export PATH=/path/to/python2/bin:$PATH    # python -> python 2.7

source build/envsetup.sh
lunch omni_ancora-eng
mka recoveryimage
```

The image is written to:

```
out/target/product/ancora/recovery.img
```

(Optionally use `lunch omni_ancora-userdebug` instead of `eng`.)

### If you already have the trees checked out

The device tree, vendor blobs and kernel were placed in the tree manually; the
other three are repo-managed. `repo sync` after adding the local manifest will
pick up the forks on their `twrp-9.0` branches and check out the right commits.
Note that `repo sync` resets those projects to the manifest revision.

## Porting changes

The build works because of these commits on the forks (short hashes at the time
of writing):

| Repository | Commit | What it does |
| --- | --- | --- |
| `device/samsung/ancora` | `24974b2` | TWRP 9.0 port: `BoardConfig.mk` (cortex-a8, 4096 page size, LZMA ramdisk, trimmed features, `RECOVERY_POLICYVERS := 26`), `omni_ancora.mk`, Android 9 sepolicy port, `trim_ramdisk.sh` |
| `samsung-kernel-msm7x30` | `3bc3b6929` | `CONFIG_RD_LZMA=y` in `ancora_defconfig` so the kernel can unpack the LZMA-compressed recovery ramdisk |
| `android_system_core_old` | `e6a90a393` | `init`: skip `mmap_rnd_bits` tuning when `/proc/sys/vm/mmap_rnd_bits` does not exist |
| `android_bootable_recovery` | `abd6e5bb` | TWRP build fixes for the 3.4 kernel: `-isystem` kernel headers, optional HIDL/vintf relink and UBSan libraries, `fb2png` signedness fix |
| `android_system_sepolicy` | `31e4ff93` | allow building the recovery policy for older policydb versions (`RECOVERY_POLICYVERS`) |

Why these are needed:

- **Kernel and ramdisk size.** The recovery partition is only 7.5 MiB. The
  ramdisk is compressed with LZMA (`LZMA_RAMDISK_TARGETS := recovery`), which
  requires `CONFIG_RD_LZMA=y` in the kernel. Features are disabled and the
  ramdisk ELFs stripped by `device/samsung/ancora/trim_ramdisk.sh` to fit.
- **SELinux policy version.** The 3.4 kernel can only load SELinux policy
  versions up to 26 and has no ioctl xperm support. The Android 9 reference
  policy is built for newer versions, so `system/sepolicy` strips xperm rules
  and runs `checkpolicy -c 26` when `RECOVERY_POLICYVERS := 26` is set.
- **Boot fix.** Android 9 `init` unconditionally runs `SetMmapRndBitsAction`
  and calls `LOG(FATAL)` if it cannot write `/proc/sys/vm/mmap_rnd_bits`.
  That sysctl does not exist before Linux 3.10. `LOG(FATAL)` in PID 1 triggers
  a reboot to bootloader (download mode) before the TWRP service starts; the
  `system/core` patch checks for the file and skips tuning when absent.

Note: `TARGET_CPU_VARIANT` in **BoardConfig.mk** is set to `cortex-a8`. The `scorpion` variant is obsolete and **mka** will complain about that, but the Scorpion cores are similar to the Cortex-A8, so that's what we use.

## Recovery image

- TWRP version: `3.7.0_9-0`
- Android 9 (OmniROM / TWRP minimal manifest branch `twrp-9.0`)
- Kernel: 3.4.107 (`msm7x30`), `zImage`, base `0x00400000`, page size 4096
- SELinux policy: policydb version 26
- Partition map (`/etc/twrp.fstab`):

  | Mount | Device |
  | --- | --- |
  | `/boot` | `/dev/block/mmcblk0p8` |
  | `/recovery` | `/dev/block/mmcblk0p13` |
  | `/system` | `/dev/block/mmcblk0p17` |
  | `/cache` | `/dev/block/mmcblk0p15` |
  | `/data` | `/dev/block/mmcblk0p28` (`length=-16384`) |
  | `/external_sd` | `/dev/block/mmcblk1p1` |

- Common zip (update-binary) flashing, backup/restore and adb sideload are
  supported. Zip signature verification is off by default; leave it off for
  unsigned ROM zips.

## Flashing

Flash `out/target/product/ancora/recovery.img` to the recovery partition, e.g.
with Odin (PDA/AP slot, make sure it's in the correct format) or:

```bash
heimdall flash --RECOVERY out/target/product/ancora/recovery.img
```

After flashing, boot to recovery and verify in the Mount screen that
`/system`, `/cache` and `/data` show the expected sizes.

## What's not included (and what it means for you)

The Galaxy W's recovery partition is only 7.5 MB, and a full TWRP 9.0 build is
much bigger than that. Even compressed, it doesn't fit unless some optional
extras are left out. Everything you need for flashing ROMs, backing up and
restoring, and adb sideload is still there — these are the extras that were
cut:

**No MTP**
- Recovery can't share the SD card or internal storage with your PC over MTP.
- Use `adb push` / `adb pull` or `adb sideload` instead.

**No exFAT**
- SD cards formatted as exFAT won't mount. Use FAT32 (vfat).

**No f2fs tools**
- Recovery can't format or repair f2fs partitions. Not a problem in practice —
  this phone's system, cache and data are ext4.

**No Python, bash or nano**
- The built-in terminal uses `/sbin/sh` (mksh). There is no text editor in
  recovery, and no Python interpreter for add-on scripts.

**No timezone data**
- Timezone selection in TWRP's settings is limited.

**No screenshot support (fb2png)**
- You can't take a screenshot from within TWRP.

**No UBSan or HIDL/VINTF libraries**
- Internal build extras that aren't used on this device. Nothing you can see or
  use in the UI is affected.

Other notes:

- Zip signature verification is off by default. Leave it off — custom ROM zips
  are usually unsigned.
- TWRP logs `no misc device set` at startup. This is harmless: the Galaxy W has
  no `/misc` partition.
- SELinux runs in permissive mode in recovery, so a few SELinux denials may
  show up in the recovery log; they don't stop anything.

## Credits

- CyanogenMod / arco — original ancora device tree, vendor blobs and kernel
- TeamHackDroid — TWRP device tree and sepolicy base
- OmniROM / TeamWin — TWRP and the minimal manifest
