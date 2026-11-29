# R11 报告：`0x37` ClearLayer 的离线复核对

日期：2026-11-18。基线提交：`b0ebac7`。指令：`0x37` / ClearLayer。
Runtime 源码 HEAD：`0f9e35b76f02e58ba1709f4c55fed4e356e0b9a8`（工作树干净）。

本轮只做离线核对的结论汇总。不启动、不附加、不注入原版进程；不复制脚本正文、商业资源或内存转储。原版动态阶段仍待审。

## 1. 结论摘要

`0x37` 是「按选择器清理图层及其关联演出对象」的候选指令，结构为 `S`（一个含终止符的 NUL 终止字节串），记录长度 `1 + len(S)`。

本轮新增的、可独立复核的六项：

1. `37 2A 00` 的边界 `[0,3)` 由 `1 + len(S)` 重新推出，不是重述。
2. ROR2/ROL2 在 256 个值上互逆，所以编码形式被唯一确定：`37 2A 00 ↔ DC A8 00`，长度守恒。
3. 四组「读取后 PC − 起点 PC」全等于 3，与布局长度一致——布局与运行时两个独立记录互相印证。
4. **`coverage.rs` 的静态分类与 `scene.rs` 的运行时决策在一种输入上不一致**：当存在带 `associated_name` 的图层时，静态仍报 `UnassociatedLiteralClearScene`，运行时却拒绝为 `UnsupportedLayerSelector`。
5. **关联对象遍历没有接在执行路径上**：`remove_associated_layers` 有定义、有单测，但 `step_with_scene` 的 `0x37` 分支只调用 `clear_primary_layers_and_events`，后者的注释自己写明「does not add opcode 37's separate associated-object traversal」。
6. **Android 收不到任何「清层指令」**：清层只表现为下一次 `SceneUpdate::Picture` 的整帧重发布，图层资源在 Rust 侧 `Drop` 释放。

因此：结构可解码、派发路径可证、Rust 现有语义可读；但清理效果的对象集合、所有图层类型、子层、动画取消、资源释放时机仍未验证。`0x37` 的清理语义维持「部分支持」。

## 2. 已有证据（继承，只引用不重整理）

| 结论 | 类型 | 位置 |
| --- | --- | --- |
| `37: S`，含终止符，记录长度 `1 + len(S)` | 结构 | `advhd/docs/WS2_NATIVE_LAYOUTS.md:54`、`WS2_NATIVE_PROFILE.md:13` |
| 两个 profile 都把 `0x37` 登记为一个 `NulTerminated` | 结构 | `advhd-script/src/lib.rs` 两处 `(0x37, &[Field::NulTerminated])` |
| 样本 `Rio.arc #85 [16,19)`、`Rio1.arc #1 [5,8)` | 样本位置 | `WS2_NATIVE_LAYOUTS.md:54`、round4:9 |
| 8 对实际调用/返回，均进入 `0x45C770`，返回值 0 | 运行时观测 | `otohime-ws2-round4.md:24` |
| 读取后 PC `8/1212/1826/1924`，起点 `5/1209/1823/1921`，字节均 `37 2A 00` | 运行时观测 | round4:24-26 |
| 选择器传给 `0x4984A0`，对 `"*"` 作特殊比较并遍历对象容器 | 运行时观测 | round4:30 |
| 完整对象集合前后差分、所有图层类型、子层、动画取消、资源释放与清理时机未确认 | 未证 | round4:30 |
| 公开 `ClearLayer.php` 继承 `AbstractNullByteText`，类名不是执行语义证明 | 第三方结构 | `DarthFly/advhd_ws2_tools@d30d48c` |

## 3. 本轮新增证据

全部由 `tools/r11_clear_layer.py` 生成，输出 `fixtures/runs/20261118T072704Z/R11-CLEAR-LAYER-20261118T072704Z.json`：19 条断言、22 条源码比对、0 失败。

### 3.1 边界重推（`derive_boundary`）

```
raw                   37 2A 00
parsed.operands       "2A 00"   （含终止符）
parsed.record_len     3
parsed.next_pc        3
derivation            1 + len(S), S = "2A 00"
```

判定项：记录三字节、`next_pc==3`、字符串为 `2A`、操作数含 NUL、长度符合公式，全部成立。

### 3.2 编码唯一化（`derive_encoding`）

```
ROR2(b) = (b >> 2) | ((b << 6) & 0xFF)
bijection on all 256 values   true
decoded  37 2A 00
encoded  DC A8 00
length_preserved              true
round_trip_restores_record    true
```

这不是「猜一个编码」，而是：ROR2 是单字节双射，所以 `37 2A 00` 的编码形式被数学唯一确定，且长度必然守恒。若某 ARC 条目还原为 `37 2A 00`，其原始字节必为 `DC A8 00`——这句话是对变换的身份陈述，不是对某条目内容的断言。

### 3.3 PC 差交叉验证（`derive_pc_pairs`）

| 起点 | 读取后 | 差 | 等于记录长度 |
| --- | --- | --- | --- |
| 5 | 8 | 3 | 是 |
| 1209 | 1212 | 3 | 是 |
| 1823 | 1826 | 3 | 是 |
| 1921 | 1924 | 3 | 是 |

布局（长度 3）与运行时（四组差值）是两条独立记录，四组全等，互相印证。

### 3.4 关联类型（`association_probe`）

- `operand_kind = layer_selector`，**不是变量**。对照：`0x6F` 才是变量路径，且从未观测到实际调用。
- 目标三类：图层键（精确/子串）、`associated_name`、事件队列。
- 事件过滤只作用于 `kind ∈ {5,7,10,11}` 且名字精确相等。
- `*` 对图层是通配符，对事件队列**不是**——两个语义刻意不同，源码注释明示。

### 3.5 两个 Rust 决策点的不一致（`rust_decision_sites` + `source_claims`）

| 输入 | `coverage.rs` 静态 | `scene.rs` 运行时 | 一致 |
| --- | --- | --- | --- |
| `2A 00` (`*`) | `SceneStateHost` | 全清 | 是 |
| `61 00` (`a`) | `UnassociatedLiteralClearScene` | 移除匹配图层 | 是 |
| `61 2E 00` (`a.`) | `UnsupportedLayerSelector` | 拒绝 | 是 |
| `80 00`（非 ASCII） | `UnsupportedLayerSelector` | 拒绝 | 是 |
| `61 00` 且存在带 `associated_name` 的图层 | `UnassociatedLiteralClearScene` | `UnsupportedLayerSelector` | **否** |

原因：`coverage.rs` 只看操作数字节，窗口内不出现 `associated_name`；`scene.rs` 额外检查 `!layer.associated_name.is_empty()` 并拒绝。**静态标签在有关联图层时是乐观的**。任何依据静态标签放行宿主的做法都会在这里出错。

这是本轮最实质的新发现：它不是「文档少写了一句」，而是两个源码位置的判据真的不同，且可用一行输入复现。

### 3.6 关联遍历的真实接入状态（`associated_traversal_reach`）

```
定义        crates/advhd-vm/src/scene.rs:143 remove_associated_layers
执行路径    scene.rs:235 clear_primary_layers_and_events
step 内调用 否
自述遗漏    scene.rs:105-106 "does not add opcode 37's separate associated-object traversal"
仅有直接调用  tests/scene.rs:78、:89、tests/scene_checkpoint.rs:39
```

即：关联对象遍历**有实现、有单测，但不在 `0x37` 的执行路径上**。原处理器侧已知会调用关联对象路径（round4:30），所以这是「未接入」而非「原版没有」。本轮不把它补上——补它需要原处理器行为证据，属于动态阶段。

顺带固定两个精确语义事实：

- `selector.is_empty() || name.windows(selector.len())`：空选择器短路为「匹配所有图层」，即清空，不是不清。
- `self.cancel_layer_events(&[42])`：`*` 清掉**所有图层**，但事件阶段只取消**名为 `*` 的事件**。二者范围不同，是有意设计，不是笔误。

### 3.7 Android 契约（`android_contract`）

| 项 | 实际 |
| --- | --- |
| 发给 Android 的 opcode 消息 | 无 |
| 载体 | `SceneUpdate::Picture { pc, fade, render }`（`advhd-probe/src/lib.rs`） |
| Android 处理 | `bridge.rs` 的 Picture 分支，`presentation_frame(render)` 送出整帧 |
| 线格式 | `V\t{pc}\t{duration}\t{delay}` + 一帧 `0xAARRGGBB` |
| 资源释放 | Rust 侧 `drop(layer)`，Android 不按名字释放图层 |

Android 不该做的事：收到「ClearLayer 命令」并按名字释放图层；从音频或文本事件推断清层；在通配清层后继续持有旧帧。

## 4. Rust 核心现有语义（对照）

- **解码**：`advhd_script::Decoder` 两个 profile 都把 `0x37` 读成 `NulTerminated`，返回原始操作数（含 NUL），不执行。`Instruction.next_pc` 前进 3 字节。
- **执行**：`step_with_scene` 专设 `0x37` 分支，解析选择器、调 `clear_primary_layers_and_events`、取消注册、推进 PC，返回 `Advanced { opcode: 0x37 }`。
- **清理**：`*` → 全清；否则拒绝非 ASCII 与 `.\^$*+?()[]{}|`，拒绝任何带 `associated_name` 的图层，然后按子串匹配移除并取消同名事件。
- **事件**：`clear_layer_cancels_event(kind, name, selector)` 只匹配 `5|7|10|11` 且 `name == selector`。
- **分类**：`coverage.rs` 三分支（`SceneStateHost` / `UnassociatedLiteralClearScene` / `UnsupportedLayerSelector`），但只看操作数。
- **测试**：`tests/clear_layer_events.rs` 用合成名字覆盖 16 种 kind × 8 个选择器的事件存活表；`tests/scene.rs` 覆盖通配全清与拒绝后不改状态。

## 5. 尚缺（未证，不得当作已实现）

| 未证项 | 为什么现在不能定 |
| --- | --- |
| 完整对象集合的前后差分 | 需要在原版进程里前后采样，属动态阶段 |
| 所有图层类型与子层是否都被清理 | 只有 `"*"` 一个选择器的四个短区间 |
| 动画是否被取消、在哪个时点取消 | 未观测动画状态变化 |
| 资源何时释放 | 只有 Rust 侧的 `Drop` 语义，非原版行为 |
| 返回值 0 的语义 | 只知返回 0，不知含义 |
| 关联对象遍历的具体规则 | 原处理器路径存在，但核心未接入，规则未提取 |
| `0x37` 与非 `*` 选择器在样本中的实际效果 | 只复核了 `"*"` 的四处，其余未默认同参 |
| 与转场的因果 | 未把某次转场单独归因于该 opcode |

## 6. 结论分级

**已证实（本轮可复核）**：`0x37` 的结构为 `S`；`37 2A 00` 边界 `[0,3)`；四组 PC 差等于 3；ROR2 双射与 `DC A8 00` 编码；`0x37` 是图层选择器而非变量；两个 Rust 决策点在关联图层场景下不一致；关联遍历未接入执行路径；Android 只收整帧。

**已有运行时证据（继承）**：8 对派发、处理函数 `0x45C770`、字符串传 `0x4984A0`、`"*"` 特殊比较。

**推断**：「按名称或通配符清理图层及关联演出对象」。与公开工具命名一致，但效果未完整验证。

**未知**：§5 全表。

## 7. 边界与下一步

- 本轮未改 `<WORKSPACE>/advhd` 任何文件；只读并记录六个源码文件的 SHA-256 与仓库 HEAD `0f9e35b7`。
- 未启动任何原版进程；未复制脚本正文、资源或转储。
- 下一步若继续 `0x37`：需动态阶段批准后，对对象集合做前后差分，并单独采集动画取消与资源释放时点。在此之前 `0x37` 的清理语义保持「部分支持」。
- G02/G04/G08/G10 与 G06 仍 `partial`；原版动态阶段仍待审。
