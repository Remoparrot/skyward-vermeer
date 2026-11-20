# 现在在哪（00-status）

> 更新日期：2026-11-20
> 当前版本：**v0.3.1-vermeer.2**

---

## 1. 当前版本

| 项 | 值 |
| --- | --- |
| 版本（显示） | `v0.3.1-vermeer.2`（`dmesg` / 关于本机） |
| 镜像 | `out/skyward-v0.3.1-vermeer.2-OS3.0.307.0.WNKCNXM.img` |
| 大小 | 104,857,600 字节 |
| SHA-256 | `939ac15919c39dc702f0c4a1ba9067375654adbd6f6280b77c4318ca499194c3` |
| ramdisk | 48,634,892 字节（LZ4）· 903 个 cpio 条目 |
| 内含 skyward | 9,021,808 字节 · `cb70f427b250a97fa4dca3519eebf34ccd083824a4c14b396d834b00b1268034` |
| 内含配置 | `devices/vermeer.toml`（`version = "0.3.1-vermeer.2"`） |
| 底包 | HyperOS OS3.0.307.0.WNKCNXM（Android 16） |
| 原厂 recovery | 104,857,600 字节 · `58e508fe836d9f469e76440329d180a6556ed13ee42eb975a19124e7cc90c987` |
| 上游 | `kirklin/skyward` @ `bd34c05`（v0.3.1）+ 补丁 0001–0008 |

### 这一版做了什么

1. **把 onyx 的移植搬到 vermeer**：设备配置、触摸（Goodix）、WLAN（`qca_cld3_kiwi_v2` + `cnss2`）、振动（`qcom-hv-haptics`）、备份跳过 `/data/extm`；
2. **修好密钥服务链**：`qseecomd` 依赖的 `libdmabufheap.so` 在 VNDK 里，而补丁 0003 把安装系统的库排在前面，链到系统版 `libxml2` → 缺 `libandroidicu.so`，`qseecomd` 每秒退出一次。补丁 0008 把 VNDK bundle 排到安装系统的库之前，整条链（qseecomd / ssgtzd / keymint / gatekeeper / boot）起来了，`/data` 解开；
3. **显示版本跟设备走**：构建时读 `devices/<codename>.toml` 的 `[device] version`，经 `SKYWARD_VERSION` 编进二进制；K70 显示 `0.3.1-vermeer.2`；
4. **文件管理放首页**：设备卡片内、读数条正下方（补丁 0008），点开是完整文件管理器；
5. **5 GHz WLAN**：国家码 `CN`、关闭扫描卸载、SAE 两种 PWE；真机连上 `CMCC-A9s7-5G`（5260 MHz / 160 MHz）。
6. **分区工具**：安装页 →「分区」，A/B 分区合并成一项，点进去选槽位，可提取成分区镜像或从 `/sdcard/Download` 刷入；支持按名称搜索分区（长列表按需绘制，能滚到最后一个）。
7. **Root 模块管理**：首页「安装」下面，读 `/data/adb/modules`，开关会写/删模块目录下的 `disable`。
8. **在线更新指向本仓库**：`devices/vermeer.toml` 的 `[update] skyward = "Remoparrot/skyward-vermeer"`，构建时打进 `/skyward/device.toml`；K70 不再查询上游或 onyx 仓库，更新只取本仓库 Release 的 `recovery.img`。

---

## 2. 真机验证（2026-11-19 ~ 11-20，K70 / a、b 槽）

> `.2` 只改了版本字符串与内嵌配置，二进制与 `.1` 相同；下表的功能项来自 `.1` 的真机验证，`.2` 另验了刷入、版本与在线更新配置。

| 项 | 结果 | 证据 |
| --- | --- | --- |
| 进入 recovery | ✅ | `fastboot flash recovery_b` + `fastboot reboot recovery`，约 20 s 后 `adb devices` 出现 `vermeer recovery` |
| 镜像内容 | ✅ | `skyward-pack list`：`header v4 kernel 0 bytes`，903 条目；`system/bin/recovery` 的 sha256 与构建产物一致 |
| 版本 | ✅ | `dmesg`：`vermeer 0.3.1-vermeer.2 recovery up` |
| 在线更新配置 | ✅ | 镜像内 `/skyward/device.toml` 的 `[update] skyward = "Remoparrot/skyward-vermeer"`；`v0.3.1-vermeer.2` 已刷入 `recovery_a` / `recovery_b` |
| `/data` 自动解密 | ✅ | 首页「已解密」；`/sdcard`、`/data/media/0` 列出真实文件（`Alarms/Android/DCIM/...`） |
| user 0 CE | ✅ | `/data/media/0/DCIM` 可读；解密页显示「已解密」 |
| 密钥服务 | ✅ | `qseecomd / ssgtzd / keymint / hwservicemanager / gatekeeper / boot@1.2` 全部在跑；`vendor.sys.listeners.registered=true` |
| WLAN 2.4 GHz | ✅ | `iw dev wlan0 link`：`CMCC-A9s7`，2462 MHz |
| WLAN 5 GHz | ✅ | 手动连接 `CMCC-A9s7-5G` 后：5260 MHz、160 MHz、2401.9 Mbit/s（DFS 信道 52） |
| 锁屏 | ✅ | 注入电源键：息屏再点亮出现日期 / 时钟 / 电量 / 模糊快照 / 滑动胶囊；滑开回原页 |
| 文件管理 | ✅ | 首页卡片下方第一行打开，列出 `/` 下 `acct/apex/bin/...` 与 `/data` |
| 首页读数 | ✅ | 截图：`B / 当前槽位`、`已解密 / 数据分区`、`218.2GB / 可用空间`、`73% / 充电中` |
| 关于页版本 | ✅（.1 验证） | 版本来自 `skyward_info::VERSION`（构建时 `SKYWARD_VERSION=0.3.1-vermeer.1`），与 `dmesg` 同源；.2 未重复打开关于页 |
| 触摸 | ✅（注入） | `/dev/input/event7`（`goodix_ts`）的 ABS_MT 坐标注入可点按/滑动；实手指未单独记录 |
| 终端 | ✅ | 页面 `vermeer:/ #` 有 root shell |

**未验证**：安装（官方整包 / zip）、备份 / 恢复、MTP、双系统、fastbootd、AVB 页、双击亮屏、振动听感、recovery 数字密码键盘、user 999、Skyward 在线更新页面的实际点按 / 下载回刷、KernelSU root。

---

## 3. 未验证 / 已知限制

| 项 | 状态 | 说明 |
| --- | --- | --- |
| 安装系统整包 | ❌ | K70 上把 A/B 整包装到另一槽会报错误 7（`kInstallDeviceOpenError`）：recovery 里的 `update_engine` 快照路径失败，`/data` 上残留的 COW 镜像在 recovery 里删不掉；本次未修 |
| 备份 / 恢复 | ⚠️ | `[backup] data_skipped = ["extm", "vendor/tzstorage", ...]` 已配；2026-11-20 真机完成一次 18 GB 的 data 备份，恢复未验证 |
| MTP | ⚠️ | `skyward-mtp.rc` 已加，未连接验证 |
| 双系统 | ❌ | A/B 整包装到另一槽即报错误 7（同上）；/data 第二系统需要专用 `system.toml` 包，未实测 |
| 在线更新 | ✅ | `v0.3.1-vermeer.2` 起指向 `Remoparrot/skyward-vermeer`；配置与 Release 已核对，界面点按 / 下载回刷未实测 |
| user 999 | ❌ | 只有 weaver 绑定的 protector，recovery 无 eSE 通道 |
| KernelSU | ⏳ | 未做；K70 是 init_boot 机型，需要单独 patch `init_boot_b` |
| 换底包 | ⚠️ | 只对 OS3.0.307.0.WNKCNXM 验证；换版本要重验服务路径 / VINTF / WLAN 固件 |
| `setprop ctl.stop recovery` | ❌ | 实测会重启整机，禁止使用 |
| 恢复模式 adb | ⚠️ | root + `ro.adb.secure=0`（打包器按上游设计写入），共享镜像前留意 |

---

## 4. 当前阻塞 / 下一步

0. **KernelSU root**（用户 2026-11-19 提过，recovery 修好后可做）：用 KernelSU 管理器生成/修补 `init_boot.img`，`fastboot flash init_boot_b`；刷前先备份原厂 `init_boot_b`。
1. **逐项复测**：触摸（实手指）、振动、安装整包、data 备份 / 恢复、MTP、双击亮屏、数字键盘锁屏。
2. **在线更新**：仓库已改为 `Remoparrot/skyward-vermeer`（`v0.3.1-vermeer.2`）；剩下真机点按更新页、下载与回刷的实测。
3. **Release**：`v0.3.1-vermeer.2` 已发布（2026-11-20），资产 `recovery.img` + `recovery-stock-OS3.0.307.0.WNKCNXM.img` + `SHA256SUMS`：https://github.com/Remoparrot/skyward-vermeer/releases/tag/v0.3.1-vermeer.2
4. **上游继续演进**：0.3.1 之后 main 上的 #52（库查找重写）可能取代补丁 0008 的库顺序；下次同步时先读 upstream 再决定是否保留。
5. **zip 资产**：按官方 OTA 结构重打（未做）。

---

## 5. 构建环境（参考）

| 组件 | 版本 |
| --- | --- |
| 宿主 | Windows 10/11 + MSYS2 bash |
| Rust | 1.100.0 `1.100.0-x86_64-pc-windows-gnu`，target `aarch64-linux-android` |
| Android NDK | r29（29.0.14206865） |
| MinGW-w64 | gcc 16.2.0 + binutils 2.47 |
| lz4 | 1.10.0（PATH） |
| 原厂包 | `vermeer-ota_full-OS3.0.307.0.WNKCNXM-user-16.0-e8ac729fa5.zip`（7.56 GB，阿里云 OSS 镜像） |

完整命令见 [`03-build.md`](03-build.md)。

---

## 6. 发布检查单

- [x] 镜像大小 104,857,600
- [x] 头部 v4 / kernel 0 / ramdisk 48,634,892
- [x] `system/bin/recovery`、`skyward/system-init`、`skyward/device.toml`、`skyward/MiSansVF.ttf` 存在
- [x] 镜像内二进制与编译产物 sha256 一致
- [x] 原厂 recovery 的 sha256 与配置 `[stock] recovery` 一致（`58e508fe…`）
- [x] 真机：`/data` 解密 / user 0 CE / 5 GHz WLAN / 锁屏 / 文件管理 / 首页读数 / 版本
- [x] `SHA256SUMS` 已更新
- [x] `docs/07-changelog.md` 顶部已记录
- [x] README 版本 / 哈希表已更新
- [ ] 安装整包 / 备份 / 恢复 / MTP / 振动 / 双击（未验证）
- [x] Release v0.3.1-vermeer.1 已创建（2026-11-20）
- [x] Release v0.3.1-vermeer.2 已创建（2026-11-20）：https://github.com/Remoparrot/skyward-vermeer/releases/tag/v0.3.1-vermeer.2
