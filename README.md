# Foxos-turnip

Mesa's open-source Vulkan driver for Qualcomm Adreno GPUs.
Mesa 面向高通 Adreno GPU 的开源 Vulkan 驱动。

Upstream: https://gitlab.freedesktop.org/mesa/mesa

## 预构建包

本批资料日期：2026-12-31。Release：[turnip-packages](https://github.com/Foxos-v2/Foxos-turnip/releases/tag/turnip-packages)

这些是预编译输出包，不含源码、补丁或构建脚本。上传后以 Release 资产保存，不进入 Git 文件树。

目标环境：**FoxOS glibc 版**（不是 bionic）。

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [turnip-23.3.0.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-23.3.0.tar.gz) | 23.3.0 | 2,008,882 | `895e18af8d11c8df513604e6e4ac6fa81cdcdfd64499a8827d829c45d2a45f5d` |
| [turnip-24.0.0-32.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-24.0.0-32.tar.gz) | 24.0.0-32 | 3,745,839 | `cde8a7d9998d180cb4f38fe68e39edb779a9a4ae4e240440ad939cfebc47553d` |
| [turnip-24.1.0.2077.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-24.1.0.2077.tar.gz) | 24.1.0.2077 | 1,567,303 | `f0d75745a3d1e1ad6696950ddce5a75f482d01f562deec4b50aa935a177038c3` |
| [turnip-24.3.0.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-24.3.0.tar.gz) | 24.3.0 | 2,063,381 | `db3e3c4099f6f8f30d81d01d37f5f11da1fadd2466988d7c5eaba78786f9ea1f` |
| [turnip-24.3.0-r10.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-24.3.0-r10.tar.gz) | 24.3.0-r10 | 2,086,087 | `8a9ed76fbe8b5c7bb4675ca3e8f0abde24f2ef19d9c7c56eebccd35e99b1cd30` |
| [turnip-25.0.0-r5.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-25.0.0-r5.tar.gz) | 25.0.0-r5 | 2,124,112 | `54702da5540c6b92c0b85a9b4f005a062765f1170d1a14a8a18adc2e70681bc9` |
| [turnip-25.1.0-r1.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-25.1.0-r1.tar.gz) | 25.1.0-r1 | 2,357,579 | `6668e423a4c7d5ab9354f73ce648c48d8585a164159f45280a5e868658eb1ec2` |
| [turnip-25.2.0.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-25.2.0.tar.gz) | 25.2.0 | 2,793,115 | `6b902e0baa78c4abf8c743a143ec7bc8db4c0c5ad269c2bb0d5553e30dc40c3b` |
| [turnip-25.3.0.tar.xz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-25.3.0.tar.xz) | 25.3.0 | 1,727,128 | `8074aeb076d2da7e67f5b5866ab4a0171c1e9ede36599ac0f7691c0cdab13ee5` |
| [turnip-26.1.0-2.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-26.1.0-2.tar.gz) | 26.1.0-2 | 3,242,852 | `817b68d58dcadfb17ec5f06c64328cf3639eaf339dbd29092eda770cfc0388db` |
| [turnip-26.1.0-fix.tar.gz](https://github.com/Foxos-v2/Foxos-turnip/releases/download/turnip-packages/turnip-26.1.0-fix.tar.gz) | 26.1.0-fix | 3,235,703 | `771bbd136e842a2b25d17fa13da3bb7f4dc6ebba528454b68d009b5123902700` |

## 包结构

以下按包内文件集合分组；同一组内的包具有相同的目录/文件结构。表格中的 `<br>` 表示换行。

| 适用版本 | 目录与文件 |
| --- | --- |
| 23.3.0, 24.1.0.2077, 24.3.0, 24.3.0-r10, 25.0.0-r5, 25.1.0-r1, 25.2.0, 25.3.0, 26.1.0-2, 26.1.0-fix | `lib`: `libvulkan_freedreno.so` |
| 24.0.0-32 | `lib`: `libvulkan_freedreno.so`<br>`lib32`: `libvulkan_freedreno.so` |

## 上游与后续更新

上游：https://gitlab.freedesktop.org/mesa/mesa。

上游为 Mesa 的 Turnip/Freedreno 驱动；带 `-rN`、`fix` 等后缀的包是额外构建。

本批包只有编译后的覆盖文件；后续从上游拉取最新源码自动更新时，还需要在对应上游源码基础上建立/确认构建环境、目标 ABI 和打包流程。
