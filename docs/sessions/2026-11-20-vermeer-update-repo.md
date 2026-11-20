# 在线更新仓库改到 skyward-vermeer（2026-11-20）

状态：已完成
关联版本：v0.3.1-vermeer.1 → v0.3.1-vermeer.2
关联提交：b487f33（`feat(update): 在线更新仓库改到 Remoparrot/skyward-vermeer`）
Release：https://github.com/Remoparrot/skyward-vermeer/releases/tag/v0.3.1-vermeer.2

## 1. TL;DR

把 Skyward 在线更新的 GitHub 仓库显式指到 `Remoparrot/skyward-vermeer`，版本升到 `v0.3.1-vermeer.2` 并重打镜像；镜像已刷入 K70 的 `recovery_a` / `recovery_b`，`dmesg` 与镜像内 `/skyward/device.toml` 都验证通过。

## 2. 对话重点

- 用户要求：「把在线更新的仓库更新到 skyward-vermeer」；
- 背景：`v0.3.1-vermeer.1` 已刷入 K70，`v0.3.1-vermeer.1` 的 Release 也已创建；
- 决定：只改设备配置（`[update] skyward`）+ 版本号，不改 Rust 代码；发 `v0.3.1-vermeer.2`，资产仍是裸 `recovery.img` + 原厂 recovery + `SHA256SUMS`；
- 范围外但被提到：双系统 / A/B 整包装到另一槽的错误 7 本次**未修**，仍按已知问题记录。

## 3. 修复内容

| 文件 | 改了什么 | 为什么 |
| --- | --- | --- |
| `devices/vermeer.toml` | `[device] version = "0.3.1-vermeer.2"`；`[update]` 新增 `skyward = "Remoparrot/skyward-vermeer"` | 更新器读 `/skyward/device.toml` 的 `[update] skyward`；不写就回退到上游默认 `kirklin/skyward` |
| `SHA256SUMS` | 换 .2 镜像的 SHA-256 | 发版资产校验 |
| `README.md` | 版本 / 哈希 / ramdisk / 内含 skyward；在线更新能力与已知限制 | 对外状态同步 |
| `docs/00-status.md` | 版本、哈希、验证表、在线更新行、下一步 | 当前状态同步 |
| `docs/07-changelog.md` | 顶部新增 `v0.3.1-vermeer.2` 一节 | 发版记录 |
| `docs/02/03/04/05/06/08-*.md` | 当前版本的路径 / 版本号 / ramdisk 数字 | 文档与镜像一致 |
| `scripts/build-image.sh` | 默认 `OUT` 改成 .2 镜像名 | 构建默认值跟当前版本 |

没有改 Rust 源码，也没有新增补丁：`skyward` 只是用新的 `SKYWARD_VERSION` 重编，配置由打包器写进 ramdisk 的 `skyward/device.toml`。

## 4. 设计思路

- **为什么放设备配置而不是补丁**：上游代码已经支持 `[update] skyward`（`crates/skyward-config` 的 `Update`，`ui.rs` 里 `cfg.update.skyward`，缺省回退 `kirklin/skyward`）。改配置最符合上游设计，也比在源码里写死仓库名更容易按设备维护。
- **为什么升 .2**：`.1` 已发布，不能覆盖 tag / Release；更新器按 semver 比较，`0.3.1-vermeer.2` 比 `.1` 新，用户以后能收到 `.3` 这样的更新。
- **为什么仍是裸 `recovery.img`**：更新器在 release 资产里**优先**找名为 `recovery.img` 的资产，并取 GitHub API 的 `digest`（sha256）做校验；我们的 Release 正好有这两个条件。旧文档说更新仓库是 onyx，但 `.1` 的配置里其实没有 `skyward` 键，实际会查询上游 `kirklin/skyward`；本次把这个记录纠正并显式写死。
- **代价**：仓库里只有 vermeer 的资产，更新器会拿到 vermeer 的裸镜像；以后如果别的机型也指向这个仓库，需要再加按 codename 的资产命名/过滤。

## 5. 踩过的坑

**现象**：旧文档写「在线更新仍是 onyx 仓库」，但镜像里 `/skyward/device.toml` 的 `[update]` 没有 `skyward` 键。
**根因**：`v0.3.1-vermeer.1` 构建时直接用了没有 `[update] skyward` 的 `devices/vermeer.toml`，代码回退到上游默认 `kirklin/skyward`；文档沿用了 onyx 时期的说法。
**解法**：显式写 `skyward = "Remoparrot/skyward-vermeer"`，并改文档；`v0.3.1-vermeer.2` 起不会再回退。
**如何避免**：每次发版用 `skyward-pack cat <img> skyward/device.toml` 核对实际配置，不只看仓库里的 TOML。

**现象**：构建脚本找不到 `lz4` / `dlltool`。
**根因**：这台机器的 MSYS2 / NDK / lz4 不在默认 PATH。
**解法**：`export ANDROID_NDK=/d/skyward-work/ndk/android-ndk-r29`，`export PATH="/d/skyward-work/tools:$PATH"`，MinGW 用 `/d/msys2/mingw64/bin`。
**如何避免**：按 `docs/03-build.md` 的 env 一次配齐，再跑 `build-phone.sh` / `build-image.sh`。

**现象**：K70 重启显示 “Your device is corrupt. It can't be trusted…”。
**根因**：B 槽 `init_boot_b` 被 KernelSU 补丁改过（能读到 `Hello, KernelSU!` / `kernelsu.ko`），AVB 校验失败，和本次镜像无关。
**解法**：从官方 OS3.0.307.0 全量包里用 Range 只取 8 MB 的原厂 `init_boot`，`fastboot flash init_boot_b` 恢复；根丢失，需要时重新 patch。
**如何避免**：动 `init_boot` 前留原厂备份；出现 corrupt 屏先看 `init_boot` 是否被 root 方案改过。

## 6. 验证与证据

在 `skyward-onyx` 构建树里（同一份上游 + 补丁 0001–0008）用 vermeer 配置构建：

```sh
export ANDROID_NDK=/d/skyward-work/ndk/android-ndk-r29
export PATH="/d/skyward-work/tools:$PATH"
CONFIG=devices/vermeer.toml scripts/build-phone.sh
# 输出：version: 0.3.1-vermeer.2；skyward 9,021,808 字节
CONFIG=devices/vermeer.toml \
  STOCK=stock/vermeer-OS3.0.307.0/recovery.img \
  OUT=out/skyward-v0.3.1-vermeer.2-OS3.0.307.0.WNKCNXM.img \
  scripts/build-image.sh
```

镜像校验：

```
大小：104,857,600 字节
header v4  kernel 0 bytes  ramdisk 48,634,892 bytes
ramdisk 条目：903
SHA-256：939ac15919c39dc702f0c4a1ba9067375654adbd6f6280b77c4318ca499194c3
✓ system/bin/recovery / skyward/system-init / skyward/device.toml / skyward/MiSansVF.ttf
```

镜像内 `system/bin/recovery` 的 sha256 = 构建产物 `cb70f427b250a97fa4dca3519eebf34ccd083824a4c14b396d834b00b1268034`；二进制里能搜到 `0.3.1-vermeer.2`。

真机（K70，2026-11-20）：

```sh
fastboot flash recovery_a out/skyward-v0.3.1-vermeer.2-OS3.0.307.0.WNKCNXM.img
fastboot flash recovery_b out/skyward-v0.3.1-vermeer.2-OS3.0.307.0.WNKCNXM.img
fastboot reboot recovery
```

```
[    5.440255] vermeer 0.3.1-vermeer.2 recovery up, misc command "boot-recovery" args [], asking for Menu
```

镜像内配置：

```toml
[update]
server = "https://update.miui.com/updates/miotaV3.php"
skyward = "Remoparrot/skyward-vermeer"
```

**未验证**：在线更新页面的实际点按、下载 `recovery.img` 与回刷 recovery 分区；界面实测留到下一次发版（`.3`）时做。

Release `v0.3.1-vermeer.2` 已创建，资产 `recovery.img`（`939ac159…`）、`recovery-stock-OS3.0.307.0.WNKCNXM.img`、`SHA256SUMS`；GitHub 资产 `digest` 与本地 SHA-256 一致。

## 7. 未完成 / 下一步 / 风险

- 更新器与 Release 的端到端：在 Skyward 的「Skyward 更新」页点检查，确认查询的是 `Remoparrot/skyward-vermeer`（正确仓库下 `.2` 会显示「已是最新版本」；若还显示「新版本 0.3.1」说明仍在查上游）；
- 双系统 / A/B 整包装到另一槽的错误 7 仍未修（根因与可用的手动方案见 `docs/06-pitfalls.md` / 后续单独版本）；
- 以后发 `.3` 时注意：tag 必须 semver 可比（`v0.3.1-vermeer.3`），Release 必须带裸 `recovery.img`，GitHub 资产要有 `digest`，否则更新器会拒绝；
- 更新仓库只放 vermeer 资产，别把 onyx / 其他机型镜像放进来。
