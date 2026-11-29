# R18A · 桥接证据的定向更正：`C` / `V(0)` / `C` / `V(+)`

仅离线。**不重跑** R16/R17/R18 的任何 Rust 部分，不编译、不注入、不上设备。输入只有两样：
R18 那次运行的 203 行日志（实测更新流），以及运行时 `HEAD = 0f9e35b` 的桥接与 Kotlin 源码
（静态）。本轮新增 0 行插桩、0 个二进制、0 张截图。

## 1. 摘要

R18 的三处表述超出了那次运行能支撑的范围，本轮逐条收回：

| # | R18 原文 | 本轮判定 |
| --- | --- | --- |
| 1 | 「`C` 事件在桥接处**必然**随之产生」 | 只到「VM 发布了 `Capture` 更新」（实测）。`C` 是桥接源码的静态映射，本轮桥接没有运行，**产生未观测** |
| 2 | 「它在桥接层**已经作为 `C` 事件送达**」 | 撤回。「送达」意味着 Kotlin/设备收到；本轮无桥接日志、无设备，**收取未证** |
| 3 | §8(3)「若在 35362 的 `C` 之后、下一条 `C` 之前出现一个 `duration != 0` 的 `V`……两边给出不同的可见结果」 | 该字面场景**不能由当前生产路径生成**（§8 证明链）。撤回「可复现的分歧窗口」 |

一句话：**四件事的顺序是实测的，桥接与 Kotlin 的动作是源码静态的，设备结果是未证的；
R18 把第二层写成了第一层，又把一个自相矛盾的场景写成了契约缺口。**

## 2. `superseded`：逐条更正

> 用户所指的「§7 假设场景」在 R18 文本里位于 **§8(3)**（R18 §7 是 35284 对照表）。
> 本轮按内容定位，§7 与 §8(3) 都改。旧文件不动，更正只写在这里。

### 2.1 §1 表格「是否发布 Capture」

- 旧：「**发布**。第 132 条更新 `capture#2`，`C` 事件在桥接处必然随之产生」／等级「实测（更新）/ 静态（`C`）」。
- 新：**VM 发布了 `Capture`**（实测：第 132 条更新 `capture#2`，`fnv=81faffa9fa536325`）。
  按 `bridge.rs:1554-1566`，若该更新进入 Android 桥且 `quiet=false`，桥接会
  `store_scene_capture` 后 `events.send(("C", Some(frame)))`；**本轮没有运行桥接**，
  `C` 是否被发出未观测。等级改为「实测（更新）/ 静态（桥接代码）/ 未证（发送与收取）」。

### 2.2 §1 末句

- 旧：「但它在桥接层已经作为 `C` 事件送达，Kotlin 侧不会因此清除。」
- 新：「**若**桥接把该更新映射为 `C`，Kotlin 会把帧存进 `capturedFrame`（`MainActivity.kt:2289`）；
  零时长 `V` **不清**这个缓存（`MainActivity.kt:2310-2316`），这是源码静态事实。C 是否发出、Kotlin 是否收到，
  本轮未证。」

### 2.3 §8(3)

- 旧：「若在 35362 的 `C` 之后、下一条 `C` 之前出现一个 `duration != 0` 的 `V`，Kotlin 会拿这张
  『VM 已丢弃』的帧做淡入……两边对同一条脚本给出不同的可见结果。……契约上这个洞是存在的。」
- 新：该场景**不可生成**。正时长 `V` 蕴含派发时 `capture_present=true`；Clear 之后要再为真，
  必须先有一条新的 `0x64`；而场景入口下这条 `0x64` 的 `Capture` 更新一定发布，也就一定先有
  `C` 覆盖 UI 缓存。所以「用已丢弃的帧做淡入」这一步走不到（详见 §8）。
  残留的只是两条**条件性**路径（开场入口的低 pc、`quiet` 翻转），本轮未观测，
  **不得写成已发生的显示差异**。

### 2.4 README R18 段末句

- 旧：「于是『VM 已丢弃、UI 仍持有』这个分歧窗口在契约上存在。」
- 新：「VM 丢弃捕获时不过桥；UI 缓存要等下一个 `C` 或 `VCANCEL` 才更新。但在场景入口下，
  下一个正时长 `V` 之前必有一条新的 `0x64` 与它对应的 `C`，所以这个缓存差不会被正时长 `V` 消费。」

## 3. 四件事：顺序、映射、缓存读写

| 更新 | VM（实测） | 桥接（静态） | Kotlin（静态） | 缓存 | 设备 |
| --- | --- | --- | --- | --- | --- |
| `U132` | `Capture` #2，黑帧 `81faffa9fa536325` | `store_scene_capture` → `send(("C", frame))`（`bridge.rs:1559/1566`） | `capturedFrame = nativeBitmap(nativeTakeFrame(null))`（`MainActivity.kt:2289`） | **写 1** | 未证 |
| `U133`、`U134` | `other`（R18 未分类；不是 `Capture`/`Picture`） | — | — | — | — |
| `U135` | `Picture pc=35591`，`fade=None`；`started=false`、`batch_end=true`、`capture_present=false` | `fade` 为 `None` ⇒ `(0,0)`（`bridge.rs:1569-1571`），发 `V\t35591\t0\t0`（`bridge.rs:1574`） | `clearCrossfade()` → `applyNativeFrame()` → `duration==0` **不**调用 `startCrossfade`（`MainActivity.kt:2310-2316`） | **读 0 / 写 0** | 未证 |
| `U136` | `other` | — | — | — | — |
| `U137` | `Capture` #3 | 同 `U132` | `capturedFrame` 被覆盖（`MainActivity.kt:2289`） | **写 1（覆盖 #2）** | 未证 |
| `U138` | `Picture pc=35690`，`fade=1500:0`；`started=true`、`capture_present=true` | 发 `V\t35690\t1500\t0`（`bridge.rs:1574`） | `duration!=0` ⇒ `startCrossfade`，读 `capturedFrame`（`MainActivity.kt:2316/2092`） | **读 1（读到 #3）** | 未证 |

窗口内缓存账：**写 2、读 1**；`V(0)` 既不读也不写；`VCANCEL` 没出现（`U133`–`U136` 里没有任何
取消事件，日志也没有 `VCANCEL`）。

三点必须一起读：

1. **`V(0)` 是这两次捕获之间唯一的 `Picture`**。`U133`、`U134`、`U136` 是未分类更新，R18 没有
   解析它们的类型；但更新计数与 R17 逐字节相同，所以「中间没有别的捕获/画面发布」在
   「同一次运行、同一窗口」的意义上成立。
2. **正时长 `V` 落在第二次 `C` 之后**（`U137` → `U138`），不是第一次之后。它读到的只可能是
   `capture#3` 的帧，不是 `capture#2` 的。
3. **两次 `C` 的帧摘要完全相同**（都是 1 色黑帧）。所以即使读错帧，像素上也看不出来——
   这正是本轮不能拿像素反推缓存身份的原因。

## 4. `capturedFrame` 的读写全集

Kotlin 侧这个字段一共 6 次出现（`grep` 可数）：1 次声明、3 次置 `null`、1 次 `C` 写入、
1 次读取。

| 行 | 动作 | 触发 |
| --- | --- | --- |
| `141` | 声明 `Bitmap? = null` | — |
| `1573` | `= null` | 开场/菜单清理（`clearOpeningKeeping`） |
| `2289` | `= nativeBitmap(nativeTakeFrame(null))` | `"C"` |
| `2292` | `= null` | `"VCANCEL"` |
| `3098` | `= null` | `onDestroy` |
| `2092` | `checkNotNull(capturedFrame)` | `startCrossfade`，**唯一读取点** |

因此「VM 丢弃捕获」这件事在 UI 侧没有任何直接对应物：`clear_captured_layer()` 只改
`injected_capture`（`lib.rs:1872-1874`），不发更新；`clearCrossfade()` 只取消动画、清 overlay，
不碰这个字段（`MainActivity.kt:2084-2089`）。UI 要换帧，只有下一个 `C`（`MainActivity.kt:2289`）或 `VCANCEL`（`2292`）
或整场重置（`1573`）。这是静态事实，本轮没有设备去确认它何时发生。

## 5. 运输层：帧是「每事件一个槽」，不是「一直有效的一个槽」

这一点 R18 没写清，容易和上面那个应用层缓存混为一谈：

- 队列元素是 `(String, Option<Frame>)`；`nativePoll` 每弹出一个事件就执行
  `s.frame = frame`（`bridge.rs:3025-3029`），**包括 `None`**；
- Kotlin 在同一次 `run()` 里先派发字符串，`"C"`/`"V"` 分支立刻 `nativeTakeFrame` 把这个槽
  `take()` 走（`bridge.rs:3230-3237`），单线程、无并发 `poll`。

所以：**运输层**按事件配对，`C` 取到的是 `C` 自己那一刻 `render()` 的帧；**应用层**的
`capturedFrame` 才是跨事件缓存。R18 §8 表格写的 `("C", frame)` 在 Rust 队列这一层是对的，
但线上字符串只有 `"C"` 两个字节，帧走侧槽——不妨碍结论，但措辞要分清两层。

## 6. 桥接的两道门

`C` 和 `V` 都不是无条件发出的：

1. **`quiet` 过滤**：`QuietEvents::prepare` 在 `quiet=true` 时把 `C`、`V` 与 `T`/`M` 等一起丢弃
   （`quiet_events.rs:147-170`，`"C"` 在 155、`"V"` 在 157）；`presentation_frame` 在 `quiet`
   下还会把画面预渲染后丢掉（`61-71`）。
2. **发布 gate**：`Capture` 更新只在
   `callback_session || (origin == script_identity && (transferred || pc >= 10269))` 时发布
   （`lib.rs:5522-5525`）。同一个谓词也用来决定 `pacing_scene`（`4908-4910`），两者在本轮
   场景里同真同假。

本轮三次请求的 pc 是 35284、35362、35682，**全部 ≥ 10269**，所以走 `pc >= 10269` 这一支；
三次都有 `CAP-EMIT`，说明 gate 在运行中是开的。**但 gate 开只等于「VM 决定发布更新」，
不等于「桥接发出 `C`」**——桥接代码那次运行根本没参与编译。

## 7. 零时长 `V` 到底做了什么

`pc 35591` 的记录是 `0x65`、主 0.0、模式 2、无资源。派发时 `capture_present` 还是真
（35284 留下的），走 `TimingPlan::Clear`（`transition_session.rs:96`）→ `clear_captured_layer()`
→ `injected_capture=false`；`started` 保持 `false`，`batch_end = capture = true`，
所以仍发布 `Picture`，但 `fade` 为 `None`（`lib.rs:5127-5141`）。

到了 Kotlin，`V` 分支依次：`clearCrossfade()`（取消在飞动画、清 overlay，**不清缓存**）→
`applyNativeFrame()`（把这次的画面贴到背景）→ `duration == 0` 所以不 `startCrossfade`。
净效果在 UI 侧是「瞬时切到目标帧」，缓存原样保留。

一个 R18 没提的细节：`clearCrossfade()` 会**取消正在进行**的 crossfade。35591 到达时
35348 那次 1 秒淡入是否已经结束，取决于设备上的真实时序；本轮无设备，**未证**。

## 8. 假设场景能不能生成

### 8.1 证明链（全部静态，行号在 `HEAD=0f9e35b`）

1. `Picture.fade` 为 `Some` 需要三个条件同时成立：`effective_index()==0`、
   `TimingPlan::Start`、`started==true`（`lib.rs:5127-5141`）。
2. `started` 在本路径上只有一处赋值：`if capture { ... started = try_start(...) }`
   （`transition_session.rs:92/94/107`）；`capture` 为假时块不进入，`started` 恒 `false`。
3. 所以 **`fade=Some` ⇒ 该次派发时 `capture_present==true`**。
4. `capture_present` 的唯一置位是 `0x64`（`lib.rs:5568`）；清零有三处：Clear（`1873`）、
   selected-registration 完成（`1805`，`transition_completion.rs:21-33`）、快照复位（`5424-5426`）。
   普通完成**不**清（`transition_completion.rs:38-49`）。
5. 零时长 `V` 走 Clear，把标志清掉（`transition_session.rs:96`）。这也有运行读数佐证：
   `35591` 的 `PIC-PARAMS` 里 `capture_present=false`，而 `batch_end=true`。
6. 因此 `V(0)` 之后若还要出现 `V(+)`，**其间必有一条 `0x64`**。
7. 场景入口 `StoryEntry::Scene` ⇒ `is_opening=false` ⇒ `transferred` 初值 `true`
   （`lib.rs:1114/2637`），发布 gate 的 `transferred` 一支恒真，故该 `0x64` 的 `Capture`
   一定发布，`C` 先于任何后续 `V(+)`。
8. 第 6、7 条合起来与「下一条 `C` 之前出现 `V(+)`」矛盾。**R18 §8(3) 的字面场景为空。**

### 8.2 四条候选路径的判定

| 路径 | 前提 | 判定 | 依据 |
| --- | --- | --- | --- |
| A 字面场景 | Clear 后直接用已丢弃的帧做 `V(+)` | **不可生成** | `V(+)` 要求 `capture_present=true`；Clear 后只能由新 `0x64` 置位，而它必先发 `C` |
| B 场景入口 gate 抑制 | `transferred=false && pc<10269` | **不可生成** | 场景入口 `transferred` 初值就是 `true`（`lib.rs:2637`） |
| C 开场入口 gate 抑制 | `StoryEntry::Opening`，`transferred=false`，`pc<10269` 的 `0x64` | **条件性，未观测** | 字节码候选存在：`anna_1_07` 有 **27/251** 条 `0x64` 在 10269 以下（最小 `pc 40`，R15 解码）；是否执行取决于控制流 |
| D `quiet` 在 C 与 V 之间翻转 | 恢复/回放边界恰好落在 `0x64` 与 `0x65` 之间 | **条件性，未观测** | `quiet=true` 时 `C`、`V` 一起被丢（`quiet_events.rs:147-170`）；只有边界正好卡在中间才会只剩一侧 |

C 与 D 都**不是**本轮观察到的现象，也都**不能**写成「已发生的显示差异」。它们只说明：
「VM 状态和 UI 缓存没有共同的清除信号」这件事在契约上仍然值得记录，但它的可见后果需要
另外一台设备、另外一次运行去证。

### 8.3 顺带更正一处措辞

R18 §8(1) 说「Kotlin 的规则是最近一次 `C` 存下来的帧，喂给下一个 `duration != 0` 的 `V`」——
这句作为 UI 规则没错，但不能推成「VM 已经丢掉的帧会被下一个 `V(+)` 用上」。VM 侧对同一条
`V(+)` 有自己的前置条件（第 3 条），两侧能对上，靠的是 `0x64`/`0x65` 与 `C`/`V` 的一一对应，
不是靠帧的身份。

## 9. 与 `pc 35284` 的对照：保留什么、降级什么

R18 §7 的表在「Rust 侧差别」这一列仍然成立，逐项都能回到日志：

- 35284 进门前 `capture_present=false`，35362 进门前 `true`（`CAP-STATE` 两行）；
- 前者的捕获被 35348 的 1.0 秒 `V(+)` 消费（`started=true`、`fade=true`）；
- 后者的捕获被 35591 的零时长 `V(0)` 清掉（`started=false`、`capture_present` 由真变假）。

要降级的是「Android 可见后果」这一列的读法：它不是观察，是**按源码的预测**，而且预测的
结论是「没有可见差异」——两处捕获、两处 `Picture` 都是同一张黑帧，`V(0)` 又不产生动画。
R18 把它写成「分歧窗口」，与本轮第 8 节的证明相反。

## 10. 未证

- **`C` 的产生与收取**：桥接代码在本轮没有运行；没有 `C` 的日志、没有 `adb`、没有设备。
- **设备上的可见结果**：无设备、无截图、无录屏。`V(0)` 是否取消了在飞的 crossfade 也未证。
- **条件性路径 C/D 是否真实发生**：`anna_1_07` 的低 pc `0x64` 只是字节码候选；`quiet` 的
  真实取值序列本轮没有观测。
- **原版在这些 pc 上的行为**：未证，本轮只对这次 Rust 运行与当前源码作结论。
- **捕获缓冲是否取自屏幕**：未证；三帧同摘要不构成来源证明。

## 11. 核对

- 证据 `tools/r18a_evidence.py`：**123 条断言，0 失败**。分三组：
  日志侧（U 序号、`PIC-PARAMS`/`CAP-STATE` 字段、三次 `CAP-REQ` 的 pc 与操作码、
  两次捕获之间没有 `dur=`）；源码侧（6 个文件的 SHA-256、49 个锚点行号现算、
  7 条不变量、`capturedFrame` 的 6 次出现）；可生成性侧（251/27、最小 pc 40、
  场景入口 `transferred=true`）。
- 自检 `tools/plan_r18a_check.py`：**108 项，0 失败**。逐条把报告里的数字与证据 JSON 对齐，
  并检查 R18 未被改动、`rounds/r9h/REPORT.md` 的既有改动仍在、运行时 HEAD 未变、冻结清单未变。
- 本轮**没有**新增补丁、没有新增 Rust 文件、没有编译产物。

## 12. 复现

```bash
cd <WORKSPACE>/otome-no-tsurugi-research
python rounds/r18a/tools/r18a_evidence.py
python rounds/r18a/tools/plan_r18a_check.py
```

两个脚本都不碰运行时仓库：前者只读 R18 日志、R15 解码日志与源码，写出本轮的证据 JSON；
后者只读报告、证据与 git 状态，写出本轮的 CHECK JSON。不启动游戏、不编译。

## 13. 边界

- 仅离线：未启动、附加或注入原版进程；未回调、未操作其他窗口、未发通知。
- 只更正表述与可生成性判断，不新增运行读数；R18 的实测数字全部保留。
- 报告与证据只给偏移、行号、长度、哈希与摘要；不含脚本正文与帧图像。
- 树外冻结：678 文件、missing 0 / extra 0、`hash_mismatches = 1`
  （仍只 `RESPONSE-R9-ACCEPTANCE.md`，裁决 B 开放）。
- `rounds/r9h/REPORT.md` 的既有工作区改动保持原样，未暂存、未回滚、未提交。
