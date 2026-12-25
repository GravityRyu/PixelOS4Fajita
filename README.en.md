# PixelOS4Fajita

[简体中文](README.md) · **English**

This unofficial patch set brings PixelOS 17.2 (Android 17 QPR2) to the OnePlus 6T (`fajita`, A6013). The build target is `custom_fajita-cp4a-userdebug` for the Snapdragon 845 with kernel 4.19.

> **This build requires a static A/B layout with the system partition in each slot already expanded to 3584 MiB.** The stock layout has only 2860 MiB per slot. Don’t flash the resulting image on a phone with the stock layout. The partition size patch only changes the build configuration. It won’t move partitions or write to the GPT. This repository contains no flashable packages, partition migration tools, or device backups.

## Choosing a patch

| Your source tree | Patch |
| --- | --- |
| Clean checkout at the revisions listed under “Source revisions and build instructions” | [PixelOS4Fajita.patch](PixelOS4Fajita.patch) (full patch) |
| Already includes the camera fix and 16 KiB EROFS compression clusters, but needs the new partition sizes | [27-fajita-3584.patch](patches/27-fajita-3584.patch) |
| Uses the same device tree and only needs the network defaults | [28-fajita-network.patch](patches/28-fajita-network.patch) |

Patches 27 and 28 work independently. The full patch includes both, so apply each change only once. Don’t combine these patches with earlier changes that trimmed GMS, moved apps to vendor, or temporarily overrode the partition sizes.

## Measured partition sizes

These measurements come from Recovery and bootloader Fastboot on a 128 GB A6013. Check your own phone even if it’s the same model. Devices with matching partition sizes can still have different partition boundaries, firmware, or partition contents.

| Physical partition | Bytes per partition | Fastboot value |
| --- | ---: | --- |
| `system_a`, `system_b` | 3,758,096,384 | `0xE0000000` |
| Shared `userdata` | 116,594,028,544 | `0x1B258BB000` |
| `vendor_a`, `vendor_b` | 1,073,741,824 | `0x40000000` |
| `odm_a`, `odm_b` | 104,857,600 | `0x6400000` |

The layout takes 1448 MiB from userdata and adds 724 MiB to each system slot. The vendor and ODM partitions kept their original sizes, and the ODM partitions moved. The phone still uses separate physical partitions and doesn’t need a dynamic super partition. The patch overrides the system and userdata sizes in `device/oneplus/fajita/BoardConfig.mk` after loading the common and vendor settings. Other phones that share the common device tree keep their original values.

In bootloader Fastboot mode, run these read-only commands to check the partition sizes.

```sh
fastboot getvar partition-size:system_a
fastboot getvar partition-size:system_b
fastboot getvar partition-size:userdata
```

## What changed

- **Boot and camera**  If an older kernel returns `INVALID_OPERATION` when CameraService registers for Binder freeze notifications, CameraService keeps the listener and its death notifications. It still returns other errors as usual. The patch also covers sensors, screen-off fingerprint unlock, Doze, and device configuration.
- **System image**  The system partition uses EROFS with 4 KiB blocks, 16 KiB compression clusters, and LZ4HC at level 9. The last FullGMS filesystem occupied 2,863,939,584 bytes. After reserving space for AVB, the build limit was 3,698,716,672 bytes, leaving about 796 MiB for the image to grow. Available user storage depends on the formatted capacity of the phone.
- **Google apps**  The build uses the PixelOS GMS modules. Gmail, Maps, Photos, and Calendar all live in `/system/product/app`, outside vendor and userdata. This repository doesn’t distribute APKs or proprietary binaries.
- **Networking**  Two static resource overlays in product set the network defaults. Both HTTP and HTTPS connectivity checks use Huawei’s `connectivitycheck.platform.hicloud.com/generate_204` endpoint. NTP uses `ntp://ntp.ntsc.ac.cn` from China’s National Time Service Center. Existing system settings can override these defaults.

## Source revisions and build instructions

The patches target the `seventeen-qpr2` branch of [PixelOS android_manifest](https://github.com/PixelOS-AOSP/android_manifest) at commit `9a1763be2da6f2763fefac2f0d6e9d381bedbcb8`. [fajita.xml](fajita.xml) pins the device trees, kernel, hardware, and vendor projects. You can place it in `.repo/local_manifests/`. Remove any duplicate project paths before syncing. The manifest branch continues to change, so the table lists the exact revisions used to test the full patch.

| Path | Base commit |
| --- | --- |
| `device/oneplus/fajita` | `de6df69576e5ba3d8fbbade35eeed864de6883f6` |
| `device/oneplus/sdm845-common` | `07a63c51458fd379baeefb6cb09d09c4a4e8cb46` |
| `frameworks/av` | `eca30a7d152bfbb562bad1caac471b72aadc6474` |
| `hardware/oneplus` | `37f806c3edbe5e5ff099958b30cab6a3c33db35d` |
| `vendor/oneplus/sdm845-common` | `4ede47e31f04c00308e0695b33c28e59a91fced1` |

After syncing, go to the root of the Android source tree. The example assumes that the source tree and the patch repository share a parent directory. Make sure all five projects have clean working trees before running these commands. If the check fails, stop and compare your revisions with the table above.

```sh
git apply --check ../PixelOS4Fajita/PixelOS4Fajita.patch &&
git apply ../PixelOS4Fajita/PixelOS4Fajita.patch
```

Once the patch applies, check the build target and partition sizes in the same Bash session. The expected sizes for system, userdata, and vendor are `3758096384`, `116594028544`, and `1073741824` bytes, respectively.

```sh
source build/envsetup.sh
breakfast fajita userdebug
_get_build_var_cached BOARD_SYSTEMIMAGE_PARTITION_SIZE
_get_build_var_cached BOARD_USERDATAIMAGE_PARTITION_SIZE
_get_build_var_cached BOARD_VENDORIMAGE_PARTITION_SIZE
```

If the values match your device, build the package with `m -j4 updatepackage`. To undo the full patch, run `git apply -R --check ../PixelOS4Fajita/PixelOS4Fajita.patch` first. If the check passes, run it again without `--check`. Reverting the patch leaves the physical partition layout unchanged.

## Test results

| Check | Result | Details |
| --- | --- | --- |
| Slot A boot | Passed | The previous image for the expanded layout booted into a stable setup wizard |
| Connectivity and time sync | Passed | With the settings applied manually on the phone, both HTTP and HTTPS returned 204 and the phone synced with the National Time Service Center |
| Source and build configuration | Passed | All 16 patches replayed successfully. Applying the full patch to a clean checkout reproduced the contents and permissions of all 43 paths in the working tree. The configured partition sizes matched the measurements |
| Network defaults | Passed | Both static overlays compiled with AAPT2 and passed the target resource checks |

The latest changes haven’t yet been built and tested together on the phone.

This development build is for devices with an unlocked bootloader. The existing vbmeta configuration disables AVB verification and hashtree verification. Keep the bootloader unlocked while running this build. The original firmware version is unconfirmed.

Third-party code and the surrounding source lines in the patches retain their upstream copyright and license notices.
