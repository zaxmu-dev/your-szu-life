# UOOC 独立软件化 —— 交接报告

> 更新：2026-11-16。原任务（UOOC 视频发现 Gate 修复）已暂停；新方向：**把 UOOC 功能从 your-szu-life 抽出，做成一个独立软件**。本文档记录可复用资产、耦合点、候选方案、环境状态、已落盘改动与未决问题，供后续接手。

## 1. 背景与结论摘要

- 原任务：修复 UOOC 课程发现被 600（闯关锁定）提前终止的 bug（P0~P2 方案已审阅）。代码改动已全部落盘在分支 `fix/uooc-gated-discovery`，但 Rust 侧尚未编译/测试验证。
- 用户改主意：不继续修进原 App，而是把 UOOC 功能整体拿出来做一个独立软件。
- 关键结论：`szu-uooc` 是作者刻意按可分离设计的（`src-tauri/crates/szu-uooc/src/lib.rs` 注释：「它与其它学习类模块没有互相依赖，只依赖 `szu-core` 提供的基础设施」）。核心业务代码可以整块搬走，只需替换 8 个 szu-core 基础设施薄片。

## 2. 现有功能全景（独立软件的功能范围候选）

现 your-szu-life 的 UOOC 模块已实现：

1. 课程进度发现与自动标记（章节/小节遍历、视频观看上报 `markVideoLearn`，含本次 Gate 跨序修复）
2. 闯关/测验编排（quiz 编排、试卷解析、答案提交）
3. AI 自动答题（async-openai / rig-core，多 provider 配置）
4. 题库检索（本地 BGE 嵌入 + 共享题库平台）
5. 签到（checkin）
6. 讨论区（discussion，提问/回复解析）
7. 媒体下载（media，m3u8/mp4 直链）
8. WebView 登录（www.uooc.net.cn，含深大统一认证跳转，登录完成抓 cookie）

## 3. 可复用资产清单

### 3.1 Rust：`src-tauri/crates/szu-uooc`（27 个源文件，可整 crate 搬走）

| 模块 | 作用 |
|---|---|
| `uooc/client.rs`（1039 行） | UOOC 全部 HTTP 协议：课程目录、章节/小节、进度、测验列表、讨论区、媒体直链 |
| `uooc/runner.rs` | 刷课流水线：课程发现 → 视频标记完成 → 测验编排（Gate 跨序逻辑在此） |
| `uooc/quiz/`（7 文件） | 试卷 HTML 解析（scraper）、提交协议、AI 答题、题库检索 |
| `uooc/checkin.rs` / `discussion.rs` / `media.rs` / `duration.rs` | 签到、讨论区、媒体下载、时长处理 |
| `uooc/model.rs` / `db.rs` / `migrations.rs` / `persistence.rs` | 数据模型 + SQLite 持久化 |
| `uooc/login.rs` / `session.rs` | WebView 登录与 cookie 会话管理 |
| `uooc/tests.rs` 等 6 个测试文件 | 可一并带走（含本次重写的 Gate 测试） |

### 3.2 前端：`src/uooc`（整目录搬走）

- 组件：`UoocPage.tsx`（1369 行主页面）+ QuizPanel / ExamListPanel / ExamPaperModal / HomeworkListPanel / QuizListPanel / CourseProgressView / AiSettings / UoocQaSettings / BankRebuildModal / PeerEvalModal / RichText / DimmedHtmlText 等 19 个文件，全部带 `.test.tsx`。
- 技术栈：React + `@tanstack/react-router` ^1.170 + `material` 3.2.4 + `@tauri-apps/api` ^2.12.4 + vite-plus。
- 路由挂载：`src/routes/study/uooc.tsx` → `/study/uooc`（tab: courses|tasks|exams|qa|settings），摘出即可。

### 3.3 外部资产

- 题库共享平台：`https://uooc.rinne.in`（写死在 `src/uooc/constants.ts` 的 `DEFAULT_QA_SERVER_URL`），独立软件可继续使用。

## 4. 耦合点与独立化对策

UOOC 只碰了 szu-core 的 8 个薄片（szu-core 其余 120+ 文件：校园网、电费、统一认证域等都不需要）：

| 耦合点 | 作用 | 独立化对策 |
|---|---|---|
| `szu_core::netproxy::client_builder` | 代理支持 | 普通 reqwest + 手动代理配置 |
| `szu_core::platform_tls` | TLS 证书校验 | 直接用 `rustls-platform-verifier` |
| `szu_core::webview_cookies` | **WebView↔HTTP cookie 桥（登录核心）** | 整模块复制，不能省 |
| `szu_core::migrations::db` | SQLite 封装 | rusqlite 直用；UOOC 表结构在自带的 `migrations.rs` |
| `szu_core::storage::SharedCredentialStore` | keyring 加密凭据 | 简化为 keyring 直存 JSON |
| `szu_core::ipc_channel::SubscriberPool` | 事件推送 | Tauri 原生 Channel |
| `szu_core::settings_sync_signal` / `preferences` / `activity` | 多端同步/节流 | 删除或简化 |
| `szu_core::notification` | 系统通知 | 可选保留（tauri-plugin-notification） |

前端耦合（需做最小壳替换）：`../ui`、`../components`（PageShell）、`../shell/TopAppBar`、`../logical-navigation`、`../tauri-channel.ts`、`../ModelDownloadModal` + `../EmbeddingModelSettings`（本地 BGE 嵌入模型，题库向量检索用，**较重，建议砍掉**）。

## 5. 候选路线

- **A. 剪枝式独立化（推荐）**：新仓库 = Tauri 2 壳 + 原样搬 `szu-uooc` + 复制/简化上述 8 个薄片 + 前端搬 `src/uooc` 配最小壳。业务代码几乎不动，工作量集中在替换基础设施（估 2~4 天）。
- **B. 纯后端库 + 自选前端**：`szu-uooc` 改造成不依赖 Tauri 的库（命令层剥离），前端自选。更干净但工作量大，WebView 登录需重想方案。
- **C. 现有仓库瘦身**：删掉其他 crates 与页面只留 UOOC。最快但带历史包袱。

## 6. 环境与工具链状态（重要）

- **VS Build Tools 已装好**：17.14.45+37906.3 @ `D:\VS\BuildTools`；MSVC 14.44.35207（cl/link 就绪）；Windows SDK 10.0.26100.0（Lib ucrt/um + x64 rc.exe 就绪）。
- **Rust**：rustup 装在 `%USERPROFILE%\.cargo\bin`（未写 PATH，每次会话需前置）；已装 stable-msvc（rustc/cargo 1.100.0）与 stable-gnu 两个工具链。
- **Node/pnpm**：node v24.22.1 @ `D:\Tools\nodejs`；pnpm 12.18.0（corepack 启用）。注意：PowerShell 执行策略会拦 `pnpm.ps1`，用 `cmd /c pnpm` 调用。
- **网络**：用户开了 GitHub 加速（Steam++ 监听 443，hosts 指向 127.0.0.1）。git 需 `GIT_SSL_NO_VERIFY=1`（schannel 报 `CRYPT_E_NO_REVOCATION_CHECK 0x80092012`）；cargo 需 `CARGO_NET_GIT_FETCH_WITH_CLI=true`。codeload 实测 ~20KB/s，crates.io ~100KB/s，本机无 cargo 镜像（可配 rsproxy 等加速，见未决问题）。
- **EasyTier 卡点**：唯一 git 依赖（根 Cargo.toml:107 easytier、:124 easytier-core，rev 2abb1676b475947e46c527b57acc5f296cb48482），克隆长时间停滞。仅被 `crates/szu-mesh` 使用（szu-signin→szu-mesh，szu-todos→szu-signin），`szu-uooc` 完全不依赖。
- **临时工作区**：`D:\tmp\szu-test`（485 文件/7MB）= src-tauri 的副本（无 target）。计划：排除 szu-mesh/szu-signin/szu-todos 三个 crate 并删掉根 Cargo.toml:166/170 对应依赖后，直接 `cargo check/test -p szu-uooc`，绕开 EasyTier。
- 磁盘：C: 243GB / D: 122.4GB 可用。

## 7. 已落盘但未验证的改动（Gate 修复，分支 `fix/uooc-gated-discovery`）

基于 c4d6550 创建，7 处改动：

1. `runner.rs` discover()：`Err(Error::Gate) => { gate = true; continue; }`（不再提前 return），结尾返回 gate。
2. `runner.rs` run() 早退分支：把 `gate` 传给 quiz::run；pending 里含非 quiz 视频时传 false 并落回常规流程。
3. `runner.rs` dry_run 判定：补 `|| video_gate`。
4. `quiz/mod.rs` paper-failure：仅被 600 拦时返回 Blocked，其余 Err 保持 AwaitingDecision。
5. `src/uooc/types.ts` isCourseTaskCompleted：过滤 quiz 行 + 用平台 `video.total` 判定。
6. `src/uooc/UoocPage.tsx`：完成计数改用视频行与平台总数。
7. 测试：`tests.rs:706-775` 重写为 Gate 跨序发现用例；`UoocPage.test.tsx` 新增平台总数判定用例。

验证状态：

- 前端：`vp check --no-fmt` 0 error（3 条既有 warning）；`vp test` 1086/1088 通过，2 个失败与改动无关（`src/oj/back-navigation.test.tsx`、`src/uooc/AiSettings.test.tsx` 中文 mojibake/GBK 问题）。
- Rust：**尚未编译/测试**（当时被 EasyTier + 无 MSVC 挡住；现 MSVC 已就绪，EasyTier 仍需绕开，见 §6）。
- 目标 goal-d3e7ff15-c812-4a7d-920a-c7808dcc3724 已 pause。

## 8. 未决问题（需拍板）

1. **形态**：桌面 App（路线 A，最省事）/ 网页 / CLI？
2. **范围**：只刷视频进度，还是全套（签到、测验 AI 答题、题库、讨论区、媒体下载）？
3. **AI 答题**：保留（用户配 AI Key + 题库平台）还是砍掉？
4. **平台**：Windows only 还是跨平台/Android？
5. **发布方式**：开源？闭源？（原仓库已有 publish-pr-to-github 技能）

## 9. 关键代码坐标速查

- `client.rs:735`：`600 => Err(Error::Gate)`；`:985` unit 请求送 `section_id=video.section`；`mark` 路径 `/home/learn/markVideoLearn`（需响应含 `finished`）；`quiz_list` 路径 `/home/task/testList`。
- `login.rs:20-30`：`is_completion_url`（https://www.uooc.net.cn/home… 判定登录完成）。
- `quiz/protocol.rs`：试卷 DOM 解析与富文本转换；`quiz/mod.rs` run() 形参含 `gated: bool`。
- `runner.rs`：discover() 65-175（Gate 修复在 118-126）、run() 173-349。
- 依赖链（独立化需断开的）：`easytier` ← `szu-mesh` ← `szu-signin` ← `szu-todos`；`szu-uooc` 不在这条链上。
- `pnpm-workspace.yaml`：vite 走 `@voidzero-dev/vite-plus-core@1.6.0`（vite-plus 1.6.0 catalog）。
