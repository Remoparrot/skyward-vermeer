# 版本记录

> 状态：**现行**
> 只追加，不改写旧条目。顶部是最新版本。

---

## v0.3.1-vermeer.2（2026-11-20）

在线更新仓库改到本仓库：K70 只从 `Remoparrot/skyward-vermeer` 的 Release 取 `recovery.img`，不会再去上游或 onyx 的仓库拿别的设备镜像。

`v0.3.1-vermeer.1` 的 `devices/vermeer.toml` 没有 `[update] skyward`，按上游代码默认查询 `kirklin/skyward`（旧文档曾写作 onyx，实际不是）；本版显式写死本仓库。

| 项 | 值 |
| --- | --- |
| 镜像 | `recovery.img` · 104,857,600 字节 |
| SHA-256 | `939ac15919c39dc702f0c4a1ba9067375654adbd6f6280b77c4318ca499194c3` |
| ramdisk | 48,634,892 字节（LZ4）· 903 个 cpio 条目 |
| 内含 skyward | 9,021,808 字节 · `cb70f427b250a97fa4dca3519eebf34ccd083824a4c14b396d834b00b1268034` |
| 内含配置 | `devices/vermeer.toml`（`version = "0.3.1-vermeer.2"`；`[update] skyward = "Remoparrot/skyward-vermeer"`） |
| 底包 | OS3.0.307.0.WNKCNXM |
| 原厂 recovery | `58e508fe836d9f469e76440329d180a6556ed13ee42eb975a19124e7cc90c987` |

### 变更

- `devices/vermeer.toml`：新增 `[update] skyward = "Remoparrot/skyward-vermeer"`；`[device] version` 升到 `0.3.1-vermeer.2`；
- 其余代码与 v0.3.1-vermeer.1 相同，只重编 skyward 让版本号和新配置进镜像；
- `SHA256SUMS` / README / 状态文档同步到 .2。

### 真机验证（K70，2026-11-20）

- `fastboot flash recovery_a`、`fastboot flash recovery_b` + `fastboot reboot recovery`；
- `dmesg`：`vermeer 0.3.1-vermeer.2 recovery up`；
- 镜像内 `/skyward/device.toml`：`[update] skyward = "Remoparrot/skyward-vermeer"`；
- 镜像 104,857,600 字节，`skyward-pack list` 903 条；镜像内 `system/bin/recovery` 的 sha256 与构建产物一致。

### 未验证

- 在线更新页面的实际点按、下载与回刷；
- 安装整包 / 双系统 / 备份恢复 / MTP 与 .1 相同，未修（A/B 整包装到另一槽仍会报错误 7）。

---

## v0.3.1-vermeer.1（2026-11-19）

首个可刷的 Redmi K70（vermeer）版本，基于上游 Skyward v0.3.1（`bd34c05`）。

| 项 | 值 |
| --- | --- |
| 镜像 | `recovery.img` · 104,857,600 字节 |
| SHA-256 | `e661d91741689cb10ed7f57df0a2771e3b3f6ca35c1ab38dcf02ef58f31fe2fd` |
| ramdisk | 48,632,517 字节（LZ4）· 903 个 cpio 条目 |
| 内含 skyward | 9,018,224 字节 · `17b4ea6243cc4215d6da2c177f0180bcaa1e2aa778ab7b5e1c6b07d3bd1b276a` |
| 底包 | OS3.0.307.0.WNKCNXM |
| 原厂 recovery | `58e508fe836d9f469e76440329d180a6556ed13ee42eb975a19124e7cc90c987` |

### 新增

- `devices/vermeer.toml`：Goodix 触摸、`qca_cld3_kiwi_v2` + `cnss2`、`qcom-hv-haptics`、备份跳过 `/data/extm`；
- 补丁 0008：库顺序（VNDK 在安装系统库之前）、`[device] version`、`SKYWARD_VERSION`、文件管理放首页设备卡片；
- 构建脚本支持 `CONFIG` 与按设备版本号（`build-phone.sh` 读 `[device] version`）。
- 分区工具：安装页「分区」，A/B 分区合并成一项 + 槽位页 + 提取 / 刷入 + 分区搜索；长列表按需绘制；
- Root 模块管理：首页「安装」下面，读 `/data/adb/modules` 并开关模块；
- 文件管理入口移到首页设备卡片内、读数条正下方。

### 修复

- `qseecomd` 因 `libdmabufheap.so` 解析到安装系统副本、连带缺 `libandroidicu.so` 而每秒退出，导致密钥链断、`/data` 解不开；
- 关于本机显示 onyx 版本号（改为按设备配置显示）；
- 文件管理入口不在首页（改为设备卡片内、读数条正下方）。

### 真机验证（K70，b 槽）

- 通过 `fastboot flash recovery_b` + `fastboot reboot recovery` 进入 Skyward；
- `/data` 自动解密，user 0 CE 打开，`/sdcard` 与 `/data/media/0` 可读；
- 密钥服务：qseecomd / ssgtzd / keymint / hwservicemanager / gatekeeper / boot 全部在跑；
- WLAN：2.4 GHz 自动连接；5 GHz `CMCC-A9s7-5G` 5260 MHz / 160 MHz 连接成功；
- 锁屏（电源键息屏再点亮，滑动解锁）、文件管理、首页读数、终端、版本号。

### 未验证 / 已知限制

- 安装整包 / 备份 / 恢复 / MTP / 双系统 / fastbootd / AVB 页 / 双击亮屏 / 振动听感 / 数字密码键盘 / user 999；
- 在线更新仍指向 onyx 仓库，K70 上不要使用；
- KernelSU root 未做（init_boot 机型，需单独 patch）。

### 回滚

```sh
fastboot flash recovery_b recovery-stock-OS3.0.307.0.WNKCNXM.img
```
