R15 报告：第 4 条 capture 与第 5 条 Picture（pc 35348）

# 1. 摘要

沿 R13A 同一次运行的第 4、5 条更新往前追，四个问题各有明确等级：

| 问题 | 结论 | 等级 |
| --- | --- | --- |
| 这段属于哪个脚本 | 先由 REPLAY_EXE 的 `0x07`（pc 88）转到 `ANNA_1_07`；`pc 35348` 是该脚本第 6 条（Rio1.arc，正文 130,288 字节）的记录起点 | 实测（解码器 + 档案字节双证） |
| 触发记录是什么 | `0x65`，14 字节：效果 0、样式 0、**主 1.0 秒**、次 0、**模式 2**、空回调 | 实测（两路一致） |
| 捕获从哪来 | 执行的是 `pc 35284` 的 `0x64`，捕获的是**当时屏幕上那一帧**（与前一条 Picture 同一指纹），`replace_active_source=false` | 捕获程序与帧内容实测；**具体 pc 属推断** |
| 这一帧与前一帧什么关系 | 三帧（pc38、捕获、pc35348）**像素完全相同**；1 秒淡入是从黑帧淡到同一个黑帧 | 实测 |
| Android 会看到什么 | `C` + 一帧，然后 `V\t35348\t1000\t0` + 同一帧；有捕获时启动 1 秒 crossfade，像素不变但文本被清 | 静态契约，本轮无设备 |

一句话：**这不是"画面变了"，而是"同一个黑帧被捕获、又被 1 秒淡入重新发布一次"，同时脚本按模式 2 等这 1 秒走完。**

# 2. 两条更新的原始读数

本轮用同一入口（`StoryEntry::Scene { selection: 1, permanent_flags: [1100] }`，`run_scene_probe_with_lazy_frames`）重跑，得到与 R13A 逐字相同的三行：

```
R15|U|3|picture|pc=38|fade=none|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
R15|U|4|capture|replace_active=false|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
R15|U|5|picture|pc=35348|fade=some|dur=1000|delay=0|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
```

R13A 的旧日志（`82206df2…`，按哈希比对未改）里只有 `fade=false`/`fade=true` 的布尔值；本轮补上的是 **dur=1000、delay=0** 与**捕获帧的指纹**。三帧 FNV-1a64 全是 `81faffa9fa536325`，颜色数都是 1，首像素都是 `ff000000`。

# 3. 脚本与触发记录

## 3.1 从 REPLAY_EXE 到场景脚本

`REPLAY_EXE`（Rio.arc #85，正文 546 字节，46 条记录，**0 条 `0x64`**）在 pc 88 是一条 `0x07`，操作数是脚本名 `ANNA_1_07`；VM 的 `transfer_script` 把 `pc` 置 0（`session.rs`）。所以场景从这里开始执行。

`anna_1_07`（Rio1.arc #6，条目 130,296 字节、正文 130,288 字节）解码为 **6,824 条记录**，含 **251 条 `0x64`**。

## 3.2 pc 35348 是记录起点

两路独立确认：

- 解码器：`R15|BOUNDARY|…|is_record_start=true|used_elsewhere=0`，`R15|RECORD|…|opcode=65|next=35362`；
- 档案字节（Python 独立 ROR2 解码）：`65 0000 00 0000803F 00000000 02 00`，14 字节，下一字节正好是 35362 的 `0x64`。

| 偏移 | 字节 | 字段 |
| --- | --- | --- |
| 35348 | `65` | opcode `0x65` |
| 35349–35350 | `00 00` | 效果索引 0 |
| 35351 | `00` | 样式 0 |
| 35352–35355 | `00 00 80 3f` | 主时长 1.0 秒（`0x3F800000`） |
| 35356–35359 | `00 00 00 00` | 次时长 0.0 |
| 35360 | `02` | **模式 2** |
| 35361 | `00` | 空回调串终止符 |

操作数 SHA-256 `93e7dd49…`。1.0 × 1000 = 1000 ticks，与实测 `dur=1000` 相等；`0.0 × 1000 = 0` 与 `delay=0` 相等。

## 3.3 紧邻的前导块

| pc | opcode | 内容 |
| --- | --- | --- |
| 35284 | `0x64` | 捕获（操作数 `[00]`） |
| 35286 | `0x37` | 清层 `*` |
| 35289 | `0x33` | 装载背景：层名 4 字节（`374ba50c…`）、资源名 12 字节（`a10cfc64…`）、选项 `01 01` |
| 35310 | `0x04` | 层序（操作数 `LAYER_ORDER`） |
| 35323 | `0x46` | 属性写（同名层，24 字节操作数） |
| **35348** | **`0x65`** | 1 秒、模式 2 的转场 |

# 4. 捕获来源

## 4.1 不可能是 REPLAY_EXE

`REPLAY_EXE` 解码后 `0x64` 计数为 **0**。所以第 4 条更新只能来自转移后的 `anna_1_07`。

## 4.2 为什么是 pc 35284（推断，但被观测唯一确定）

`pc 35348` 之前共有 **85 条 `0x64`** 与 **84 条 `0x65`**。逐条检查"该捕获之后、35348 之前有没有 `0x65`"：

- 84 条捕获有后继转场，只有 **35284** 没有；
- 转场在 `pacing_scene` 为真时会发布 Picture（`lib.rs` 的 gate），而本轮更新的第 5 条之前**没有任何 Picture**；
- 所以若执行的是别的捕获，第 4、5 条之间必然夹着一条 Picture。事实没有。

因此执行的是 35284。**但这仍是推断**：`Capture` 更新不带 `pc`，已验收日志里也没有逐指令轨迹。要把它变成实测，需要给捕获更新加一个 pc 字段或一条逐指令 trace——本轮按"优先复用"没做。

## 4.3 捕获的内容

捕获帧与前一条 Picture 的指纹**完全相同**（同为 `81faffa9fa536325`），说明捕获的是"当时已经在屏幕上的那一帧"，不是新渲染的画面。`replace_active_source=false`，即这不是转场中途的重捕获，只是为下一次转场准备一张旧图。

# 5. 为什么这里会有 fade，而 pc 38 没有

两处记录的唯一结构性差别是"捕获在不在"：

- pc 38 的 `0x65` 执行时，宿主捕获标志还是假（R14 已证：同字节只要有捕获，`fade` 就是 `Some((500,0))`）；
- pc 35284 的 `0x64` 之后，探针把 `host.injected_capture` 置真（`lib.rs:5568`，紧接在 Capture 更新之后），于是 pc 35348 的 `0x65` 满足 `started` 的前提，`fade` 才出现。

本条记录的 `fade` 是 1000 ticks，而不是 pc 38 参数里的 500：因为它的主时长写的是 1.0 秒。参数与捕获是两件事——R14 的三变体是"同参数、翻捕获"，本轮是"捕获相同、参数不同"。

# 6. 等待

模式 2 与模式 0 不同：探针在模式 2 下会推一条 `WaitingForTransition` 并循环推进时钟，直到转场完成才继续（`lib.rs` 5030 附近）；模式 0 只派发不等。所以第 5 条 Picture 之后，脚本要等这 1 秒走完。

原版侧：既有文档记录模式 2 登记完成等待、模式 0 不登记（`IYO_06` 原码执行）；**本 pc 没有执行证据**，仍属未证。

# 7. Android 可见后果

桥按契约发两条：捕获时 `C` + 一帧；随后 `V\t35348\t1000\t0` + 同一帧。Android 侧：

- `V` 分支先 `clearCrossfade()`、应用新帧，`duration != 0` 时调 `startCrossfade(nativeEffectDuration(1000), 0)`；
- `startCrossfade` 里 `checkNotNull(capturedFrame)`——没有前一条 `C` 就会抛"转场缺少捕获画面"；
- `nativeEffectDuration` 按效果速度换算，速度 1.0 时 1000 ticks → 1000 ms；
- 同时清空字幕/文本。

**像素上什么都看不到**（同一帧淡到同一帧），但会跑满 1 秒的覆盖层动画并清文本。这是源码静态契约，本轮无设备、未实测。

# 8. 三层边界

| 项 | Rust 实测 | 源码推断 | 原版 | Android |
| --- | --- | --- | --- | --- |
| pc38 无 fade | 是（日志） | — | 未证 | — |
| 捕获帧 = 前帧 | 是（同指纹） | — | 未证 | 收到 `C` |
| pc35348 = 0x65 / 1.0s / mode2 | 是（解码 + 档案） | — | 未证 | 收到 `V\t35348\t1000\t0` |
| 捕获执行于 35284 | 否 | **是**（85/84 排除法） | 未证 | — |
| 模式 2 会等 | 是（日志：Picture 后继续推进） | — | 已证于别处，本 pc 未证 | 异步动画，不等脚本 |
| 1 秒淡入的可见性 | — | — | — | 像素无变化，文本被清（静态） |

# 9. 仍未证清单

- 原版在 pc 35348 是否照建 1000 ms 时钟并登记等待。
- 原版在 pc 35284 捕获到的是哪一帧（是否同样为黑）。
- 捕获更新的确切 pc（需加字段或逐指令 trace）。
- Android 实机对"零像素变化 + 1 秒 crossfade"的观感与耗时。

`0x37` 维持"部分支持"；G02/G04/G08/G10 与 G06 仍 `partial`；原版动态阶段未放行，仍待审。

# 10. 证据与复现

| 文件 | 说明 |
| --- | --- |
| `rounds/r15/tools/r15_capture_next_picture.rs` | 探针夹具：打印每条更新的脚本、捕获帧与 Picture 帧 |
| `rounds/r15/tools/r15_decode_records.rs` | 解码夹具：两条脚本的记录表、捕获/转场计数、35348 邻域 |
| `rounds/r15/tools/r15_evidence.py` | 证据生成器（33 条断言，含档案独立复解码） |
| `rounds/r15/tools/plan_r15_check.py` | 独立自检 |
| `rounds/r15/fixtures/runs/20261118T171500Z/` | 两份日志与证据 JSON |

复现：

```
cp rounds/r15/tools/r15_capture_next_picture.rs \
   <WORKSPACE>/advhd/crates/advhd-probe/examples/
cp rounds/r15/tools/r15_decode_records.rs \
   <WORKSPACE>/advhd/crates/advhd-vm/examples/
R15_SAMPLE_DIR=<本机游戏目录> cargo run -q -p advhd-probe --features lua-menu \
  --example r15_capture_next_picture --offline --locked
R15_SAMPLE_DIR=<本机游戏目录> cargo run -q -p advhd-vm \
  --example r15_decode_records --offline --locked
rm crates/advhd-probe/examples/r15_capture_next_picture.rs \
   crates/advhd-vm/examples/r15_decode_records.rs
python rounds/r15/tools/r15_evidence.py && python rounds/r15/tools/plan_r15_check.py
```

绑定运行时 HEAD `0f9e35b…`，工作树干净；两个临时 example 已删除，未进入提交。

# 11. 边界

- 仅离线：未启动、附加或注入原版进程。
- 本报告与证据 JSON 只给长度与哈希，不写层名、资源名明文；夹具日志保留解码器原样输出（含 `bg01`/`EF_BLACK.PNG`/`st10`，与 R13A 日志同例）。脚本正文、帧图像留在本机。
- R12–R14A 的产物未改动；R13A 日志按哈希复用，本轮只补读数不重算旧结论。
