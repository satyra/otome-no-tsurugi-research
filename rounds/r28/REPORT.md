# R28 · `pc 36334` 的 `AdditiveFlash` 在 Android 现有实现里怎么呈现

R27 停在探针的发布边界：`u1383` 是 `pc 36270` 的两层捕获，`u1384` 是 `pc 36334` 的一层全白
"目标"。本轮只问一件事：这条 `0x65` 的 **effect 22** 从脚本字节走到手机屏幕，中间经过谁、
每一步拿到什么，现有 Android 实现能不能把收到的参数用于这个效果。

结论先说：**不能——不是因为参数错了，而是参数根本没有到 Kotlin。** 效果编号、样式、模式、
时长都在 Rust 侧被消费完，桥接交给 Kotlin 的只有整帧像素；`AdditiveFlash` 的呈现完全等于
"按 VM 时钟逐帧合成好的画面"。而 R27 记的 `u1384` 全白帧是**探针示例发布的目标闭包**，
桥接在起点实际合成的是**捕获到的旧画面**（progress 0 的加法合成不改变源帧）。这是本轮能
明确指出的第一处"记录与实机路径不同"。

覆盖范围：只对这一条 `pc 36334`、这一次运行、这一份桥接与 Kotlin 源码作结论。没有启动
APK、没有设备、没有改生产代码、没有给探针加帧缓冲；原版商业动态仍未放行。

## 1. 三类证据分开写

后文在关键结论处标注类别，避免把静态阅读写成实测：

| 类别 | 本轮的来源 | 能证明什么 |
| --- | --- | --- |
| **Rust 实测** | R27 已提交日志（复用，未重采）+ 本轮在隔离副本跑的一次合成小图 | VM 的时钟/发布次序；`compose_transition` 在给定输入上的真实输出 |
| **源码推断** | `bridge.rs`、`FramePacing`、`MainActivity.kt`、`transition_clock.rs` 与两份文档的静态阅读 | 什么字段过桥、Kotlin 有没有对应分支、清理发生在哪一行 |
| **实际运行** | 只有上面那次 Rust 合成小图 | Android/设备侧**没有**运行结果 |

"Rust 实测"不等于"原版实测"：R27 的日志来自 `advhd-probe` 的正常入口，不是 `AdvHD_CN.exe`。

## 2. 输入：R27 的四个数

复用的四个事实（均可在 R27 日志中逐行核对）：

| 事实 | 值 | 位置 |
| --- | --- | --- |
| 捕获 | `u1383`，`pc 36270`，2 层，帧摘要 `c66c978a663880a4` | `R27\|PUB\|tag=capture` |
| 转场起点 | `u1384`，`pc 36334`，1 层，帧摘要 `3edc6f9fceab5325`，`effect=AdditiveFlash` | `R24\|U\|1384` |
| 参数 | idx **22**、style **0**、mode **2**、primary **1.0 s**、secondary 0、`capture=1`、`dur=1000` | `R27\|TRANS\|pc=36334` |
| 时钟 | 63 个 `effect_tick`；其中 16 条 `captured_progress`、47 条 `transition_presentation` | `u1384..u1574` |

`u1383 → u1384` 之间没有任何 `R24|U`，这一点 R27A 已核定，本轮不重新论证。

## 3. 效果编号 22 在哪里被消费

| 环节 | 拿到什么 | 证据 |
| --- | --- | --- |
| 脚本字节 | `0x65` 的 `i16` 索引 22、style 0、两段时间、mode 2 | 档案字节（R27 §6） |
| `TransitionParameters` | `effective_index() == 22`、`timing_plan` 得 1000 ms / 0 | `advhd-script` 解析（静态，R14 已核布局） |
| `advhd-probe` 的 `0x65` 分支 | `22 if pacing_scene && !parallel_active() => Some(CapturedTransition::AdditiveFlash)`，并断言 style/mode/时长组合在已验证子集内 | `crates/advhd-probe/src/lib.rs` 约 4944 行 |
| `TransitionClock` | style 0 → 线性进度 `p = elapsed / duration` | `transition_clock.rs` 55–66 行 |
| 桥接 | 收到的是**类型化枚举** `CapturedTransition::AdditiveFlash`，只用于 `compose_transition` | `bridge.rs` 1685 / 1716 行 |
| Kotlin | **什么都收不到** | 见 §5 |

也就是说：编号 22 的最远传播点是桥接里的 Rust 枚举；跨 JNI 的字符串协议里没有它。

## 4. 源帧、目标帧、进度、结束清理，各自从哪里来

| 项 | 产生处 | 形态 | 去向 |
| --- | --- | --- | --- |
| **源帧** | `pc 36270` 的 `0x64` → `SceneUpdate::Capture { render }` | 一帧完整 ARGB | 桥接 `store_scene_capture` 克隆进 `captured`；同时发 `C` 给 Kotlin，Kotlin 存成 `capturedFrame` 位图 |
| **目标帧** | `pc 36275` 装入的白层后的 `render_scene` | 一帧完整 ARGB | 转场起点 `render()` 与每次带 `target` 的进度更新 |
| **进度** | `TransitionClock`，每 tick 16 ms | `f32`，style 0 线性 | 探针每 4 tick 发一条 `captured_progress`（16 条），其余 tick 发只读样本（47 条）；桥接把两者都合成成帧 |
| **结束清理** | `tick.completion_event` → `complete=true` | 目标帧 | 桥接 `captured_transition.take()` 释放捕获/目标两帧并发送最后一帧；Kotlin 只应用这一帧，没有"结束"消息 |

关键点：**源帧在桥接里用的是 Rust 自己保存的 `captured`，不是 Kotlin 的 `capturedFrame`。**
Kotlin 那份位图只在 `startCrossfade` 里被读（`clearCrossfade` 之外的唯一读者），而这条路径
不会走 `startCrossfade`。

## 5. 桥接到底发了什么

| 更新 | 桥接动作 | 线上字符串 | 帧 |
| --- | --- | --- | --- |
| `Capture` | 存捕获、发事件 | `C` | 捕获帧 |
| `CapturedTransitionStart` | `initial = previous.compose_transition(&next, effect, 0.0)` | `V\t36334\t0\t0` | 起点合成帧 |
| `CapturedTransitionProgress` | 每条都重新合成 | `M\t36334\t{render_us}` | 该进度帧 |
| `TransitionPresentation::Captured` | 受 `pacing.present_idle(false)` 闸门，可丢 | `M\t...` | 该进度帧或丢弃 |
| 完成 | `captured_transition.take()` | `M\t...` | 目标帧 |
| `TransitionCanceled` | 清三个捕获槽 | `VCANCEL` | 无 |

三件事因此是可证的（源码推断）：

1. **效果编号不下传。** `V` 行只有 `pc / duration / delay`，而捕获转场固定发 `0\t0`。
2. **时长不过桥。** 1.0 s 只存在于 63 个 tick 与 `FramePacing` 的墙钟节流里；剧情路径上
   Kotlin 的 `nativeEffectDuration` 只接 `Picture` 的 fade（探针只在效果 0 且控制器启动时
   给出 `SceneFade`）。
3. **进度不过桥。** `M` 行的第三个字段是 `render_us`（渲染耗时），不是进度；Kotlin 也不解析它
   作为时间轴。

## 6. Kotlin 收到什么，能拿它做什么

`MainActivity.kt` 的三个分支（2289 / 2294 / 2310 行）：

- `C`：`capturedFrame = nativeBitmap(nativeTakeFrame(null))`，只存不画。
- `M`：`applyNativeFrame()` 整帧替换，日志里只记 `render_us`；没有进度、没有补间。
- `V`：`clearCrossfade()` → `applyNativeFrame()`；`duration != 0` 才 `startCrossfade`。

判断：**现有实现不能把收到的参数用于效果 22。** 它没有第 22 号效果的概念，也没有源帧/目标帧
的配对、进度或时长；唯一与"转场"有关的机制是 `startCrossfade`——把 `capturedFrame` 盖在新帧上
做 1→0 的 alpha 淡出。这条路径在效果 22 上不会触发，因为 `V` 的 duration 是 0。

这不是"参数被误用"，而是"呈现责任在 Rust 侧"：真正"把参数用于效果"的是桥接里的 Rust——
`effect` 决定 `compose_transition` 走哪个 match 分支，`progress` 决定混合系数；Kotlin 只消费
结果。它的正确性因此完全取决于桥接合成出的像素，代价是可证的三种能力缺失：不能按效果类型
分支、不能补间、不能在丢帧时自行外推。

顺带一条可证的状态事实：`clearCrossfade()` 在 `V` 开头无条件执行，所以捕获转场起点会取消
任何仍在运行的 crossfade；本路径上一条视觉事件是 Motion，没有正在运行的 crossfade，故本轮
没有观感后果。`capturedFrame` 也不在 `V`/`M`/完成时清空，只在下一次 `C`、`VCANCEL` 或停止
时被覆盖/置空。

## 7. 与已有原处理器证据的对照

已有证据（`docs/WS2_TRANSITION_PARAMETERS.md`、`docs/IYO_MAINLINE_VALIDATION.md`、
`docs/compatibility/otohime-ws2-round34.md`）：

| 项 | 原处理器记录 | Rust 侧 | 是否可证不同 |
| --- | --- | --- | --- |
| 处理器 | 效果 22 → `0x5196F0`（原进程内实测表项） | `AdditiveFlash` | 否（同一编号） |
| p < 0.5 | 复制目标、全幅恢复旧捕获，再以 bltBasic **P6** 叠目标，alpha **2p** | base=旧捕获，overlay=目标，alpha 2p | 否（同式） |
| p ≥ 0.5 | 保留目标，P6 叠旧捕获，alpha **2−2p** | base=目标，overlay=旧捕获，alpha 2−2p | 否（同式） |
| 混合 | P6 = `SRCALPHA/ONE`（加法） | `rgb + add*alpha` | 否（同式） |
| 曲线 | style 2 / style 1 的中点 alpha 实测 `0.58578646` | 曲线 2/1 由时钟缓动，style 0 线性 | 否（曲线映射已实现） |
| style 0 实例 | `IYO_12@0x1B8C5`：效果 22、样式 0、3 s、模式 0，证据是点击/时钟，不是像素 | 线性 p | **像素未证** |
| 像素对照 | 文档明确"不宣称已绘制转场效果" | CPU 参考合成 | **无对照记录** |

所以：**在公式层面找不到可证差异；能证的差异都在宿主侧**，且都不是"Rust 算错了"：

- **D1 起点帧语义。** R27 的 `u1384` 是探针示例对 `render()` 求值的结果（目标闭包，1 层白）；
  桥接在起点做的是 `compose(prev, next, 0.0)`，返回值等于 `prev`（捕获帧，2 层旧画面）。
  合成小图实测 `equals_source=1 / equals_target=0` 直接支撑这一点。
- **D2 帧的密度。** 原处理器的隔离实验按 tick 取样（例如效果 15 的 0/16/250/499、效果 25 的
  0/125/250/375、效果 30 的 250/500），效果 22 只留了中点一个样本；桥接则明确允许在
  `present_idle` 为假时丢掉 47 条可选样本。生产路径的 `nativePoll` 一次返回一条事件，Kotlin
  的 `poll` 处理完一条视觉事件就让出到下一个 `Choreographer` 帧。丢多少取决于手机，本轮
  没测（N5）。
- **D3 参数可达性。** 见 §5/§6：Kotlin 拿不到 22/style/mode/时长/进度。
- **D4 清理寿命。** Rust 在完成事件上 `take()` 掉两帧；Kotlin 的 `capturedFrame` 要等到下一次
  `C` 或 `VCANCEL` 才释放（`C` 覆盖、`VCANCEL` 置空、停止时置空）。

## 8. 本地合成小图实跑（唯一的实际运行）

在隔离副本里用**桥接同一个** `Frame::compose_transition`，输入是 8×4 的合成渐变源与纯白目标
（`rounds/r28/instrumentation/r28_additive_flash.rs`）。摘要以 FNV-1a/64 对 u32 像素序列计算，
与 R27 的 `stats()` 同一定义。

| 观测 | 结果 |
| --- | --- |
| `p=0` 起点 | 与源帧逐字节同摘要（`6a39b6eaa5b5eda5`），**不等于**目标 |
| `p=0.25` | 首像素 `ffa8bcff`、末像素 `ffe0ecff`（源 + 0.5×白） |
| `p=0.499` | 已是纯白（该合成源较亮，加法提前饱和） |
| `p=0.5 / 1.0` | 与目标同摘要 |
| style 0 时钟 | 63 tick，首帧 p=0.016，末帧 p=1.0，`elapsed=1000` |
| 该渐变源的饱和点 | 第 27 tick（p=0.432）；中灰源（`ff808080`）第 16 tick（p=0.256） |
| 1280×720 纯白画布 | `3edc6f9fceab5325` —— 与 R27 `u1384` / `u1574` 的摘要**完全相同** |
| 1280×720 不透明黑画布 | `81faffa9fa536325` —— 与 R27 `pc 911` 的"全黑"摘要相同 |
| 全零（alpha=0）画布 | `4bd87a07a4536325`，与前两者都不同 |

两条用途要分清：

- 画布摘要相同只说明"R27 那一帧的像素等于一张纯白画布"，**不说明**它由哪一层画出，也不说明
  缓冲身份（R27 §5 的界限继续有效）。
- 饱和点的两个 tick 数只属于这两个合成源；真实捕获帧只留了摘要 `c66c…`，像素没有入仓，
  所以"玩家在第几毫秒看到纯白"**不能**从本轮推出（N2）。

## 9. 界限

以下五条本轮没有证据，报告里不当作结论，与证据 JSON 的 `not_established` 一一对应：

1. **N1 设备帧率。** 没有 APK、设备或录屏；帧密度是从 `present_idle` 与
   `Choreographer` 轮询推出来的，不是测出来的。
2. **N2 真实捕获帧的饱和时刻。** R27 只有摘要，没有像素；§8 的两个 tick 数来自合成源。
3. **N3 与原处理器的逐像素一致。** 效果 22 没有原版绘制对照记录，style 0 只有时钟/点击证据；
   "公式相同"不等于"每个 tick 的像素相同"。
4. **N4 玩家看到的第一帧是白还是旧画面。** 桥接源码指向旧画面，R27 记录指向白；两者是
   不同宿主对同一更新的处理，设备侧未观测。
5. **N5 丢帧的可见程度。** 跳过规则是源码事实，具体丢多少、是否被察觉未测。

另有范围限制：原版 `AdvHD_CN.exe` 未启动、未附加、未注入；全部"原处理器"陈述都来自仓库
`docs/` 的既有记录，本轮没有新增原版动态证据。

## 10. 证据与复现

`rounds/r28/`：

- `REPORT.md`：本文件。
- `fixtures/runs/20261119T144500Z/R28-ADDITIVE-FLASH-20261119T144500Z.log`：87 行合成小图输出
  （`sha256=215395582258b37486cb5eadc6b1924df1ef685b8ecfe102575bdebfdd9d8dcb`）。
- `fixtures/R28-ADDITIVE-FLASH-20261119T144500Z.json`：断言、来源摘要、差异表与 5 条未证。
- `fixtures/R28-CHECK-20261119T144500Z.json`：独立自检。
- `instrumentation/r28_additive_flash.rs`：跑出上面日志的示例（只调用公开的
  `Frame::compose_transition`，不含游戏资源）。
- `tools/r28_evidence.py`、`tools/plan_r28_check.py`：可重复运行、输出幂等。

复现（隔离副本，不碰生产树）：

```
cp rounds/r28/instrumentation/r28_additive_flash.rs \
   <WORKSPACE>/r25-rust/crates/advhd-probe/examples/r28_additive_flash.rs
cd <WORKSPACE>/r25-rust
CARGO_TARGET_DIR=<WORKSPACE>/advhd/target cargo run -q --offline --locked \
  -p advhd-probe --example r28_additive_flash
rm crates/advhd-probe/examples/r28_additive_flash.rs
```

复用的 R27 日志按 `sha256=b3058d5c…` 锁定；本轮没有重跑 VM，也没有新增探针通道。
`<WORKSPACE>/advhd` 保持 HEAD `0f9e35b`、工作树干净，只借用其 `target/` 缓存。

合规：日志与 JSON 只含尺寸、进度、像素值、摘要与哈希，没有游戏像素、脚本正文或音频字节；
没有把任何游戏资源复制进仓库。
