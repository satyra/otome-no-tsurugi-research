# R9F 阶段记录 · 窗口界的证据前提与序列异常的因果

- 目标版本：`AdvHD_CN.exe` SHA-256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 冻结工具：`orig_sample_r9.ps1` `ebe8607c…`（45475 B）、`hwbp_cs12.ps1` `90f48b8f…`（101 个 JSON 键）
- 范围：只修 R9E 的**证据判定**与**序列异常因果**。R9E 的窗口公式 `0 ≤ E ≤ J` 与 W1 保留不动。
- 动态阶段：**未放行**；未启动、未附加、未注入原版。仅离线。

## 为什么退回，改了什么

### ① 缺证据被当成证据齐全

`load_meta()` 对"没给 JSON / JSON 坏了 / JSON 缺字段"三种情况都返回一个看似正常的字典，`capture_is_complete` 都评 true。修法：

- 21 个必填字段名**从写出器源码正则抽取**（101 键，sha256 `90f48b8f…`），断言子集，不手抄；
- 字段按 JSON 类型严格检查（`true ≠ 1`，`"0" ≠ 0`）；
- 缺、坏、类型错都归为硬失败并点名原因；"没给"与"给了但读不出"分成 `probe_json_present` / `probe_json_readable`；
- 同窗口由三条独立见证把住：`hits == begin+end`、`begin/end_events == 文件行数`、`win_arm_qpc ≤ ev_qpc ≤ win_loop_end_qpc`。

### ② 丢掉 tid 却断言丢行

R9E 写"两类同行只可能来自丢行"。块内 `0x417CD3` 是 `call dword ptr [eax+0x4c]`（间接/vtable），**重入无法排除**，该断言不成立。同时解析器把 `tid` 列丢了，"相邻"其实默认了单线程。

## 已证行为

1. **块内只有一条 call，且是间接的**（`ff504c` @ `0x417CD3`，从映像重新反汇编，58 条指令）：非重入性不可静态证明。
2. **回边唯一**：`0x417CE5` `je 0x417cc1`（`74da`）；`(0x417CC1, 0x417CE5]` 内无任何分支目标（0 条）。
3. **删掉整对 HJ 仍能被检出**：`R4` 的文件严格交替、`H==J`、删失关系自洽，但 `begin/end_events` 仍记 3/3 而文件只有 2/2 → `rows_match_witness` 失败 → `not_bounded`。R9E 会照常出界。
4. **同类相邻不是丢行的证据**：`R11`（`H,H,J,J`，计数 2/2）判 `sequence_anomaly`、`cause=not_proven`、`row_loss` 归入 `excluded_causes`；`R12`（`H,H,J`，计数仍 2/2）才是真丢行，被计数抓住。两者形状相近、结论相反——这正是把因果从断言降为"未证"的依据。
5. **抑制生效**：14 例里只有 `R3`（合法）与 `R13`（仅 foreign 告警）出界，其余全部 withholds `bounds`；`bounds` 只在 `status ∈ {ok, vacuous}` 出现（有断言直接测）。

## 未证项

- **重入**：虚调用目标 `[eax+0x4c]` 静态不可解析，无法证其不重入，也无法证其一定重入 → 只记序列异常。
- **槽位误判**：`kind` 由 DR6 槽位推导，一次错位会把行重新贴标签而不丢行；文件无法区分。
- **调用完整**：仍需入口与 `ret` 当事件，两个调试槽已被占用 → 永不可观测（R9E 结论不变）。
- **`win_go_qpc`**：采样器第 7 个实参是空串（`orig_sample_r9.ps1:560`），`qGo` 恒 -1，故下界只能用 `win_arm_qpc`。

## 测试与证据位置

| 内容 | 位置 |
|---|---|
| 计划 | `rounds/r9f/PLAN-R9F-EVIDENCE.md` |
| 证据层 | `rounds/r9f/tools/r9f_evidence.py`（21 字段 schema、22 条 gate） |
| 窗口界与异常判定 | `rounds/r9f/tools/r9f_bounds.py`（CLI，`--probe-json` 变必答项） |
| 夹具（14 例 / 78 断言，全部经真实 CLI） | `rounds/r9f/fixtures/`、`FIXTURES-R9F-20261118T033421Z.json` |
| 计划自检（28 项，含从映像重做的结构核对） | `PLAN-R9F-CHECK-20261118T033543Z.json` |
| 首跑失败输出（保留） | `FIXTURES-R9F-20261118T033346Z.json`、`PLAN-R9F-CHECK-20261118T033515Z.json` |
| 上一轮（保留不覆盖） | `rounds/r9e/`、`rounds/r9d/` |

首跑两份失败都不是实现错，而是**断言写错**：把 `R13`（foreign 告警）误当成"不应出界"；把块内 call 的扫描范围放宽到 `ret`，把出口路径上的 call 也数了进去。两份输出都保留，作为"检查确实会咬"的证据。

## 已知差异（保持开放）

`RESPONSE-R9-ACCEPTANCE.md` 2026-11-18T02:55:15Z 由 19665 B 变为 29600 B，来源未确认。按裁决 **B** 保留原清单与偏离，不重定基线；树外校验持续报 `hash_mismatches=1`，属设计后果。
