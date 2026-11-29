# R17：`ANNA_1_07 pc 35348` 的模式 2 等待

## 1. 摘要

同一入口（`StoryEntry::Scene{selection:1, permanent_flags:[1100]}`），在 R16 的插桩上只加
6 条日志，把这次等待拆成四段。日志 196 行，一次跑完整个等待（63 次推进）。

| 问题 | 读数 | 等级 |
| --- | --- | --- |
| 登记 | `pc 35348` 的 `0x65` 在 `step_transition` 内构造时钟并置 `waiting`；`vm.step()` 返回 `WaitingForTransition`；`blocks_dispatch=true` | 实测（字段值）+ 源码（`waiting = mode != 0`） |
| 时间基准 | 控制器时钟 `duration=1000`、`delay=0`、`first_tick_cap=16`；每次推进由探针供给 `delta=16`；时钟只累加供给量，自身不读墙钟 | 实测（`CLOCK`/`TICK`）+ 源码契约（见 §4） |
| 推进 | **63 次** `advance(16)`，供给 **1008**，第 63 次从 992 直接截断到 1000 并完成 | 实测 |
| 解除 | `consume_transition_completion` 移除登记：`blocks_dispatch=false`、`active=false`、`special_resets=1` | 实测 |
| 恢复首条指令 | `ANNA_1_07` 的 **`pc 35362`**，`opcode 0x64`（又一次捕获） | 实测 |
| 实际墙钟 | 整段等待 **1824 µs**（重复运行 2246 µs） | 实测（`Instant`） |

一句话：**脚本参数是 1000 个单位、控制器按 16/次推进 63 次走完，而真实耗时约 2 毫秒**——
三者不是同一个量。

## 2. 三个时间量分开

| 量 | 本轮的值 | 依据 | 说明 |
| --- | --- | --- | --- |
| 脚本参数 | `primary=1`（秒）、`secondary=0`、`mode=2` | `WAIT-REG` | `TimingPlan` 把它换成 1000，落到时钟的 `duration` |
| 控制器时间基准 | `duration=1000`、`cap=16`、`delta=16/次` | `CLOCK`、`TICK` | 单位由宿主供给，控制器不声明它是毫秒还是帧 |
| 模拟推进总量 | 63 × 16 = **1008**，截断到 **1000** | `WAIT-END`、`TICK i=62` | 最后一步多给 8，被 `.min(duration)` 吃掉 |
| 实际墙钟 | **1824 µs**（重复 **2246 µs**） | `WAIT-END` | 循环里没有 sleep，63 次推进就是 63 次内存运算 |

**这四行不能互相换算。** 1000 之所以"像一秒"，只因为探针每次恰好供给 16；控制器本身
只做加法（见 §4 的源码契约）。墙钟与模拟量差三个数量级，原因就是中间没有任何等待。

## 3. 登记：三行原文与顺序

```
R17|CLOCK|pc=35348|mode=2|duration=1000|delay=0|cap=16
R16|PICTURE|origin=Some("ANNA_1_07")|pc=35348|fade=1000:0
R17|U|5|picture#2|pc=35348|dur=1000|delay=0|…
R17|WAIT-REG|pc=35348|mode=2|primary=1|secondary=0|cap=16|blocks_dispatch=true
```

- **顺序是时钟 → 画面 → 登记**：时钟在 `step_transition` 里先建好（`CLOCK` 行），随后探针
  才发布第 5 条更新（`PICTURE`），最后 `vm.step()` 才确认等待（`WAIT-REG`）。这与源码一致：
  `step_transition` 先 `try_start` 再 `waiting = parameters.mode != 0`，探针在 `Picture`
  之后才走 `vm.step()`。
- `blocks_dispatch=true` 来自 `vm.transition_wait_blocks_dispatch()`，即
  `!callback_batch && waiting`。这是"登记真的挡住了派发"的直接读数，不是从顺序推的。
- `primary=1` 与 `duration=1000` 同时出现，说明"秒 → ticks"这步在时钟构造前就做完了。

## 4. 时间基准：控制器只累加宿主给的量

`CLOCK` 行的四个字段（`duration=1000`、`delay=0`、`cap=16`）来自构造点；源码里这个类型的
注释把边界写得很清楚：

> The host supplies tick deltas and the resolved first-frame cap; no wall clock unit or
> original global frame-rate configuration is inferred here.

也就是说：

- `TransitionClock` 只有 `elapsed`、`duration`、`delay`、`first_tick_cap` 四个数，没有
  `Instant`、没有系统时间、没有帧率；
- `advance(delta)` 做的是 `elapsed = (elapsed + delta).min(duration)`，第一次推进还会把
  `delta` 截到 `first_tick_cap`；
- 因此"1000 单位 = 1 秒"这个换算，本轮只能说是**宿主每轮给 16** 的结果，不是控制器自己
  知道的。原版每帧给多少，本轮**未证**（见 §8）。

## 5. 推进：63 次、992 + 16 → 1000

稀疏采样（`i` 为 0/1/2/16/32/48/62）：

```
R17|TICK|i=0|delta=16|elapsed_before=Some(0)|progress=0.0160|complete=false
R17|TICK|i=16|delta=16|elapsed_before=Some(256)|progress=0.2720|complete=false
R17|TICK|i=32|delta=16|elapsed_before=Some(512)|progress=0.5280|complete=false
R17|TICK|i=48|delta=16|elapsed_before=Some(768)|progress=0.7840|complete=false
R17|TICK|i=62|delta=16|elapsed_before=Some(992)|progress=1.0000|complete=true
R17|WAIT-END|iterations=63|supplied_ms=1008|wall_us=1824|complete=true
```

- 62 × 16 = 992 < 1000，第 63 次供给 16 得到 1008，被 `.min(1000)` 截断 → 恰好完成；
  所以**迭代数是 63 而不是 62.5**，也不是 63 次"多等"。
- `progress` 严格等于 `elapsed / duration`：0.0160 / 0.2720 / 0.5280 / 0.7840 / 1.0000，
  与 `elapsed_before` 一一对应，说明采样点没有错位。
- 等待期间每次迭代发两条更新（`PollCancellation` 与 `EffectTick(16)`，源码可见），
  于是 `U|6` 到 `U|131` 正好 126 条 = 63 × 2。R16 报告里"6–40 全是其他类型"就是这个，
  本轮把它的来源补上了。

## 6. 实际墙钟：1824 µs，且每次不同

`WAIT-END` 里的 `wall_us` 是 `Instant::now()` 在等待前后的差：

| 运行 | 迭代 | 供给 | 墙钟 |
| --- | --- | --- | --- |
| 主日志 | 63 | 1008 | **1824 µs** |
| 重复日志 | 63 | 1008 | **2246 µs** |

两次除 `wall_us` 外逐行相同（`diff` 归一化后为空）。这说明墙钟是观测值而不是常量：
同一份代码、同一份输入，差 20% 以上。把它当成"转场耗时"会直接错三个数量级。

## 7. 解除与恢复

```
R17|WAIT-END|iterations=63|supplied_ms=1008|wall_us=1824|complete=true
R17|RELEASE|pc=35348|blocks_dispatch=false|active=false|special_resets=1
R17|RESUME|after_pc=35348|origin=Some("ANNA_1_07")|pc=35362|opcode=Some(100)
R16|CAP-REQ|origin=Some("ANNA_1_07")|pc=35362|opcode=Some(100)|id=1
```

- **两步解除**：循环在 `tick.completion_event` 上退出（`WAIT-END`），此时登记还在——源码
  紧接着用一次 `vm.step()` 断言它仍返回 `WaitingForTransition`（本次未 panic）；随后
  `consume_transition_completion` 才真正移除登记（`RELEASE` 的 `blocks_dispatch=false`、
  `active=false`），并触发一次 `reset_special_layers`（`special_resets=1`）。
- **恢复首条指令**：`RESUME` 行由下一次取指打印，`pc 35362` 与解码日志里 `35348` 的
  `next=35362` 完全一致；opcode 是 `0x64`，即恢复后立刻又发了一次捕获（`id=1`）。
  这也解释了 R16 那句"全程只有 1 条捕获"为什么只是窗口结论（见 §9）。
- 之后脚本继续：`pc 35591` 的 `Picture`（`fade=none`）、`pc 35682` 的第三次捕获、
  `pc 35690` 的 `mode 0`、`duration=1500` 的第二个时钟。这些不在本轮问题内，仅作后续可查。

## 8. 未证

| 项 | 状态 | 原因 |
| --- | --- | --- |
| 原版每帧给控制器多少 delta | **未证** | 本轮只测到探针给 16；原版帧率与 delta 不在这条链上 |
| 原版是否也阻塞派发 | **未证** | `blocks_dispatch` 是本实现的读数 |
| 设备在 1000 单位内显示什么 | **未证 / 静态** | 无设备；Android 侧只是 `V\t35348\t1000\t0` + `startCrossfade` 的契约 |
| "1000 单位 = 1 秒"在设备上成立 | **推断（弱）** | 取决于 `nativeEffectDuration` 与真实帧间隔，本轮无计时 |
| 等待期间是否有文本/输入被吞 | **未证** | 本轮未投喂输入 |

## 9. 对 R16 的两处更正（R16 文件未改）

1. `rounds/r16/instrumentation/r16_capture_pc.rs` 里有一行 `{presentation:?}`，
   `TransitionPresentation` 没有实现 `Debug`，照原文重建会编译失败；当时编译用的是改过的
   副本，没有写回。修正文本见 `rounds/r17/instrumentation/r17_wait_mode2.rs`。
   不影响 R16 的任何读数（那一行在 R16 的运行里从未执行）。
2. R16 的"全程只有 1 条 capture"应读作"**40 条更新窗口内**只有 1 条"：本轮把窗口放宽到
   160 条后，`35362` 与 `35682` 各还有一次捕获。

两处都写在 `instrumentation/CORRECTION-R16-FIXTURE.md`，R16 文件保持原样
（`git status -- rounds/r16` 为空）。

## 10. 前段对照

前 40 条更新（`U|1` … `U|40`）与 R16 那次**逐字节相同**（0 mismatch）。也就是说：加了
6 条日志、放长了窗口，第 1–40 条更新的类型、pc、fade、帧摘要一个都没变，R16 的读数继续
成立。

## 11. 复现

```bash
git -C <WORKSPACE>/advhd -c core.autocrlf=false archive HEAD | tar -x -C <WORKSPACE>/r17-rust
cd <WORKSPACE>/r17-rust && git apply -p1 --unsafe-paths \
  rounds/r17/instrumentation/r17-cumulative.patch
cp rounds/r17/instrumentation/r17_wait_mode2.rs crates/advhd-probe/examples/
CARGO_TARGET_DIR=<WORKSPACE>/advhd/target \
  cargo build --offline --locked -p advhd-probe --features lua-menu --example r17_wait_mode2
R17_SAMPLE_DIR=<本机游戏目录> <WORKSPACE>/advhd/target/debug/examples/r17_wait_mode2.exe
```

构建沿 R16 的做法：本机 GNU 工具链无 `dlltool.exe`，全新建 target 会在 `parking_lot_core`
处失败，故复用 `<WORKSPACE>/advhd/target` 的依赖产物（不跟踪，`git status` 仍为空）。
`git apply` 在 `core.autocrlf=true` 下会把整份文件转成 CRLF，本轮因此先关闭转换再导出，
并在出补丁前把副本统一为 LF；否则 diff 会把整个文件算成改动。

## 12. 产物

| 文件 | 说明 |
| --- | --- |
| `PLAN-R17-MODE2-WAIT.md` | 范围、插桩点、证据标准 |
| `instrumentation/r17-cumulative.patch` | HEAD → R17，两文件 +94 / −0 |
| `instrumentation/r17-delta.patch` | R16 插桩 → R17 插桩，+61 |
| `instrumentation/r17_wait_mode2.rs` | 夹具（更新上限 160，覆盖整个等待） |
| `instrumentation/CORRECTION-R16-FIXTURE.md` | 对 R16 的两处更正 |
| `fixtures/runs/20261118T234000Z/R17-WAIT-MODE2-*.log` | 主日志（196 行） |
| `fixtures/runs/20261118T234000Z/R17-WAIT-MODE2-REPEAT-*.log` | 重复运行（墙钟对照） |
| `fixtures/runs/20261118T234000Z/R17-WAIT-MODE2-*.json` | 证据，56 条断言 |
| `tools/r17_evidence.py` | 证据生成器 |
| `tools/plan_r17_check.py` | 自检 |
