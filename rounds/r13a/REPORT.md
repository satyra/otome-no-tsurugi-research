R13A 报告：操作数宽度、真实发布顺序、三处撤回

# 1. 摘要

R13A 是定向返修，范围只有三项。结论先说：

| 项 | R13 的说法 | R13A 的实测 | 处理 |
| --- | --- | --- | --- |
| ① 宽度 | "操作数 18 字节" | 整条 `[19,37)` 18 字节，opcode 占 1，**操作数 17** | 更正；R13 报告与回执的错误原样保留，更正在本轮 |
| ② 发布顺序 | 单步 `entry_pc=19`，据此说首帧戳 19 | 真实 Scene 入口下，`pc 16`（清层）与 `pc 19`（装载）**一条更新都没有**；首帧戳 `pc=38`，`fade` 不存在 | 换入口重测，结论翻转 |
| ③ 三处措辞 | 三条过强表述（见第 6 节） | 都无法由一次测量支撑 | 撤回，见第 6 节 |

一句话概括第 ② 项：清层与装载之间没有任何帧输出，**不是**因为运行时对"清层"做了特殊处理，而是因为探针的逐指令发布闸门 `pacing_scene` 在到达第一个 `0x65` 转场之前一直是 `false`。这两条指令落在闸门关着的窗口里。

# 2. 更正一：操作数的宽度

`[19,37)` 是一条记录，18 字节。逐字节核对（不引用 R13 的数字，重新从档案算）：

| 位置 | 字节 | 含义 |
| --- | --- | --- |
| 16–18 | `37 2a 00` | `0x37` 清层，`*` 选择器，NUL 终止 |
| 19 | `33` | 记录起点，opcode |
| 20–23 | 4 字节 ASCII | 层名（SHA-256 `9d94ee84…`，等于仓库文档已公开的名字） |
| 24 | `00` | 层名 NUL |
| 25–33 | 9 字节 ASCII | 资源名（SHA-256 `45d3718f…`，等于已公开的资源名） |
| 34 | `00` | 资源名 NUL |
| 35–36 | `01 01` | 两个选项字节 |

核对链：

- `body[18] == 0x00` 是上一条 `0x37` 的终止符，所以 **19 必然是记录起点**，不是按偏移猜的；
- 从 19 起扫两个 NUL 终止串，落点 `second_nul + 3 = 37`，与解码器给出的 `next_pc` 一致；
- 于是 `record_len = 37 − 19 = 18`，`operands_len = 18 − 1 = 17`，布局 `1 + (4+1) + (9+1) + 2 = 18`。

R13 报告第 1 节写的"`0x33` 长度 18（层名 4 + NUL + 资源名 9 + NUL + 2）"是对的；错的是第 3 节表格里的"操作数 18 字节"一格，以及通知回执里的同一句。本轮不改 R13 文件（其 SHA-256 `764e171d…` 与 R13 自检记录一致，已核），只在本轮记录更正关系。

# 3. 更正二：真实发布入口下的顺序

## 3.1 入口

R13 的单步是 `step_with_graphics(entry_pc=19)`：它绕过了 `pc 0` 的守卫、`pc 16` 的清层，也从未碰到桥。R13A 改用公开的场景入口：

```
StoryEntry::Scene { selection: 1, permanent_flags: vec![1100] }
run_scene_probe_with_lazy_frames(files, scope, &entry, present, on_audio, update)
```

`StoryEntry::Scene` 有快照校验，`permanent_flags` 必须包含 `1099 + selection`；首次用 `1101` 被拒（"Scene selection is locked in its initial snapshot"），改 `1100` 后通过。这条路径真的执行了守卫、清层、装载、快照重置与转场。

## 3.2 有序输出（原始日志摘录）

```
R13A|U|1|bookkeeping
STREAMED_RESOURCE archive_bytes=81887 index_bytes=4622 payload_bytes=1296
R13A|U|2|bookkeeping
NATIVE_SNAPSHOT_RESET script=Some("REPLAY_EXE") pc=0x25 state17=false snapshot_name_empty=true
R13A|U|3|picture|pc=38|fade=false|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
NATIVE_TRANSITION_NO_CAPTURE location=ExecutionLocation { origin: Some("REPLAY_EXE"), pc: 38, opcode: Some(101), depth: 0 } parameters=TransitionParameters { effect_index: 0, style: 0, primary: 0.5, secondary: 0.0, mode: 0, resource: [] }
R13A|U|4|capture
R13A|U|5|picture|pc=35348|fade=true|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
```

对应关系：

| 脚本 PC | 指令 | 宿主/桥看到的 |
| --- | --- | --- |
| 16 | `0x37` 清层 | 无（连 `pc` 字段的更新都没有） |
| 19 | `0x33` 装载 | 无 |
| 37 | `0xFD` 快照重置 | 只有运行时内部日志 `NATIVE_SNAPSHOT_RESET pc=0x25`（0x25 = 37） |
| 38 | `0x65` 转场 | **首条 `Picture`，`pc=38`，`fade` 不存在** |
| 38 之后 | 转场完成 | `Capture` |
| 转移后另一脚本 | 又一次转场 | 第二条 `Picture`，`pc=35348`（超出 `REPLAY_EXE` 的 546 字节，来自转移后的脚本），`fade` 存在 |

`fade=false` 与 `NATIVE_TRANSITION_NO_CAPTURE` 是同一件事的两面：效果 0 的 `0x65` 这次没有真的启动控制器（`started: false`），而 `fade` 只在"效果 0 且 `TransitionDispatched { started: true }`"时才生成。所以首帧是**没有淡入参数**的。

## 3.3 为什么 16 和 19 一条更新都没有

这不是"清层被特殊对待"，而是发布闸门的位置：

- `lib.rs:2636` `let mut pacing_scene = false;`——逐指令发布默认关闭；
- `lib.rs:2637` `let mut transferred = !is_opening;`——非 Opening 入口（Scene）从一开始就算"已转移"；
- `lib.rs:4908` 只有在 `location.opcode == Some(0x65)` 的分支里才重新计算 `pacing_scene = callback_session || (同 origin && (transferred || pc >= 10269))`；Scene 入口下 `transferred` 为真，于是**第一次 `0x65` 一到这里就变成 `true`**；
- `lib.rs:3719` 脚本转移时也会置 `true`；
- `lib.rs:5145` 的 `Picture` 更新被 `if pacing_scene && (...)` 包着。

因此在第一个 `0x65` 之前，`Picture` 根本不会被发出。`pc 16` 与 `pc 19` 正好落在这个窗口内。R13 把"没看到帧"解释成清层的语义，其实一半原因是发布时机。

# 4. 首帧的"前置场景"能不能当证据

首帧统计：`1280x720`，唯一颜色数 **1**，首像素 `ff000000`，FNV-1a 64 `81faffa9fa536325`。第二帧（`pc=35348`）指纹完全相同。

看起来像"整屏纯黑"，但它**不能**证明 `bg01` 图层被合成过，因为：

- 探针的合成基底是 `Frame::black(1280, 720)`（`Frame::black` 在测试段被反复用作画布初值），空画布本身就是不透明纯黑；
- `0x33 @19` 装的资源本身也是纯黑。本轮直接解 `Graphic.arc` 里的那份 PNG：`1280x720`、色彩类型 2（RGB 无 alpha）、唯一颜色 1 种、`000000` 覆盖全部 921,600 像素。

两者都是纯黑，所以"合成过"和"没合成"在这一帧上像素完全一致。要区分只能看图层状态，而不是看像素。本轮不把首帧内容写成"背景已显示"，只说：**首帧是全屏不透明黑，尺寸与资源一致，但像素层面不可判别**。

附带一个存储事实：`Graphic.arc` 的图像条目是**原样 PNG**（`black.png` 偏移 744,282，5,480 字节，首字节即 PNG 签名），R12 测到的 footer8 + ROR2 是 `.ws2` 脚本条目的封装，不适用于图像条目。

# 5. 桥输出与 Android 接收，证据等级不同

| 层 | 内容 | 证据等级 |
| --- | --- | --- |
| Rust 更新流 | 首帧 `Picture { pc: 38, fade: None }` | **本轮实测**（探针真实入口，日志在案） |
| 桥输出 | `V\t{pc}\t{duration}\t{delay}` + 一帧 ARGB；`fade` 为 `None` 时 `duration/delay` 取 `unwrap_or_default()`，即 `V\t38\t0\t0` | **静态**：读 `platforms/android/native/src/bridge.rs`，本轮未执行桥 |
| Android 接收 | 应用侧把 `V` 行当帧戳换帧 | **沿用既有证据**，本轮无设备、未复测 |

桥里仍然没有"清层"消息类型（`ClearLayer` 不存在；`ClearDialogue`、`ClearTextHistory` 是文本/历史清理）。所以即使顺序换了，结论的这一半不变：清层本身不会作为独立消息到达。

按 R13 的写法，桥输出的首行应是 `V\t19\t0\t0`；按本轮实测应为 `V\t38\t0\t0`。差别只在帧戳所标的指令，帧内容一样。

# 6. 撤回清单

三处措辞都来自"孤立单步 + 推断"，本轮换成实测能支撑的说法。R13 原文保留，不删。

> 撤回①：**"清空后的画面永远不单独离开 Rust 运行时"**（R13 第 1 节第 4 条、第 6 节）
> 站不住的原因：这是从一次单步推出来的；"永远"需要覆盖所有以清层结尾的路径，而本条目另一条守卫分支（跳 72）根本不走画面前导。R13A 只测了一条条目、一个入口。
> 可用的说法：**在 `Rio.arc #85` 的 Scene 入口这条路径上，`pc 16` 与 `pc 38` 之间没有任何帧被发布。**

> 撤回②：**"该 Picture 戳 pc=19……落到桥上是 V\t19\t0\t0"**（R13 第 1 节第 3 条、第 5.3 节、第 6 节；回执第 30 行）
> 站不住的原因：`pc=19` 来自 `entry_pc=19` 的孤立单步，那个夹具没有经过真实发布路径。实测首帧戳是 38。
> 可用的说法：**首条被发布的 Picture 戳 `pc=38`、无 `fade`；桥会写成 `V\t38\t0\t0` 加一帧 ARGB。**

> 撤回③：**"这是唯一可能'第一帧就错'的环节"**（R13 第 1 节第 4 条、第 6 节）
> 站不住的原因：两个选项字节只是一个候选，不是枚举。原处理器未测、中间空白帧是否存在也未测，它们同样开着的口子没有被排除，没有任何测量给选项字节排位。
> 可用的说法：**选项字节 `01 01` 是"首帧可能错"的一个未解候选，其影响未被测量，也不优先于其他未证环节。**

# 7. 仍未证清单

- `pc 19` 的原处理器调用与返回（原控制流 oracle 仍自述不执行图像前导）。
- 选项字节 `01 01` 在合成中的作用。
- 原版在 `pc 16` 与 `pc 38` 之间是否真的合成过帧——本轮只证明**我们的发布路径**不发布，不证明原版不绘制。
- 首帧是否包含 `bg01`：像素层面不可判别（第 4 节）。
- `pc 35348` 属于哪个脚本、第二帧为何带 `fade`（本轮不追）。
- `0xFD` 在 `REPLAY_EXE` origin 下的快照语义细节。

`0x37` 维持"部分支持"；G02/G04/G08/G10 与 G06 仍 `partial`；原版动态阶段未放行。

# 8. 证据与复现

| 文件 | 说明 |
| --- | --- |
| `rounds/r13a/tools/r13a_publish_order.rs` | 真实 Scene 发布路径夹具；显式分类全部携带帧的 `SceneUpdate` 变体，`bookkeeping` 里不可能藏首帧 |
| `rounds/r13a/tools/r13a_black_png_probe.py` | 解析 `Graphic.arc`、自行解 PNG（IHDR + IDAT + 反滤波），量像素分布 |
| `rounds/r13a/tools/r13a_fix_and_order.py` | 重算宽度、解析两份日志、读桥契约、生成证据，31 条断言 |
| `rounds/r13a/tools/plan_r13a_check.py` | 独立自检 |
| `fixtures/runs/20261118T081500Z/R13A-PUBLISH-ORDER-20261118T081500Z.log` | 夹具原始输出（60 条更新、2 帧） |
| `fixtures/runs/20261118T081500Z/R13A-BLACK-PNG-20261118T081500Z.log` | 资源像素探针输出 |
| `fixtures/runs/20261118T081500Z/R13A-FIX-AND-ORDER-20261118T081500Z.json` | 本轮证据主文件 |

复现：

```
cp rounds/r13a/tools/r13a_publish_order.rs \
   <WORKSPACE>/advhd/crates/advhd-probe/examples/r13a_publish_order.rs
cd <WORKSPACE>/advhd
R13A_SAMPLE_DIR=<本机游戏目录> cargo run -q -p advhd-probe --features lua-menu \
  --example r13a_publish_order --offline --locked
rm crates/advhd-probe/examples/r13a_publish_order.rs   # 跑完删除，工作树保持干净

python rounds/r13a/tools/r13a_black_png_probe.py
python rounds/r13a/tools/r13a_fix_and_order.py
python rounds/r13a/tools/plan_r13a_check.py
```

夹具二进制 `target/debug/examples/r13a_publish_order.exe`，SHA-256 记在证据 JSON 的 `harness` 段。绑定源码 HEAD `0f9e35b76f02e58ba1709f4c55fed4e356e0b9a8`，工作树干净（`dirty=false`），各文件哈希记在 `runtime_source.files`。

# 9. 边界

- 仅离线：未启动、附加或注入原版进程；未使用调试寄存器或进程内存读取；本轮工具里没有进程启动/附加/写入调用（自检断言覆盖）。
- 证据 JSON 只存偏移、长度、哈希、opcode、PC、计数与一个 ARGB 字，不含层名与资源名的原始字节；报告正文引用的两个名字是仓库既有文档已公开的那两个，不引入新的脚本内容。
- R12、R13 的报告、日志、证据 JSON 未改动（哈希与 R13 自检记录逐项比对通过）。
- `advhd` 工作树在生成证据前后均干净，临时 example 已删除，未进入任何提交。
- 下一步若要终结第 7 节，最小增量仍是取 `REPLAY_EXE pc 19` 的原处理器实际调用证据；在那之前不把"我们的发布路径不发帧"写成"原版不绘制"。
