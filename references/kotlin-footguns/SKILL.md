---
name: kotlin-footguns
description: "Kotlin / Compose / Compose-Multiplatform / Android 的 228 条踩坑目录（maxrave-dev/kotlin-footguns，GPL-3.0）。写或改 Kotlin·Compose 代码、审 Kotlin diff、遇到「编译过但行为诡异 / 只在低端机炸」的 Kotlin 问题时，先读本入口，按路由打开对应 area 原文条目；合入前跑 footgun-scan 扫 diff。纯文档、纯数据、非 Kotlin/Compose 改动不必用。"
license: GPL-3.0
---

# Kotlin Footguns（Kotlin/Compose 踩坑目录）

上游 `maxrave-dev/kotlin-footguns`：area 索引技能 + 每坑一 markdown，按需打开，不全量加载。

## 硬规则
1. 命中即读原文：先 `Read skills/<area>/SKILL.md` 索引，再 `Read skills/<area>/references/<trap>.md`；不许凭条目名猜内容。
2. 扫描只给形状不给结论：`scan.py` 的 `likely` 命中必须回 trap 原文核对例外条件才能定性。
3. 项目铁律优先：禁本地编译、只走云端 CI、进度只报 HEAD sha + CI 绿红。

## 提交前扫描
```bash
python3 /home/user/.doubao/agent_mode/workspace/.user_skills/kotlin-footguns/skills/footgun-scan/scripts/scan.py --base <BASE_SHA>
```
- 默认只看工作区/索引相对 HEAD 的新增行；分支用 `--base`；全量审计用 `--all <path>`（吵，只在指定路径跑）。
- 命中会给出 `-> 陷阱文件`，按路径打开判断；加 `--fail` 时任何 `likely` 命中退 1，可当合入门禁。
- 注意：`--base` 只适合「工作树 HEAD 就是分支头」的干净 worktree；若当前工作树的 HEAD 是无关快照，diff 会扫全仓并极慢，改用 `--base` 指向与 HEAD 相邻的 sha，或直接在子代理自己的 worktree 里跑。

## 路由表（在做什么 → area）
- Compose 屏幕：导航、自适应、Insets、Pager、顶栏、Sheet、列表拖拽/多选、滑杆、输入框、设置页、一次性副作用 → `compose-screens-footguns`（32）
- 视觉：主题与色 token、插画配色、渐变/蒙层、微光、玻璃与粒子、动画、图片加载、图表与百分比 → `compose-visuals-footguns`（36）
- 数据层：迁移、NOT IN 与 NULL、LIKE 转义、删除顺序、本地时区分桶、导入、缓存、分页 → `data-layer-footguns`（26）
- 构建与桌面：JNA、打包、内存、签名、R8、深链、Gradle 与 CI 发布 → `desktop-and-build-footguns`（24）
- 工程方法：先跑判定性实验、从底往上读构建日志、「空实际值=没写」、删功能前先查共享句柄、批判性读提交历史 → `engineering-method-footguns`（9）
- 多模块架构：模块切分、expect/actual、Koin/ViewModel 作用域、分层、version catalog、重载擦除 → `kmp-architecture-footguns`（25）
- 音频：crossfade、音频焦点、淡入淡出、响度、DSP、队列与随机、进度恢复、Service 生命周期 → `media-playback-footguns`（33）
- 网络：Ktor client、防御性解析、假 OK、鉴权回调、退避重试、下载、WebSocket、时钟同步 → `remote-api-footguns`（17）
- 状态与后台：StateFlow 合流、flatMapLatest、Job 生命周期、ViewModel 基类、WorkManager、备份、崩溃上报、Glance → `state-and-background-footguns`（23）
- WebView：低内存机型启动卡死、渲染进程被杀带崩宿主、AndroidView 生命周期与 Cookie → `webview-footguns`（3）
- 扫 diff → `footgun-scan`

## 与既有门的分工
- `scratch/precheck2.py`：非代码/空 diff 初筛。
- `docs/tools/kotlin_sanity.py`：三类编译级错（包名、非 Composable 上下文、Compose 作用域）。
- 本技能 `footgun-scan`：语义级形状（尾随 lambda 绑错参数、可空赋非空、StateFlow 合流、Insets 叠加等）。
- 三道一起进了 `docs/tools/presubmit.sh`（2026-12-14 起：Kotlin diff 进 main 前 presubmit 必须绿）。
