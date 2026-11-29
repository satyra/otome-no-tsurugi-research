# R18B · 未分类槽位：`other` 不等于「没有取消」

仅离线。**不重跑** R16/R17/R18 的任何 Rust 部分，不编译、不注入、不上设备。输入三样：
R18 那次运行的 203 行日志（与 R18、R18A 同一份，SHA-256 复核）、R18 夹具
`rounds/r18/instrumentation/r18_resume_capture.rs`（决定谁被印成 `other`）、以及运行时
`HEAD = 0f9e35b` 的 `SceneUpdate` 定义、桥接与 Kotlin 源码（静态）。
本轮新增 0 行插桩、0 个二进制、0 张截图；R18 与 R18A 的文件一字未改。

## 1. 摘要

R18A §3 有一句越界：「`VCANCEL` 没出现（`U133`–`U136` 里没有任何取消事件，日志也没有
`VCANCEL`）」。这条要收回，理由三条：

1. **日志里没有 `VCANCEL` 是必然的，不是证据。** 那次运行的示例只 `use advhd_probe`，
   桥接代码没参与编译；`VCANCEL` 只在 `bridge.rs:1096` 产生。
2. **夹具对 `SceneUpdate` 用 `_ => other` 通配**（`r18_resume_capture.rs:112-114`）。
   `TransitionCanceled` 不在任何具名分支里，一旦发生，印出来就是 `other`——与
   `U133`/`U134`/`U136` 现在印的一模一样。
3. 所以 `other` 只证明「不是那五个具名变体」，**不证明「不是取消」**。三条槽位类型记
   **未证**；「写 2、读 1」降为**四条已分类更新在桥接前提下的贡献**，整窗总量未定。

## 2. `superseded`：逐条更正

> 旧文件不动。R18A 的正文、证据 JSON 与自检 JSON 都按原字节保留，下面只写本轮判定。

### 2.1 R18A §3 表格 `U133`、`U134` 两行

- 旧：桥接列、Kotlin 列、缓存列全是 `—`，读起来像「与缓存无关」。
- 新：**类型未证**。这两条落在 `Capture #2`（U132）与 `Picture pc=35591`（U135）之间，
  日志只给了 `other`。39 个变体都会印成 `other`，其中 `TransitionCanceled` 会经 `VCANCEL`
  把 `capturedFrame` 清空（§4）。所以「无关」不能写，只能写「若为取消则多一次清空写」。

### 2.2 R18A §3 表格 `U136` 行

- 旧：同上，全部 `—`。
- 新：同上。`U136` 落在零时长 `V(0)` 之后、下一条 `0x64`（`pc 35682`）之前；若它是取消，
  UI 缓存会在这一刻被清空，随后才被 `C#3` 重新写入。这一条对 `U138` 读到哪张帧没有影响
  （`C#3` 覆盖），但「中间没有取消」这句话不能留。

### 2.3 R18A §3 末句（缓存账）

- 旧：「窗口内缓存账：**写 2、读 1**；`V(0)` 既不读也不写；`VCANCEL` 没出现（`U133`–`U136`
  里没有任何取消事件，日志也没有 `VCANCEL`）。」
- 新：「**写 2、读 1** 是四条已分类更新在「桥接消费这些更新且 `quiet=false`」前提下的贡献；
  三个未分类槽位各可能多一次清空写，于是整窗写 ∈ [2,5]、读 = 1。`quiet` 覆盖这一段时
  `C` 与 `V` 一起被丢，写 0、读 0。**整窗总量未定。**」——「日志没有 `VCANCEL`」不再作为
  任何结论的支撑（理由见 §1）。

### 2.4 README R18A 段那句序列

- 旧：「U132 `C`（写 1）→ U135 `V(0)`（读 0 写 0）→ U137 `C`（写 1，覆盖）→ U138 `V(1500)`
  （读 1，读到 #3）」——读起来像整窗账单。
- 新：同一句保留为**已分类四条**的序列，后面补「三条未分类槽位未定，整窗总量未定」。

## 3. 通配符到底排除了什么

夹具的 `match` 只有五个具名臂，其余落 `_ =>` 打 `other`：

| 具名臂 | 打印 | 说明 |
| --- | --- | --- |
| `SceneUpdate::Capture` | `capture#n\|...` | 会带上 `replace_active` 与帧摘要 |
| `SceneUpdate::Picture` | `picture#n\|pc=...` | 会带上 `dur`/`delay` 或 `fade=none` |
| `SceneUpdate::SnapshotOpportunity` | `snapshot_opportunity\|...` | 快照机会 |
| `SceneUpdate::SnapshotBoundary` | `snapshot_boundary\|...` | 快照边界 |
| `SceneUpdate::TransitionPresentation` | `transition_presentation\|pc=...` | 逐帧呈现 |
| `_` | `other` | **其余 39 个变体全部落这里** |

`SceneUpdate` 一共 **44** 个变体（`lib.rs:541` 起），减去这 5 个，**39 个**只能印 `other`。
其中与这一段直接相关、且都不可区分的至少有：

- `TransitionCanceled`（取消）——会动 UI 缓存，见 §4；
- `PollCancellation`（并行边界轮询，`lib.rs:3413`）——**并行边界本身也印 `other`**，
  所以连「这一段有没有并行边界」都不能从日志数出来；
- `Motion` / `IdleMotion` / `WindowOpacity` / `MaskedStart` / `MaskedProgress` /
  `CapturedTransitionStart` / `UnstartedCapturedTransition` / `TextPhaseTransition` …

窗口内 `other` 恰好三条（`U133`、`U134`、`U136`）；整份日志 **153** 条 `other`（160 条更新里
只有 3 条 capture、4 条 picture 走了具名臂）。这个数字只能说明「日志很粗」，不能说明类型。

**能保住的**：`other` 排除 `Capture` 与 `Picture`（这两类会打 `capture#`/`picture#`），
所以「两条捕获之间没有别的捕获/画面发布」依然成立——R18A §3 第 1 点保留。

## 4. 三个槽位里唯一能碰 UI 缓存的变体

### 4.1 写点只有两个

`capturedFrame` 在 Kotlin 侧一共出现 6 次（`MainActivity.kt:141` 声明、`:1573` 开场/菜单清理、
`:2289` `C`、`:2292` `VCANCEL`、`:3098` `onDestroy`、`:2092` 读取）。事件驱动的写只有两个：
`C` 与 `VCANCEL`。**任何一个 `other` 变体若想改变这个缓存，只能通过这两条事件之一。**
写点与读点的完整位置：`MainActivity.kt:2289`（`C`）、`MainActivity.kt:2292`（`VCANCEL`）、
`MainActivity.kt:2092`（唯一读取点）。

### 4.2 39 个未分类变体里，只有 `TransitionCanceled` 会产出 `VCANCEL`

`bridge.rs:1090-1096`（`HEAD=0f9e35b`）：

```
1090  if let advhd_probe::SceneUpdate::TransitionCanceled { pc } = update {
1091      journal.borrow_mut().observe_transition_canceled(pc);
1092      captured = None;
1093      captured_transition = None;
1094      masked_transition = None;
1095      text_phase_frame.borrow_mut().take();
1096      return events.quiet.get() || events.send(("VCANCEL".into(), None)).is_ok();
```

Kotlin 侧 `MainActivity.kt:2290-2292`：

```
2290  "VCANCEL" -> {
2291      clearCrossfade()
2292      capturedFrame = null
```

所以一条取消在 UI 侧是两件事：**取消在飞的 crossfade**、**把缓存置空**。
`VCANCEL` 不带帧（`None` 载荷），与 `C` 的每事件一个帧槽是两回事（R18A §5）。`C` 一侧的
映射没有变化，仍是 `bridge.rs:1554-1566`（`store_scene_capture` 后 `send(("C", frame))`）。

两点补充（都是静态，均不改变上面的结论）：

- `UnstartedCapturedTransition` 在 `bridge.rs:1076-1083` 也会 `captured.take()`，但那是桥接
  自己的 Rust 侧帧槽，且**不发任何事件**，碰不到 `capturedFrame`。
- `QuietEvents::prepare`（`quiet_events.rs:147-170`）的丢弃表里有 `"VC"`（`quiet_events.rs:166`），
  那对应的是**另一条**事件：`bridge.rs:1390` 的 `send(("VC", None))`，它没有自己的 `quiet` 判断，
  靠过滤器兜底。`VCANCEL` 是整串、没有制表符，与 `"VC"` 不相等，过滤器匹配不上；
  所以取消事件的 `quiet` 门**只在 `bridge.rs:1096` 这一处**。

### 4.3 取消的产生条件

`TransitionCanceled` 只有一个发布点：并行循环里，一次并行批派发把原本活着的转场做完了
（`lib.rs:3497` 守卫 `transition_was_active && !vm.transition_active()`，`lib.rs:3499` 发布）。
也就是说，它需要「这一段正在跑并行批、且批里有 E6 之类把转场收掉」。

本轮**没有观测**这三条槽位是否满足这个条件，也没有观测并行边界的次数（同印 `other`）。
所以这一节给的是「如果有取消，它会长什么样、会动什么」，不是「这里有取消」。

## 5. 缓存账：从两个数改成一段区间

### 5.1 已分类四条（有实测更新 + 静态映射）

| 更新 | 事件 | 缓存贡献 |
| --- | --- | --- |
| `U132` | `Capture #2` → `C` | 写 1 |
| `U135` | `Picture pc=35591`，零时长 → `V(0)` | 读 0 / 写 0 |
| `U137` | `Capture #3` → `C` | 写 1（覆盖 #2） |
| `U138` | `Picture pc=35690`，1500 → `V(1500)` | 读 1（#3） |

四条合计：**写 2、读 1**。前提是桥接确实消费这些更新、且 `quiet=false`；桥接那次运行没
参与编译，所以这仍是「前提成立时的贡献」，不是设备读数。

### 5.2 未分类三条

`U133`、`U134`、`U136` 各贡献 **0 或 1** 次清空写：若某条是 `TransitionCanceled` 且 `quiet`
为假，就多一次 `capturedFrame = null`；否则 0 次。取消不读缓存（`2092` 只在 `V(+)` 分支
被调到），所以读次数不受影响。

### 5.3 整窗

| 前提 | 写 | 读 |
| --- | --- | --- |
| 桥接消费全部更新、`quiet=false` | 2 … 5 | 1 |
| `quiet=true` 覆盖这一段 | 0 | 0 |

真实取值落在哪一端，取决于三个槽位的类型**与** `quiet` 的取值序列，两者本轮都没有观测。
**整窗总量未定**，R18A 的「写 2、读 1」只保留为 5.1 那一格的贡献。

## 6. 保留项（本轮不动）

- `U132 < U135 < U137 < U138` 的顺序（实测）；`U137` 与 `U138` **相邻**，中间没有别的更新。
- 三条槽位里没有 `Capture`/`Picture`（通配臂结构可证）。
- 零时长 `V(0)` 在 UI 侧既不读也不写 `capturedFrame`；`C` 覆盖；在桥接前提下 `U138`
  读到的是 `#3` 而不是 `#2`。
- 三帧同摘要（`81faffa9fa536325`），不能拿像素反推缓存身份。
- R18A §8 的不可生成性证明不依赖这三条的类型，结论不变。
- R18A 已通过的 Rust 侧读数（`CAP-REQ`/`CAP-EMIT`/`PIC-PARAMS`/`CAP-STATE`）一字不改。

## 7. 未证

- `U133`/`U134`/`U136` 的实际类型（本条是本轮的主要结论）。
- `quiet` 在真实播放中的取值序列；并行边界是否在这三条位置发生。
- 桥接是否运行、`C` 与 `VCANCEL` 是否发出、Kotlin 是否收到。
- 设备上的可见结果：无设备、无截图、无录屏。
- 原版在这些 pc 上的行为。

## 8. 核对

- 证据 `tools/r18b_evidence.py`：**52 条断言，0 失败**。分四组：日志侧（三条槽位字面为
  `other`、四条已分类更新未变、`other` 计数 153、`VCANCEL` 缺席）、夹具侧（5 个具名臂、
  `_` 通配、44 个变体、39 个落 `other`、`PollCancellation` 同落）、源码侧（取消分支四行
  清槽 + 1096 的 `quiet` 短路、`VCANCEL` 全桥接仅 1 处、Kotlin 三行分支、`capturedFrame`
  6 次出现中只有 2 次是事件驱动写）、账侧（已分类 2/1、上界 5、`quiet` 端点 0/0）。
- 自检 `tools/plan_r18b_check.py`：**99 项，0 失败**。逐条把报告里的数字与证据 JSON 对齐，
  检查 26 条引用行号落点，并核对 R18、R18A 未被改动、`r9h` 既有改动仍在、运行时 HEAD 未变、
  冻结清单未变。
- 本轮没有新增补丁、没有新增 Rust 文件、没有编译产物。

## 9. 复现

```bash
cd <WORKSPACE>/otome-no-tsurugi-research
python rounds/r18b/tools/r18b_evidence.py
python rounds/r18b/tools/plan_r18b_check.py
```

两个脚本都不碰运行时仓库：前者只读 R18 日志、R18 夹具、R18A 产物与源码，写出本轮证据
JSON；后者只读报告、证据与 git 状态，写出本轮 CHECK JSON。不启动游戏、不编译、不上设备。

## 10. 边界

- 仅离线：未启动、附加或注入原版进程；未回调、未操作其他窗口、未发通知。
- 只更正类型判定与缓存账的口径，不新增运行读数；R18 的实测数字全部保留。
- 报告与证据只给偏移、行号、长度、哈希与摘要；不含脚本正文与帧图像。
- 树外冻结：678 文件、missing 0 / extra 0、`hash_mismatches = 1`
  （仍只 `RESPONSE-R9-ACCEPTANCE.md`，裁决 B 开放）。
- `rounds/r9h/REPORT.md` 的既有工作区改动保持原样，未暂存、未回滚、未提交。
