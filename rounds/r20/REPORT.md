# R20 · U138 多色画面的来源：`0x37` 清掉全屏黑片，露出两层 CG

一次离线运行，外加一次静态解码。运行沿用 R18/R19 的入口、scope 与 160 条更新窗口；
探针副本只增加三类只读转储（`R20|EXEC` / `R20|SCENE` / `R20|LAYER`，四处插入点），
触发区间限定在 `ANNA_1_07` 的 `35600..=35700`。R16/R17/R18 的日志行原样保留，
没有改动一行。

## 1. 摘要

| 问题 | 结果 |
| --- | --- |
| U137 到 U138 之间执行了什么 | **只有一条**：`pc 35684`、`0x37`、操作数 5 字节（`odigest 4fd5a7ac5b3c3f61`）、`next=35690` |
| 这条指令做什么 | 清掉一个 4 字符图层（名字 FNV `f9ccca8b291ed2d3`）；转储给出层名 `st10` |
| 被清掉的层是什么 | 1280×720、**单色** `000000ff` 的全屏不透明黑片；资源名 12 字节（FNV `93bc28fb458ad031`），落在 9 字节档案（FNV `e693801fb249d9e3`）|
| 清掉之后剩什么 | 两层 CG：`st01`（1280×720、266808 色）、`st05`（2560×1440、515192 色、位置 `-1180,-290`、缩放 `1.5`）|
| 目标帧 | **清层后的合成**：`8fcca7183713bda2`、169764 色、首像素 `ffdca3d8`，与 U138 发布值逐位相同 |
| `0x65` 贡献的像素 | **零**。清层后、`0x65` 执行前、Picture 发布时三次转储同摘要 |
| 归因粒度 | 层级别唯一（画面里只有这两层）；`st01`/`st05` 之间的逐像素贡献未分离，记为**候选** |

一句话：U138 不是 `0x65` 画出来的，也不是新加载的资源。它是在 `pc 35684` 把盖在
画面上的全屏黑片 `st10` 清掉之后，早就存在于场景里的两层 CG 的合成结果。

证据链一句话：

```
U137  capture#3  pc 35682   render = 81faffa9fa536325   1 色 ff000000
      pc 35684  0x37 st10   清层（唯一一条）
U138  picture#4  pc 35690   render = 8fcca7183713bda2   169764 色 ffdca3d8
```

清层前的转储是 `layers=3`、帧 `81faffa9fa536325`；清层后 `layers=2`、帧
`8fcca7183713bda2`。两条帧摘要正好各接住 U137 与 U138。

## 2. 运行与窗口

### 2.1 与 R19 同一入口、同一窗口

```rust
StoryEntry::Scene { selection: 1, permanent_flags: vec![1100] }
ProbeScope { retain_history_checkpoints: false, delegate_audio_playback: true,
             transferred_text_limit: Some(2000), ..through_composited_transitions() }
// 窗口：回调返回 n < 160
```

日志 246 行、`updates=160`、`captures=3`、`pictures=4`。把新日志的 160 条 `U` 行与
`DONE` 行按 `R20|`→`R19|` 投影后与 R19 的同类行逐行比对：**161 行全等，0 处差异**。
也就是说，本轮看到的是同一条路径、同一批更新、同一批帧摘要；不同的只是多了 43 行
转储（6 条 `EXEC`、10 条 `SCENE`、27 条 `LAYER`）。

### 2.2 实测执行序列

`ANNA_1_07` 的 `35600..=35700` 里，VM 实际执行了 6 条：

| pc | opcode | next | 说明 |
| --- | --- | --- | --- |
| 35605 | `0x1e` | 35639 | 音乐 |
| 35639 | `0x0b` | 35643 | 置标志 |
| 35643 | `0x28` | 35682 | 音效 |
| 35682 | `0x64` | 35684 | 捕获 #3 |
| **35684** | **`0x37`** | **35690** | **清层** |
| 35690 | `0x65` | 35704 | 1.5 s 淡入 |

静态解码给出的区间内指令表与之一致：`(35682, 35690)` 之间**只有** `35684`，
`0x37` 的操作数 5 字节（`st10` 加终止符），`odigest` 与运行时 `EXEC` 行相同。

## 3. 这条指令的语义

`0x37` 是清层：`crates/advhd-vm/src/scene.rs:227` 取选择器，交给
`clear_primary_layers_and_events`（`scene.rs:107`），按**子串**匹配层名逐层
`remove_layer`（`scene.rs:135`），再取消同名事件。选择器为 `*` 时走 `clear_all_layers`。

本轮解码窗口（`34000..35760`）里，`0x37` 出现五次，前四次都是通配：

| pc | 操作数长度 | 选择器 |
| --- | --- | --- |
| 34330 | 2 | `*`（清全部） |
| 35030 | 2 | `*` |
| 35136 | 2 | `*` |
| 35286 | 2 | `*`（紧接着加载黑片） |
| **35684** | **5** | 单层名（`st10`） |

这条单层清层是本窗口唯一一次“只动一层”的图层变更，也是 U137 与 U138 之间唯一的指令。

## 4. 三层与像素证据

清层前的转储（`tag=pre|pc=35684`，`layers=3|face=0|fx=0`）：

| i | 层 | 尺寸 | 颜色数 | 首像素 | 位置 / 缩放 | 档案 | 资源 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `st01` | 1280×720 | 266808 | `fcffffff` | `0,0` / `1.0,1.0` | 9 字节 `efb2df3b4e53c647` | 14 字节 `c886af1b15885e24` |
| 1 | `st05` | 2560×1440 | 515192 | `fbffffff` | `-1180,-290` / `1.5,1.5` | 9 字节 `efb2df3b4e53c647` | 14 字节 `2c6a61571ae76f6d` |
| 2 | `st10` | 1280×720 | **1** | `000000ff` | `0,0` / `1.0,1.0` | 9 字节 `e693801fb249d9e3` | 12 字节 `93bc28fb458ad031` |

- `st10` 排在 z 序最后。`render_scene`（`crates/advhd-probe/src/lib.rs:1298`）按
  `scene.layer_order()` 顺序逐层绘制，后画的盖住先画的；`st10` 又是 1280×720、
  缩放 1、位置原点、单色 `000000ff`（alpha 255），所以它把整个画布盖成纯黑。
- 清层后（`tag=post|pc=35684`）只剩 `st01`、`st05`，两者载荷摘要与清层前**逐字段相同**
  （`pfnv 68f99ea04b00f19e` / `73fe5e6c96507dc4`），位置、缩放、alpha 也没变。
  变的只有“黑片在不在”。
- 帧摘要：清层前 `1 色 ff000000 / 81faffa9fa536325`，清层后
  `169764 色 ffdca3d8 / 8fcca7183713bda2`。

`st10` 的“身份”不靠名字辨认，靠三件事：1280×720、**只有一种颜色**、该颜色是
`000000ff`（全不透明黑）。同一个 12 字节资源在 `pc 35033` 还被另一层用过一次
（`res_fnv 93bc28fb458ad031`、位置 `0,0`），说明这是引擎里可复用的黑片，不是这一处
专属的贴图。

## 5. 关键指令参数与实际解析的资源

三层都在捕获之前就已建好，参数如下（静态解码，`R20|LOAD` / `R20|VEC`）：

| pc | 指令 | 层 | 参数 | 运行时是否吻合 |
| --- | --- | --- | --- | --- |
| 35289 | `0x33` 加载 | `st10` | 资源 12 字节 `93bc28fb458ad031`，flag=1、value=1 | 是（转储 `en=1 opt=1`）|
| 35323 | `0x46` 属性 0 | `st10` | `0,0,0` | 是（`pos=0.00,0.00`）|
| 35364 | `0x33` 加载 | `st01` | 资源 14 字节 `c886af1b15885e24`，flag=1、value=1 | 是 |
| 35440 | `0x46` 属性 0 | `st01` | `0,0,0` | 是 |
| 35465 | `0x33` 加载 | `st05` | 资源 14 字节 `2c6a61571ae76f6d`，flag=1、value=1 | 是 |
| 35541 | `0x46` 属性 0 | `st05` | `-1180,-290,0` | 是 |
| 35566 | `0x46` 属性 2 | `st05` | `1.5,1.5,0` | 是（`scale=1.50,1.50`）|

`0x46` 的属性 0..=2 分别是三个向量（`graphics.rs:786`），运行时用的就是
`vectors[0]`（位置）与 `vectors[2]`（缩放）。资源一路由 `Host::resolve` 分派：
`st01`、`st05` 落到同一个 9 字节档案（`arch_fnv efb2df3b4e53c647`），`st10` 落到另一个
（`e693801fb249d9e3`）。档案名与资源名在日志里只留长度与 FNV，映射表留在本机。

层序由脚本 `LAYER_ORDER` 固定：它只有一条 `0x3f`（操作数 910 字节的模式表，
`crates/advhd-vm/src/layer_order.rs:30`），把匹配到的层按模式表先后重排
（`scene.order = order;`，`layer_order.rs:78`）。本窗口内 `st01` → `st05` → `st10` 的结果由转储实测，
不依赖对模式表的解读。

## 6. 因果链：转场源、目标帧、Android 显示

| 角色 | 内容 | 证据等级 |
| --- | --- | --- |
| 转场源（起始画面） | 捕获 #3：`81faffa9fa536325`、1 色 `ff000000` | **实测**（Rust 渲染 + 捕获发布） |
| 目标帧 | 清层后的合成：`8fcca7183713bda2`、169764 色 `ffdca3d8` | **实测**（与 U138 逐位相同） |
| `0x65` 自身 | 不带资源（`resource: []`）、不碰图层；执行前后帧不变 | **实测**（转储 + 参数） |
| 桥接发送 | `C`（`bridge.rs:1566`）、`V\t35690\t1500\t0`（`bridge.rs:1574`） | **静态** |
| 设备显示 | 未观测 | **未证** |

Kotlin 侧的顺序（静态）：`C` 把帧存进 `capturedFrame`（`MainActivity.kt:2289`）；
`V` 分支先 `clearCrossfade()`、再 `applyNativeFrame()` 应用当前帧，`duration != 0` 时
`startCrossfade`（`MainActivity.kt:2316`）。`startCrossfade` 把 `capturedFrame` 铺到
overlay 上、alpha 置 1（`MainActivity.kt:2093-2094`），再用
`ValueAnimator.ofFloat(1f, 0f)`（`MainActivity.kt:2095`）在 1500 ms 内把 overlay 淡出。所以按契约，设备上看到的是**黑片淡出、下面的 CG 逐渐露出**——方向是
“黑 → 画”，与 U138 的 `fade=1500:0` 一致。这一步没有设备证据，只能记**未证**。

## 7. 排除掉的其它解释

| 假设 | 为什么排除 |
| --- | --- |
| `0x65` 自带画面／换了资源 | 参数 `effect=0/style=0/primary=1.5/secondary=0/mode=0/resource=[]`；`0x65` 前后帧摘要相同 |
| 捕获里就有这张 CG | 捕获帧是 1 色 `ff000000`，与 CG 无关 |
| `st01`/`st05` 是清层时新加载的 | 两层在 `35364`、`35465` 就已加载，清层前后载荷摘要逐字段相同；`(35684, 35690)` 之间没有 `0x33` |
| 有动画/特效在中间改了像素 | 中间没有指令；`fx=0`、`face=0`；两次转储与 Picture 发布值三者相同 |
| 是别的层（比如立绘/前景）在画 | 清层后场景里只有这 2 层，`face=0`，无 noise/rain 附着（清层前纯黑即证）|

## 8. 归因粒度

- **唯一**：全黑→多色这一步由“清掉 `st10`”引起，这一点在层级别没有第二种解释：
  其余两层的每一个可视参数（载荷摘要、位置、缩放、alpha、opt）在清层前后完全一致。
- **候选**：`st01` 与 `st05` 各自贡献多少像素没有分离。我们只有每层载荷的独立摘要
  （266808 色 / 515192 色）与合成后的总摘要（169764 色），没有逐层单独渲染的对照，
  所以“某块像素来自哪一层”仍是候选。若要收口，需要一次“逐层隐藏后重渲染”的观测。

## 9. 与旧轮次的关系

本轮不修改任何旧结论，也没有 `superseded`：

- R18 的 `35682` 捕获、`35591` 零时长清捕获、`35690` 的 `fade=true` 全部沿用。
- R19 的三条 `GalleryFlags`、`写 2 读 1` 不受影响。
- R18A 关于“正时长 `V` 蕴含 `capture_present=true`”的推论不受影响：本处捕获 #3 确实
  在 `0x65` 之前，`PIC-PARAMS` 也记 `capture_present=true`。

仅补充一条此前没答的问题：U138 的像素从哪来。

## 10. 未证

- 桥接是否消费这些更新、`C`/`V` 是否发出、Kotlin 是否收到：本轮不链接桥接。
- 设备上是否真的呈现“黑淡出、CG 露出”：无设备、无截图、无录屏。
- `st01`/`st05` 的逐像素贡献：见 §8。
- 原版在这两个 pc 上的行为：未证。
- 本窗口之外（其它恢复点、其它 pc）是否有同类“黑片遮挡”结构：未观测。

## 11. 核对

- 证据 `tools/r20_evidence.py`：**56 条断言，0 失败**。五组：运行与投影（246 行、
  160 条、1..160 连续、与 R19 的 161 行全等、U137/U138 正文）；执行序列（6 条 pc/opcode、
  区间内只有 35684、操作数长度与摘要、与静态表一致）；帧（四次转储与 U138 的等式、
  `face=0`/`fx=0`）；层（3→2、名字与顺序、被清层的尺寸/颜色/资源身份、两层 CG 的
  尺寸/颜色/参数、档案异同）；静态参数（三条 `0x33`、四条 `0x46`、黑片复用、四次通配清层、
  `0x37` 单层清层、`LAYER_ORDER` 单条 `0x3f`）；契约（桥接 `C`/`V`、Kotlin 写帧/读帧/
  overlay alpha）。
- 自检 `tools/plan_r20_check.py`：**101 项，0 失败**。把报告里的每个数字与证据 JSON 对齐，
  核对引用行号落点、两个补丁能否重放出同一份源码，并检查 R18/R18A/R18B/R19 未被改动、
  `r9h` 既有改动仍在、运行时 HEAD 未变、冻结清单未变。

## 12. 复现

```bash
# 隔离副本（无 .git / 无 target），保持 LF
rm -rf <WORKSPACE>/r20-rust && mkdir -p <WORKSPACE>/r20-rust
git -C <WORKSPACE>/advhd -c core.autocrlf=false archive HEAD | tar -x -C <WORKSPACE>/r20-rust
mkdir -p <WORKSPACE>/r20-rust/crates/advhd-probe/examples
cd <WORKSPACE>/r20-rust
git -c core.autocrlf=false apply -p1 --unsafe-paths \
  <WORKSPACE>/otome-no-tsurugi-research/rounds/r20/instrumentation/r20-cumulative.patch

export PATH="<USER_HOME>/AppData/Local/RustGNU/rustup/toolchains/stable-x86_64-pc-windows-gnu/bin:$PATH"
export CARGO_HOME=<USER_HOME>/AppData/Local/RustGNU/cargo
export CARGO_TARGET_DIR=<WORKSPACE>/advhd/target
cargo build --offline --locked -p advhd-probe --features lua-menu \
  --example r20_source_window --example r20_decode_window

export R20_SAMPLE_DIR="<game dir>"
$CARGO_TARGET_DIR/debug/examples/r20_source_window.exe > r20.log 2>&1
$CARGO_TARGET_DIR/debug/examples/r20_decode_window.exe > r20-decode.log 2>&1
```

`r20-cumulative.patch` = R19 累计补丁 + R20 探针增量（`crates/advhd-probe/src/lib.rs`）
+ 两个示例文件；已有 `r19-rust` 副本时也可只打 `r20-probe-delta.patch`（只动探针）。
三者都能重放出同一份源码，自检逐文件核对哈希。`StoryEntry::Scene` 必须带
`--features lua-menu`；`CARGO_TARGET_DIR` 复用是为绕开本机 GNU 工具链缺 `dlltool`。

## 13. 边界

- 仅离线：未启动、附加或注入原版进程；未回调、未操作其他窗口、未发通知。
- 只对这一次 Rust 运行作结论；原版动态仍待审。
- 日志只留层名（脚本固定词表）、长度、FNV 与像素摘要；资源名一律哈希，映射留本机。
- `0x37` 维持「部分支持」；G02/G04/G08/G10 与 G06 仍 `partial`。
- 树外冻结：678 文件、missing 0 / extra 0、`hash_mismatches = 1`
  （仍只 `RESPONSE-R9-ACCEPTANCE.md`，裁决 B 开放）。
- `rounds/r9h/REPORT.md` 的既有工作区改动保持原样，未暂存、未回滚、未提交。
