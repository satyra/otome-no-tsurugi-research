# R9D 阶段记录 · G06 计数口径修订

- 目标版本：`AdvHD_CN.exe` SHA-256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 冻结工具：`orig_sample_r9.ps1` `ebe8607c8d3dc2872a9c7ebc4a6d53aef4389efde3355a426f45300e1122ddba`（45475 B）、`hwbp_cs12.ps1` `90f48b8f…`
- 范围：**只修 G06**（计数口径）。R9C 其余结论继续有效，不重述。
- 动态阶段：**未放行**。本阶段未启动、未附加、未注入原版。

## 已证行为（离线可复核）

1. **kind 由 slot 决定，不由地址决定**：`hwbp_cs12.ps1` L663–668 `if(slot==0) return K_BEGIN; if(slot==1) return K_END;`。
   因此 "begin" 的含义是"slot0 站点被执行"，不是"循环被进入"。
2. **rec.csv 的 kind 列是数字 0/1**（L952 `sb2.Append(k)`），且只保留 begin/end 行（L951）。
   `drain` / `ambig` / `foreign` / `other` 全部不落盘 → `slot1` 的行**永远是 1**，不存在可数的 "begin"。
3. **`hits` 是两槽合并计数**（L486），`begin_events`/`end_events` 是 trap 阶段计数（L795），
   两者都不能当作 `H` 或 `J`。
4. **门控在本工具是关的**：`orig_sample_r9.ps1` L560–563 传 `slotGate = 0` → 两槽始终同时 armed，
   `H` 与 `J` 相互独立，不存在 1:1 交替约束。
5. **该配对下 `H == J` 是结构必然**：`0x417CC1 → 0x417CE5` 是直线代码（中间一次 `call [eax+0x4c]`，无分支），
   取用的 `je` 直接跳回 `0x417CC1`。所以 `H > J` 是**丢行**信号，`H < J` 在该配对下不可能。
6. **`E` 只能给区间**：`E = J - H + 1 + R`，`R ≥ 0` 不可观测 ⇒ `max(0, J-H+1) ≤ E ≤ J`。
   `J-H+1 < 0` 等于 `E < R`，**不是自相矛盾**，只做钳位记账。

## 未证项

- **退出条件**：每一次 `je` 是取用还是落空、以及循环为什么结束 —— 执行断点无法回答，G06 保持 `partial`。
- **`R`（重入次数）**：需要第三个站点，只有 `DR0/DR1`，本轮不做。
- 逐区间的帧对应（G07 域）与 `E` 的点估计，本轮均不涉及。

## 测试与证据位置

| 内容 | 位置 |
|---|---|
| 计划 | `rounds/r9d/PLAN-R9D-G06.md` |
| 冻结格式夹具（7 份）与验证 | `rounds/r9d/fixtures/`、`rounds/r9d/G06-FIXTURES-20261118T031845Z.json`（7 用例 / 21 断言全过） |
| 计划自检 | `rounds/r9d/PLAN-R9D-CHECK-20261118T032002Z.json`（35 项全过）；首跑失败 `…T031938Z.json` 保留 |
| 计数器 | `rounds/r9d/tools/g06_count.py`；夹具生成 `tools/g06_fixtures.py`；自检 `tools/plan_r9d_check.py` |

## 已知差异（保持开放）

`RESPONSE-R9-ACCEPTANCE.md` 在 2026-11-18T02:55:15Z 由 19665 B 变为 29600 B，来源未确认。
按 Codex 裁决 **B**：保留原清单与偏离记录，**不重定基线**。后果是树外清单校验会持续报
`hash_mismatches=1`，属设计后果，不是新故障。
