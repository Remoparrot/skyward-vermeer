# 补丁

> 上游：[kirklin/skyward](https://github.com/kirklin/skyward) @ `bd34c05`（v0.3.1）。
> `scripts/bootstrap.sh` 克隆上游、检出 `bd34c05`，按序号应用本目录的补丁。

| 补丁 | 改了什么 | 为什么 |
| --- | --- | --- |
| `0001-windows-host-build.patch` | 固定 `x86_64-pc-windows-gnu` 宿主工具链；`dlltool`/临时文件放仓库 `tmp/` | Windows 上 msvc 缺 `link.exe`，`%TEMP%` 不可写 |
| `0002-ce-fallback.patch` | weaver 不可用时回退到 gatekeeper 绑定的第二份 protector | recovery 没有 eSE 通道；user 0 的 CE 用锁屏密码解开 |
| `0003-config-wlan-haptics.patch` | `[wlan] preload`、国家码、PMF / SAE、`qcom-hv-haptics`、库路径字段 | 5 GHz、振动、AIDL supplicant |
| `0004-updates-downloads.patch` | 在线更新优先裸 `recovery.img`；512 连接并行分段下载 | 更新/下载速度与兼容性 |
| `0005-ui.patch` | 锁屏、模糊快照、双击亮屏、解密页、倒计时、下载页、关于页等 | onyx/vermeer 的 UI 需求 |
| `0006-version.patch` | Cargo 包版本改为 `0.3.1-vermeer.1` | 包元数据与项目版本一致（显示版本另由配置决定） |
| `0007-install-payload-progress-and-recovery-write.patch` | 安装进度按 payload 区间计数；整包刷完把 Skyward 写回目标槽位 recovery | 进度 100% 卡住、刷完丢 recovery |
| `0008-libraries-version-files.patch` | vendor/odm 程序的 VNDK 库排到安装系统库之前；`[device] version`；`SKYWARD_VERSION`；文件管理放首页设备卡片 | qseecomd 的 `libdmabufheap.so`；按设备显示版本；入口位置 |

## 应用顺序

`0001` → `0008`，不能乱序：`0003` 改过 `skyward-config`，`0006` 改版本，`0008` 改的是它们之后的文件。

## 生成 / 修改补丁

```sh
rm -rf vendor/skyward && scripts/bootstrap.sh   # 确认补丁从零可应用
# 在 vendor/skyward 里改完后：
git -C vendor/skyward diff > patches/NNNN-<slug>.patch
```

**不要**直接改 `vendor/skyward/` 后不落补丁——`vendor/` 不进 git，下次 bootstrap 就丢。

## 上游演进

v0.3.1 之后 main 上有几个未发版的提交（例如重写库查找路径的 #52）。同步上游时先读那些提交，可能直接取代 `0008` 的库顺序改动；取代后更新本表和 `docs/02-architecture.md`。
