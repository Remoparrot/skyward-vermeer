# 现在在哪（00-status）

> 更新日期：2026-12-02
> 当前版本：**v0.5.1-vermeer.1**
> 上游基线：`kirklin/skyward` @ `43ec6da`（v0.5.1）

---

## 1. 当前版本

| 项 | 值 |
| --- | --- |
| 版本（显示） | `0.5.1-vermeer.1`（`dmesg` / 关于本机，来自 `devices/vermeer.toml` 的 `[device] version`） |
| 镜像 | `out/skyward-v0.5.1-vermeer.1-OS3.0.307.0.WNKCNXM.img`（本机构建产物现在 `tmp/synctest/out/`，仓库 `out/` 里没有） |
| 大小 | 104,857,600 字节 |
| SHA-256 | `6665f1a6c20aba3f16b3f3ddba46e3f3e33862bef2acf86256b3ec4a60f213ff` |
| ramdisk | 60,740,278 字节（LZ4） |
| 内含 skyward | 11,766,176 字节 · `033e472519add337d2a020d2a5bc377cc6871db7205d78eca465b77f9fd6a9ef` |
| 内含 system-init | 1,037,928 字节 · `23c857770ef035ebb6ccdd99ecd44cc2cb46f896035616dee1f2785b043bfe73` |
| 内含配置 | `devices/vermeer.toml`（`version = "0.5.1-vermeer.1"`） |
| 底包 | HyperOS OS3.0.307.0.WNKCNXM（Android 16） |
| 原厂 recovery | 104,857,600 字节 · `58e508fe836d9f469e76440329d180a6556ed13ee42eb975a19124e7cc90c987` |
| 上游 | `kirklin/skyward` @ `43ec6da`（v0.5.1）+ 9 个补丁（编号 0001–0010，跳过 0005） |
| Root 资产 | `assets/root/`：`kptools` 248,616 B、`kpimg` 294,384 B、`sukisu-nova.apk` 12,016,450 B（`1202adb835a64d8b3df703da7884a2966f8728c131cffb29fb5f48d31d81ac85`） |

> **本版尚未在真机刷入**。仓库里最近一次真机验证仍然是 `v0.3.1-vermeer.2`（2026-11-20）；本版只做到编译、镜像结构与压缩包内容校验。

发布资产在 [Releases](https://github.com/Remoparrot/skyward-vermeer/releases)；仓库里只有源码、补丁、配置和文档。

### 这一版做了什么

1. **整条线迁到上游 0.5.1**：`upstream.lock` 改为 `commit=43ec6da` / `version=v0.5.1`，`patches/` 换成 9 个新补丁（`0001`–`0010`，无 `0005`），旧的 0.3.1 补丁系列作废；逐条说明见 [`patches/README.md`](../patches/README.md)；
2. **一键 Root（SukiSU Nova + KernelPatch）**：安装页二级界面新增「Root」。recovery 内用 `assets/root/kptools` 给当前槽位的 boot 打 KernelPatch、备份原 boot、生成 superkey，并把 SukiSU Nova 管理器装到 `/data/app`；无损、可移除。用法与风险见 [`08-root.md`](08-root.md)；
3. **浏览器**：主界面「下载」下面新增「浏览器」页，WPE WebKit 运行时**首次使用时下载**（约 52.8 MB，来自 `Remoparrot/skyward-vermeer` 的 `runtime-v1.5.6` release），跑在沙箱 worker 里（uid 99090）；实现说明见 [`browser.md`](browser.md)；
4. **系统更新**：默认按机型读小米官方卡刷包（小米更新服务器接口，失败回退 `mirom.ezbox.idv.tw` 索引），支持自定义下载源（`/data/skyward/update-source.txt`，`/data` 未解密时用 `/cache/skyward/update-source.txt`），下载完成直接进安装；
5. **安装页**：刷入中可以退出页面转到后台继续，屏幕顶部常驻进度条（点击回到对应页面），进度卡下面滚动显示日志（`update_engine` 日志优先），刷入期间禁用关机 / 重启 / 切换系统；
6. **CI**：`release.yml`（tag=`v<version>` 时从零构建并发布 `recovery.img` + 原厂 recovery + `SHA256SUMS`）与 `sync-upstream.yml`（跟随上游新 commit、重生成补丁并开 PR）已按新基线更新，说明见 [`09-ci.md`](09-ci.md)。

---

## 2. 已校验 / 未验证（本版）

### 已校验（都不是真机证据）

| 项 | 结果 | 证据 |
| --- | --- | --- |
| 编译 | ✅ 已校验 | 按 `aarch64-linux-android` 编出 `recovery`，`skyward-system-init` 用 `+crt-static` 静态链接编出 |
| 镜像结构 | ✅ 已校验 | 905 个 newc 条目可解析；`system/bin/recovery`、`skyward/system-init`、`skyward/device.toml`、字体、`skyward/kptools` / `kpimg` / `sukisu-nova.apk` 都在；大小 104,857,600 字节 |
| 镜像哈希 | ✅ 已校验 | 见上表；本机 `sha256sum` 与构建记录一致 |
| 压缩包 / 解包一致性 | ✅ 已校验 | 重新解包 ramdisk 后条目与源目录一致（60,740,278 字节） |
| 补丁与锁 | ✅ 已校验 | `upstream.lock` = `43ec6da` / `v0.5.1`，`patches/` 9 个文件与 `patches/README.md` 一一对应（**未在干净 clone 上重跑 `bootstrap.sh`**） |
| 版本号 | ✅ 已校验 | `devices/vermeer.toml` 的 `[device] version = "0.5.1-vermeer.1"`，构建时经 `SKYWARD_VERSION` 编入 |

### 未验证

| 项 | 状态 | 说明 |
| --- | --- | --- |
| 真机刷入 | ⏳ 未验证 | `fastboot flash recovery_b` 后能否进 recovery、触摸 / `/data` 解密 / user 0 CE 是否照旧，本版都没跑 |
| 一键 Root | ⏳ 镜像级已校验 | 2026-12-02 用本机 K70 原厂 `boot.img`（`D:\dsh-workspace\stock\vermeer-OS3.0.307.0\boot.img`，100,663,296 B，header v4，kernel 47,577,600 B raw ARM64）跑通 `kptools -d/-p/-u`（kpimg 0xe00）：`-d` 读出 kallsyms（Linux 5.15.194-android13），`-p` 得到 100,663,296 B 镜像（kernel 47,873,648 B，AVB footer 保留），`-u` 还原后仅 32 B 差异。**未验证**：写入真机 boot、重启后系统能否起来、管理器安装 |
| 浏览器 | ⏳ 未验证 | 运行时首次下载（52.8 MB）、沙箱 worker（uid 99090）启动、`blit_argb` 上屏、触摸坐标映射都没上机 |
| 系统更新（官方源） | ⏳ 部分离线校验 | 2026-12-02 用与 `official.rs` 相同的解析逻辑对线上 `mirom.ezbox.idv.tw/phone/{vermeer,onyx}/` 实测：大陆稳定版的「卡刷包」块、最新版本/大小/MD5 字段都能解析，选中 bigota 的 `vermeer-ota_full-OS3.0.308.0.WNKCNXM-user-16.0-0534f299eb.zip`（MD5 `0534f299eb014d7f9a14c92bb8454b8b`，7.0G）；官方更新接口 `update.miui.com` 与自定义源仍未实测 |
| 安装页后台刷入 | ⏳ 未验证 | 退出页面后台继续、顶部进度条、滚动日志、刷入期间禁用关机 / 重启 / 切系统，都只在代码层面存在 |
| CI | ❌ 未上线 | 工作流文件已写好但**没有推到 GitHub**（token 缺 `workflow` scope）；GitHub Actions 不会运行，发布靠本机构建 |
| GPU / 渲染质量 | ⏳ 未验证 | 浏览器用软件渲染路径；真机上的帧率与色彩未看 |

---

## 3. 未验证 / 已知限制（沿用）

| 项 | 状态 | 说明 |
| --- | --- | --- |
| 安装系统整包 | ⚠️ | 0.3.1 时代 K70 把 A/B 整包装到另一槽会报错误 7（`kInstallDeviceOpenError`）；0.5.1 上游重写了安装与镜像路径，本版**未复验**，不再断言必现 |
| 备份 / 恢复 | ⚠️ | `[backup] data_skipped = ["extm", "vendor/tzstorage", ...]` 已配；2026-11-20 真机完成一次 18 GB data 备份，恢复未验证 |
| MTP | ⚠️ | `skyward-mtp.rc` 已加，未连接验证 |
| 双系统 | ❌ | A/B 整包装到另一槽即报错误 7（同上）；`/data` 第二系统需要专用 `system.toml` 包，未实测 |
| user 999 | ❌ | 只有 weaver 绑定的 protector，recovery 无 eSE 通道 |
| 换底包 | ⚠️ | 只对 OS3.0.307.0.WNKCNXM 验证；换版本要重验服务路径 / VINTF / WLAN 固件 |
| `setprop ctl.stop recovery` | ❌ | 实测会重启整机，禁止使用 |
| 恢复模式 adb | ⚠️ | root + `ro.adb.secure=0`（打包器按上游设计写入），共享镜像前留意 |
| 发布资产 | ✅ | `v0.5.1-vermeer.1` 已发布；`SHA256SUMS` 已是 0.5.1 条目（`6665f1a6…213ff` / `58e508fe…c987`），资产名 `recovery.img` / `recovery-stock-OS3.0.307.0.WNKCNXM.img` |
| 文档数字 | ✅ | 本版 ramdisk 905 个 cpio 条目（`skyward-pack list`）；内含 `system/bin/recovery` 11,766,176 字节（`033e4725…a9ef`）、`skyward/system-init` 1,037,928 字节（`23c85777…e73`） |

---

## 4. 当前阻塞 / 下一步

0. **真机刷入复验（第一优先）**：`fastboot flash recovery_b out/skyward-v0.5.1-vermeer.1-OS3.0.307.0.WNKCNXM.img` → `fastboot reboot recovery`；回滚仍是 `fastboot flash recovery_b recovery-stock-OS3.0.307.0.WNKCNXM.img`。重点看触摸、`/data` 自动解密、user 0 CE、WLAN、首页读数有没有被 0.5.1 的 UI 重构打坏。
1. **一键 Root 的 boot 路径**：本机已有 K70 原厂 `boot.img`，离线 `kptools -d/-p/-u` 已通过（见 [`08-root.md`](08-root.md) 第 7 节）；剩下真机 `fastboot flash boot` 与重启验证。`init_boot` 仍只走到 `State::Unsupported`。
2. **浏览器**：真机首次下载运行时并核对 `runtime.zst` 的 52,805,378 字节 / `7ebfb25d…`；看沙箱启动、`blit_argb` 上屏、触摸映射与退出回收。
3. **系统更新**：联网验证官方接口（含回退到 mirom 索引）；自定义源两种路径（`/data` 已解密 / 未解密）各试一次。
4. **安装页**：整包刷入时退出页面，确认后台继续、顶部进度条可点回、日志滚动、刷入期间按钮被禁用。
5. **CI**：先在 GitHub 上手动 `workflow_dispatch`（`publish=false`）跑一次 `release.yml`，确认 NDK 下载、`lz4`、`fetch-stock`、`cargo build --workspace` 四步；`sync-upstream.yml` 观察第一次是否直接 no-op（lock 已等于 v0.5.1）。
6. **发布**：0.5.1 已发布（`v0.5.1-vermeer.1`），发版流程见 `agent.md` §6；下个版本按同一流程走。
7. **上游继续演进**：0.5.1 之后的新提交走 `sync-upstream.yml`；补丁重生成后要重跑本机构建与镜像结构校验。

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

完整命令见 [`03-build.md`](03-build.md)；CI 的等价流程见 [`09-ci.md`](09-ci.md) 第 8 节。

---

## 6. 发布检查单

- [x] 镜像大小 104,857,600
- [x] 头部 v4 / kernel 0 / ramdisk 60,740,278
- [x] `system/bin/recovery`、`skyward/system-init`、`skyward/device.toml`、`skyward/MiSansVF.ttf` 存在
- [x] `skyward/kptools`、`skyward/kpimg`、`skyward/sukisu-nova.apk` 在 ramdisk 里（`assets/root/` 的三个资产）
- [x] 镜像 SHA-256 与构建记录一致（`6665f1a6…fb0d`）
- [x] 原厂 recovery 的 sha256 与配置 `[stock] recovery` 一致（`58e508fe…c987`）
- [x] `upstream.lock` = `43ec6da` / `v0.5.1`，`patches/` 9 个补丁与说明一致
- [x] `devices/vermeer.toml` 的 `[device] version = "0.5.1-vermeer.1"`
- [ ] 真机：刷入 / 触摸 / `/data` 解密 / user 0 CE / WLAN / 首页读数（未验证）
- [x] 一键 Root 镜像级离线校验（K70 原厂 `boot.img` 上 `kptools -d/-p/-u` 通过）
- [ ] 一键 Root 真机写入 boot 并重启（未验证）
- [ ] 浏览器运行时下载与沙箱（未验证）
- [ ] 系统更新官方源联网（索引解析已离线核对，接口与设备端未验证）
- [ ] CI 首次真实运行（未验证）
- [x] `SHA256SUMS` 更新到 0.5.1
- [x] Release `v0.5.1-vermeer.1`（已发布）
