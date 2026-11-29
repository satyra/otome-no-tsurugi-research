# R17A：时间线表述校正（`ANNA_1_07 pc 35348` 的模式 2 等待）

## 1. 摘要

R17 的三项读数（63 次推进、解除、恢复 `pc 35362`）两次运行一致，本轮不动。本轮只改
**时间线怎么描述**，不改任何数值、不新增运行、不新增补丁、不重新编译。

| 修正 | R17 原表述 | 校正后 | 依据 |
| --- | --- | --- | --- |
| 登记 vs 观测 | 「`vm.step()` 返回 `WaitingForTransition`」被当作登记 | 登记在 `step_transition` 内（`transition_session.rs:139`），**无日志**；`WAIT-REG` 是之后另一次 `vm.step()` 的**观测** | 源码顺序 + 补丁落点 |
| 墙钟区间 | 「整段等待 1824 µs」 | 插桩副本 **5274 → 5346**，即「第二次 `vm.step` → 63 次推进结束」 | 补丁行号 |
| 1000 与 16 | 「1000 之所以像一秒，只因为探针每次恰好供给 16」 | `1000 = ticks(1.0 × 1000)`（`native_effects.rs:95`）；`16` 是探针字面量。两者独立 | 源码 + 日志 |

一句话：**上一个版本把「置位」「观测」「计时窗口」三件事按日志出现顺序串成了一条线，
而日志只能看见观测**——这是本轮要拆开的东西。

## 2. 修正一：登记与观测是两个动作

### 2.1 登记发生在 `step_transition` 内

`transition_session.rs` 的 `pub fn step_transition` 里，`TimingPlan::Start` 分支的末尾是这样：

```
try_start(TransitionClock::with_style(...))   ← R17|CLOCK 行打在它前面一行
...
self.transition.active = true;                ← 138 行
self.transition.waiting = parameters.mode != 0;  ← 139 行，真正的登记
self.control.pc = instruction.next_pc;        ← 141 行
...
Ok(ScriptStepOutcome::TransitionDispatched { .. })
```

登记是 `mode != 0` 的直接结果，位置在 `try_start` 之后、`pc` 前移之前、函数返回之前。
**没有任何日志记录这一次写入**——`R17|CLOCK` 只是时钟构造的读数，不是登记。

### 2.2 观测是之后另一次调用

探针在 `0x65` 分支里先调用的是 `vm.step_transition(&mut host, settings)`（插桩副本 5027 /
HEAD 5012），拿到 `result`；`Picture` 的发布 gate 是

```
if pacing_scene
    && (captured_effect.is_none()
        || matches!(result, TransitionDispatched { started: true, .. }))
```

（插桩副本 5109 / HEAD 5094，更新在 5174 / 5145）。此后才走到等待分支，用**另一个函数**

```
assert_eq!(vm.step(|_| None).unwrap(), ScriptStepOutcome::WaitingForTransition);
```

（插桩副本 5276–5279 / HEAD 5245–5248）读回那个已经置位的标志，紧接着打印 `WAIT-REG`。

所以两个动作的差别不只是「先后」，而是**不同的调用**：`vm.step_transition()` 置位，
`vm.step()` 观测。

### 2.3 日志顺序证明不了什么

日志里 `WAIT-REG` 出现在 `PICTURE` 与 `U|5` 之后，这只说明**观测**发生在发布之后。
登记在 `Picture` 之前就已写进 `transition.waiting`——`Picture` 的 gate 之所以能放行，
前提正是 `started: true`，而 `started` 与 `waiting` 出自同一次 `try_start`/`step_transition`。

正确顺序：

```
时钟（CLOCK，实测） → 登记（源码，无日志） → 画面（PICTURE/U|5，实测） → 观测（WAIT-REG，实测）
```

R17 §3 的加粗标题「顺序是时钟 → 画面 → 登记」与自己同一段后半句「`step_transition` 先
`try_start` 再 `waiting = parameters.mode != 0`」直接矛盾；后者是对的，本轮按后者改标题。
§3 的那两行后半句（43、44 行）**原文保留**，因为它们本来就是对的。

## 3. 修正二：1824 / 2246 µs 覆盖的是哪一段

### 3.1 起止点

插桩副本里只有一处 `Instant::now()`：

```
5274|  let r17_wait_start = std::time::Instant::now();
5275|  let mut r17_ticks = 0u32;
5276|  assert_eq!(
5277|      vm.step(|_| None).unwrap(),                 ← 观测 WaitingForTransition
5278|      ScriptStepOutcome::WaitingForTransition
5279|  );
5281|  eprintln!("R17|WAIT-REG|...");
5290|  assert!(!vm.consume_transition_completion(&mut host, true));   ← 未移除
5296|  for tick_index in 0u64.. {
5304|      let tick = vm.advance_transition(16);       ×63
5338|      if tick.completion_event { break; }
5343|  assert!(completed, "...");
5345|  eprintln!(
5346|      "R17|WAIT-END|...|wall_us={}|...",  r17_wait_start.elapsed().as_micros()
```

起点在**第二次** `vm.step()` 之前；终点在循环 `break` 与 `assert!(completed)` 之后。
所以 `wall_us` 覆盖的是「观测 → 63 次推进结束」，长度只与这 63 次迭代有关。

### 3.2 含与不含

| 含 | 不含 |
| --- | --- |
| 一次 `vm.step()`（观测 `WaitingForTransition`） | `0x65` 派发与时钟构造（`step_transition`，5027 一带） |
| 一次 `consume_transition_completion` 断言（返回 false，不移除） | `waiting` 置位本身（`transition_session.rs:139`） |
| 63 次迭代：每次 2 条更新 + `advance_transition(16)` + 可能的阻塞 tick 发布 | `Picture` 的发布（5174） |
| `assert!(completed)` | 真正移除登记的 `consume_transition_completion`（5290 之后那次之外，在 5346 之后） |
| | `RESUME` 取指 `pc 35362` |

所以它**不能**叫「登记至恢复的整段耗时」，也不能叫「整段等待」——`Picture` 之前那一段
（派发、时钟构造、置位、发布）完全在窗口之外。

### 3.3 两个值仍是实测

| 运行 | 迭代 | 供给 | 窗口内墙钟 |
| --- | --- | --- | --- |
| 主日志 | 63 | 1008 | **1824 µs** |
| 重复日志 | 63 | 1008 | **2246 µs** |

两次除 `wall_us` 外逐行相同。20% 以上的差异只说明这个窗口内没有等待原语（没有 `sleep`、
没有 IO），耗时随调度浮动；它不构成任何「转场时长」的估计。

## 4. 修正三：1000 与 16 是两个来源

### 4.1 换算链

```
脚本记录 operands[3..7] = f32 1.0            （primary，本 pc 实测）
        │
        ├─ native_effects.rs:95  ticks(primary * 1000.0) = 1000   ← 发生在时钟构造之前
        │                                                         与「每次给多少」无关
        ▼
TransitionClock { duration: 1000, delay: 0, first_tick_cap: 16 }

探针循环（lib.rs / 插桩 5304）
        advance_transition(16)  ×63  → 供给 1008 → .min(1000) 截断
                    ↑
                    └─ 探针自己写死的字面量，与脚本无关
```

### 4.2 三处 16 要分开

| 出现处 | 是什么 | 来源 |
| --- | --- | --- |
| `advance_transition(16)`（插桩 5304 / HEAD 5262） | 每次推进供给的 delta | 探针字面量 |
| `EffectTick(16)`（插桩 5300） | 同步发给宿主的 tick 通知 | 同一字面量 |
| `settings.first_tick_cap: 16`（HEAD 4920 一带） | 控制器第一帧的截断上限 | 探针另一处字面量，**不同字段** |

三者数值相同纯属巧合，不能互推。

### 4.3 被驳回的那句

R17 §2 写「1000 之所以『像一秒』，只因为探针每次恰好供给 16」。这句把两件事绑在一起：

- `1000` 是 `primary × 1000` 的结果，**先于任何 delta 存在**；
- `1008 = 63 × 16` 是探针步长乘出来的；
- 两者数值接近是算术结果，不能据此说控制器知道「一秒」。

因此本轮把该句标为**驳回**，替换为「1000 是 `primary×1000` 的直接结果，与探针每次供给
多少无关」。

## 5. 未变：R17 已通过的读数

本轮证据把这四项从同一份日志原样复读，未做任何改动：

| 项 | 值 | 来源 |
| --- | --- | --- |
| 推进次数 | 63 | `WAIT-END iterations=63` |
| 供给总量 | 1008 = 63 × 16 | `WAIT-END supplied_ms=1008` |
| 截断 | 第 63 次从 `elapsed=992` 加 16 得 1008，被 `.min(1000)` 截到 1000 完成 | `TICK i=62` |
| 解除 | `blocks_dispatch=false`、`active=false`、`special_resets=1` | `RELEASE` |
| 恢复 | `pc 35362`、`opcode 0x64`、`after_pc=35348` | `RESUME` |

## 6. 机器证据

`tools/r17a_evidence.py` → **63 条断言，0 失败**。它不重跑任何东西，只做三件事：

1. **把 R17 补丁重新打到 HEAD blob 上**，得到两份源码，与 `<WORKSPACE>/r17-rust` 逐行相等
   （`patch_replays_to_the_probe_copy_byte_for_byte`、`..._session_copy_...`）。这样后面引用的
   行号就是真正参与编译的那份文件的行号，而不是我手抄的。
2. **在重建出来的源码上核对落点**：`Instant` 只有一处、在 5274；窗口内只有一次 `vm.step(`；
   `assert!(completed)` 在窗口内且早于打印；`step_transition` 调用在窗口外；窗口内无 `sleep`；
   `waiting` 写入在 `fn step_transition` 内、`try_start` 之后、`pc` 前移之前、返回之前；
   `Picture` gate 在同一次 `result` 上要求 `started: true`；会话文件里没有任何日志行。
3. **复读日志**：63 / 1008 / 1000 / 1824 / 2246 / 释放字段 / 35362，以及
   `CLOCK < PICTURE < U|5 < WAIT-REG` 的实际顺序。

行号对照（HEAD 与插桩副本）写进证据的 `timeline.line_map`，并由
`the_line_map_matches_the_anchors_read_by_hand` 逐项绑定：

| 锚点 | HEAD | 插桩副本 |
| --- | --- | --- |
| `vm.step_transition(...)` 调用 | 5012 | 5027 |
| `Picture` gate（`started: true`） | 5094 | 5109 |
| `Picture` 发布 | 5145 | 5174 |
| 观测用 `vm.step(...)` | 5246 | 5277 |
| 循环内 `advance_transition(16)` | 5262 | 5304 |
| `assert!(completed)` | 5293 | 5343 |
| `Instant::now()` | — | 5274 |
| `WAIT-END` 格式串 | — | 5346 |

## 7. R17 原文逐行更正

R17 文件**未改**（`rounds/r17` 工作区干净，`git status` 为空）。更正如下，`before` 是
该行现有文字的片段，自检逐行核对它确实还在那一行：

| 行 | before（片段） | after | 为什么 |
| --- | --- | --- | --- |
| 10 | `\| 登记 \| ... 构造时钟并置 waiting；vm.step() 返回 WaitingForTransition；` | 拆成「登记（源码，无日志）」与「观测（`WAIT-REG`，实测）」两行 | 把置位与观测压成一件 |
| 15 | `\| 实际墙钟 \| 整段等待 **1824 µs** ...` | `\| 实际墙钟 \| 探针第二次 vm.step 到 63 次推进结束（5274→5346）**1824 µs**（重复 2246 µs） \|` | 「整段等待」夸大了区间 |
| 17 | `一句话：**脚本参数是 1000 个单位、控制器按 16/次推进 63 次走完，而真实耗时约 2 毫秒**` | `一句话：**duration=1000 由 primary×1000 算出，63×16=1008 由探针自己的步长算出，墙钟约 2 毫秒只覆盖那 63 次推进**` | 三个量来源与区间都不同 |
| 18 | `三者不是同一个量。` | `三者不是同一个量，也不共享同一个区间；见 §2、§6。` | 补上区间限定 |
| 24 | `\| 脚本参数 \| primary=1（秒）... \| TimingPlan 把它换成 1000，落到时钟的 duration \|` | `\| 脚本参数 \| primary=1.0（记录里的 f32）... \| timing_plan 做 ticks(primary*1000) 得 1000，此时还没有任何 delta \|` | 换算在时钟构造前完成 |
| 27 | `\| 实际墙钟 \| ... \| 循环里没有 sleep，63 次推进就是 63 次内存运算 \|` | `\| 实际墙钟 \| ... \| 区间＝一次观测 vm.step ＋一次不生效的 consume 断言 ＋ 63 次推进 \|` | 补全起止，不只说「循环里」 |
| 29 | `**这四行不能互相换算。** 1000 之所以"像一秒"，只因为探针每次恰好供给 16；控制器本身` | `**这四行不能互相换算。** 1000 是 primary×1000 的直接结果，与探针每次供给多少无关；` | 驳回原句 |
| 41 | `- **顺序是时钟 → 画面 → 登记**：` | `- **顺序是时钟 → 登记（源码，无日志）→ 画面 → 观测**：` | 与自己后半句矛盾 |
| 42 | `最后 vm.step() 才确认等待（WAIT-REG）。` | `最后 vm.step() 才**观测到**已置位的等待（WAIT-REG）。` | 「确认」仍是把观测当登记 |
| 89 | `WAIT-END 里的 wall_us 是 Instant::now() 在等待前后的差：` | `... 是插桩副本 5274 行 Instant::now() 到 5346 行打印的差；起点在登记之后、Picture 之后，终点在 break 与 assert!(completed) 之后。` | 「等待前后」不是实际起止点 |
| 97 | `把它当成"转场耗时"会直接错三个数量级。` | `把它当成"登记到恢复的耗时"会直接错三个数量级；它连 Picture 之前那一段都不含。` | 把区间说得更死 |

同一份表以 `superseded` 写进证据 JSON，每条带 `before` / `after` / `why`，自检用
`superseded_line_N_still_holds_the_quoted_text` 验证 `before` 真的落在第 N 行。

R17 §3 的 43、44 行（「先 `try_start` 再 `waiting`」「`Picture` 之后才走 `vm.step()`」）
**本来就是对的，未列入更正**，自检用 `retained_line_43/44_...` 确认它们仍在。

## 8. 未证

| 项 | 状态 | 原因 |
| --- | --- | --- |
| 原版每帧给多少 delta | 未证 | 本轮没有原版计时 |
| 原版是否同样阻塞派发 | 未证 | `blocks_dispatch` 是本实现的读数 |
| 设备在 1000 单位内显示什么 | 未证 | 无设备 |
| 「1000 单位 = 1 秒」在设备上成立 | 未证 | 取决于真实帧间隔 |
| 登记那一次写入耗时多久 | **无法测** | 它发生在窗口起点之前，且没有被任何时间戳夹住 |
| 从登记到 `Picture` 之间耗时 | **无法测** | 同上，窗口不含这一段 |

最后两项是本轮新增的边界：拆开登记与观测之后，**原来的 1824/2246 µs 不再覆盖登记**，
所以「登记有多快」这个问题在这份插桩下答不了，只能另加时间戳——本轮不做。

## 9. 产物与复现

| 文件 | 说明 |
| --- | --- |
| `PLAN-R17A-TIMELINE-WORDING.md` | 范围、三处修正、标签口径 |
| `fixtures/runs/20261118T234500Z/R17A-EVIDENCE-20261118T234500Z.json` | 证据，63 条断言 |
| `tools/r17a_evidence.py` | 证据生成器（重放补丁 + 复读日志） |

复现：

```bash
cd <WORKSPACE>/otome-no-tsurugi-research
python rounds/r17a/tools/r17a_evidence.py     # R17A|ASSERTIONS|n=63|failures=0|ok=True
python rounds/r17a/tools/plan_r17a_check.py
```

本轮**未编译、未运行任何夹具**，日志与补丁按哈希复用（见证据 `reused`）。

## 10. 边界

- 仅离线：未启动、附加或注入原版进程。
- 只对这次 Rust 运行作结论；原版动态仍待审。
- 结论口径沿用 R14A/R15A：实测 / 源码 / 推断 / 未证 / 驳回。
- `rounds/r17` 未改；`rounds/r9h/REPORT.md` 的既有工作区改动保留，未暂存、未回滚。
