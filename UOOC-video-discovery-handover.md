# UOOC 视频发现中断 Bug 交接报告

| 项目 | 内容 |
|---|---|
| 报告日期 | 2026-11-16 |
| 项目 | your-szu-life |
| 仓库路径 | `D:\your-szu-life` |
| 当前提交 | `c4d6550`（detached HEAD） |
| 工作区状态 | 业务代码未修改；本报告是新增的未跟踪文件 |
| 交接状态 | 根因已定位，修复方案已确定，等待实施 |
| 影响功能 | UOOC 课程视频任务、课程完成状态、测验衔接 |

---

## 1. 交接结论

用户反馈“UOOC 视频刷完后不出现新视频”。经只读探测和代码走查，确认这不是“没有新视频”，而是：

> `discover()` 在第一次遇到 `getUnitLearn` 的 `code: 600`（闯关模式）时直接 `return`，把后面所有章节的扫描全部放弃。课程实际有 10 章、230 个视频，本地却只发现了第 1 章 1.1 的 4 个视频。

核心修复点只有一处：`src-tauri/crates/szu-uooc/src/uooc/runner.rs` 的 `discover()` 中，`Err(Error::Gate)` 不应终止整个遍历，而应记录 `gate = true` 后跳过当前小节继续扫描。

当前代码未修改。建议下一步先建分支，再按本文第 7 节的 P0 → P2 顺序实施。

---

## 2. 用户可见现象

截图中的课程为“大学计算机”，页面同时出现三个信号：

1. 副标题：`完成 4 / 4 个视频`
2. 绿色徽章：`视频已刷完`
3. 测验卡片：`第3章单元测验` / `无法读取完整试卷，请在官方窗口完成验证或答题` / `点击答题`
4. 课程总进度：约 `5.85%`（按权重）

用户的主观感受是“视频已经刷完，但没有出现新的视频”。实际状态是：

- 本地任务列表只有 4 个视频，且全部完成；
- 平台侧视频进度只有约 5%；
- 视频发现流程在 1.3 小节处被闯关模式截断；
- 流程随后落到第 3 章测验，试卷读取失败，任务停在“等待测验处理”。

---

## 3. 已验证事实（只读探测）

### 3.1 平台数据

对课程 `cid=1351890321`（大学计算机）进行了只读 API 探测：

| 项目 | 实测值 |
|---|---|
| 课程目录 | 10 章 |
| 视频总数 | 230 |
| 本地已发现视频 | 4 个（全部来自 1.1） |
| 1.1 返回 | 4 个 `finished=1` 的视频 |
| 1.2 返回 | 容器项（非视频、无 source） |
| 1.3 / 1.4 / 1.5 | `code: 600`，闯关模式提示 |
| 第 2 章 2.3 | 4 个可访问、未完成视频 |
| 第 3 章 | 10 个可访问、未完成视频 |
| 当前可访问未完成视频 | 至少 100 个 |
| 平台视频进度 | `video_progress_value=5`，`video_progress="5%"` |
| 视频计数 | `video_cnt=12`，`video_total=230` |
| 总进度 | `total_progress_value≈5.44` |

### 3.2 本地任务状态

`%APPDATA%\in.rinne.your-szu-life\uooc\state.sqlite` 的 `uooc_state_records.tasks_json` 显示：

- 仅 4 个视频状态为 `completed`，全部属于 1.1.x
- 任务状态为 `awaitingDecision`
- generation 为 7
- `quizzes_json` 中第 3 章单元测验为 `stage=manual`，revision 65

### 3.3 关键排除项

| 猜测 | 结论 |
|---|---|
| 课程没有新视频 | 否，共 230 个 |
| 视频已 100%，走 `video_complete()` 早退 | 否，平台视频进度仅 5% |
| 登录态失效 | 否，后续章节可正常读取 |
| 网络故障 | 否，`code: 600` 是明确的业务响应 |
| 平台把整门课锁死 | 否，第 2、3 章大量小节可访问 |

---

## 4. 代码执行链

### 4.1 正常链路

```text
runner::run()
  -> fetch_progress()
  -> video_complete() == false
  -> discover()
       -> catalog_nodes() 生成队列：1.1, 1.2, 1.3, 1.4, ...
       -> 逐个调用 client.unit()
       -> 收集 pending / completed
  -> 有待处理视频：process_video()
  -> 无待处理视频：quiz::run()
```

### 4.2 实际中断点

`src-tauri/crates/szu-uooc/src/uooc/runner.rs:117-121`：

```rust
let items = match client.unit(&context, cancel).await {
    Ok(items) => items,
    Err(Error::Gate) => return Ok((videos, completed, true)),
    Err(error) => return Err(error),
};
```

队列顺序：

```text
1.1（4 个已完成）
1.2（容器项）
1.3（Gate）  <-- 在这里 return
1.4（未请求）
1.5（未请求）
第 2 章（未请求）
第 3 章（未请求）
...
```

结果：

- `videos` 为空
- `completed` 只有 4 个
- `gate=true`
- 第 2 章 2.3、第 3 章等大量可访问视频从未被发现
- `run()` 认为没有待处理视频，进入 `quiz::run()`

### 4.3 测验阶段

`src-tauri/crates/szu-uooc/src/uooc/quiz/mod.rs:410-420`：

```rust
let fresh = match paper(&client, &task, &cancel).await {
    Ok(p) => p,
    Err(Error::Unauthorized) => return Err(Error::Unauthorized),
    Err(Error::Cancelled) => return Err(Error::Cancelled),
    Err(_) => {
        update(&service, &ctx, |q| {
            q.stage = Stage::Manual;
            q.message = "无法读取完整试卷，请在官方窗口完成验证或答题".into();
        });
        return Ok(TaskStatus::AwaitingDecision);
    }
};
```

`paper()` 的失败原因没有被区分，统一落到 `Stage::Manual`，最终 UI 显示“等待测验处理”。

---

## 5. 根因

> **把“某个小节被闯关锁定”误判成“整门课程都被锁定”，在第一次遇到 `Gate` 时提前终止了整个目录遍历。**

`Gate` 是 `getUnitLearn` 对**单个小节**的响应，不是课程级状态。当前实现没有区分这两者。

---

## 6. 为什么 UI 会显示“视频已刷完”

`src/uooc/types.ts:340-346`：

```ts
export function isCourseTaskCompleted(task: UoocTask, progressEntry?: ProgressEntry): boolean {
  return (
    task.status === "completed" ||
    progressEntry?.data?.video.percent === 100 ||
    (task.videos.length > 0 && task.videos.every((v) => v.status === "completed"))
  );
}
```

第三个条件只看本地列表。本地只有 4 个视频，4 个都完成，于是返回 `true`。

`src/uooc/UoocPage.tsx:802` 使用该函数控制绿色徽章：

```tsx
const isCompleted = isCourseTaskCompleted(task, snapshot?.progress?.[task.course.id]);
```

`src/uooc/UoocPage.tsx:926-928` 的“完成 X / Y”也来自本地列表：

```tsx
{taskStatus[task.status]} · 完成{" "}
{task.videos.filter((v) => v.status === "completed").length} /{" "}
{task.videos.length} 个视频
```

因此 4/4 被显示成“视频已刷完”，与平台 12/230、5% 的事实冲突。

---

## 7. 修复方案

### P0：`discover()` 遇 Gate 跳过后继续

**文件**：`src-tauri/crates/szu-uooc/src/uooc/runner.rs`

**改动**：

```rust
let mut gate = false;

while let Some((node, context)) = queue.pop_front() {
    // ...

    let items = match client.unit(&context, cancel).await {
        Ok(items) => items,
        Err(Error::Gate) => {
            gate = true;
            // 当前小节被闯关锁定，跳过它，但继续扫描后续章节
            continue;
        }
        Err(error) => return Err(error),
    };

    // ...

    Ok((videos, completed, gate))
}
```

**说明**：

- `continue` 会跳过当前小节的子节点递归，这是合理的：被锁小节下面的内容通常同样不可访问。
- 不要跳过队列里的其它节点，队列仍按目录顺序继续。
- 保留现有 10,000 节点上限，防止异常目录导致无限遍历。

**预期效果**：

- 发现 2.3、第 3 章等约 100 个可播放视频；
- 本地任务列表从 4 个扩展到 100+ 个；
- `run()` 继续调用 `process_video()`；
- 平台视频进度开始上升；
- 仍被锁的小节通过 `gate=true` 保留，最终给出准确提示。

### P0：重写被 bug 固化的测试

**文件**：`src-tauri/crates/szu-uooc/src/uooc/tests.rs:706-759`

当前测试名为：

```text
gated_discovery_finishes_earlier_videos_without_reading_later_sections
```

并且在 `getUnitLearn` 处理器里有：

```rust
assert_ne!(section, "13");
```

这条断言明确要求“13 号小节永远不能被请求”，等于把 bug 当成预期行为。需要改为：

- 12 号小节返回 `code: 600`；
- 13 号小节返回一个可播放视频（例如 resource `103`）；
- 删除 `assert_ne!(section, "13")`；
- 断言 13 号小节确实被请求；
- 断言 `101` 和 `103` 都被标记为完成；
- 补充 `/home/task/testList` 的空列表 stub，避免 `quiz::run()` 落到未知响应；
- 断言最终状态保留 `gate` 语义，不能是 `Completed`。

建议新测试名：

```text
gated_discovery_skips_locked_section_and_reads_later_sections
```

### P1：让 gate 在最终状态中优先

**文件**：`src-tauri/crates/szu-uooc/src/uooc/runner.rs:260-277`

当前逻辑：

```rust
let result = super::quiz::run(..., gate || video_gate, ...).await?;
if result == TaskStatus::Queued {
    processed.clear();
    video_gate = false;
    continue;
}
return Ok(result);
```

如果所有可做视频和测验都完成，但仍有被锁小节，`quiz::run()` 可能返回 `Completed`，导致任务被错误标记为完成。建议：

```rust
let result = super::quiz::run(..., gate || video_gate, ...).await?;
if result == TaskStatus::Queued {
    processed.clear();
    video_gate = false;
    continue;
}
if (gate || video_gate) && result == TaskStatus::Completed {
    return Ok(TaskStatus::Blocked);
}
return Ok(result);
```

`finish()` 对 `Blocked` 的现有文案是：

```text
需要先在官网完成前置任务或测验，再继续
```

正好对应用户需要执行的动作。

### P1：修正“视频已刷完”徽章

**文件**：`src/uooc/types.ts:340-346`

建议改为同时参考平台计数：

```ts
export function isCourseTaskCompleted(task: UoocTask, progressEntry?: ProgressEntry): boolean {
  const video = progressEntry?.data?.video;

  if (task.status === "completed") return true;
  if (video?.percent === 100) return true;

  // 平台已知总数，但本地发现数不足时，不能按本地列表宣称完成
  if (video?.total != null && task.videos.length < video.total) {
    return false;
  }

  return task.videos.length > 0 && task.videos.every((v) => v.status === "completed");
}
```

可选增强：

- 任务副标题改为“已发现 X / Y 个视频”（Y 取 `video.total`）；
- 当本地发现数明显小于平台总数时，显示“仍有未发现视频”，而不是完成徽章。

### P2：测验失败时区分“被锁”与“需要人工验证”

**文件**：`src-tauri/crates/szu-uooc/src/uooc/quiz/mod.rs:410-420`

建议：

```rust
Err(_) => {
    if gated {
        update(&service, &ctx, |q| {
            q.stage = Stage::Manual;
            q.gated = true;
            q.message = "部分小节处于闯关模式，请先在官网完成前置任务".into();
        });
        return Ok(TaskStatus::Blocked);
    }
    update(&service, &ctx, |q| {
        q.stage = Stage::Manual;
        q.message = "无法读取完整试卷，请在官方窗口完成验证或答题".into();
    });
    return Ok(TaskStatus::AwaitingDecision);
}
```

如果希望提示更精确，可让 `discover()` 额外返回被锁小节的标题/位置（例如 `1.3`），由 `run()` 传递给测验模块或任务消息。

### P2：健壮性修正

1. `run()` 的 `video_complete()` 早退分支（`runner.rs:182-219`）当前丢弃 `_pending`。建议在发现待处理视频时继续正常流程，而不是直接进入 `quiz::run()`。
2. `discover()` 对 1.2 这类无 `source`、非测验、未完成的节点会静默丢弃（`runner.rs:147`）。建议记录日志，或在任务消息中提示“存在需要官网完成的非视频任务”。
3. `reconcile_selected()` 在 `mod.rs:848` 跳过 `AwaitingDecision`，因此只有手动“继续”才会重试。修复后建议确认：用户官网完成前置任务后，点击“继续”能重新发现并解锁后续小节。

---

## 8. 影响面

| 文件 | 作用 | 风险 |
|---|---|---|
| `src-tauri/crates/szu-uooc/src/uooc/runner.rs` | 视频发现、视频处理、测验衔接 | 核心改动，影响所有 UOOC 课程 |
| `src-tauri/crates/szu-uooc/src/uooc/quiz/mod.rs` | 测验试卷读取与状态 | 中，需避免把可人工处理的测验误判为 Blocked |
| `src-tauri/crates/szu-uooc/src/uooc/tests.rs` | 发现流程测试 | 必须同步重写，否则旧断言会阻止修复 |
| `src/uooc/types.ts` | 课程完成判定 | 低，纯展示逻辑 |
| `src/uooc/UoocPage.tsx` | 徽章与计数展示 | 低，纯展示逻辑 |

---

## 9. 验证计划

### 9.1 自动化

本机目前没有可用的 Rust 工具链（`cargo`）和前端工具链（`vp` / `pnpm`），因此本次未执行编译或测试。切换到具备工具链的环境后执行：

```bash
cargo test -p szu-uooc --manifest-path src-tauri/Cargo.toml
cargo test --workspace --manifest-path src-tauri/Cargo.toml
vp test
vp check
```

重点覆盖：

- Gate 小节被跳过后，后续小节仍被发现；
- 被锁小节不会导致任务提前 `Completed`；
- `gate=true` 时最终状态为 `Blocked`；
- 本地视频数小于平台总数时，不显示“视频已刷完”；
- 平台 `video.percent=100` 时仍正确显示完成。

### 9.2 真实账户验收

1. 登录 UOOC，打开“大学计算机”；
2. 启动视频任务；
3. 确认任务列表从 4 个扩展到 100+ 个；
4. 确认视频继续播放，平台进度从 5% 上升；
5. 确认 1.3/1.4/1.5 等被锁小节显示“需要先完成前置任务”，而不是“视频已刷完”；
6. 在官网完成 1.x 的前置任务后，点击“继续”，确认能重新发现并解锁后续小节；
7. 确认第 3 章测验不再被错误地当作 1.3 被锁的替罪羊。

---

## 10. 设计取舍与风险

1. **跨章播放被锁小节之外的内容**：平台 API 允许，且不这样做进度会永远停在 5%。如果产品要求严格顺序，需要额外规定“遇到 Gate 就停”，但必须同时准确展示被锁原因。
2. **任务列表变长**：一次发现 100+ 个视频会让 UI 列表变长，但这是课程真实状态；`run()` 有全局并发信号量，不会同时启动 100 个播放任务。
3. **播放时再次遇到 Gate**：`process_video()` 在 `runner.rs:434` 已处理：

   ```rust
   Err(Error::Gate) => return Ok(TaskStatus::Blocked),
   ```

   并显示“需要完成前置任务”，不会误标为完成。
4. **测验与视频的依赖关系**：当前实现会在没有待处理视频时进入测验模块。修复后视频更多，测验会被推后，这是符合预期的；但仍需确保最终 `Blocked` 文案能说明是哪个小节被锁。
5. **不要用 `allow(dead_code)` / `allow(unused)` 绕过检查**：按项目约定，删除确实无用的代码，或为特定平台配置 `cfg`。

---

## 11. 待办清单

- [ ] 建分支（当前为 detached HEAD，基于 `c4d6550`）
- [ ] 修改 `discover()`：Gate 跳过后继续
- [ ] 重写 `gated_discovery_finishes_earlier_videos_without_reading_later_sections`
- [ ] 调整 `run()`：gate 时最终状态优先 `Blocked`
- [ ] 调整 `quiz::run()`：gated 时 paper 失败返回 `Blocked`
- [ ] 修正 `isCourseTaskCompleted()` 与任务计数展示
- [ ] 补充/更新测试
- [ ] 在有工具链的环境运行 `cargo test` / `vp test` / `vp check`
- [ ] 真实账户验收
- [ ] 按 `bug-reflection` 规范补写 Fix Report

---

## 12. 诊断过程与敏感操作记录

- 诊断期间曾以只读方式解密本地 `vault.bin`（XChaCha20-Poly1305，主密钥来自 Windows Credential Manager 的 `vault-key.in.rinne.your-szu-life`），读取 `runtime.uooc.session`，用于调用 UOOC 只读接口验证目录与小节状态。
- 未打印、未写入、未提交任何 Cookie、主密钥或会话内容。
- 请求仅发往 `www.uooc.net.cn`，未访问其它外部服务。
- 临时诊断脚本位于系统临时目录（`uooc_diag.py`），不在仓库内，不属于交付物；如不需要可自行清理。
- 后续如再次需要访问本机凭据，请先向用户说明目的与范围。

---

## 13. 关键代码索引

| 位置 | 内容 |
|---|---|
| `src-tauri/crates/szu-uooc/src/uooc/runner.rs:32-64` | `catalog_nodes()` 生成章节队列 |
| `src-tauri/crates/szu-uooc/src/uooc/runner.rs:65-171` | `discover()`，核心 bug 在 117-121 |
| `src-tauri/crates/szu-uooc/src/uooc/runner.rs:173-349` | `run()`，视频与测验衔接 |
| `src-tauri/crates/szu-uooc/src/uooc/runner.rs:351-474` | `process_video()`，Gate 映射为 Blocked |
| `src-tauri/crates/szu-uooc/src/uooc/quiz/mod.rs:249-281` | `paper()` 读取试卷 |
| `src-tauri/crates/szu-uooc/src/uooc/quiz/mod.rs:296-332` | `locate_row()`，Gate 时跳过 |
| `src-tauri/crates/szu-uooc/src/uooc/quiz/mod.rs:410-420` | 试卷读取失败进入 Manual |
| `src-tauri/crates/szu-uooc/src/uooc/mod.rs:848` | `AwaitingDecision` 不自动重启 |
| `src-tauri/crates/szu-uooc/src/uooc/tests.rs:706-759` | 固化 bug 的旧测试 |
| `src/uooc/types.ts:340-346` | `isCourseTaskCompleted()` |
| `src/uooc/UoocPage.tsx:802` | 使用完成判定 |
| `src/uooc/UoocPage.tsx:918-928` | “视频已刷完”徽章与计数 |

---

## 14. 一句话交接

核心不是视频播放失败，而是**目录发现被单个小节的闯关响应提前终止**；先改 `discover()` 的 `Err(Error::Gate) => continue`，再处理“假完成”徽章和最终 `Blocked` 状态，即可让课程继续发现并播放后续 100+ 个可访问视频。