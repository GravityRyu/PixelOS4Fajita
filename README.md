# PixelOS4Fajita

OnePlus 6T（`fajita`，A6013）适配 PixelOS 17.2（Android 17 QPR2）的非官方源码补丁。目标为 `custom_fajita-cp4a-userdebug`，基于 Snapdragon 845 和 4.19 内核。

> **仅适用于已经完成 3584 MiB 扩容的静态 A/B 布局。** 原厂每槽 system 只有 2860 MiB。补丁只改变编译配置，不会移动分区或写入 GPT。请勿将生成的镜像刷入原厂布局。仓库不提供刷机包、分区迁移工具或设备备份。

## 选择补丁

| 当前源码 | 使用的文件 |
| --- | --- |
| 下方列出的干净基线 | [PixelOS4Fajita.patch](PixelOS4Fajita.patch) 一次应用完整适配 |
| 已有相机修复和 16 KiB EROFS 压缩簇，只缺扩容参数 | [27-fajita-3584.patch](patches/27-fajita-3584.patch) |
| 已有相同设备树，只缺网络默认值 | [28-fajita-network.patch](patches/28-fajita-network.patch) |

完整补丁已包含 27、28 两项。两份增量补丁相互独立。不要重复应用，也不要叠加早期的精简 GMS、迁移到 vendor 或临时扩容方案。

## 实测分区

以下数值来自一台 128 GB 规格 A6013 的 Recovery 分区表和 Bootloader Fastboot 回读。另一台同型号手机也需要独立核对。容量相符不代表起止位置、固件和分区内容相同。

| 物理分区 | 每个分区的字节数 | Fastboot 返回值 |
| --- | ---: | --- |
| `system_a`、`system_b` | 3,758,096,384 | `0xE0000000` |
| 共享 `userdata` | 116,594,028,544 | `0x1B258BB000` |
| `vendor_a`、`vendor_b` | 1,073,741,824 | `0x40000000` |
| `odm_a`、`odm_b` | 104,857,600 | `0x6400000` |

每槽 system 增加 724 MiB，共从 userdata 划出 1448 MiB。vendor 和 ODM 的容量保持不变，ODM 的位置已迁移。设备仍使用独立物理分区，无需动态 super。只在 `device/oneplus/fajita/BoardConfig.mk` 的公共配置和厂商配置之后覆盖两个容量，其他使用同一公共设备树的机型沿用原值。

可在 Bootloader Fastboot 下只读核对关键容量。

```sh
fastboot getvar partition-size:system_a
fastboot getvar partition-size:system_b
fastboot getvar partition-size:userdata
```

## 主要改动

- **启动和相机**。当旧内核的 Binder 冻结通知注册返回 `INVALID_OPERATION` 时，CameraService 保留监听器和死亡通知，其他错误仍正常返回。另包含传感器、息屏指纹、Doze 和设备配置适配。
- **系统镜像**。system 采用 EROFS、4 KiB 文件系统块、16 KiB 压缩簇和 LZ4HC 等级 9。上次 FullGMS 文件系统为 2,863,939,584 字节，扣除 AVB 预留后的生成上限为 3,698,716,672 字节，约余 796 MiB。该数字衡量镜像构建余量，手机可用存储以实际格式化结果为准。
- **Google 应用**。沿用 PixelOS 的 GMS 模块，Gmail、地图、相册和日历位于 `/system/product/app`。没有把这些应用放到 vendor 或 userdata。仓库不分发 APK 或专有二进制文件。
- **网络**。通过两个 product 静态资源覆盖包配置默认值。HTTP 和 HTTPS 访问华为 `connectivitycheck.platform.hicloud.com/generate_204`，NTP 使用国家授时中心 `ntp://ntp.ntsc.ac.cn`。已有的系统设置可能覆盖资源默认值。

## 基线与使用

基于 [PixelOS android_manifest](https://github.com/PixelOS-AOSP/android_manifest) 的 `seventeen-qpr2`，清单提交为 `9a1763be2da6f2763fefac2f0d6e9d381bedbcb8`。[fajita.xml](fajita.xml) 固定了设备树、内核、硬件和厂商项目，可放入 `.repo/local_manifests/`，同步前先排除相同路径的重复项目。清单分支会继续更新，以下是合并补丁验证所用的五个项目提交。

| 路径 | 基线提交 |
| --- | --- |
| `device/oneplus/fajita` | `de6df69576e5ba3d8fbbade35eeed864de6883f6` |
| `device/oneplus/sdm845-common` | `07a63c51458fd379baeefb6cb09d09c4a4e8cb46` |
| `frameworks/av` | `eca30a7d152bfbb562bad1caac471b72aadc6474` |
| `hardware/oneplus` | `37f806c3edbe5e5ff099958b30cab6a3c33db35d` |
| `vendor/oneplus/sdm845-common` | `4ede47e31f04c00308e0695b33c28e59a91fced1` |

在已同步的 Android 源码根目录操作。以下示例假设补丁仓库与源码根目录同级。先确认五个项目没有未保存的修改。检查失败时停止并核对基线。

```sh
git apply --check ../PixelOS4Fajita/PixelOS4Fajita.patch &&
git apply ../PixelOS4Fajita/PixelOS4Fajita.patch
```

应用成功后，在同一个 Bash 会话内检查编译目标及容量。前两项应分别输出 `3758096384` 和 `116594028544`，第三项应为 `1073741824`。

```sh
source build/envsetup.sh
breakfast fajita userdebug
_get_build_var_cached BOARD_SYSTEMIMAGE_PARTITION_SIZE
_get_build_var_cached BOARD_USERDATAIMAGE_PARTITION_SIZE
_get_build_var_cached BOARD_VENDORIMAGE_PARTITION_SIZE
```

确认结果符合目标设备后，可用 `m -j4 updatepackage` 构建。需要撤销完整补丁时，先运行 `git apply -R --check ../PixelOS4Fajita/PixelOS4Fajita.patch`，检查通过后再用相同命令去掉 `--check`。撤销源码不会恢复物理分区。

## 验证范围

| 检查 | 结果 |
| --- | --- |
| 上一版扩容镜像 | A 槽启动后设置向导保持稳定。没有据此判定 B 槽或所有硬件功能均可用 |
| 手机上的运行设置 | 手动配置后 HTTP 和 HTTPS 均返回 204，系统记录了国家授时中心成功校时 |
| 源码及构建参数 | 16 份补丁回放通过。统一补丁在干净基线上实际应用，43 个路径的内容和权限与工作树相符。构建配置读取到上表容量 |
| 新网络默认值 | 两套资源均通过 AAPT2 编译和目标资源检查。包含全部最新改动的整包尚未重新编译或实机验证 |

此为解锁设备上的开发构建。沿用的 vbmeta 配置关闭了 AVB 校验和哈希树验证。请勿据此重新锁定引导加载程序。原始固件版本未确认。

仓库中的第三方代码及补丁上下文沿用各自上游的版权和许可声明。
