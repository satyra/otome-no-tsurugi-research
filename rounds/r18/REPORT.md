# R18 · ANNA_1_07 `pc 35362` 的 `0x64`：一次被下一条 `0x65` 丢弃的捕获

仅离线。同一 Rust 正常入口（`StoryEntry::Scene{selection:1, flags:[1100]}`、
`through_composited_transitions`），从 R17 的恢复点继续。未启动、附加或注入原版进程。

## 1. 摘要

| 问题 | 结论 | 等级 |
| --- | --- | --- |
| `pc 35362` 的记录参数 | `0x64`，操作数 `[00]`（捕获模式 0），`next_pc = 35364`，请求 `id = 1` | 实测（档案字节 + R15 解码行） |
| 是否发布 `Capture` | **发布**。第 132 条更新 `capture#2`，`C` 事件在桥接处必然随之产生 | 实测（更新）/ 静态（`C`） |
| `replace_active_source` 实际值 | `None`。但本 scope 下 `staged_scene_capture_enabled = false`，该字段**结构上只能为 `None`**，因此它不能说明"当时有没有转场在跑" | 实测值 + 静态规则 |
| 随后第一条 `Picture` | `pc 35591`：`0x65`，效果 0、样式 0、**主 0.0**、次 0.0、**模式 2**、无资源；`started = false`、`batch_end = true`、`fade = None` | 实测（档案 + 运行） |
| 这条 `0x65` 对捕获做了什么 | 把 `capture_present` 从 `true` 清成 `false`：走 `TimingPlan::Clear` → `clear_captured_layer()` | 实测（前后读数）+ 静态（分支） |
| 转场与像素 | 无转场；Picture 帧仍是 `81faffa9fa536325`（1 色、`ff000000`） | 实测 |
| 与 `pc 35284` 的差别 | 35284 的捕获被 1.0 秒转场消费；35362 的捕获被零时长 `0x65` 丢弃 | 实测 |

一句话：**35362 这次捕获拍下的是一张黑帧，然后被 35591 的零时长 `0x65` 从 VM 状态里清掉，
没有任何转场用它。** 但它在桥接层已经作为 `C` 事件送达，Kotlin 侧不会因此清除。

## 2. 这次读的是哪次运行

- 入口、scope、停止条件与 R17 完全相同：更新窗口 160，`returned=false`。
- 日志 203 行；`R18|DONE|returned=false|updates=160|captures=3|pictures=4`。
- **未扰动**：与 R17 那次的 160 条更新**逐字节相同**（0 mismatch）；整段事件流在行首
  `R17`/`R18` 前缀归一后，除新增的 7 条观测行与一处 `wall_us` 采样（1824 → 2066 µs）外逐行一致。

R17 的日志其实已经跨过 `35591`、`35682`、`35690`，只是 R17 的分析止于恢复点。本轮沿用
**同一个窗口、同一个入口**，没有把夹具往前推，只是多打了两行日志：

| 行 | 位置 | 内容 |
| --- | --- | --- |
| `R18|CAP-STATE` | `SceneUpdate::Capture` 发布前 | `staged / verified / async / capture_present / replace` |
| `R18|PIC-PARAMS` | `SceneUpdate::Picture` 发布前 | 记录里的 `effect/style/primary/secondary/mode` 与 `started/batch_end/capture_present/fade` |

累计补丁两文件 **+126 / −0**，增量补丁（R17→R18）**+32 / −0**，无删改、无分支变化。

## 3. 记录参数

`pc` 是正文的字节偏移，因此可以脱离 Rust 解码器直接核：

| 记录 | 字节 | 含义 | 校验 |
| --- | --- | --- | --- |
| `35362` | `64 00` | `0x64`，模式 0，`next 35364` | `body[35362] == 0x64`、`body[35363] == 0` |
| `35591` | `65 0000 00 00000000 00000000 02 00` | `0x65`，效果 0、样式 0、主 0.0、次 0.0、模式 2、空回调 | 14 字节，`next 35605` |
| `35284` | `64 00` | 同 35362 形状 | `body[35284] == 0x64` |
| `35348` | 主 1.0、模式 2 | R15/R16 已证 | `body[35348] == 0x65` |
| `35682` | `64 00` | 同形状 | `body[35682] == 0x64` |
| `35690` | 主 1.5、模式 0 | 本窗口内第一个两端不同的转场 | `body[35690] == 0x65` |

`0x64` 只有一个参数字节，VM 只接受 0：

```rust
0x64 => self.begin_scene_capture(instruction.operands[0], instruction.next_pc)
```

`begin_scene_capture` 对 `mode != 0` 直接返回 `UnsupportedSceneCaptureMode`，请求体只有 `id`
（`scene_capture.rs:7-10`）。所以"该记录参数"就是**模式 0 + 一个自增 id**，没有别的可调项。

## 4. 这次请求是否发布 `Capture`

发布。四条互相独立证据：

```
R16|CAP-REQ|origin=Some("ANNA_1_07")|pc=35362|opcode=Some(100)|id=1
R16|CAP-EMIT|origin=Some("ANNA_1_07")|pc=35362|replace=false
R17|U|132|capture#2|replace_active=false|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
R18|CAP-STATE|pc=35362|staged=false|verified=true|async=false|capture_present=true|replace=false
```

- `CAP-EMIT` 打在 `update(SceneUpdate::Capture{..})` **之前**，命中即发布。
- 发布 gate 是 `callback_session || (origin == script_identity && (transferred || pc >= 10269))`；
  35362 走 `pc >= 10269` 分支。VM 接受请求 ≠ 一定发布，这里是两者都成立。
- 帧摘要与前三次捕获一致：1 色、首像素 `ff000000`、`fnv=81faffa9fa536325`。

## 5. `replace_active_source` 的实际值——以及它为什么说明不了太多

实测 `None`（日志中 `replace=false`）。但看它的构造：

```rust
let replace_active_source = (staged_scene_capture_enabled && phase_effects.capture_verified)
    .then(|| { async_scene_transition.as_ref().map(|_| ScenePhaseTransition::Captured { .. }) })
    .flatten();
```

本 scope 的 `ProbeScope` 链最终落在 `first_two_pages()`，其中
`staged_scene_capture_enabled: false`（`lib.rs:365`）。于是 `(false && true) = false`，
`.then(..)` 恒为 `None`——**这个字段在本轮配置下没有判别力**，不能拿它反推"当时没有转场"。

真正有判别力的是同一条 `CAP-STATE` 里的另外两项：

| 项 | 值 | 说明 |
| --- | --- | --- |
| `staged` | `false` | 特性关闭，`replace` 被强制为 `None` |
| `async` | `false` | 探针侧没有在飞的 staged 转场（35348 已 `RELEASE active=false`） |
| `capture_present` | `true` | 进来之前**已经**有一个捕获挂着（来自 35284） |

`capture_present` 这一项是意外收获：`0x64` 之于这个标志是**置位而非计数**。35284 置真，
35348 的转场启动读真、完成时**没有**清零，所以 35362 再来一次时它仍是真。标志只在两种情况下
归零：`0x65` 走 `TimingPlan::Clear`（`clear_captured_layer`），或取消
（`cancel_parallel_transition`）。正常完成不清（`transition_session.rs:176-178` 只清 `waiting`）。

## 6. 随后第一条 `Picture`：`pc 35591`

| 项 | 档案 | 运行 |
| --- | --- | --- |
| 操作码 | `0x65` | — |
| 效果 / 样式 | 0 / 0 | `effect=0 style=0` |
| 主 / 次时长 | 0.0 / 0.0 | `primary=0.0 secondary=0.0` |
| 模式 | 2 | `mode=2` |
| 资源 | 空 | — |
| 派发结果 | — | `started=false batch_end=true` |
| 捕获标志 | — | 之前 `true`，之后 `false` |
| 发布的 `fade` | — | `None` |

档案与运行两路给出同一组参数，说明这不是"日志碰巧"。

派发过程（静态规则，逐条都能在本轮读数里对上）：

1. `capture = host.capture_present()` → `true`（35284 留下的）；
2. `timing_plan(0)` → `TimingPlan::Clear`（`transition_session.rs:96`），走
   `host.clear_captured_layer()` → `injected_capture = false`；
3. `TimingPlan::Start` 分支没进，所以 `try_start` 没调用 → `started = false`、没有时钟（日志里
   35591 处确实**没有** `R17|CLOCK` 行）；
4. `batch_end = capture = true`，所以不满足"无捕获提前返回"的条件（日志里 35591 处确实**没有**
   `NATIVE_TRANSITION_NO_CAPTURE`）；
5. `waiting = parameters.mode != 0` 只在 `Start` 分支里写，`Clear` 不写 → **不登记等待**；
6. Picture gate 通过（`pacing_scene` 真、`captured_effect` 为 `None`），发布 `fade = None`；
7. 探针随后走 `if transition_parameters.primary == 0.0` 分支，断言 `started=false`、
   `!injected_capture`，然后继续。

第 5 条是**推断**（源码分支决定，日志不打印 `waiting`）；其余 1–4、6–7 都是实测或实测+静态唯一确定。
脚本确实继续往下走了（`U|136` 之后是 35682 的捕获），与"没登记等待"一致。

## 7. 与 `pc 35284` 的对照

| 项 | 35284 | 35362 |
| --- | --- | --- |
| 进入前 `capture_present` | `false` | `true`（上一次还挂着） |
| 发布 | `capture#1` | `capture#2` |
| 帧摘要 | `81faffa9fa536325` | `81faffa9fa536325`（同一个黑帧） |
| 下一条 `0x65` | `35348`：主 1.0、模式 2 | `35591`：主 0.0、模式 2 |
| `started` | `true` | `false` |
| 转场后 `capture_present` | `true`（仍挂着） | `false`（被清） |
| 发布的 `fade` | `Some(1000:0)` | `None` |
| Picture 帧 | 黑（同帧） | 黑（同帧） |

差别不在像素——两处捕获、两处 Picture 全是同一张黑帧——而在**这次捕获有没有被转场消费**。
35284 的捕获喂给了 35348 的 1 秒淡入；35362 的捕获被 35591 判为"清除"，没有转场用它。

顺带给出窗口内的第三个对照：`35682` 捕获 → `35690` 的 `0x65`（主 1.5、模式 0、`started=true`），
Picture 帧是真实画面（169764 色、`8fcca7183713bda2`）。这是本窗口内第一个**两端不同**的转场，
也说明"黑帧"是本场景在这一段的状态，不是渲染管线坏了。

## 8. 对 Android 桥接契约的具体意义

桥接侧的事件形状（静态，未上设备）：

| VM 更新 | 事件 | Kotlin 处理 |
| --- | --- | --- |
| `Capture{render, replace}` | `("C", frame)`（`bridge.rs:1566`） | `capturedFrame = nativeBitmap(nativeTakeFrame(null))`（`MainActivity.kt:2289`） |
| `Picture{pc, fade, render}` | `"V\t{pc}\t{duration}\t{delay}"` | `clearCrossfade()` → `applyNativeFrame()` → `if (duration != 0L) startCrossfade(...)`（`2310-2316`） |
| `TransitionCanceled` | `("VCANCEL", None)`（`bridge.rs:1096`） | `clearCrossfade(); capturedFrame = null`（`2290-2293`） |

由此有三条具体后果：

**（1）配对是位置式的，且 `V(0)` 既不消费也不作废。**
`C` 只带一帧，`V` 只带 `pc/duration/delay`，两边都没有 id 或 pc 可以把"这次捕获"和"那次转场"
绑起来。Kotlin 的规则实际是"最近一次 `C` 存下来的帧，喂给下一个 `duration != 0` 的 `V`"。
35362 的 `C` 之后跟的是 `V\t35591\t0\t0`：`duration == 0`，`startCrossfade` 不调用，
`capturedFrame` 原样保留。于是 VM 已经 `clear_captured_layer()`，UI 还攥着那张帧。

**（2）清除是不对称的，唯一对齐点是 `VCANCEL`。**
`clear_captured_layer()` 只改 `injected_capture`，不发任何更新；`clearCrossfade()` 只取消动画、
清 overlay，**不**清 `capturedFrame`（`2084-2088`）。因此"VM 丢弃捕获"这件事根本没有过桥。
桥接层能清掉 UI 帧的路径只有两条：下一个 `C` 覆盖，或 `VCANCEL`。

**（3）后果是一个可复现的分歧窗口。**
若在 35362 的 `C` 之后、下一条 `C` 之前出现一个 `duration != 0` 的 `V`，Kotlin 会拿这张
"VM 已丢弃"的帧做淡入；而 VM 侧因为没有捕获（`capture_present=false`）不会启动转场，
`started` 为 `false`。两边对同一条脚本给出不同的可见结果。本轮窗口里 35682 的 `C` 及时覆盖，
所以没有暴露；但契约上这个洞是存在的，且只靠 `checkNotNull(capturedFrame)`（`2092`）兜底——
它只挡"从来没有捕获"，挡不住"捕获已被丢弃"。

**边界**：以上全是源码契约（静态），本轮无设备、无截图。黑帧也不构成"捕获缓冲来自屏幕"的证据
——本场景在该段的渲染结果本身就是纯黑（R13A 已记基底与 `black.png` 同为纯黑），
`fnv` 相同只说明两个更新点的渲染结果不可区分。

## 9. 未证与停止条件

- **原版在这些 pc 上的行为**：未证，本轮只对这次 Rust 运行作结论。
- **设备上的可见结果**：未证。35284→35348 的两端像素相同，35362→35591 干脆没有动画；
  设备是否显示、显示成什么样，本轮无设备、无截图，不作陈述。
- **捕获缓冲是否取自屏幕**：未证。三帧同摘要不构成来源证明。
- **35362 与 35591 之间**：`U|133`、`U|134` 是未分类更新，本轮没有解析它们的类型；
  结论不依赖它们，但"这中间没有别的发布"这一点只在"更新计数与 R17 逐字节一致"的意义上成立。
- **窗口外**：夹具在 160 条更新处停止（`returned=false`），`35690` 的 1.5 秒转场没有跑完，
  之后的行为未观察。
- **`replace_active_source` 的"真值"**：本 scope 下 `staged=false`，无法观测到 `Some` 的情形，
  也不能用该字段判断转场是否在飞。这是本轮配置的硬限制，不是证据缺失。

## 10. 核对

- 证据 `r18_evidence.py`：**69 条断言，0 失败**。档案侧独立用 ROR2 重解 `Rio1.arc #6
  anna_1_07.ws2`，按字节偏移直读 6 条记录的操作数与 `0x65` 的 14 字节布局；运行侧逐条解析
  `CAP-REQ / CAP-EMIT / CAP-STATE / PIC-PARAMS / U`。
- 自检 `plan_r18_check.py`：**56 项，0 失败**。把 R18 累计补丁重放到运行时 HEAD 的 blob 上，
  得到与 `<WORKSPACE>/r18-rust` 逐行相等的两份源码；再把增量补丁打到 R17 副本上得到同一结果，
  然后逐条核对报告引用的数字、行号与措辞。
- 未扰动：与 R17 的 160 条更新逐字节相同；整段流仅差 `wall_us` 采样与新增行。
- 运行时 `HEAD = 0f9e35b`，工作树干净；原仓库源码与 HEAD 未改。
- 树外冻结清单：见 §12。

## 11. 复现

```bash
# 隔离副本（无 .git / 无 target），保持 LF
rm -rf <WORKSPACE>/r18-rust && mkdir -p <WORKSPACE>/r18-rust
git -C <WORKSPACE>/advhd -c core.autocrlf=false archive HEAD | tar -x -C <WORKSPACE>/r18-rust
cd <WORKSPACE>/r18-rust
git apply -p1 --unsafe-paths \
  <WORKSPACE>/otome-no-tsurugi-research/rounds/r18/instrumentation/r18-cumulative.patch

export PATH="<USER_HOME>/AppData/Local/RustGNU/rustup/toolchains/stable-x86_64-pc-windows-gnu/bin:$PATH"
export CARGO_HOME=<USER_HOME>/AppData/Local/RustGNU/cargo
export CARGO_TARGET_DIR=<WORKSPACE>/advhd/target
cargo build --offline --locked -p advhd-probe --features lua-menu --example r18_resume_capture

export R18_SAMPLE_DIR="<game dir>"
<WORKSPACE>/advhd/target/debug/examples/r18_resume_capture.exe
```

本机 GNU 工具链 `bin/` 下没有 `dlltool.exe`，全新建 target 会在 `parking_lot_core` 的构建脚本
处失败；所以复用 `<WORKSPACE>/advhd/target` 里已编译的依赖（该目录不跟踪，运行前后
`git status` 为空）。另：`StoryEntry::Scene` 在非 `lua-menu` 构建下会直接 `assert!(is_opening)`
崩，必须带 `--features lua-menu`。

## 12. 边界

- 仅离线：未启动、附加或注入原版进程；未回调、未操作其他窗口、未发通知。
- 只对这一次 Rust 运行作结论；原版动态仍待审。
- `0x37` 维持"部分支持"；G02/G04/G08/G10 与 G06 仍 `partial`。
- 报告与证据 JSON 只给长度、哈希与摘要；脚本正文、帧图像留本机。夹具日志保留解码器原样输出
  （与 R13A/R15 同例）。
- 树外冻结：678 文件、missing 0 / extra 0、`hash_mismatches = 1`（仍只
  `RESPONSE-R9-ACCEPTANCE.md`，裁决 B 开放）。
- `rounds/r9h/REPORT.md` 的既有工作区改动保持原样，未暂存、未回滚、未提交。
