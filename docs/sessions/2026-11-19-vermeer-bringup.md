# Redmi K70（vermeer）移植与首版真机验证（2026-11-19）

状态：**部分完成**（recovery 可用；安装/备份/MTP/双系统/KernelSU 未验证）
关联版本：v0.3.1-vermeer.1
关联提交：（本仓库首个提交）

## 1. TL;DR

按 skyward-onyx 的移植把 Skyward v0.3.1 搬到 Redmi K70（vermeer）+ OS3.0.307.0.WNKCNXM，修好密钥服务链后 `/data` 能自动解密、5 GHz WLAN 能连；版本改为 `0.3.1-vermeer.1`，文件管理放首页设备卡片内。安装/备份/MTP/双系统/KernelSU 仍未验证。

## 2. 对话重点

- 用户要求：
  - 「按我 GitHub 仓库 skyward-onyx 中新增的功能（对比 skyward 源码）编译适用于红米 K70 的 skyward recovery 0.3.1」；
  - 「我连接了设备，顺便帮我刷入此 recovery 和帮我 root（KernelSU）」；
  - 中途：「我感觉是 init_boot 的问题，刷回原机的后再排查」；「现在 recovery 是 xiaomi recovery，不是 skyward」；
  - 首版可用后反馈四件事：「data 无法解密、5 GHz WiFi 连不上、版本号还是 onyx、锁屏没有」；
  - 最后：「把文件管理放在主界面的本机数据概览的下面」（第一次理解成 WLAN 卡片，被纠正：「是放在和数据概况的下面，并且是同一个卡片，不是在 WiFi 的卡片」）；
  - 「WiFi 连接成功，创建 GitHub 仓库，写好 agent.md 等」。
- 决策：
  - 不刷 vbmeta、不关校验：本镜像无签名 AVB footer 在原厂 vbmeta + 解锁下可启动（实测）；
  - 只写 `recovery_b`，不动 boot / init_boot / system；
  - 用 onyx 的补丁 0001–0007 作为基础，新增 0008 做设备通用化（VNDK 库顺序、`[device] version`、文件管理入口）；
  - 显示版本从 `devices/vermeer.toml` 取，不再改 Cargo 包版本；
  - 文件管理放在设备卡片内、读数条正下方。
- 范围外但被提到：KernelSU root（未做，见下一步）。

## 3. 修复内容

| 文件 | 改了什么 | 为什么 |
| --- | --- | --- |
| `devices/vermeer.toml` | 新增；Added `[device] version = "0.3.1-vermeer.1"` | 设备配置与显示版本 |
| `scripts/build-image.sh` | `CONFIG` 可覆盖、大小按 STOCK 校验、默认 vermeer 路径 | 同一套脚本支持多设备 |
| `scripts/fetch-stock.sh` | `CONFIG` / `OUT` 可覆盖，默认 vermeer | 取原厂 recovery |
| `scripts/verify-image.sh` | `EXPECTED_SIZE` 可覆盖 | 不再写死 104857600 |
| `scripts/build-phone.sh` | 读 `[device] version` → `SKYWARD_VERSION` | 显示版本跟设备走 |
| `crates/skyward/src/services.rs`（补丁 0008） | vendor/odm 程序的 VNDK 库插到 `/mnt/system` 之前 | qseecomd 的 `libdmabufheap.so` 必须从 VNDK 取 |
| `crates/skyward-config/src/lib.rs`（补丁 0008） | `Device.version: Option<String>` | 配置携带显示版本 |
| `crates/skyward-info/src/lib.rs`（补丁 0008） | `VERSION` 优先取 `option_env!("SKYWARD_VERSION")` | 构建期注入 |
| `crates/skyward-ui/src/pages.rs`（补丁 0008） | `home()` 的设备卡片 rows 里加「文件管理」 | 放在读数条正下方、同一卡片 |
| `patches/0006-version.patch` | 版本字符串改为 `0.3.1-vermeer.1` | 包版本与新仓库一致 |

## 4. 设计思路

- **问题本质**：vermeer 的密钥链第一步 qseecomd 是 vendor 程序，依赖 VNDK 里的库；而 onyx 时代的补丁把安装系统库排在前面，等于用 system 的副本喂 vendor 程序，链到 system-only 的依赖就断。
- **方案 A（选）**：在 `services.rs` 里按程序所在分区调整库顺序，VNDK 只对 `/vendor`、`/odm` 程序提前；system 程序不动。设备无关、可回退、onyx 也能受益。
- **方案 B（否）**：删掉补丁 0003 的 `/mnt/system/system/lib64`。更简单，但 onyx 可能依赖它（历史上加它就是为了类似缺库），没有 onyx 真机复验，风险更大。
- **方案 C（否）**：把 VNDK 目录固定写进 `VENDOR_LIBRARIES`。版本号（v33）写死，换机型/换底包就错；运行时拿到实际目录更稳。
- 取舍：优先保证「密钥链能起来 + 两台机器都不回归」，接受多了几十行插入逻辑。

## 5. 踩过的坑

1. **data 解不开**：`qseecomd` 每秒退出 → 见 [`../06-pitfalls.md`](../06-pitfalls.md) 第 1 条（`libdmabufheap.so` → 系统版 `libxml2` → 缺 `libandroidicu.so`）。
2. **以为镜像刷坏了**：首启等待密钥服务 + USB 重新枚举，90 秒没 adb 不等于失败；后来同一条镜像在 20–30 秒内进入，此前一度等到数分钟。见坑 2。
3. **`fastboot boot` 装不下 100 MB 镜像**：`Bad Buffer Size`，只能 flash。见坑 3。
4. **动了 vbmeta**：为过校验刷了 `--disable-verification` 的 vbmeta，多了一步回滚；最终用原厂 vbmeta 就能启动。见坑 4。
5. **USB `Too many links`**：发送 100 MB 时掉链路，换口重刷。见坑 5。
6. **版本的来源**：以为改 Cargo 版本就能改「关于本机」，实际显示走 `skyward_info::VERSION`；改为构建期注入。见坑 9。
7. **文件管理位置**：第一次放到 WLAN 卡片，被用户纠正为「设备卡片内、读数条下面」。见 `pages::home` 的 `device_card` rows。

## 6. 验证与证据

构建：

```
size 104857600
header v4  kernel 0 bytes  ramdisk 48598835 bytes
ramdisk 条目：903
SHA-256：e1f91dd47b5ce1caeb5d0a75b0983f65d08f022726042fed3ec11ef1087f1f08
内含 system/bin/recovery sha256 = 39bd8b684c130ae14a7c97c8eef493e33c56cbb5e16678febefbd2b308e278e9
原厂 recovery sha256 = 58e508fe836d9f469e76440329d180a6556ed13ee42eb975a19124e7cc90c987
```

真机（K70，b 槽）：

```
fastboot flash recovery_b out/skyward-v0.3.1-vermeer.1-OS3.0.307.0.WNKCNXM.img
fastboot reboot recovery
adb devices -l
  5fd3...  recovery product:vermeer model:23113RKC6C device:vermeer
adb shell id
  uid=0(root)
adb shell head -1 /skyward/run/recovery.log
  [    5.539675] vermeer 0.3.1-vermeer.1 recovery up, misc command "boot-recovery" args [], asking for Menu
adb shell ps -A | grep -E 'qseecomd|ssgtzd|keymint|gatekeeper|hwserv'
  system 710 qseecomd
  system 764 ssgtzd
  system 765 android.hardware.security.keymint-service-qti
  system 771 hwservicemanager
  system 774 android.hardware.gatekeeper@1.0-service-qti
  root   781 android.hardware.boot@1.2-service
adb shell getprop vendor.sys.listeners.registered
  true
```

`/data`：

```
adb shell ls /sdcard | head
  Alarms Android Audiobooks DCIM DNA ...
adb shell ls /data/media/0 | head
  Alarms Android Audiobooks DCIM DNA ...
```

WLAN：

```
iw dev wlan0 link
  Connected to 48:e5:33:f3:fe:ca
  SSID: CMCC-A9s7-5G
  freq: 5260
  rx bitrate: 2401.9 MBit/s 160MHz
```

锁屏 / 文件管理 / 首页读数 / 版本：截图（`tmp/vermeer-cap40.png`、`cap41.png` 等，不入仓库）。

**未验证**：安装整包、备份 / 恢复、MTP、双系统、fastbootd、AVB 页、双击亮屏、振动听感、数字密码键盘、user 999、在线更新、KernelSU。

## 7. 未完成 / 下一步 / 风险

- **KernelSU root**：patch `init_boot_b`（先备份原厂），刷入后用 KernelSU 管理器验证。
- **安装整包**：跑一次官方 OTA，确认进度从 0 到 100%、结束时「已将 Skyward 重新刷入」，重启进 recovery 仍是 Skyward。
- **备份 / 恢复**：先小 data 验证，再跑全量；确认 `data_skipped` 生效。
- **在线更新**：把仓库改成 vermeer 的，或在 UI 里按 codename 拒绝更新，避免刷入 onyx 镜像。
- **Release**：建 `v0.3.1-vermeer.1` Release，资产 `recovery.img` + 原厂 recovery + `SHA256SUMS`。
- **风险**：换底包后 VNDK 版本、服务路径、WLAN 固件都可能变；改 `services.rs` 后一定要真机看 qseecomd 是否常驻。

## 追加 2026-11-19（同日，首版之后）

- 文件管理入口改为**设备卡片内、读数条正下方**（用户两次纠正后定稿）。
- 新增**分区工具**：安装页「分区」；A/B 合并、槽位页、提取/刷入、分区搜索；长列表用 `Rows` 按需绘制，解决 133 个分区超出 3 屏画布被截断的问题。
- 新增 **Root 模块管理**：首页「安装」下面，读 `/data/adb/modules`，开关 `disable`。
- 重打镜像：`e661d91741689cb10ed7f57df0a2771e3b3f6ca35c1ab38dcf02ef58f31fe2fd`（ramdisk 48,632,517，内含 skyward `17b4ea62…`）。
- **未验证**：分区提取 / 刷入的真机完整流程（页面与代码已加）、Root 模块开关（未装 root）。
