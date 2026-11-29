R14A 报告：只改一处证据等级——pc 38 无 fade 的原因

# 1. 本次返修做了什么

R14 报告把"本路径 `capture_present()` 为假"写成了**实测**，本轮改为**推断**。核对后原标签站不住：

- 已验收的发布日志里，`pc 38` 只记录了一个事实——**那一帧不带 fade**；日志里没有任何字段记录捕获标志；
- R14 自己的三个变体里，**两个都给出 `fade=None`**：`no_capture`（无捕获）与 `capture_without_effect`（有捕获、效果 0 不可用）。所以"无 fade"本身不能挑出原因。

因此本轮只做一件事：把"为什么没有 fade"这一环从**实测**降为**推断**，并补上这个混淆项。参数、等待、转场、Android 契约、R13A 的首帧判定一律不改。

R14 的文件一个字节也没动（`REPORT.md` SHA-256 `1d942c20…`、证据 JSON `e856367e…`、日志 `2acd7f1c…` 与 R14 自检记录逐项相等），更正写在 R14A。本轮**没有**编译、没有运行任何夹具，只读已验收日志、已验收变体结果与运行时源码。

# 2. 更正后的结论

| 命题 | 更正后等级 | 依据 |
| --- | --- | --- |
| `pc 38` 发布的那一帧不带 fade | **观测** | R13A 发布日志第 16 行（`fade=false`，按哈希复用，未重跑） |
| 该帧是全屏不透明黑、像素不可判别 | **观测**（沿用 R13A） | 同日志：1280×720、1 色、首像素 `ff000000` |
| 正常入口在 `pc 38` 走的是"无捕获"分支 | **观测**（分支结果）+ **推断**（标志取值） | 日志第 17 行的诊断只在 `started:false && batch_end:false` 时打印 |
| 探针的捕获标志在 `pc 38` 为假 | **推断** | 源码 + 变体 + 记录链扫描，见第 4 节 |
| "无 fade"等于"没有捕获" | **否** | `capture_without_effect` 同样 `fade=None` |
| 原版在 `pc 38` 的捕获状态 | **未证** | 原版动态阶段未放行 |

一句话：**观测到的是"这一帧没有 fade"；"原因是捕获为空"是推断，且单凭 fade 得不出这个结论——真正的判别依据是分支结果 `batch_end` 与 `active`，不是 fade。**

# 3. 为什么"无 fade"本身不能定因

R14 的三个变体（同一入口 `step_transition`、同一记录 `pc 38`、一次只翻一个谓词）：

| 变体 | capture | effect | started | batch_end | active | 宿主调用 | fade |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `no_capture` | 否 | 是 | false | **false** | **false** | 只有 `prepare` | `None` |
| `capture_and_effect` | 是 | 是 | true | true | true | `prepare`+`select(0,0)` | `Some((500, 0))` |
| `capture_without_effect` | 是 | 否 | false | **true** | **true** | 只有 `prepare` | **`None`** |

第 1 行与第 3 行的 `fade` 完全相同。也就是说：

- 只看到 `fade=None`，无法区分"没有捕获"与"有捕获但效果 0 不可用"；
- 两种原因在 `batch_end`（`false` / `true`）与 `active`（`false` / `true`）上分开；
- 所以 R14 那句"'没有 fade'的可解释部分完全落在第 4 环"是过强的——fade 是结果，不是证据。

这也解释了第 3 行为什么"没有完成事件"：启动失败被忽略，`active` 仍置真，而代码注释写明不能让缺失的效果自动完成。

# 4. 正常入口实际走了哪条分支

`crates/advhd-probe/src/lib.rs` 的发布循环里，只有一个分支会打印那条诊断：

```
if matches!(result, ScriptStepOutcome::TransitionDispatched {
        started: false, batch_end: false, .. }) {
    assert!(!host.capture_present());          // lib.rs:5165
    eprintln!("NATIVE_TRANSITION_NO_CAPTURE …"); // lib.rs:5166
    …
}
```

已验收日志第 17 行正是这条打印，`pc: 38`、`opcode: Some(101)`。这给出两个层次：

- **观测到分支结果**：`started=false && batch_end=false`。`capture_without_effect` 给的是 `batch_end=true`，落在另一条路，所以"有捕获但效果不可用"这个候选可以排除；
- **标志取值仍是推断**：`capture_present()` 的实现是 `self.injected_capture`（`lib.rs:1831-1833`），一个探针宿主字段，整份源码只在 `lib.rs:5568`（`0x64` 捕获路径）置真；而前导记录链上没有 `0x64`。断言 `assert!(!host.capture_present())` 在本次运行通过，说明该字段当时为假——但这个断言与字段定义出自同一份源码，约束的是探针的模型，**不是原版的捕获状态**，因此不把它升格为"实测"。

另外核对了一处措辞：R14 写"脚本 pc 38 之前没有 `0x64`（扫描计数 0）"。本轮改成**记录链**核对——`0:0x01 16:0x37 19:0x33 37:0xfd 38:0x65` 五条记录里没有 `0x64`。字节级扫描对 `0x64` 没有判别力（它可能是别的指令的操作数），所以不采用字节计数。

# 5. 更正清单（逐条）

| # | 位置 | 原文（R14 保留不动） | 更正 |
| --- | --- | --- | --- |
| 1 | `rounds/r14/REPORT.md:10` | "…本路径 `capture_present()` 为假…"，类别"Rust 实测（三变体 + 两条合成记录）/ 探针源码静态" | 类别改为：观测（无 fade）+ **推断**（捕获为空）；并注明原因不唯一 |
| 2 | `rounds/r14/REPORT.md:15` | "…因为这一刻没有可淡出的捕获画面…" | 改为"原因指向启动前置条件未满足，而'未满足的是捕获'属推断；'无 fade'本身不构成该推断的证据" |
| 3 | `rounds/r14/REPORT.md:50` | 第 4 环"本路径 `capture_present()` 为假"，依据写作"实测：…与已验收日志一致…" | 改为 **推断**，依据写成：分支条件 + 变体 `batch_end` 差异 + 记录链无 `0x64` + 标志只在一处置真 |
| 4 | `rounds/r14/REPORT.md:63` | "…可解释部分完全落在第 4 环…只要捕获存在，fade 就是 `Some((500, 0))`" | 补上反例：`capture_without_effect` 也有 `fade=None`；判别字段是 `batch_end` 与 `active` |
| 5 | `rounds/r14/REPORT.md:107` | "…而这里没有捕获…" | 同句改为"按推断没有捕获" |
| 6 | `rounds/r14/…R14-PC38-TRANSITION-….json` `fade_chain[3].kind` | `"measured: no_capture variant matches …, and the script contains no 0x64 before pc 38"` | `label = "inferred"`，`basis` 列四条（见本目录 JSON 的 `claims`） |

更正的机器可读副本在 `fixtures/runs/20261118T085500Z/R14A-FADE-EVIDENCE-20261118T085500Z.json` 的 `superseded` 段，逐条带文件、行号、原文与替换句。

# 6. 更正后的因果链

| # | 环节 | 等级 |
| --- | --- | --- |
| 1 | 记录是效果 0、0.5 秒、模式 0、空回调（14 字节） | 档案字节，实测 |
| 2 | `fade` 只在 `effective_index()==0 && TransitionDispatched{started:true}` 时生成 | 探针源码，静态 |
| 3 | `started` 要求：有捕获、没有在跑的时钟、`effect_available(0)` | 源码静态；三变体实测 |
| 4 | 本路径取"无捕获"分支 | **推断**：分支条件 + `assert!(!host.capture_present())` 通过 + 记录链无 `0x64` + 标志只在 `0x64` 路径置真 |
| 5 | 于是发布的一帧 `fade=None` | **观测**（R13A 日志第 16 行） |

第 4 环不写成"实测"的差别是实质性的：它决定我们说的是"我们测到了捕获为空"，还是"我们按源码与夹具判断捕获为空"。后者才是本轮能支撑的。

# 7. 未改动项（其他已验收结论保持原样）

- `pc 38` 是一条 `0x65`，整条 **14 字节**（opcode 1 + 操作数 13）：效果 0、样式 0、主 0.5 秒、次 0、模式 0、空回调；
- `timing_plan`：速度 0/1/2 → **500 / 165 / 0** ticks；
- 前导链 `0:01->16 16:37->19 19:33->37 37:fd->38 38:65->52`，链上无 `0x64`；
- 等待：Rust 在**模式 0** 下不登记等待；原版 `IYO_06` 同向（模式 0 不登记），两侧一致；
- 转场：Rust 实测不启动（无时钟、无 `select`、只 `prepare`）；原版本 pc 未证，`4990A0` 的守卫是 `scene+2C` 时钟占用而非捕获存在；
- Android：静态契约 `V\t38\t0\t0` + 一帧（无 fade → 时长 0、延迟 0），本轮无设备、未执行桥；
- R13A 的首帧判定（全屏不透明黑，与 `Frame::black` 基底及 `black.png` 同色，不可判别）不变；
- `0x37` 维持"部分支持"；G02/G04/G08/G10 与 G06 仍 **partial**；原版动态仍待审。

# 8. 证据边界（不变，只重贴标签）

| 链 | Rust 侧 | 原处理器侧 | Android 侧 |
| --- | --- | --- | --- |
| 等待 | 实测：模式 0 → `waiting=false`；本路径连赋值都没发生 | 已证（别处原码执行）：模式 0 不登记等待，模式 2 登记 | 不涉及 |
| 转场 | 实测：无时钟、无 `select`、只 `prepare`、`active=false` | 参数与规则已证；本 pc 未证 | 桥只收到一帧，不区分有没有时钟 |
| 接收 | — | — | 静态契约 `0/0`，未实测 |

# 9. 可判别但本轮未做

要把第 4 环升成观测，只有一条路：在正常入口把捕获标志作为字段记录进更新流或日志（改夹具或加一条 `eprintln!`），再跑一次同一 `StoryEntry::Scene`。本轮按派单"复用现有记录"没有做，因此维持推断。原版侧的判别需要动态阶段，未放行。

# 10. 证据与复现

| 文件 | 说明 |
| --- | --- |
| `rounds/r14a/tools/r14a_label_audit.py` | 只读审计：验证复用输入哈希、复算记录链、读分支源码、产出更正后的标签集 |
| `rounds/r14a/tools/plan_r14a_check.py` | 独立自检 |
| `rounds/r14a/fixtures/runs/20261118T085500Z/R14A-FADE-EVIDENCE-20261118T085500Z.json` | 本轮证据主文件（30 条断言） |
| `rounds/r14a/PLAN-R14A-CHECK-20261118T085500Z.json` | 自检结果（45 项全过） |
| `rounds/r14a/PLAN-R14A-FADE-EVIDENCE.md` | 计划与边界 |

复现（无需 Rust 工具链，本轮不建不跑）：

```
python rounds/r14a/tools/r14a_label_audit.py
python rounds/r14a/tools/plan_r14a_check.py
```

复用输入（全部按哈希比对，未重跑）：R13A 发布日志 `82206df2…`、R13A 证据 `c7af1ccd…`、R14 日志 `2acd7f1c…`、R14 证据 `e856367e…`。绑定运行时 HEAD `0f9e35b…`，工作树干净，与 R14 测量时一致。

# 11. 边界

- 仅离线：未启动、附加或注入原版进程；本轮工具里没有任何进程启动/附加/写入调用，也没有编译任何夹具。
- 未改动 R12、R13、R13A、R14 的任何文件；R14A 只新增证据与说明。
- 证据 JSON 只存哈希、PC、计数字段与一个 ARGB 字；不含层名、资源名原始字节，不含图像。
- 合成记录仍标 `SYNTH`，不得当作本条脚本的证据。
