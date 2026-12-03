# 会话记录索引

> 每次会话结束必须新增一份 `YYYY-MM-DD-<slug>.md`，包含 [`../../agent.md`](../../agent.md) 第 2 节规定的 7 节，并登记到本表。
> 只追加，不改写历史；发现旧记录有错，在文件末尾加「勘误」。

| 日期 | 标题 | 一句话结论 | 状态 |
| --- | --- | --- | --- |
| 2026-12-03 | [浏览器顶栏重做、中文输入法、网页输入与 Root 模块页](2026-12-03-browser-bar-ime-root-modules.md) | 顶栏按参考图重做并自动隐藏、拼音输入法、网页内输入路由、`/data/adb/modules` 管理页；镜像 `.6` 已构建，**未上机**（K70 构建时离线） | 部分完成 |
| 2026-12-02 | [整条线迁到上游 0.5.1](2026-12-02-upstream-0.5.1.md) | 基线换 `43ec6da`（v0.5.1）、补丁换代成 9 个（0001–0010）、新增一键 Root / WPE 浏览器 / 系统更新；两镜像已构建、校验并随 `v0.5.1-vermeer.1` 发布，**未真机刷入** | 部分完成 |
| 2026-11-20 | [在线更新仓库改到 skyward-vermeer](2026-11-20-vermeer-update-repo.md) | `[update] skyward = "Remoparrot/skyward-vermeer"`，版本升 `v0.3.1-vermeer.2`；镜像已刷入 K70 双 recovery 槽并验证，更新页点按未实测 | 已完成 |
| 2026-11-19 | [Redmi K70（vermeer）移植与首版真机验证](2026-11-19-vermeer-bringup.md) | 搬 onyx 补丁到 vermeer；修 VNDK 库顺序让密钥链起来，`/data` 解密、5 GHz、锁屏、文件管理、版本号都通了；安装/备份/MTP/双系统/KernelSU 未验证 | 部分完成 |
