# R9G 阶段记录 · kind/slot 一致性恢复与行丢失诊断按见证生成

- 目标版本：`AdvHD_CN.exe` SHA-256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 冻结工具：`orig_sample_r9.ps1` `ebe8607c…`（45475 B）、`hwbp_cs12.ps1` `90f48b8f…`（101 个 JSON 键）
- 范围：只修两处。R9E 的窗口界 `0 ≤ E ≤ J`、R9F 的证据层与 14 个通过用例全部保留。
- 动态阶段：**未放行**；未启动、未附加、未注入原版。仅离线。

## 为什么退回，改了什么

### ① 正常 CLI 漏掉 kind/slot 一致性

R9E 本来有 `kind_slot_consistent`；R9F 重写时仍在解析 `slot` 列，却再没有把它与 `kind` 比对，H/J 只从 `kind` 数。于是 **R3 只把 slot 列交换** 仍然出界。

写出器侧的事实：`KindOf`（`hwbp_cs12.ps1:663-668`）由 slot 序号决定 kind，slot0→`K_BEGIN=0`、slot1→`K_END=1`；rec 行两列同写（:948-952）；`slot_gate=0`（`orig_sample_r9.ps1:560-563`）使两槽独立，slot0 装在头部 `0x417CC1`、slot1 装在 je `0x417CE5`。所以 `kind=0, slot=1` 等于声称"slot1 执行了头部指令"，本次运行不可能产生。

修法：恢复检查，失败即 `format_invalid` / `kind_slot_inconsistent`，优先于一切证据判定（这不是"证据不足"，是"文件不可能是该写出器的输出"）。

证据：夹具 `R15` 是 R3 的字节、只把 slot 写成 `1,0,1,0,1,0`。同一文件跑两个 CLI：

| 分析器 | status | bounds |
|---|---|---|
| `r9f_bounds.py` | `ok` | `[0, 3]` |
| `r9g_bounds.py` | `format_invalid` | `None` |

断言 `R15_r9f_cli_used_to_bound_it` 直接 subprocess 调 R9F 的 CLI 核对，不靠文字声明。

### ② R12 计数不符仍无条件排除 `writer_side_row_loss`

R9F 的 `excluded_causes` 是**写死的常量**，在"计数器声称 2/2、文件只有 2/1"的 R12 上照旧输出"行丢失已排除"——恰好把唯一存活解释排除掉。

修法：把两个见证拆开，因为它们的失败方向不同。

```
W1  hits == begin_events + end_events      已分类（:486） == 已追加（:795）
W2  begin_events == rows(kind=0) 且 end_events == rows(kind=1)
```

| 见证状态 | 方向 | 行丢失 | 重入（若存在异常） |
|---|---|---|---|
| 两者都成立 | `none` | `excluded` | `live` |
| W2 不成立 | `rows_below_counters` | `live_candidate` | `excluded` |
| W1 不成立且 `hits > begin+end` | `classifications_above_rows` | `live_candidate` | `excluded` |
| W1 不成立且 `hits < begin+end` | `counters_inconsistent` | `unknown` | `unknown` |
| 计数不可算 | `unknown` | `unknown` | `unknown` |

两处细节值得单独说：

- **`counters_inconsistent` 是新拆出来的一档**。`hits < begin+end` 意味着追加数超过分类数，这种计数器自相矛盾：既不能拿它判"行丢了"，也不能拿它判"没丢"，只能说未知。R9F 把这种情况与"确证丢行"混成一档，方向被抹平了。
- **重入与行丢失是对立解释**：重入增加执行，行与计数器一起增，不可能让计数器跑到文件前面。所以行丢失 `live` 时重入 `excluded`，反之亦然，二者不会同时 `live`。

`status` 不变（它回答"是否给出区间"），新增 `diagnosis`（回答"哪个成因说得通"）。两者分开，修复②才不必改动 R9F 已通过的 14 个用例的期望。

## 已证行为

1. **kind 由 slot 决定**：`KindOf` 由 slot 序号推导，合法对只有 `(0,0)` 与 `(1,1)`；交换 slot 的 6 行全部被记为 `n_kind_slot_bad=6`。
2. **R9F 确实会给交换过 slot 的文件出界**：R15 上 R9F 返回 `ok` + `[0,3]`，R9G 返回 `format_invalid`。这是"修了一个真缺陷"而非"加了一个检查"的证据。
3. **R11 与 R12 形状相近、结论相反**：R11（`H,H,J,J`，2/2）→ 行丢失 `excluded`、重入与槽位误判 `live`、`sequence_anomaly`；R12（`H,H,J`，2/2，文件 2/1）→ 行丢失 `live_candidate`、`not_bounded`。
4. **三个方向可分辨**：R7/R8（`hits 9/8 > begin+end 6`）→ `classifications_above_rows`；R12/R4（W2 不符）→ `rows_below_counters`；R14（`hits 5 < 6`）→ `counters_inconsistent` 且零排除。
5. **"排除行丢失"与"是否出界"是两件事**：R6、R9、R10、R15 的见证 `holds`，行丢失都 `excluded`，但它们分别因类型错、越窗、双 tid、kind/slot 而被抑制。诊断不因出界失败而虚报丢行。
6. **抑制仍生效**：16 例里只有 R3、R13 出界；`bounds` 只在 `status ∈ {ok, vacuous}` 出现，且 `bounds` 非空必伴随见证 `holds`（两条断言直接测）。
7. **六种组合全覆盖**：异常有无 × 见证 holds/fails/unknown，全部有用例（R3 / R4 / R1 / R11 / R12 / R16）。

## 未证项

- **G06 退出条件**：执行型断点只数"指令被执行"，分不开 je 取用与未取用 → 仍 `partial`，本轮不动。
- **`E ∈ [0, J]` 仍是区间**：不是点估计；`H==J` 不证明窗口对齐。
- **调用完整**：需入口与 `ret` 当事件，两槽已被 H/J 占用 → 永不可观测。
- **重入**：虚调用 `[eax+0x4c]` 静态不可解析，既不能证其不重入，也不能证其重入。
- **行丢失 vs 事后截断/编辑**：同一对文件无法分辨，故合并为一个候选而不硬指其一。
- **D1–D4 仪器改造**（寄存器取值+解引用+模块反查、64 位读、绝对地址参数化）：一项未实现，仍待放行。

## 测试与证据位置

| 内容 | 位置 |
|---|---|
| 计划 | `rounds/r9g/PLAN-R9G-KINDSLOT-WITNESS.md` |
| 分析器（R9F 的薄覆盖） | `rounds/r9g/tools/r9g_bounds.py` |
| 夹具生成与验证 | `rounds/r9g/tools/r9g_fixtures.py` |
| 夹具（16 例 / 97 断言，全部经真实 CLI） | `rounds/r9g/fixtures/`、`FIXTURES-R9G-20261118T034431Z.json` |
| 计划自检（23 项） | `PLAN-R9G-CHECK-20261118T034541Z.json` |
| 首跑失败输出（保留） | `FIXTURES-R9G-20261118T034311Z.json`（路径层级错）、`…T034320Z.json`（状态映射键错）、`…T034331Z.json`（3 条断言标准写错）、`PLAN-R9G-CHECK-20261118T034533Z.json`（字符串排序） |
| 上一轮（保留不覆盖） | `rounds/r9f/`、`rounds/r9e/`、`rounds/r9d/` |

首跑失败都不是被修的两个缺陷本身，而是我在写验证过程中犯的错：路径少算一级、`row_deficit` 状态映射表把结果值当键、三条断言标准写错（把"重入必须出现在 excluded"当成不变量，而它只在有异常时才列出）、自检里用字符串排序比 R1..R16。四份输出都保留，作为"检查确实会咬"的证据。

## 已知差异（保持开放）

`RESPONSE-R9-ACCEPTANCE.md` 2026-11-18T02:55:15Z 由 19665 B 变为 29600 B，来源未确认。按裁决 **B** 保留原清单与偏离，不重定基线；树外校验持续报 `hash_mismatches=1`，属设计后果。
