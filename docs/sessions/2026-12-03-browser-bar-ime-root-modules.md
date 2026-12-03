# 2026-12-03 浏览器顶栏重做、中文输入法、网页输入与 Root 模块页（v0.5.1-vermeer.6）

## 1. TL;DR

- 用户在 K70 上刷了 `.5` 后提了五件事：浏览器太卡、顶栏样式和他发的参考图不一样、要中文输入法、网页里点搜索框打字会跑到地址栏、Root 模块管理不见了。
- 本轮把前四件和第五件都做进了 `tmp/synctest`：顶栏按参考图重做（浅灰通栏 + 六个白色方块按钮 + 灰地址栏）、手指落页面即收栏、拼音输入法与候选条、网页内输入直接发给引擎、新的 `/data/adb/modules` 管理页；顺手把每帧分配的 9 MB 和 33 ms 上屏节流改成复用缓冲 + 16 ms。
- 产物：`out/skyward-v0.5.1-vermeer.6-OS3.0.307.0.WNKCNXM.img`（104,857,600 B，SHA-256 `0d60a70e…332e`）。**没有真机证据**：构建时 K70 已经离线。

## 2. 对话重点

- 用户原话（m06944）：「浏览器还是太卡了，顶栏的样式和我发的不一样，加一个中文输入法，在网页内点搜索输入的会到顶部的地址栏，root模块管理还是没有」。
- 关于 Root 模块，用户补充（m07011）：「root模块在data/adb了，我这台机子没安装模块，root模块管理功能在之前的版本就有了，直接搬」——所以本轮把 0.3.1 的 UI 页面搬回来，并补上 runtime 侧真正的读写实现（0.3.1 的补丁里只有 UI，没有读写）。
- 参考图是用户在 12-02 20:52 发的 `20261202-205258-cd8b7f.jpg`（1080x2400）：手机浏览器顶栏的样式基准。

## 3. 修复内容

| 文件 | 改动 |
| --- | --- |
| `crates/skyward-ui/src/pages.rs` | `web()` 整页重写：浅灰通栏 + 六个方块按钮 + 灰色地址栏 + 下载面板 + 候选条；`root_modules()` 新页面；`advanced()` 加入口 |
| `crates/skyward-ui/src/widgets.rs` | `WebMark` 与 `web_mark()`（×、‹、›、刷新、下载、键盘全部向量绘制）；`Cap::Ime`；`keyboard_with(…, ime)` |
| `crates/skyward-ui/src/app/web.rs` | `WebFocus`、`focus/fresh/downloads_open/ime/ime_text`、`WebOut::Key`、`web_address()`、`web_page_key()`、`ime_candidates()` |
| `crates/skyward-ui/src/app/act.rs` | Web 页的按键分流（地址栏 / 网页 / 拼音）、`WebDownloads`、`ImePick` |
| `crates/skyward-ui/src/app/input.rs` | `Drag::Web` 记录位移；手指落页面即收栏、地址栏失焦 |
| `crates/skyward-ui/src/app/root_modules.rs` | 新：`RootModule`、`set_root_modules` |
| `crates/skyward-ui/src/pinyin.rs` | 新：408 音节 / 12,988 字的拼音表 + `lookup` |
| `crates/skyward/src/root_modules.rs` | 新：读 `/data/adb/modules`、写入/删除 `disable` |
| `crates/skyward/src/ui.rs` | 接入 `ReadRootModules`/`ToggleRootModule`；帧缓冲复用；16 ms 节流；每 2 s 的时序日志 |
| `crates/skyward/src/browser.rs` | 帧尺寸与 `Out::Key` 的接线（`browser_out` 新分支） |

## 4. 设计思路

- **顶栏**：参考图里按钮是六个独立的白色圆角方块、底槽是浅灰；原来的实现是「一条白胶囊里放文字字形」，观感差得远。新实现把状态栏和工具条铺成同一种浅灰，按钮用 `Card`（白）配 `Search`（229 灰）的地址栏，图标用 Canvas 基本图元画，避免再为图标字体准备全部字形。
- **自动隐藏**：`Frame::hit` 是倒序遍历，所以「整幅画面」的命中最早 push，保证按钮与热区优先；收栏动作放在 `input.rs` 的按下分支里，因为 `Action::WebTouch` 在旧代码里根本不会派发。
- **输入法**：不做联网/远程词库，直接把「拼音音节 → 常用字」按 jieba 词频排序嵌进二进制（46 KB）。候选条画在键盘上方而不是系统输入法面板，因为 recovery 里没有 InputMethodManager。
- **网页内输入**：引擎本来就通过 `Event::Keyboard` 报告「页面上有输入框获得了焦点」，旧代码把这个事件当成「打开地址栏键盘」；现在按焦点分流：页面焦点 → `Out::Key`，地址栏焦点 → 本地字符串。
- **Root 模块**：KernelSU / Magisk / APatch 都用「目录里有没有 `disable`」表示停用，所以读写就是建/删一个空文件；`/data` 没解密时页面先提示，不去碰文件系统。

## 5. 踩过的坑

- `Frame::hit` 倒序：下载面板的「取消」被整幅画面的 `WebTouch` 吞掉；改成画面命中先 push。
- `‹`/`›` 画反：`dir = if Back { -1 }` 与 0.3.1 的字形方向相反，改为 `if Back { 1 }`。
- 拼音表第一版全排序错误：`readings` 用 int 码位做键，我写成 `if ch in readings`；jieba 词频在第二列而不是第三列。两处修好才有 12,988 字的合理顺序。
- 手动在 recovery 里再起一个 `recovery ui` 会和常驻服务抢 DRM/KMS，设备随后从 USB 上彻底消失——这是本轮最贵的教训，后续一律只用常驻服务 + `sendevent` 注入。
- 浏览器帧每帧 `to_vec()` 9 MB、33 ms 节流叠加 present 的 18 MB 拷贝，是「卡」的主要来源之一。

## 6. 验证与证据

| 项 | 结果 |
| --- | --- |
| 编译 | `cargo check -p skyward-ui -p skyward --target aarch64-linux-android` 通过 |
| 单测 | `cargo test -p skyward-ui`（宿主）通过（13:43，含长按清空与输入法分支） |
| 补丁重放 | 干净 `43ec6da` worktree 按序应用 9 个补丁，与工作树 14,721 个文件逐个比哈希：`different 0` |
| 镜像结构 | `skyward-pack cat` 可读出 `system/bin/recovery`（11,906,720 B）、`skyward/system-init`、`skyward/device.toml`（版本 `.6`） |
| 镜像哈希 | 见 changelog；`sha256sum` 与本记录一致 |
| 真机 | ❌ 无：K70 在刷入测试镜像后离线，onyx 无设备 |

## 7. 未完成 / 下一步 / 风险

- **全部 UI 改动未上机**：顶栏观感、候选条位置、网页内打字是否真的进输入框、Root 模块开关是否被 KernelSU 认，都要等能上机的机器逐项过。
- 设备离线原因未定：刷入 `bar6` 后在 recovery 里手动起第二个 UI，随后 USB 完全消失；下次上机先确认是关机、还是 KMS 抢主引发硬挂。
- 浏览器卡顿只做了结构性优化（复用缓冲、16 ms 节流），真正的帧率要看设备日志里的 `frames … draw … ms, present … ms` 与 `web fps` 两个数字。
- 拼音表只有单字，没有词组与联想；候选条宽度按 8 个候选截断。
