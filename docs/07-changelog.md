# 版本记录

> 状态：**现行**
> 只追加，不改写旧条目。顶部是最新版本。

---

## v0.3.1-vermeer.1（2026-11-19）

首个可刷的 Redmi K70（vermeer）版本，基于上游 Skyward v0.3.1（`bd34c05`）。

| 项 | 值 |
| --- | --- |
| 镜像 | `recovery.img` · 104,857,600 字节 |
| SHA-256 | `e1f91dd47b5ce1caeb5d0a75b0983f65d08f022726042fed3ec11ef1087f1f08` |
| ramdisk | 48,598,835 字节（LZ4）· 903 个 cpio 条目 |
| 内含 skyward | 8,967,056 字节 · `39bd8b684c130ae14a7c97c8eef493e33c56cbb5e16678febefbd2b308e278e9` |
| 底包 | OS3.0.307.0.WNKCNXM |
| 原厂 recovery | `58e508fe836d9f469e76440329d180a6556ed13ee42eb975a19124e7cc90c987` |

### 新增

- `devices/vermeer.toml`：Goodix 触摸、`qca_cld3_kiwi_v2` + `cnss2`、`qcom-hv-haptics`、备份跳过 `/data/extm`；
- 补丁 0008：库顺序（VNDK 在安装系统库之前）、`[device] version`、`SKYWARD_VERSION`、文件管理放首页设备卡片；
- 构建脚本支持 `CONFIG` 与按设备版本号（`build-phone.sh` 读 `[device] version`）。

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
