R14 报告：REPLAY_EXE 的 pc 38——0x65 的参数、无 fade 的原因、三条证据边界

# 1. 摘要

三条结论，各带证据类别：

| 问题 | 结论 | 类别 |
| --- | --- | --- |
| pc 38 是什么 | `0x65` 转场，14 字节（opcode 1 + 操作数 13）：效果 0、样式 0、主 0.5 秒、次 0、模式 0、空回调 | 档案字节，本轮独立解码 |
| 为什么没有 fade | fade 要求"效果 0 且控制器真的启动"，而启动要求"有捕获"；本路径 `capture_present()` 为假，于是整段启动代码没进，`fade` 不存在 | Rust 实测（三变体 + 两条合成记录）/ 探针源码静态 |
| 等待会不会发生 | 不会。模式 0 本身就不登记脚本等待；即便有捕获也如此 | Rust 实测；原处理器侧有同向的已证记录 |
| 转场会不会跑 | Rust 不跑：无时钟、无 `select`、只调了 `prepare`。原版**本 pc** 未证 | 实测 / 未证 |
| Android 收到什么 | 契约上是 `V\t38\t0\t0` 加一帧（无 fade → 时长 0、延迟 0），即立刻换帧 | 静态契约，本轮未执行桥 |

一句话：**首帧没有 fade，不是因为参数写了零时长，而是因为这一刻没有可淡出的捕获画面，运行时的启动前置条件没满足。**参数本身是 0.5 秒。

# 2. pc 38 的字节与参数

`[38,52)` 是一条记录，14 字节：

| 偏移 | 字节 | 字段 |
| --- | --- | --- |
| 38 | `65` | opcode `0x65` |
| 39–40 | `00 00` | `i16` 效果索引 = 0（负数在原处理器里被钳为 0） |
| 41 | `00` | `u8` 样式 = 0 |
| 42–45 | `00 00 00 3f` | `f32` 主时长 = 0.5（位型 `0x3F000000`） |
| 46–49 | `00 00 00 00` | `f32` 次时长 = 0.0 |
| 50 | `00` | `u8` 模式 = 0 |
| 51 | `00` | 空回调串的终止符 |

由 `timing_plan` 换算（本轮实测，不是抄文档）：

| 速度 | 主 ticks | 次 ticks |
| --- | --- | --- |
| 0（正常） | 500 | 0 |
| 1（快） | 165 | 0 |
| 2（跳过） | 0 | 0 |

前导链与 R13 一致：`0:01→16  16:37→19  19:33→37  37:fd→38  38:65→52`。**本脚本 pc 38 之前没有 `0x64`**（本轮扫描计数 0）。

# 3. 为什么发布的是一帧没有 fade 的 Picture

## 3.1 因果链

| # | 环节 | 类别 |
| --- | --- | --- |
| 1 | 记录是效果 0、0.5 秒、模式 0、空回调 | 档案字节，实测 |
| 2 | `fade` 只在 `effective_index() == 0 && TransitionDispatched { started: true }` 时生成 | 探针源码，静态 |
| 3 | `started` 只在 `if capture { ... }` 内尝试，且还要求"没有正在运行的时钟"与 `effect_available(0)` | `transition_session.rs`，静态；三变体实测 |
| 4 | 本路径 `capture_present()` 为假 | 实测：`no_capture` 变体与已验收日志一致；脚本前缀无 `0x64`；探针只在并行路径置 `injected_capture = true` |
| 5 | 于是 `fade` 为 `None`，发布的是无淡入的一帧 | R13A 日志实测，与变体一致 |

## 3.2 一次只翻一个谓词的实测

同一入口 `step_transition`，同一记录 `pc 38`：

| 变体 | capture | effect | started | active | clock | waiting | 宿主调用 | fade |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `no_capture` | 否 | 是 | false | false | 无 | false | 只有 `prepare` | `None` |
| `capture_and_effect` | 是 | 是 | **true** | true | 有，progress 0.0 | false | `prepare`+`select(0,0)` | **`Some((500,0))`** |
| `capture_without_effect` | 是 | 否 | false | **true** | 无 | false | 只有 `prepare` | `None` |

三个变体的 PC 都前进到 52；差别只在 `started`、`active`、`batch_end` 与 `fade`。所以"没有 fade"的可解释部分完全落在第 4 环：**同样的字节，只要捕获存在，fade 就是 `Some((500, 0))`**。

第三行还照出原处理器的一条注记在实现里的样子：启动失败被忽略，`transition.active` 仍置真，于是这一轮不会有任何完成事件——代码注释写明"a missing effect can leave a registered wait unresolved. Never auto-complete it"。

## 3.3 模式与捕获闸门的分工

用两条合成记录（日志标 `SYNTH`，非档案字节）把两件事分开：

| 合成变体 | started | waiting | wait_blocks |
| --- | --- | --- | --- |
| `mode 2` + 捕获 | true | **true** | true |
| `mode 2` 无捕获 | false | **false** | false |
| `mode 0` + 捕获 | true | false | false |
| `mode 0` 无捕获 | false | false | false |

结论有两层：模式决定"要不要等"（模式 2 登记、模式 0 不登记）；而捕获闸门在 `started` 之外还顺带决定了等待有没有被登记——因为 `waiting` 的赋值也在同一个 `if capture` 块里。对 `pc 38` 这个 `mode 0` 记录，两层都指向"不等"，但第一层才是原处理器也有证据的那一层。

# 4. 原处理器已有的证据（本轮不重跑）

- **参数布局**：`docs/WS2_TRANSITION_PARAMETERS.md` 记录 `65 handler=0x463A00`，操作数依次是 `i16 / u8 / f32 / f32 / u8 / NUL 串`；负数钳为 0；速度 1 时两数乘 0.33，速度 2 时第一个乘 1e-6、第二个清零；随后乘 1000 经 `0x580AD0` 转整数交给 `0x4990A0`。这与本轮解出的 13 字节逐字段吻合。
- **时钟构造与守卫**：`docs/TRANSITION_RECAPTURE_CHECKPOINTS.md` 记录 `4990A0` 在 `scene+2C`（活动转场 clock 指针）非零时返回 0，不构造也不启动；同文记录 `scene+20` 是 capture 对象，是另一个字段。也就是说，**已记录的启动守卫是"时钟占用"，不是"捕获是否存在"**。
- **效果 0 的像素路径**：同参数文档记录 `0x5160C0` 在进入主计时阶段前以不透明方式绘制**捕获的旧场景**，主阶段用 `1 - elapsed / duration` 作为旧场景覆盖层透明度。也就是说效果 0 淡出的是捕获图，不是新图。
- **模式 0 不登记等待**：`docs/IYO_MAINLINE_VALIDATION.md` 记录 `IYO_06@0x15F0C` 的 `0x65`（效果 30、0.3 秒、模式 0），原 `463A00 → 4990A0` 建立 300 毫秒时钟，模式 0 不登记脚本等待，仍在 75/150/299 毫秒派发绘制、300 毫秒释放时钟；该处前置有 `0x64`。
- **捕获的来源**：同重捕获文档记录原 `0x64` mode 0 置 `scene+18=1`，随后**主 renderer 在 stage1 执行捕获拷贝**并写 `capture+2A0=1`。本轮因此核对了本脚本前缀有无 `0x64`：没有。

# 5. 三条证据边界

| 链 | Rust 侧 | 原处理器侧 | Android 侧 |
| --- | --- | --- | --- |
| 等待 | **实测**：模式 0 → `waiting=false`；本路径连赋值都没发生 | **已证**（别处原码执行）：模式 0 不登记脚本等待，模式 2 登记 | 不涉及（等待不进桥） |
| 转场 | **实测**：无时钟、无 `select`、只 `prepare`；`active=false` | 参数与规则**已证**；**本 pc 未证**——不知道原版在此处是否仍构造 500ms 时钟 | 桥只收到一帧，不区分有没有时钟 |
| 接收 | — | — | **静态契约**：`V\t{pc}\t{duration}\t{delay}` + 一帧 ARGB；无 fade → `0/0`。本轮无设备、未执行桥 |

三者的关系要说清：**等待"不发生"是两侧同向的；转场"不跑"只有 Rust 侧是实测**。Rust 的启动前置条件（必须有捕获）在已记录的原处理器证据里找不到对应检查——原 `4990A0` 的守卫是时钟占用。所以：

- 若原版在 `pc 38` 仍构造并启动 500ms 时钟（模式 0 不登记等待，且已证在 `IYO_06` 里 `463A00 → 4990A0` 确实建了时钟），那么差异是**视觉的**：原版用 500ms 淡出捕获的旧画面，我们立刻换帧；等待结论不受影响。
- 若原版在没有捕获时根本进不了效果 0 的绘制（该渲染器要读捕获图），那么我们的"不启动"在观感上与之等价，只是理由不同。

这两条都没有本轮证据可以裁决，属于第 7 节。

# 6. 与 R13A 的关系

- R14 **复用** R13A 的发布日志作为已验收输入（哈希与 R13A 自检记录逐项比对通过），不重跑、不重算首帧指纹。
- R13A 的两条结论仍然成立，本轮只是补上解释：首帧 `pc=38`、无 fade 是**测量**；"为什么"= 第 3 节的因果链。
- R13A 说"首帧内容不可判别（全屏不透明黑）"，本轮不推翻：效果 0 要淡出的是捕获图，而这里没有捕获，也就没有可判别的中间态。

# 7. 仍未证清单

- 原版在 `pc 38`（无 `0x64` 前缀、捕获状态未知）是否仍构造 500ms 时钟。
- 原版对"无捕获 + 效果 0"的组合怎么画：空、黑，还是沿用上一屏残留。
- 原处理器 `0x463A00` 是否在 `4990A0` 之前另有捕获存在性检查（已记录的反汇编没有这一条）。
- `effects` 表里效果 0 的 `effect_available` 判据（Rust 侧是宿主谓词，本轮用注入值控制）。
- Android 实机在无 fade 帧上的换帧时机（静态契约是 0/0，未实测）。

`0x37` 维持"部分支持"；G02/G04/G08/G10 与 G06 仍 `partial`；原版动态阶段未放行。

# 8. 证据与复现

| 文件 | 说明 |
| --- | --- |
| `rounds/r14/tools/r14_pc38_transition.rs` | 三个真值变体 + 四条合成记录，走真实 `step_transition` |
| `rounds/r14/tools/r14_transition_evidence.py` | 独立解码参数、解析日志、引用既有原处理器证据，31 条断言 |
| `rounds/r14/tools/plan_r14_check.py` | 独立自检 |
| `rounds/r14/fixtures/runs/20261118T082400Z/R14-PC38-TRANSITION-20261118T082400Z.log` | 夹具原始输出 |
| `rounds/r14/fixtures/runs/20261118T082400Z/R14-PC38-TRANSITION-20261118T082400Z.json` | 本轮证据主文件 |

复现：

```
cp rounds/r14/tools/r14_pc38_transition.rs \
   <WORKSPACE>/advhd/crates/advhd-vm/examples/r14_pc38_transition.rs
cd <WORKSPACE>/advhd
R14_SAMPLE_DIR=<本机游戏目录> cargo run -q -p advhd-vm \
  --example r14_pc38_transition --offline --locked
rm crates/advhd-vm/examples/r14_pc38_transition.rs   # 跑完删除，工作树保持干净

python rounds/r14/tools/r14_transition_evidence.py
python rounds/r14/tools/plan_r14_check.py
```

夹具二进制 `target/debug/examples/r14_pc38_transition.exe`，SHA-256 `2905c21e…`，记在证据 JSON 的 `harness` 段。绑定源码 HEAD `0f9e35b76f02e58ba1709f4c55fed4e356e0b9a8`，工作树干净，各文件哈希在 `runtime_source.files`。

# 9. 边界

- 仅离线：未启动、附加或注入原版进程；本轮工具内无进程启动/附加/写入调用（自检覆盖）。
- 证据 JSON 只存字节十六进制、数值、哈希与计数；不含层名/资源名原始字节，不含图像。
- R12、R13、R13A 的产物未改动；R13A 日志按哈希复用。
- `advhd` 工作树在生成证据前后均干净，临时 example 已删除，未进入任何提交。
- 合成记录在日志里标 `SYNTH`，与档案字节分开，不能当成本条脚本的证据。
