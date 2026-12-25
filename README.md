# PixelOS4Fajita

**简体中文** · [English](README.en.md)

这是为 OnePlus 6T（`fajita`，A6013）适配 PixelOS 17.2（Android 17 QPR2）的非官方源码补丁。编译目标是 `custom_fajita-cp4a-userdebug`，硬件平台是 Snapdragon 845，内核版本为 4.19。

> **仅适用于静态 A/B 布局，两个槽的 system 分区都要先扩容到 3584 MiB。** 原厂每槽 system 只有 2860 MiB，请勿将生成的镜像刷入原厂布局。扩容补丁只改编译配置，不会移动分区或写入 GPT。仓库不提供刷机包、分区迁移工具或设备备份。

## 选择补丁

中文版的完整补丁使用华为 204 和国家授时中心 NTP。想保留 PixelOS 的默认设置，请按[英文版说明](README.en.md)使用另一份完整补丁。两份补丁选一份即可，切换手机语言不会更换服务器。

| 你的源码 | 适用的补丁 |
| --- | --- |
| 使用下文「基线与使用」列出的提交，尚未修改 | [PixelOS4Fajita.patch](PixelOS4Fajita.patch)（完整补丁） |
| 已有相机修复和 16 KiB EROFS 压缩簇，只缺扩容参数 | [27-fajita-3584.patch](patches/27-fajita-3584.patch) |
| 已有相同设备树，只缺网络默认值 | [28-fajita-network.patch](patches/28-fajita-network.patch) |

27 和 28 是两份相互独立的增量补丁。完整补丁已包含这两项，请勿重复应用。也不要叠加早期的精简 GMS、迁移到 vendor 或临时扩容方案。

## 实测分区

下表列出了一台 128 GB 版 A6013 在 Recovery 中读到的分区容量，以及 Bootloader Fastboot 返回的值。即使你的手机型号相同，也要单独核对。容量一致，分区的起止位置、固件和分区内容仍可能不同。

| 物理分区 | 每个分区的字节数 | Fastboot 返回值 |
| --- | ---: | --- |
| `system_a`、`system_b` | 3,758,096,384 | `0xE0000000` |
| 共享 `userdata` | 116,594,028,544 | `0x1B258BB000` |
| `vendor_a`、`vendor_b` | 1,073,741,824 | `0x40000000` |
| `odm_a`、`odm_b` | 104,857,600 | `0x6400000` |

扩容时，从 userdata 划出了 1448 MiB，两个槽的 system 各增加 724 MiB。vendor 和 ODM 的容量不变，ODM 的位置已调整。设备仍使用独立的物理分区，无需动态 super。补丁只在 `device/oneplus/fajita/BoardConfig.mk` 中改了分区容量，先加载公共配置和厂商配置，再覆盖 system 和 userdata 的容量。共用这套设备树的其他机型仍沿用原值。

进入 Bootloader Fastboot 后，可以用以下只读命令核对分区容量。

```sh
fastboot getvar partition-size:system_a
fastboot getvar partition-size:system_b
fastboot getvar partition-size:userdata
```

## 主要改动

- **启动和相机**　CameraService 在旧内核上注册 Binder 冻结通知时，如果收到 `INVALID_OPERATION`，就保留监听器和死亡通知。其他错误仍正常返回。补丁还适配了传感器、息屏指纹、Doze 和设备配置。
- **系统镜像**　system 使用 EROFS，文件系统块为 4 KiB，压缩簇为 16 KiB，LZ4HC 压缩等级为 9。上次构建的 FullGMS 文件系统占 2,863,939,584 字节。扣除 AVB 预留空间后，构建上限为 3,698,716,672 字节，还剩约 796 MiB。这是构建镜像时的余量，手机上的可用存储空间以格式化后的实际容量为准。
- **Google 应用**　沿用 PixelOS 的 GMS 模块。Gmail、地图、相册和日历都放在 `/system/product/app`，没有放到 vendor 或 userdata。仓库不分发 APK 或专有二进制文件。
- **网络**　两个 product 静态资源覆盖包设置了网络默认值。HTTP 和 HTTPS 联网检测都访问华为的 `connectivitycheck.platform.hicloud.com/generate_204`，NTP 校时使用国家授时中心的 `ntp://ntp.ntsc.ac.cn`。已有的系统设置可能覆盖这些默认值。

## 基线与使用

这套补丁基于 [PixelOS android_manifest](https://github.com/PixelOS-AOSP/android_manifest) 的 `seventeen-qpr2` 分支，清单提交为 `9a1763be2da6f2763fefac2f0d6e9d381bedbcb8`。[fajita.xml](fajita.xml) 固定了设备树、内核、硬件和厂商项目的版本。可以把它放进 `.repo/local_manifests/`，同步前先排除路径重复的项目。清单分支会继续更新，下表列出了验证完整补丁时五个项目各自的提交。

| 路径 | 基线提交 |
| --- | --- |
| `device/oneplus/fajita` | `de6df69576e5ba3d8fbbade35eeed864de6883f6` |
| `device/oneplus/sdm845-common` | `07a63c51458fd379baeefb6cb09d09c4a4e8cb46` |
| `frameworks/av` | `eca30a7d152bfbb562bad1caac471b72aadc6474` |
| `hardware/oneplus` | `37f806c3edbe5e5ff099958b30cab6a3c33db35d` |
| `vendor/oneplus/sdm845-common` | `4ede47e31f04c00308e0695b33c28e59a91fced1` |

同步完成后，进入 Android 源码根目录。以下示例假设补丁仓库与源码根目录同级。先确认这五个项目都没有未保存的修改，再运行以下命令。如果检查失败，请先停下来核对基线。

```sh
git apply --check ../PixelOS4Fajita/PixelOS4Fajita.patch &&
git apply ../PixelOS4Fajita/PixelOS4Fajita.patch
```

补丁应用成功后，在同一个 Bash 会话中检查编译目标和分区容量。system、userdata 和 vendor 的容量应依次为 `3758096384`、`116594028544` 和 `1073741824`。

```sh
source build/envsetup.sh
breakfast fajita userdebug
_get_build_var_cached BOARD_SYSTEMIMAGE_PARTITION_SIZE
_get_build_var_cached BOARD_USERDATAIMAGE_PARTITION_SIZE
_get_build_var_cached BOARD_VENDORIMAGE_PARTITION_SIZE
```

确认结果与目标设备一致后，可用 `m -j4 updatepackage` 构建。要撤销完整补丁，先运行 `git apply -R --check ../PixelOS4Fajita/PixelOS4Fajita.patch`。检查通过后，去掉 `--check` 再运行一次。撤销补丁不会恢复物理分区。

## 验证结果

| 检查项 | 结果 | 详情 |
| --- | --- | --- |
| A 槽启动 | 通过 | 上一版扩容镜像启动后，设置向导运行稳定 |
| 联网检测和校时 | 通过 | 在手机上手动配置后，HTTP 和 HTTPS 均返回 204，手机成功通过国家授时中心校时 |
| 源码和构建参数 | 通过 | 16 份补丁全部回放成功。在干净基线上应用完整补丁后，43 个路径的内容和权限都与工作树一致。构建配置中的分区容量与实测值一致 |
| 网络默认值 | 通过 | 两个静态资源覆盖包均通过 AAPT2 编译和目标资源检查 |

最新改动尚未合并成整包进行实机测试。

这个开发版本用于已解锁的设备。沿用的 vbmeta 配置关闭了 AVB 校验和哈希树验证。请勿在使用此版本时重新锁定引导加载程序。原始固件版本尚未确认。

仓库中的第三方代码及补丁上下文沿用各自上游的版权和许可声明。
