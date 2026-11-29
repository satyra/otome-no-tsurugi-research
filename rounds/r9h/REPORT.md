# R9H 阶段记录 · 只修诊断：三个有符号差，因果按信号分开

- 目标版本：`AdvHD_CN.exe` SHA-256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 冻结工具：`orig_sample_r9.ps1` `ebe8607c…`（45475 B）、`hwbp_cs12.ps1` `90f48b8f…`（101 个 JSON 键）
- 范围：只改诊断层。`status`、`bounds`、证据门、`tid` 作用域、`kind`/`slot` 校验、`E ∈ [0, J]` 全部沿用 R9F/R9G 的代码路径。
- 动态阶段：**未放行**；未启动、未附加、未注入原版。仅离线。
- 完整性：裁决 **B** 不变，保留原清单与偏离，不重定基线。

## 为什么退回，改了什么

### ① W2 不相等被一律报成"少行"

R9G 的判定是一个布尔：

```python
w2 = (meta["begin_events"] == h and meta["end_events"] == j)
if not w2:
    w["deficit_direction"] = "rows_below_counters"
    w["why"] = "…the file holds 3/2, so the file is missing rows relative to its own counters"
```

三份同样的计数（2/2）配三种文件，这句话只在第三种成立：

| 计数 | 文件 | R9G 的句子 | 事实 |
|---|---|---|---|
| 2/2 | 3/2 | 文件相对自己的计数丢了行 | 文件比计数**多**一行 kind=0 |
| 2/2 | 3/1 | 同上 | 一轴多一行、另一轴少一行，方向相反 |
| 2/2 | 2/1 | 同上 | 真的少一行 |

布尔量带不了符号，于是"多出来的一行"被写成"丢了一行"。

修法：不再用布尔，改写三个可减的量，各自带符号：

```
d_kind0 = rows(kind=0) − begin_events        + 表示文件多于计数
d_kind1 = rows(kind=1) − end_events
d_w1    = hits − (begin_events + end_events) + 表示分类多于追加
```

`directions` 是**非零轴的全集**，逐轴给 `axis / delta / sign / reading`，`reading` 只谈那一个轴（"文件比 begin_events 多 1 行 kind=0"），不说"文件"整体。`deficit_direction` 作为兼容用的单标签摘要保留，但不得与轴表冲突：

| 轴 | 摘要 |
|---|---|
| 全零 | `none` |
| 仅负 | `rows_below_counters` |
| 仅正 | `rows_above_counters` |
| 正负兼备 | `rows_both_directions` |
| 列全零、`d_w1>0` | `classifications_above_rows` |
| `d_w1<0` | `append_exceeds_classified` |

结论也随之按符号走：

- **正号不是丢行**。文件比计数多一行时只能报"有一行的计数不存在"（`uncounted_row_in_file` live），行丢失既没被证也没被排 → `unknown`，不是 `excluded`；
- **负号才是亏空**，且 locus 记录位置：`before_append`（Hits++ 在 `:486`，行与计数在 `:795`）或 `after_write_or_append`；
- **正负兼备**时两个方向同时列出（H2），摘要只能是 `rows_both_directions`；
- **`d_w1<0`** 表示追加数超过分类数，写出器单分支不可能产生 → 计数自相矛盾，`self_contradictory`，此时列上的差值照记，但不据此指认任何成因（H4）。

### ② 重入与丢行被当成对立解释

R9G 表里写着"重入增加执行，行与计数器一起增，不可能让计数器跑到文件前面"，于是行丢失 live 时把重入标为 `excluded`。这句话只排除了"重入**单独**造成亏空"，却被用来排除"重入**存在**"。

要求的反例正是它排除掉的那种文件：原始 `H,H,J,J`，最后一个 J 行在写盘侧丢失 → 文件 `H,H,J`，计数 2/2。重入解释 `H,H`，丢行解释少了的那条 J，两者同时为真，且缺一不可。在 H3 上 R9G 的输出是：

```
row_deficit = live_candidate
excluded    = ["reentrant_entry_via_0x417CD3", "slot_misattribution"]
```

修法：每个候选按（候选, 信号）给一个状态，`candidates` 的每项带 `signal`（`count` / `adjacency`）与 `status`（`live` / `excluded` / `unknown` / `n/a`）：

| 候选 | count 侧 | adjacency 侧 |
|---|---|---|
| `row_loss_writer_side` | 有负轴或 `d_w1>0` → live；全零 → excluded；否则 unknown | 有负轴 → live（删掉中间那行会把两个同类接起来）；全零 → excluded；否则 unknown |
| `uncounted_row_in_file` | 有正轴 → live；全零 → excluded；否则 unknown | 有正轴 → live（插入/重复的行贴着自己的同类）；全零 → excluded |
| `counter_internal_conflict` | `d_w1<0` → live | — |
| `reentrant_entry_via_0x417CD3` | — | 有异常即 live |
| `slot_misattribution` | — | 有异常即 live |

汇总：`live` 取任一信号；`excluded` 要求**所有适用信号**都 excluded（`n/a` 不计）；`unknown` 为其余。所以"被计数侧证据排除"永远不可能落到相邻异常的候选头上。

重入与槽位的依据是代码结构——`0x417CD3` 的 `call dword ptr [eax+0x4c]`（vtable 目标静态不可解析）、`KindOf` 由 DR6 slot 位推导（`:663-668`）——不依赖计数。因此计数不可读（R16）时它们仍是 live：R9G 把它们降为 `unknown` 是同一类越界，拿一个信号的证据去管另一个信号。

## 已证行为

1. **正号不被报成亏空**：H1（计数 2/2、文件 3/2、流仍交替）→ `d_kind0=+1`、`surplus`、`rows_above_counters`、行丢失 `unknown`、`uncounted_row_in_file` live。同一份字节上 R9G 的 `why` 原文是 "…so the file is missing rows relative to its own counters"（反向断言直接比对字符串）。
2. **两个方向同时保留**：H2（3/1）→ `+1 / −1`、`rows_both_directions`、两条 `directions`、丢行与未计数行同时 live、`excluded=[]`。R9G 只有 `rows_below_counters` 一个标签。
3. **共因不再被排除**：H3 → 重入、槽位、丢行三者同时 live，`excluded=[]`，`sequence_anomaly.excluded_causes=[]`；`co_occurrence.both_present=true`、`mutually_exclusive=false`。R9G 在同样字节上把重入与槽位都标为 excluded。
4. **两个见证同时失败也保留各自方向**：H4（计数 3/3、hits 5、文件 2/2）→ `−1 / −1 / −1` 三条方向全列，`self_contradictory`，`counter_internal_conflict` live，行丢失 `unknown`。R9G 在同样字节上给出 `live_candidate`，用一个自相矛盾的计数指认了亏空。
5. **旧结论逐例不变**：16 个旧夹具重跑，`status` / `ok` / `bounds` / `witness_state` / H / J / 线程数逐例与 R9G 通过轮输出相等（`n_diffs=0`），比对对象是 R9G 自己的 `FIXTURES-R9G-20261118T034431Z.json`，不是手抄表。
6. **抑制仍生效**：21 例里只有 R3、R13 出界；`bounds` 只在 `status ∈ {ok, vacuous}` 出现，且非空必伴随见证 `holds`。
7. **kind/slot 校验与证据门原样**：R15 仍 `format_invalid`（`n_kind_slot_bad=6`）；21 字段 schema、22 个门、`tid` 作用域都是原代码路径（薄覆盖）。
8. **规则由真实 CLI 验证**：21 例 127 条断言全部 subprocess 调 `r9h_bounds.py --rec … [--probe-json …]`；H1–H4 另用 `r9g_bounds.py` 跑同一份字节，把上一轮的话原样写进断言的 `detail`。

补充一例 H5（计数 2/2、文件 `B,B,E,B,E`）：正号与相邻异常同时存在时，只有"多出来的行"能被指名为复制来源（`uncounted_row_in_file` live），行丢失仍是 `unknown`，`excluded=[]`——这条分支如果只按"异常 ⇒ 重入/槽位"处理，就会漏掉"重复行本身也能造成相邻同类"。

## 未证项

- **G06 退出条件**：执行型断点只数"指令被执行"，分不开 je 取用与未取用 → 仍 `partial`。
- **`E ∈ [0, J]` 仍是区间**：不是点估计；`H==J` 不证明窗口对齐。
- **调用完整**：需入口与 `ret` 当事件，两槽已被 H/J 占用 → 永不可观测。
- **行丢失的位置**：写盘侧丢、事后截断/编辑、slot 误标三者同一对文件不可分辨，只按符号与 locus 报告。
- **重入**：虚调用目标静态不可解析，既不能证其不重入，也不能证其重入。
- **D1–D4 仪器改造**（寄存器取值+解引用+模块反查、64 位读、绝对地址参数化）：一项未实现，仍待放行。

## 测试与证据位置

| 内容 | 位置 |
|---|---|
| 计划 | `rounds/r9h/PLAN-R9H-DIAGNOSTICS.md` |
| 分析器（R9G 的薄覆盖） | `rounds/r9h/tools/r9h_bounds.py` |
| 夹具生成与验证 | `rounds/r9h/tools/r9h_fixtures.py` |
| 夹具（21 例 / 127 断言，全部经真实 CLI） | `rounds/r9h/fixtures/`、`FIXTURES-R9H-20261118T035734Z.json` |
| 计划自检（34 项） | `PLAN-R9H-CHECK-20261118T035844Z.json` |
| 首跑失败输出（保留） | `FIXTURES-R9H-20261118T035309Z-crash.log`、`PLAN-R9H-CHECK-20261118T035544Z.json` |
| 上一轮（保留不覆盖） | `rounds/r9g/`、`rounds/r9f/`、`rounds/r9e/`、`rounds/r9d/` |

两次首跑失败都不是被修的两个缺陷本身，而是我在写验证时犯的错：

- 夹具自检的 `a_positive_axis_is_never_reported_as_a_deficit` 对四个"无计数"用例比较 `None > 0`，抛 `TypeError`，脚本在写输出前退出，因此没有 JSON，只有 traceback。改为 `(v or 0) > 0` 后通过。
- 计划自检的 `code_has_no_boolean_w2_direction` 用字符串 `w2 = (` 找旧写法，结果命中了模块文档里**故意引用**的 R9G 原句。改成查分支（`if not w2`）而不是查字符串。

两份输出都保留，作为"检查确实会咬"的证据。

## 树外校验（冻结验收树）

`r9_manifest_check.py --root <WORKSPACE>/analysis/deepseek-render-audit-r9-workbuddy`：`manifest_files=678`、`files_on_disk=678`、`missing=0`、`extra_not_in_manifest=0`、`hash_mismatches=1`（即下节 `RESPONSE-R9-ACCEPTANCE.md` 的已知偏离）、两个冻结包的 `manifest_digest_ok=true`。本轮未改动该树的任何文件。

## 已知差异（保持开放）

`RESPONSE-R9-ACCEPTANCE.md` 2026-11-18T02:55:15Z 由 19665 B 变为 29600 B，来源未确认。按裁决 **B** 保留原清单与偏离，不重定基线；树外校验持续报 `hash_mismatches=1`，属设计后果。
