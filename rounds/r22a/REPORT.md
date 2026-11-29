# R22A · 只改 R22 摘要里与正文相反的两句话

不改结论、不重跑对照。R22 的日志（404 行）、证据 JSON、补丁与示例**逐字节未动**；本轮只用
同一份日志、同一份源码和 R22 已经写下的正文，把 §1 摘要里两处与正文相反的说法改正，并把
机器摘要里同源的分组拆开。R22 的正文（§5、§7）本来就是对的——错的只是摘要。

## 1. 两处更正

| # | 位置 | 原句 | 问题 | 更正 |
| --- | --- | --- | --- | --- |
| C1 | `rounds/r22/REPORT.md` §1 L22–23；README R22 段 | “缩放那条**只写了三个分量里的两个**：`v2=0.0`，所以 `vectors[2]` 变成 `(1.5,1.5,0.0)`。” | `0x46` 存的是 `values[..3]`，三个分量**都写**；第三个不是“没写”，而是被写成 `0.0`，从默认的 `1` 变成 `0` | 写满三个分量：`(1,1,1)` → `(1.5,1.5,0.0)`，第三项 1→0；**二维合成只读前两项** |
| C2 | `rounds/r22/REPORT.md` §1 L20；README R22 段 | “默认值…相机 `(1,1)` \| **加载时由 `StandardGraphic::new` 给出**” | 相机不是图层字段，`StandardGraphic::new` 不设相机；相机默认在场景初始化里 | 拆成两行：图层默认值（位置/缩放/颜色/z）来自 `StandardGraphic::new`；相机 `(1,1)` 来自 `SceneState::default` |

两处都只涉及“怎么描述”，数字一个没变：`1.5/1.5/0.0`、`1→0`、`(1,1)` 全部是 R22 日志里已有的值。

## 2. C1：`0x46` 写三个分量，合成读两个

`0x46` 的操作数是层名 NUL、`u16 property`、`u8 mask`、四个 `f32`。处理器先把四个 `f32`
全部解出来（`graphics.rs:774` 的 `let mut values = [0.0; 4];`，循环在 `:775-783`），再按属性写回：

```rust
0..=2 => layer.payload.vectors[usize::from(property)].copy_from_slice(&values[..3]),
```

`copy_from_slice(&values[..3])` 取的是**前三个**，所以 `prop=2` 写入缩放向量时，`v0`、`v1`、`v2`
三个槽位都被覆盖，第四个 `f32` 对 `0..=2` 不落盘（它只在 `prop=6` 的颜色、`prop=7` 的源矩形、
`prop=10` 的遮罩偏移里用满四个）。

`35566` 前后同一层的转储：

| 时刻 | `st05` scale | 差值 |
| --- | --- | --- |
| `35566` 前 | `1.0000,1.0000,1.0000` | — |
| `35566` 后 | `1.5000,1.5000,0.0000` | `+0.5, +0.5, −1.0` |

三个分量全变：前两个 `1→1.5`，第三个 `1→0`。位置在这一次写入里没动
（`-1180.0000,-290.0000` 前后一致）。

**为什么这个 0 不进画面**，是三件事叠起来的：

1. 合成用的 `LayerTransform.scale` 是 `[f32; 2]`（`frame.rs:67`），只有两个元素；
2. 探针填它时只读前两项：`scale: [g.vectors[2][0] * camera_x, g.vectors[2][1] * camera_y]`
   （`lib.rs:1350`）；
3. 整个 `crates/` + `platforms/` 里没有任何 `vectors[2][2]` 的读取点；所有 `vectors[2]` 的下标
   只有 `0` 和 `1`。

运行侧也一致：`35566` 前后合成帧都是 `81faffa9fa536325`（纯黑），
到 `35684` 清层后的 `8fcca7183713bda2` 与 U138 仍旧逐位相同——第三槽的 0 没有改变任何一帧。

## 3. C2：图层默认值和场景默认值是两处初始化

| 默认值 | 来源 | 锚点 |
| --- | --- | --- |
| 位置 `(0,0,0)`、缩放 `(1,1,1)`、颜色 `(1,1,1,1)`、z `0` | `StandardGraphic::new` | `graphics.rs:82-83`：`vectors: [[0.0; 3], [0.0; 3], [1.0; 3]]`、`color: [1.0; 4]` |
| 相机 `(1,1)` | `SceneState` 的场景初始化 | `scene.rs:45`：`camera_vectors: [[0.0; 3], [0.0; 3], [1.0; 3]]`；读取在 `scene.rs:80-81` |

两点可以分开验证：

- `StandardGraphic::new` 的函数体（`graphics.rs:67` 起、默认值在 `:82-83`）里**没有** `camera`
  字样——它是图层级的构造函数，根本不持有相机。
- `camera_vectors` 是 `SceneState` 的字段（`scene.rs:33`），初值在 `impl<L, E> Default for
  SceneState<L, E>` 里（`scene.rs:39-50`，`camera_vectors` 在 `:45`），与任何图层的创建无关。

R22 正文 §7 第 161 行本来就写对了（“相机 `(1,1)` \| **默认**，无写入 \| `scene.rs:45`”），
只有 §1 表格把它并进了 `StandardGraphic::new` 那一行。运行侧旁证未变：23 次层序转储的
`camera` 全是 `1.00,1.00`，窗口内没有 `0x47/0x48/0x57`。

## 4. 机器摘要

R22 的证据 JSON 里，五个默认值放在同一个对象下：

```json
"defaults": {"position": "0,0,0", "scale": "1,1,1", "colour": "1,1,1,1",
             "z_degrees": "0", "camera": "1,1"}
```

这正是 C2 的同源问题——相机和图层默认值同组，读起来就像都来自 `StandardGraphic::new`。
本轮的账目 JSON（`fixtures/R22A-CORRECTION-<stamp>.json`）把它拆成 `defaults.layer` 与
`defaults.scene`，并记录旧的路径映射：

| R22 字段 | R22A 字段 |
| --- | --- |
| `vectors.defaults.position` | `defaults.layer.position` |
| `vectors.defaults.scale` | `defaults.layer.scale` |
| `vectors.defaults.colour` | `defaults.layer.colour` |
| `vectors.defaults.z_degrees` | `defaults.layer.z_degrees` |
| `vectors.defaults.camera` | `defaults.scene.camera` |
| `vectors.scale.values` | `scale_write.operands` |

C1 在 R22 的 JSON 里没有对应的错误字段（`vectors.scale` 只存 `values`/`bits`/`raw`，值本身
是对的），错在报告和 README 的措辞；本轮新增 `scale_write` 一节，写明
`written_components: 3`、`parsed_components: 4`、`composition_components: 2`、
`third_component: {before: 1.0, after: 0.0}`，让摘要与正文同口径。

R22 目录下所有文件保持原字节（下表是本轮开工前记录、收尾时复核的 sha256）：

| 文件 | sha256（前 16 位） |
| --- | --- |
| `rounds/r22/REPORT.md` | `83d3646061d65bc7` |
| `rounds/r22/tools/r22_evidence.py` | `c3c0ad5d23e0dfa9` |
| `rounds/r22/tools/plan_r22_check.py` | `457dddd0707427e8` |
| `R22-LAYER-VECTORS-*.log` | `76ff63a3f6385232` |
| `R22-LAYER-VECTORS-*.json` | `b0af31243d71f9a4` |
| `R22-CHECK-*.json` | `82068e6ee7238e6d` |

## 5. README

R22 段里同一句“默认值（…相机 `(1,1)`）”同样把相机并进图层默认值，改为“图层默认值（…
由 `StandardGraphic::new` 给出）、场景默认值（相机 `(1,1)`，来自场景初始化）”。缩放那句
从“第三个分量被写成 `0.0`，合成只取前两个”改为“三个分量都写、第三项从 `1` 变 `0`，二维合成
只取前两个”。其余文字、数字与结论不动。

## 6. 没有重跑什么

- 没有新的 Rust 运行，没有重建 `r22-rust`，没有重打补丁；`rounds/r22/fixtures/runs/` 下的
  日志与两份 JSON 逐字节未改。
- 没有重新计算任何对照（R21 的消融、六组差分、覆盖计数都不在本轮范围内）。
- 账目脚本只读三样东西：R22 日志、R22 证据 JSON、HEAD 源码。

## 7. 核对

- `tools/r22a_accounting.py`：**33 条断言，0 失败**。五组：日志（`P46` 的操作数/位模式/原始
  字节回解、`35566` 前后 `LV` 的三个分量、位置不动、前后帧相同）；写入宽度（`values[..3]`、
  四个 `f32` 的解析、`LayerTransform.scale` 两个元素、探针只读前两项、无 `vectors[2][2]`
  读者）；默认值归属（`StandardGraphic::new` 段内无 `camera`、`camera_vectors` 在
  `SceneState::default` 内、`camera_scale` 读取点）；运行侧（23 次转储 `camera=1.00,1.00`、
  无相机/动画指令）；被改文字（R22 原句逐字命中、R22 正文原本正确、README 已拆分、
  R22 JSON 的旧分组与旧字段）。
- `tools/plan_r22a_check.py`：**48 项，0 失败**。自检报告里的数字与账目 JSON 一致、两条
  原句只出现在引文块里、R22 目录逐文件 sha256 未变、`rounds/r9h/REPORT.md` 的既有改动仍在
  且未暂存、运行时 `HEAD` 未变且工作区干净、树外冻结清单未变。

## 8. 边界

- 仅离线：未启动、附加或注入原版进程；未回调、未操作其他窗口、未发通知。
- “第三槽的 0 不影响画面”只针对本仓库这条渲染路径（`LayerTransform` 两元素 + 探针两个乘法
  + 无 `vectors[2][2]` 读者）；不据此断言原版引擎也忽略它。
- 相机默认值的结论限于场景初始化这一处；本窗口没有写相机的指令，未观测其它场景的相机初值
  来源。
- 桥接、设备显示、原版动态仍为未证；`0x37` 维持「部分支持」；G02/G04/G08/G10 与 G06 仍
  `partial`。
- 树外冻结：678 文件、missing 0 / extra 0、`hash_mismatches = 1`（仍只
  `RESPONSE-R9-ACCEPTANCE.md`，裁决 B 开放）。
- `rounds/r9h/REPORT.md` 的既有工作区改动保持原样，未暂存、未回滚、未提交。
