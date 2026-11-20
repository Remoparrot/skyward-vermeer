# Skyward for vermeer · Redmi K70

> 把 [Skyward](https://github.com/kirklin/skyward)（Rust 从零写的第三方 recovery）移植到 **Redmi K70（vermeer）**：触摸可用、`/data` 自动解密、**user 0 的 CE 存储（相册 / 微信）能用锁屏密码解开**，5 GHz WLAN、振动、recovery 锁屏、双击亮屏、文件管理都在；只改写 recovery 分区、不动用户数据。

[![License](https://img.shields.io/badge/License-GPL--3.0-blue)](LICENSE)
[![Device](https://img.shields.io/badge/device-vermeer%20%C2%B7%20Redmi%20K70-green)](#设备)
[![Base](https://img.shields.io/badge/base-OS3.0.307.0.WNKCNXM-orange)](#当前状态)
[![Upstream](https://img.shields.io/badge/upstream-kirklin%2Fskyward-8a2be2)](https://github.com/kirklin/skyward)

---

## 当前状态

| 项 | 值 |
| --- | --- |
| 版本 | `v0.3.1-vermeer.2`（显示在「关于本机」与 `dmesg`） |
| 镜像 | `recovery.img` · **104,857,600 字节**（整分区） |
| SHA-256 | `939ac15919c39dc702f0c4a1ba9067375654adbd6f6280b77c4318ca499194c3` |
| ramdisk | 48,634,892 字节（LZ4）· 903 个 cpio 条目 |
| 内含 skyward | 9,021,808 字节 · `cb70f427b250a97fa4dca3519eebf34ccd083824a4c14b396d834b00b1268034` |
| 底包 | HyperOS **OS3.0.307.0.WNKCNXM**（Android 16） |
| 原厂 recovery | SHA-256 `58e508fe836d9f469e76440329d180a6556ed13ee42eb975a19124e7cc90c987` |
| 在线更新仓库 | `Remoparrot/skyward-vermeer`（只取本仓库 Release 的 `recovery.img`） |
| 上游 | `kirklin/skyward` @ `bd34c05`（v0.3.1）+ 8 个补丁 |
| 真机 | ✅ 已刷入 K70 并验证：`/data` 自动解密、user 0 CE（`/sdcard` 与 `/data/media/0` 可读）、5 GHz WLAN（`CMCC-A9s7-5G`，5260 MHz / 160 MHz）、锁屏、文件管理、分区工具入口、首页读数、关于页版本 |
| 风险 | ⚠️ 需要解锁 bootloader；只刷 recovery 分区，详见[安装](docs/04-install.md) |

> **一句话结论**：vermeer 的 user 0 同样有两份 protector，其中一份绑在 gatekeeper 上；weaver 不可用时回退到它。恢复模式里先让**密钥服务链**起来：`qseecomd` 需要的 `libdmabufheap.so` 只在 VNDK 里，把 VNDK 排到安装系统的库前面，qseecomd / keymint / gatekeeper 才能注册，`/data` 才解得开。详细原理见[设计思路](docs/05-design-notes.md)。

### 能力

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| 触摸 | ✅ | Goodix `goodix_ts`（`/dev/input/event7`）直接上报坐标；`vendor_dlkm` 的 `goodix_core` + `xiaomi_touch` 由 recovery 加载；`enable_touch_raw=0` |
| `/data` 设备级解密 | ✅ | 0.3.1 起由上游 `skyward-programs` 从安装系统的 `system_ext` / `vendor` / `odm` 分区自动发现 qseecomd / ssgtzd / keymint / gatekeeper / boot 等程序的启动方式与就绪条件；开机自动挂载 |
| user 0 CE（相册 / 微信） | ✅ | 锁屏密码 → gatekeeper 绑定的第二份 protector → SP → CE key；`/data/media/0` 真实文件可读 |
| user 999（第二空间 / 应用分身） | ❌ | 只有 weaver 绑定的 protector；recovery 里没有 eSE 通道；解密页只等 user 0 |
| 密钥服务自动发现 | ✅ | 读安装系统分区的 init 脚本与 VINTF 描述，按手机自己的启动顺序拉起；vermeer 上拉起 6 个程序（qseecomd / ssgtzd / keymint / hwservicemanager / gatekeeper / boot） |
| 备份 / 安装 / 文件管理 / 终端 | ⚠️ | 上游能力，随镜像提供；文件管理已从首页打开验证；安装 / 备份 / 恢复未逐项真机验证（A/B 整包装到另一槽会报错误 7） |
| MTP | ⚠️ | 已带 `skyward-mtp.rc`，未逐项验证 |
| WLAN | ✅ | `qca_cld3_kiwi_v2` + `cnss2`（`fs_ready`）；2.4 GHz / 5 GHz 都能连，5 GHz DFS 信道 52 实测连上（5260 MHz / 160 MHz） |
| Skyward 在线更新 | ✅ | 更新仓库已指向 `Remoparrot/skyward-vermeer`；只取该仓库 Release 的 `recovery.img`，K70 不会再拿 onyx / 上游设备包（页面点按与下载回刷未逐项实测） |
| 首页机型卡片读数 | ✅ | 机型名 / 底包 / 槽位 / 数据分区 / 可用空间 / 电量 |
| 文件管理 | ✅ | 放在首页设备卡片内、读数条正下方（与读数同一张卡片）；可浏览 `/`、`/data`、`/sdcard` 等 |
| 分区工具 | ⚠️ | 安装页「分区」：A/B 两份合成一项，点进去选槽位；可把分区提取成 `/sdcard/Download/<name>.img`，或把 `/sdcard/Download` 里的 `.img` 刷入；带分区搜索（页面已验证，提取/刷入未跑完真机流程） |
| Root 模块管理 | ⚠️ | 首页「安装」下面；读 `/data/adb/modules`，开关写/删模块目录下的 `disable`；未装 root 时显示空提示（未装 root，未验证） |
| 振动 | ⚠️ | `qcom-hv-haptics`，点击波形 0；真机听感未逐项确认 |
| recovery 锁屏 | ✅ | 每次息屏再点亮先显示滑动锁屏（日期 / 时钟 / 电量 / 模糊快照）；解密前不锁屏（按原设计） |
| 双击亮屏 | ⚠️ | 设置页开关在；未逐项点验 |
| 下载 | ⚠️ | 上游页面在；未逐项点验 |
| 禁用 AVB 2.0 | ⚠️ | 页面在；**未测试**，也不建议在这个机型上用 |
| 双系统 / OTA / fastbootd | ⚠️ | 未在 vermeer 上验证，不建议依赖 |
| KernelSU root | ⏳ | 未做；K70 是 init_boot 机型，需要单独 patch `init_boot_b` |

---

## 这是什么

Skyward 不是 TWRP 的换皮，也不是 AOSP recovery：它用 Rust 从零写了一套 recovery，**在原厂 recovery 的 ramdisk 上替换掉 `system/bin/recovery` 及其依赖**，内核仍由 boot 分区提供。因此它不需要 AOSP 源码树，也不会改动 boot / system / vendor。

本仓库是 Skyward 的 **Redmi K70（vermeer）设备移植**，不是上游官方仓库。它包含：

- `devices/vermeer.toml`（屏幕、触摸、WLAN、振动、备份、底包、显示版本）；
- 相对上游 v0.3.1 的 8 个补丁（Windows 构建、CE 回退、配置/WLAN/振动/库路径、下载与更新、UI、版本、安装期进度与回刷、库顺序与版本/文件管理入口）；
- 可复现的构建脚本（取上游、取原厂镜像、编译、打包、校验）；
- 真机验证记录、设计思路、踩坑、排错、版本记录；
- 一个可以直接刷的 Release 镜像。

---

## 设备

| 项 | 值 |
| --- | --- |
| 机型 | Redmi K70 |
| 代号 | `vermeer` |
| SoC | 第二代骁龙 8（SM8550） |
| 屏幕 | 6.67"，1440 × 3200，density 560（411 dp 宽） |
| 触摸 | Goodix（`goodix_ts`）+ 小米触摸层；`vendor_dlkm` 的 `goodix_core` / `xiaomi_touch` |
| 分区 | A/B；recovery 独立分区，104,857,600 字节 |
| 底包 | HyperOS OS3.0.307.0.WNKCNXM（Android 16） |

---

## 安装（最短路径）

前提：bootloader 已解锁、电脑有 `adb` / `fastboot`、**手上有一份原厂 recovery 可回滚**。

```sh
# 1. 进 fastboot
adb reboot bootloader

# 2. 只写当前槽位的 recovery（本机是 b 槽）
fastboot flash recovery_b recovery.img

# 3. 进 recovery
fastboot reboot recovery
```

> **不要**刷 `vbmeta`、**不要**加 `--disable-verification`：这个镜像带自己的无签名 AVB footer，原厂 vbmeta + 解锁 bootloader 就能启动（2026-11-19 真机实测）。
>
> **不要**用 `fastboot boot recovery.img`：整分区 100 MB，bootloader 的 boot 缓冲区装不下，会报 `Bad Buffer Size`。

回滚：

```sh
fastboot flash recovery_b recovery-stock-OS3.0.307.0.WNKCNXM.img
```

完整步骤、第一次进 recovery 的注意事项、风险，见 [`docs/04-install.md`](docs/04-install.md)。

---

## 构建

```sh
export ANDROID_NDK=/path/to/android-ndk-r29
scripts/bootstrap.sh          # 只在第一次：取上游 bd34c05 + 打 8 个补丁
scripts/build-pack.sh
scripts/fetch-stock.sh        # 从官方全量包按 Range 取原厂 recovery
scripts/build-phone.sh        # 会读 devices/vermeer.toml 的 [device] version
scripts/build-system-init.sh
scripts/build-image.sh
scripts/verify-image.sh out/skyward-v0.3.1-vermeer.2-OS3.0.307.0.WNKCNXM.img
```

工具链与 Windows 细节见 [`docs/03-build.md`](docs/03-build.md)。

---

## 已知限制

- 只对 **OS3.0.307.0.WNKCNXM** 验证；换底包后服务路径、VINTF、WLAN 固件路径都可能变；
- user 999（第二空间 / 应用分身）解不开；
- 安装 / 备份 / 恢复 / MTP / 双系统未逐项验证；K70 上把 A/B 整包装到另一槽会报错误 7（recovery 的 `update_engine` 快照路径失败 + `/data` 残留 COW 删不掉），本版未修；
- Skyward 在线更新已指向 `Remoparrot/skyward-vermeer`（`v0.3.1-vermeer.2` 起）；真机点按更新页与下载回刷尚未实测；
- 恢复模式里 adb 是 root、`ro.adb.secure=0`（与 onyx 相同，供维护用），共享镜像前留意；
- 解锁 bootloader 会让设备处于 orange state，这是前提，不是本项目造成的。

---

## 文档

先读 [`agent.md`](agent.md)（强制工作流）和 [`docs/00-status.md`](docs/00-status.md)（现在在哪）。

| 文档 | 内容 |
| --- | --- |
| [`docs/01-overview.md`](docs/01-overview.md) | 项目是什么、vermeer 与 onyx 的差异 |
| [`docs/02-architecture.md`](docs/02-architecture.md) | 镜像结构、启动流程、服务图、补丁说明 |
| [`docs/03-build.md`](docs/03-build.md) | 工具链、命令、校验、Windows 坑 |
| [`docs/04-install.md`](docs/04-install.md) | 刷入、首次进入、解密、回滚 |
| [`docs/05-design-notes.md`](docs/05-design-notes.md) | 为什么回退 gatekeeper、为什么 VNDK 库要排在前面 |
| [`docs/06-pitfalls.md`](docs/06-pitfalls.md) | 踩过的坑：现象 → 根因 → 解法 → 预防 |
| [`docs/07-changelog.md`](docs/07-changelog.md) | 版本记录与哈希 |
| [`docs/08-troubleshooting.md`](docs/08-troubleshooting.md) | 症状 → 检查 → 处置 |
| [`docs/sessions/`](docs/sessions/) | 每次会话的 7 节记录 |

---

## 许可与致谢

- 本仓库与镜像中的 Skyward 代码来自 [kirklin/skyward](https://github.com/kirklin/skyward)（GPL-3.0），本项目在其上做设备移植；详见 [`NOTICE.md`](NOTICE.md)；
- 上游：`bd34c05`（v0.3.1，2026-11-13）；
- 原厂 recovery 提取自小米官方全量包，仅用于重打包与回滚，不随仓库分发完整固件；
- Xiaomi、Redmi、HyperOS 是小米通讯技术有限公司的商标，本项目与小米无隶属关系。
