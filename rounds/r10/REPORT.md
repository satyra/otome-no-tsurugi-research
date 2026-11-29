# R10 报告：D1–D4 的离线实现与验证

时间：2026-11-18。提交：见本轮 commit。范围：**仅离线**，原版未启动/未附加/未注入，动态阶段未放行；
旧冻结与完整性裁决 **B** 原样保留（树外清单校验见 §9）。

## 1. 结论

四项仪器改造（D1 绝对地址参数化、D2 64 位读、D3 寄存器+一级解引用、D4 地址归属）已经以
**可执行规格**的形式实现并验证：43 个解码用例 + 24 个记录用例，170 条断言全过，
且 **Python 参考实现与 PowerShell 候选核心逐例逐字段相等**（S1/S2 两个快照）。
首版（daa4869）在验收回执中被指出两处缺陷（页尾补零当成功值；`global(attr)` 丢弃归属错误、
`decode_rec` 只按模块名集合背书）；R10b 修了其中一半，R10A 按完整口径统一修复（见 §8）。
`ac19469` 定向验收确认这两处通过，只退回**记录归属唯一性**：R10B 用全表区间归属重做
`verify_record_instance`（见 §8 R10B 小节）。`a4611bc` 定向验收确认唯一性与顺序对照通过，
只退回**真实 CLI 的缺证据入口**：R10C 保留未知字段状态、明确不可用区间、不让无位宽证据的
`@32` 声明背书（见 §8 R10C 小节）。R10D 按正式派单只修 **PowerShell 候选核心的稀疏快照
归属**：S3-nobase / S4-nobits 的 `attribute` 与 `global(attr)` 与 Python 一致保持
`unproven`，并保留可读值状态（见 §8 R10D 小节），本文数字以 **R10D** 为准。

四项缺口（G02/G04/G08/G10）的状态**不变，仍为 `partial`**：这一轮证明的是"能正确地读"，
不是"读到了什么"。原版动态阶段仍需放行。

## 2. 四项实现

### D1 绝对地址参数化

`mode 3` 不再引用常量 `0x5E45B8`，改由 `-ArgGlobal0Hex/1Hex` 给地址。读的结果带来源：

- `raw`：文件字节，值可用；
- `zero_fill`：VirtualSize 超出 SizeOfRawData 的加载器零填充，值可用但标注"加载时值"；
- `page_tail`：超出声明区间、仍在同一页内。映射会补出零，但快照没有声明这些字节，所以
  **硬失败 `page_tail_zero`，不给值**（R10b：首版把它当 warning + 值返回，验收判为缺陷）；
- `not_captured` / `unmapped` / `guard_page`：**不产生值**。

`not_captured` 单列是本轮的关键改动：冻结 `Rpm` 只返回布尔，"没读"与"读失败"在旧记录里无法区分，
而"值恰好是 0"会让两者看起来一样。A3/A4 两个用例就是钉这一条。

### D2 64 位读

`atomic`（一次 8 字节）与 `split`（两次 4 字节）两种策略，且：

- 两半都成功时二者必须同值（B1 == B5 = `0x4030aaaaaaaaaaab`）；
- 任一半失败时**都不给 qword 值**；`split` 只保留低半 (`low_u32_hex`) 并标 `partial`；
- 非对齐地址按字节读，不做静默对齐（B6 = `0x00004030aaaaaaaa`，与 B1 不同）。

### D3 寄存器 + 一级解引用 + 位移

`source`（reg 或 global）→ `deref`（只允许 1 次，dword）→ `add` → `read`，每步记录 VA 与结果。
链内空指针报 `null_deref`，guard 报 `guard_page`，未捕获报 `not_captured`；两个 deref 的规格在
**任何读取发生之前**被拒绝（C5，`steps` 为空）。

### D4 地址归属

`attribute(va)` → 模块 leaf、基址、RVA、节、bitness、节级 provenance（`raw`/`zero_fill`/`module_only`）。
区间半开（E2 命中最后一个字节，E3 在 `base+size` 处即外部）。同名模块按 bitness 区分：
E5 落进 64 位 ntdll 时判 `wrong_bitness`（32 位指针不可能在那里），E6 落进 32 位 ntdll 正常。

## 3. 夹具真值 vs 实测

真值写在 `tools/r10_fixtures.py:expect_table()` 里，先于任何实现运行；下表"实测"是 Python CLI 的输出，
PowerShell 核心逐字段相同（`*_py_equals_ps` 41/41 通过）。完整字段与新旧实测见
`FIXTURES-R10A-20261118T045656Z.json`。

| 例 | 场景 | 声明真值 | 实测 |
|---|---|---|---|
| A1 | 文件区 dword（G10 初值 0） | ok, `0x00000000`, raw | 同 |
| A2 | 零填充尾 | ok, 0, `zero_fill` + info | 同 |
| A3 | 快照空洞 | 失败 `not_captured`，无值 | 同 |
| A4 | 声明未映射的空页 | 失败 `unmapped`，无值 | 同 |
| A5 | 2 字节 raw + 2 字节页尾零 | 失败 `page_tail_zero`，无值 | 同（got=2，值 None） |
| A6 | S2 重叠模块，`global(attr)` | 失败 `overlapping_modules`，`attribution_state=contradicted` | 同；保留目标 `0x00511000` |
| A7 | 纯页尾 4 字节 | 失败 `page_tail_zero`，`value_state=withheld` | 同 |
| A8 | 正对照：4 字节全在声明 raw 区间 | ok, `0x11111111`, `usable` | 同 |
| A9 | 组合读取 + 归属，目标在 d3d9.dll | ok, `attribution_state=verified` | 同 |
| A10 | 组合读取 + 归属，目标在模块表之外 | 失败 `attribution_unproven`，`unproven` | 同 |
| A11 | R10B：组合读取 + 归属，目标 `0x481234`（S2 表唯一命中） | ok, `0x00481234`, `verified` | 同，owner game.exe |
| B1 | 对齐 double（atomic） | ok, `0x4030aaaaaaaaaaab` | 同（≈16.6667） |
| B2 | `[ebp-0x160]` double | ok, `0x4027cccccccccccd` | 同（11.9） |
| B3 | 跨页 atomic | 失败 `partial`，无 qword 值 | 同（got=4） |
| B4 | 同址 split | 失败 `partial`，低半保留、仍无值 | 同 |
| B5 | split 两半都成功 | 与 B1 同值 | 同 |
| B6 | 非对齐 | ok，值与 B1 不同 | `0x00004030aaaaaaaa` |
| B7 | atomic qword 跨入页尾 | 失败 `page_tail_zero`，`withheld` | 同（旧实现曾给 `0x0000000011111111`） |
| B8 | split qword 高半在页尾 | 失败 `page_tail_zero`，`withheld` | 同 |
| B9 | atomic qword 纯页尾 | 失败 `page_tail_zero`，`withheld` | 同 |
| B10 | split qword 纯页尾 | 失败 `page_tail_zero`，`withheld` | 同 |
| C1 | G02 链 → d3d9 槽 | ok, `0x6a2b1234`, owner d3d9 `+0xb1234` | 同 |
| C2 | 对象指针为 0 | `null_deref`，无值 | 同 |
| C3 | 对象指针进空洞 | `not_captured` | 同 |
| C4 | 对象指针进 guard | `guard_page` | 同 |
| C5 | 两个 deref | `chain_too_long`，未发生读取 | 同 |
| C6 | G04 链 → d3d9 `+0xb5678` | ok, owner d3d9 | 同 |
| C7 | 同形，函数在 game.exe | ok, owner game.exe `+0x81234` | 同 |
| C8 | 链最终读落在纯页尾 | 失败 `page_tail_zero`，`withheld` | 同 |
| C9 | 链最终读跨入页尾 | 失败 `page_tail_zero`，`withheld` | 同 |
| C10 | 正对照：链最终读全在声明区间 | ok, `0x11111111`, `usable` | 同 |
| E1 | 模块基址 | owner game.exe `+0x0`, `module_only` | 同 |
| E2 | 模块最后一个 raw 字节 | owner d3d9 `+0x12ffff` | 同 |
| E3 | `base+size` | `outside_known_modules`, `unproven` | 同 |
| E4 | 堆对象 | `outside_known_modules`, `unproven` | 同 |
| E5 | 64 位 ntdll | `wrong_bitness`, bitness=64 | 同 |
| E6 | 32 位 ntdll | ok, bitness=32, `+0x10010` | 同 |
| E7 | `.data` 零填充尾（模块级） | owner game.exe, `zero_fill` | 同 |
| E8 | S2：两个模块同时命中 | `overlapping_modules`, `contradicted` | 同 |
| E9 | 独立归属：目标在 d3d9.dll | `verified` | 同 |
| E10 | 独立归属：64 位 ntdll | `wrong_bitness`, `contradicted` | 同 |
| E11 | 独立归属：不在任何已知模块 | `unproven` | 同 |
| E12 | R10B：独立归属 `0x481234`（S2 表，含 overlay.dll） | `verified`, owner game.exe `+0x81234` | 同 |

## 4. v13-draft 记录解码

| 例 | 输入 | 期望 | 实测 |
|---|---|---|---|
| F1 | 两行合法记录（一 H 一 J） | 有效 | `records_valid=true` |
| F2 | `arg_ok=1` 但 `pv=-` | 拒收 | `ok_without_provenance` |
| F3 | `arg_ok=1` 且 `pv=t` | 拒收 | `page_tail_as_value` |
| F4 | `arg_ok=0` 却留 `pv=r` | 拒收 | `failed_read_kept_provenance` |
| F5 | 表头少一列 | 整文件拒收 | `header_mismatch` |
| F6 | 模块表有两个 ntdll，记录写裸 `ntdll.dll` | 拒收 | `attr_ambiguous_module` |
| F7 | 记录写 `ntdll.dll@64` | 拒收 | `attr_wrong_bitness` |
| F8 | 记录写 `ntdll.dll@32` | 有效 | `records_valid=true` |
| F9 | 目标 `0x7ffb00001000` 却声称 `ntdll.dll@32` | 拒收 | `attr_instance_mismatch` |
| F10 | 64 位目标声称 `ntdll.dll@64` | 拒收 | `attr_wrong_bitness` |
| F11 | probe 缺 `size`（区间证据不足） | 未证，不得放行 | `instance_evidence_missing`（`row_unproven`） |
| F12 | `arg0=-` 无法解析目标地址 | 未证，不得放行 | `instance_evidence_missing`（`row_unproven`） |
| F13 | R10B：目标 `0x511000`（S2 表被 game.exe + overlay.dll 同时覆盖），声明 `game.exe` | 拒收 | `attr_overlapping_modules` |
| F14 | 同一目标，改声明 `overlay.dll` | 拒收（异名重叠同样不成立） | `attr_overlapping_modules` |
| F15 | R10B：目标 `0x481234`（同一 S2 表唯一命中），声明 `game.exe` | 有效 | `records_valid=true`（唯一命中正例） |
| F16 | F13 的模块表顺序反转 | 拒收，结论与 F13 逐项相同 | `attr_overlapping_modules` |
| F17 | F15 的模块表顺序反转 | 有效，结论与 F15 逐项相同 | `records_valid=true` |
| F18 | 两个同名同位宽 `game.exe@32` 同时覆盖目标 | 拒收 | `attr_overlapping_modules` |
| F19 | F18 的模块表顺序反转 | 拒收，结论与 F18 相同 | `attr_overlapping_modules` |
| F20 | 模块表中有一个模块缺 `size` | 未证，不得放行 | `instance_evidence_missing`（`row_unproven`） |
| F21 | R10C：F15 正对照删命中实例 `base` | 未证，不得放行 | `instance_evidence_missing`，`unknown_fields=[base]`，`records_valid=false` |
| F22 | R10C：F15 正对照删命中实例 `bitness` | 未证，不得放行 | `unknown_bitness`，`unknown_fields=[bitness]`，`records_valid=false` |
| F23 | R10C：删 bitness 且声明 `game.exe@32` | 无位宽证据的 `@32` 不得背书 | `unknown_bitness`，`records_valid=false` |
| F24 | R10C：`game.exe@32` + 完整表正对照 | 有效 | `records_valid=true`（拒的是缺证据，不是 `@32`） |

这些规则是"错误记录"能否成立的分水岭：没有它们，v13 只是多四列，分析师仍然可以拿半截值当结论。
归属列的格式是：leaf 唯一时可写裸 leaf；模块表里有同名双实例（两个 ntdll）时必须写
`leaf@<bitness>`，否则整行拒收（R10b）。

R10A 起，归属列**不只比对名字**：按 `argN` 的目标地址是否落在所声称实例的
`[base, base+size)` 内验证具体实例（`verify_record_instance`）。F9 的旧实现只按 leaf 名
比对，报 `attr_unknown_module`；新实现按目标地址与区间核对，报
`attr_instance_mismatch`——同一行、同一组反例，错误类别从"名字不认识"变成"实例不成立"。
区间证据缺失、目标地址不可解析、同名未带 bitness 一律 `unproven`，写入 `row_unproven`；
`records_valid` 必须同时排除 `row_errors` 与 `row_unproven`，**未证不是通过**。
F1 的 `arg0` 也统一写成十六进制 `0x481234`（rva `0x81234`），否则会被按十进制解析到
模块区间外而被新校验正确拒收。

### R10B 起：全表区间归属，先归属再核对声明

`ac19469` 的定向验收指出，`verify_record_instance`（R10A 版）**先按记录声明的 leaf
筛选模块表**，于是一个**异名模块同时覆盖目标 VA** 时完全不可见；同名同位宽时又用
`pick[0]` 取第一个，结论依赖模块表顺序。R10B 引入单一原语
`interval_hits(target, modules)`：对**同一模块表**的**同一目标 VA** 全表扫描
（不按名称、不按 bitness），结果按 `(base, size, leaf, bitness)` 排序；只有**恰好一个
区间命中**才证明唯一归属，随后才把记录的 `leaf[@bitness]` 声明与这唯一实例比对。
`attribute()` / `verify_instance()` / `verify_record_instance()` 三个入口共用这一原语。

| 全表归属结果 | 记录侧处置 |
|---|---|
| `None`（目标未知 / 表空 / 模块缺 base·size，无法排除它也覆盖目标） | `unproven`，**未证不得放行** |
| `[]`（无任何区间覆盖） | `contradicted` / `attr_instance_outside_all_modules` |
| `[m, …]`（≥2 命中：异名重叠、同名同位宽重复） | `contradicted` / `attr_overlapping_modules`，一律拒收 |
| `[m]`（唯一命中） | 再核对声明；匹配且 32 位才 `verified` |

源码中不再有 `cands[0]` / `pick[0]`，也不再有"先按名称筛再取第一个"的路径。
`probe-s2.json` 的模块表逐字段等于 S2 快照模块表（由断言核对），确保记录入口与
E8/A6 用的是**同一模块表**。

### 同一目标 VA 在三个入口的结论（`entry_points`，R10B 已纠正）

R10A 的矩阵把不同目标 VA 混进同一状态行（E10=`0x7ffb00001000`、A6=`0x511000`、
F9 又是另一声明），并未真正比较同一地址。R10B 改为**每组一个目标 VA + 一个模块表**，
只列真正跑过的入口（`—` = 未跑，不伪造），记录状态取真实 `attribution_state`：

| 组 | 目标 VA / 模块表 | 独立归属 | 组合读取 | 记录入口 | 一致状态 |
|---|---|---|---|---|---|
| 唯一命中 | `0x481234` / S2 | E12 | A11 | F15 | `verified` |
| 重叠（game.exe + overlay.dll） | `0x511000` / S2 | E8 | A6 | F13 | `contradicted`（一致拒收） |
| 实例/位宽不符 | `0x7ffb00001000` / S1 | E10 | — | F9 | `contradicted` |
| 落在已知模块之外 | `0x1000` / S1 | E11 | A10 | — | `unproven` |
| 证据不足 | `0x77a10010` / probe-nosize | — | — | F11 | `unproven` |

旧矩阵以 `entry_points_superseded` 保留在夹具汇总里。F14（同一 `0x511000` 改声明
`overlay.dll`）、F16/F19（模块顺序反转）、F18（同名同位宽双实例）、F20（模块缺 `size`）
构成正反例与顺序对照，结论见 §8。

### R10C 起：缺证据入口与同类入口实际支持范围

`a4611bc` 的 `decode_rec` 预处理直接索引 `m["base"]`（缺 `base` 先抛 `KeyError`，
CLI 退出码 1，没有任何结论），并用 `m.get("bitness", 32)` 把缺失位宽静默补 32，
于是一条**没有位宽证据**的 `game.exe@32` 声明会被判 `verified`。R10C 的处置：

| 环节 | R10C 规则 |
|---|---|
| 预处理 | 逐字段规范化；`base`/`size`/`bitness` 缺失或不可解析保留 `None`（`opt_int`/`opt_bitness`），`module_evidence` 输出 `unknown_fields` 与 `range_usable`，`row_unproven` 每项带 `unknown_fields` |
| 不可用区间 | `interval_hits` 一处判定：`base`/`size` 缺失 ⇒ 该区间无法求值 ⇒ 它也可能覆盖目标 ⇒ 整表 `None` ⇒ 结构化 `unproven` / `instance_evidence_missing`；与"已知不覆盖"（`size<=0` 跳过）严格区分，任何调用方不得悄悄丢弃该模块 |
| 位宽未证 | 唯一命中但命中实例 `bitness=None` ⇒ `unproven` / `unknown_bitness`；`decl` 不再用默认 32 匹配 `@32` |

以 **F15 唯一命中正对照**，同一行/同一目标 VA `0x481234`/同一张表，只删命中实例一个字段：

| 例 | 改动 | 新实测 | `a4611bc` 旧实测 |
|---|---|---|---|
| F15 | 正对照（表完整） | `verified` / `valid=true` | `verified` / `valid=true` |
| F21 | 删 `base` | `instance_evidence_missing` + `unknown_fields=[base]` / `valid=false` | **CLI 崩溃** `KeyError: 'base'` |
| F22 | 删 `bitness` | `unknown_bitness` + `unknown_fields=[bitness]` / `valid=false` | `verified` / `valid=true`（默认 32） |
| F23 | 删 bitness + 声明 `@32` | `unknown_bitness` / `valid=false`（无证据不背书） | `verified` / `valid=true`（正是验收所指） |
| F24 | `@32` + 完整表 | `verified` / `valid=true` | `verified` / `valid=true` |

旧实现源码按 `a4611bc` 原样抽取到 `fixtures/old-a4611bc/`，逐例 `old-r10c-F*.json`
与 `old_vs_new_r10c` 并列保留，未被覆盖。

**同类入口实际支持范围（真实 CLI 核对，不假设）**：构造 S3-nobase / S4-nobits 两张稀疏
快照，Python 的 `attribute`、`global(attr)`、`verify_instance`、`interval_hits` 都给
`unproven` / `None`（共用同一未知字段状态）。**PowerShell 核心没有 `--rec` 记录入口**，
其 `Build-Snapshot` 用 `[int]$m.bitness`，把缺失位宽静默补 0，在 S4-nobits 上报
`contradicted/wrong_bitness`——对**未知**位宽的伪证伪。修复只落在 Python 记录 CLI；
该行为原样写入 `entry_point_support` 作为**支持范围边界**，绝不冒充"两实现一致"。
`unknown ≠ wrong`：把缺字段补成 0 再"证伪"，与记未证是两件相反的事。

## 5. 逐缺口对应

| 缺口 | D 项 | 本轮离线已证 | 仍需原版取证 | 状态 |
|---|---|---|---|---|
| **G02** 提交槽归属 | D3+D4 | `eax→[eax]→+0x44` 可解码；空/guard/空洞分类；中间对象与末端函数分别归属；两个 ntdll 不混 | Present 站点真实 `eax`、`[eax]`、`[eax+0x44]` 及服务模块 | `partial` |
| **G04** 是否 vblank 等待 | D1+D3+D4 | 绝对地址可参数化；`[0x5DFCC4]→对象→+0x1F0` 可解码；换槽位能把归属从 d3d9 翻成主模块 | 真实对象指针与 `+0x1F0` 服务函数所属模块 | `partial` |
| **G08** 谁是帧起点 | D2 | 64 位读与失败规则；split==atomic；`ceil(差)=5` 的算术链在合成样本闭合 | 两处 double 的逐帧值及与压栈参数的对齐 | `partial` |
| **G10** 提交标志 | D1 | 任意绝对地址读取；五种来源分类且页尾零/未捕获/未映射不给值；R10A 统一 `value_state`（纯页尾/跨入页尾/atomic-split/链读全 `withheld`）；模块级 `.data`/zero_fill 归属 | 提交点真实值；指针式访问（静态 xref 看不见） | `partial` |

D 项覆盖：D1 → G10/G04，D2 → G08/G12，D3 → G02/G04，D4 → G02/G04。矩阵见
`R10-GAP-MATRIX-20261118T061921Z.json`（引用用例全部存在且通过，工具会拒收引用失败用例的矩阵；
R10A 后 G08 引用 B7–B10、G10 引用 A6–A10/C8–C10；R10B 后 G02 引用 E8/E12/A6/A11
及 F13–F20 的全表归属与顺序对照；R10C 后 G02 引用 F21–F24 的缺证据正反例与同类入口核对）。
四项状态仍全部 `partial`。

## 6. 明确未证

1. **任何运行时值**：所有数值来自合成快照，不是原版内存；
2. **方法名**：D4 只能到"模块 + RVA"，`Present`/`WaitForVBlank` 仍是结构推断，不是符号；
3. **G10 读者穷尽**：指针式访问静态不可见，本轮不改变这一限制；
4. **D3 的多级解引用**：明确不做，超过一级即拒；
5. **D2 的语义归属**：哪个 double 是帧标记、哪个是已用时间，读得出来才谈得上分辨；
6. **D5（第三断点）**：不在清单内，未做。

## 7. 对 Android runtime 的影响

结论先说：**D1–D4 是 Windows 侧的审计仪器，不是端口的实现；它们不改变端口行为，只改变我们对原版语义的置信度。**
具体到每一项：

| 项 | 能迁移的 | 不能迁移的 |
|---|---|---|
| D1 | "提交路径有一个状态字"这一语义；读取必须带来源（文件字节 / 零页 / 未映射）的纪律 | 绝对地址 `0x5DFC80`、`0x5DFCC4` 是 Windows 加载器布局的产物；ARM64 端口没有对应全局，也不应为了对齐地址而模拟 x86 |
| D2 | `f64` 类型与 `ceil` 的算法形状；"读不满 8 字节就不给值"的规则 | QPC（100 ns 计数）与 `Sleep(ms)` 的时间基准；Android 用 `CLOCK_MONOTONIC` 与 Choreographer/vsync 相位，数值不可比 |
| D3 | "先解引用再取槽"的访问顺序；失败必须分类的纪律 | MSVC 对象布局：`+0x44`/`+0x1F0` 是 vtable 字节偏移，Rust trait object 没有稳定等价物；端口应显式定义接口，而不是复刻偏移 |
| D4 | "值在可用之前必须先归属"的规则；未知归属不得猜测 | PE 模块表；Android 对应物是 `/proc/self/maps` + `dladdr`，而且只能归属端口自己的 `.so`，对原版模块没有意义 |

对错误记录的影响是最实质的：端口的读取层应当沿用同一分类（未映射 / 越界 / 短读 / 零页），
把"读失败"建模成 `Result`，而不是返回 0。原版审计里"0 到底是值还是失败"这个歧义，
不应该在端口里重现。

另外，硬件断点（DR0/DR1）在 ARM64 Android 用户态没有等价能力（`ptrace` 受限，硬件观察点
不可移植），所以这条审计链**不能**搬到 Android 上继续跑；它只在 Windows 侧完成取证。

## 8. 本轮失败与修正（保留）

### R10D 定向返修（PowerShell 核心稀疏快照归属，`c6e43ec`）

正式派单只修 §12.4 记下的边界。旧核心 `Build-Snapshot` 把 `$null` 静默补成 0：
S3-nobase 造出 `[0,0x2c5000)` 区间报 `outside_known_modules`，S4-nobits 把未知位宽
补成 0 后报 `contradicted/wrong_bitness`（对**未知**的伪证伪）。旧核心按 `c6e43ec`
原样抽取到 `fixtures/old-c6e43ec/`，真实 CLI 输出 `old-r10d-S{3,4}-*-ps.json` 保留。

| 缺陷（真实 CLI） | R10D 修正 | 证据 |
|---|---|---|
| 模块表字段缺失被静默补 0 | `Opt-HexVal`/`Opt-Bitness` 保留 `$null`；`Attrib` 先扫整表，区间不可用或表为空即 `unproven`/`instance_evidence_missing` | `ps_core_keeps_unknown_module_fields_instead_of_coercing`、`ps_attrib_proves_whole_table_usability_before_naming_owner` |
| 未知位宽被判 `wrong_bitness` | 唯一命中但 `bitness=$null` 判 `unproven`/`unknown_bitness`；只有已知且不符才 `contradicted` | `ps_unknown_bitness_is_unproven_not_a_false_contradiction`；旧核心 `old-r10d-S4-nobits-ps.json` 并列 |
| 归属未证可能扣掉读值 | `global(attr)` 的 `value_state` 只来自读本身；`attribute` 无读保持 `withheld` | `sparse_read_keeps_usable_value_when_attribution_is_unproven`、`read_failure_is_not_converted_into_a_value_or_an_owner` |
| 修复可能把所有归属都变未证 | 完整表正例 S5-complete `verified`、重叠反例 S6-overlap `contradicted`、主 43 例逐例相等 | `complete_table_positive_control_stays_verified`、`complete_table_overlap_control_stays_contradicted`、`main_case_set_still_agrees_after_ps_core_change` |

S3/S4 的 `SP-ATTR` / `SP-GLOBAL` 与 S5/S6 的 6 个控制用例全部经 Python 与 PS 真实 CLI，
用同一 `norm()` 投影逐字段相等；`entry_point_support.entries.powershell_core` 改为
`supports_sparse_table=true`，R10C 旧描述保留在 `r10c_observed`。`unknown ≠ wrong` 的方向
不变，但这次两实现**真的一致**，不是把分歧写成边界。

### R10C 定向返修（缺证据 CLI 入口，`a4611bc`）

验收确认全表重叠、唯一命中、顺序对照通过，只退回记录 CLI 的缺证据入口。三处改动：

| 缺陷（真实 CLI 复现） | R10C 修正 | 证据 |
|---|---|---|
| `decode_rec` 预处理 `m["base"]`，缺 `base` 先抛 `KeyError`，无任何结构化结论 | 逐字段规范化保留 `None` + `module_evidence.unknown_fields` / `range_usable`；`interval_hits` 把不可用区间统一判 `unproven` | F21 新 `instance_evidence_missing` + `unknown_fields=[base]` / `valid=false`；旧 `a4611bc` 崩溃 `KeyError: 'base'` |
| 缺 `bitness` 默认 32，无位宽证据的 `@32` 声明被判 `verified` | `opt_bitness` 保留 `None`；唯一命中位宽未知即 `unproven`/`unknown_bitness`；`decl` 不再默认 32 匹配 | F22/F23 新 `unknown_bitness` / `valid=false`；F24 完整表 `@32` 仍 `verified`；旧 F22/F23 误判 `verified` |
| 同类入口支持范围未核对 | 真实 CLI 核对 S3/S4 稀疏快照：Python 各入口 `unproven`；PS 核心无 `--rec` 且静默补 0 报 `contradicted/wrong_bitness`，如实记为边界 | `entry_point_support.measured`；`sibling_python_entries_answer_unproven_on_sparse_tables`；`powershell_core_coerces_unknown_bitness_into_a_false_contradiction` |

**旧/新实测并列保留**：`a4611bc` 源码按原样抽取到 `fixtures/old-a4611bc/`，
F15/F21/F22/F23/F24 逐例跑真实 CLI，旧崩溃与旧 `verified` 与新的结构化 `unproven`
一起写入 `FIXTURES-R10C-20261118T061921Z.json` 的 `old_vs_new_r10c`，未覆盖 daa4869 /
ac19469 / a4611bc 的任何旧证据。

**同类入口边界是关键**：`unknown ≠ wrong`。PS 核心把缺失位宽补成 0 后"证伪"，
与 Python 记未证方向相反；修复只在 Python 记录 CLI，不把这一分歧粉饰成一致。
主用例集（S1/S2 双实现逐例相等）不变，43 例解码 + 24 例记录、160 条断言全过，
自检扩到 68 项全过（见 §9）。范围仅离线，原版动态阶段未放行，旧冻结与裁决 B 保留。

### R10B 定向返修（记录归属唯一性，`ac19469`）

验收确认页尾与 `global(attr)` 两处返修通过，只退回记录归属唯一性。三处改动：

| 缺陷 | R10B 修正 | 证据 |
|---|---|---|
| `verify_record_instance` 先按 leaf 名筛模块表，异名模块同时覆盖目标时不可见 | 新增 `interval_hits(target, modules)`：同一模块表、同一目标 VA 的全表区间归属，无名称/位宽筛选，结果排序；`attribute` / `verify_instance` / `verify_record_instance` 共用 | `full_table_interval_attribution_is_name_blind_and_order_independent`；F13（声明 `game.exe`）与 F14（声明 `overlay.dll`）在 `0x511000` 上均拒收 |
| 同名同位宽 `pick[0]` 依赖模块表顺序 | 只有恰好一个区间命中才判 `verified`；多命中一律 `attr_overlapping_modules`，源码不再有 `cands[0]`/`pick[0]` | F16/F19（顺序反转）与 F13/F18 逐项相同；F18/F19 两个 `game.exe@32` 同时覆盖目标仍拒收 |
| 证据不足时结论不可靠 | 目标未知 / 表空 / 任一模块缺 `size` ⇒ `interval_hits=None` ⇒ `unproven`，写入 `row_unproven` 并关闭 `records_valid` | F11/F12/F20；`insufficient_evidence_is_unproven_not_a_pass` |
| `entry_points` 矩阵把不同目标 VA 混进同一状态行，`rec_state` 无声明时靠 errors 反推状态 | 改为每组一个目标 VA + 一个模块表，只列真正跑过的入口；记录状态取真实 `attribution_state`，旧矩阵以 `entry_points_superseded` 保留 | 5 组 `entry_points_agree_*` 全过；`entry_point_groups_name_one_target_va_each` |

**旧/新实测并列保留**：`daa4869` 的 `decode_rec` 只验名字与 bitness 集合，从不看目标地址和
区间，在 F13 上给出 `records_valid=true, errors=[]`（把重叠目标误判为有效归属）；
R10B 给出 `records_valid=false, errors=["attr_overlapping_modules"]`。同一旧实现在
唯一命中正例 F15 上仍是 `records_valid=true`——证明拒收的是"归属不唯一"，不是所有记录。
两者都写入 `FIXTURES-R10B-20261118T052754Z.json` 的 `old_vs_new.old_records / new_records`，
并各有独立 `old-F13.json` / `old-F15.json` 输出文件。

**开发期失败轮保留**：`failed-runs/FIXTURES-R10B-20261118T052654Z.json`（43 用例 / 142 断言、
1 条失败）——`unproven_evidence` 组只有记录入口一个，被"至少 2 个入口"的矩阵核对条件卡住；
状态本身正确（`unproven`），改为矩阵自带 `min_entries=1` 后全过。这是矩阵口径问题，不是实现缺陷。

**PowerShell 核心本轮未改动**：记录解码（`decode_rec`）只存在于 Python 解码器，而 PS 核心的
`Attrib` 本来就是对 `$S.modules` 做全表区间扫描、不按 leaf 筛选、多命中即 `contradicted`，
与新增的 `interval_hits` 口径一致；自检新增一条机器检查确认这一点，避免一侧改了另一侧没改。

最终 43 个解码用例 + 20 个记录用例、142 条断言全过；两快照 × 两实现逐例逐字段相等。
范围仅离线，原版动态阶段未放行，旧冻结与裁决 B 保留，四项缺口仍 `partial`。

### R10A 定向返修（统一可用值与归属状态）

Codex 的两条反馈在 R10b 只修了一半，R10A 按完整口径统一处理：

| 缺陷 | R10A 修正 | 证据 |
|---|---|---|
| `Snapshot.read` 把 `page_tail` 补出的零仅作告警，`global` / `qword` 仍返回成功数值 | `USABLE_PROVENANCE = ("raw","zero_fill")` 一处声明；`value_state` 是唯一闸门，纯页尾、跨入页尾、`atomic`/`split`、链读取最终读一律 `withheld`、值 `None` | A5/A7/B7–B10/C8/C9（`withheld`），A8/C10/B1/B5 正对照仍 `usable`；`no_withheld_read_reports_a_value` |
| `global(attr)` 丢弃归属错误；`decode_rec` 只按模块名集合检查 bitness，同名 32 位实例可替 64 位背书 | 四入口统一 `attribution_state ∈ {verified, contradicted, unproven}`；记录按目标地址与 `[base, base+size)` 验证具体实例；证据不足记 `row_unproven` 并关闭 `records_valid` | E9/E10/E11 ↔ A9/A6/A10 ↔ F8/F9/F11 三入口逐态一致；F9 旧报 `attr_unknown_module`、新报 `attr_instance_mismatch` |

旧实现 `daa4869` 的源码按原样抽取到 `fixtures/old-daa4869/`，与四个反例在同一组输入上
跑出的旧实测并列保留，不被覆盖：

| 反例 | 旧实测（daa4869） | 新实测（R10A） |
|---|---|---|
| A7 纯页尾 global | ok=true, `0x00000000`（仅 warning `page_tail_zero`） | ok=false, `withheld`, 值 None |
| B7 atomic qword 跨入页尾 | ok=true, `0x0000000011111111` | ok=false, `withheld`, 值 None |
| C8 链最终读落在页尾 | ok=true, `0x00000000` | ok=false, `withheld`, 值 None |
| A6 `global(attr)` 重叠模块 | ok=true, `errors=[]`（归属错误被丢弃） | ok=false, `contradicted`, `overlapping_modules` |
| F9 记录实例 | `attr_unknown_module` | `attr_instance_mismatch` |

开发期失败同样保留（`failed-runs/FIXTURES-R10A-20261118T045513Z.json`，2 条断言失败）：
① `F1` 的 `arg0=481234` 被按十进制解析到 game.exe 区间外，被新的区间校验正确判为
`attr_instance_mismatch`——夹具数据不合法，改为 `0x481234`；
② `no_failed_case_reports_a_value` 把"读取成功但归属失败"（A6/A10，`usable` 且必须保留
目标地址供复核）与"读被扣住"（`withheld`）混为一谈，改为按 `value_state` 判定，
并另加一条断言显式区分两类失败。
另修 `make_snapshot()` 的提前 `return`：它使 `if overlap:` 分支不可达、`snap` 未定义，
S2 一直复用 S1 的模块表——没有这个修正，`overlapping_modules` 反例根本不存在。

最终 41 个解码用例 + 12 个记录用例、117 条断言全过；两快照 × 两实现逐例逐字段相等。

### 验收回执定向返修（R10b）

| 缺陷（验收回执要义） | 修正 |
|---|---|
| "解码器会把页尾补出的零作为成功值返回" | `page_tail_zero` 改为 error 级硬失败，值一律 `None`；A5 期望同步改为失败；两实现重跑一致 |
| "记录校验也可能把同名的两个模块实例混在一起" | 归属列支持 `leaf@<bitness>`；同名双实例必须带 bitness，否则 `attr_ambiguous_module` 拒收；新增 F6/F7/F8 三例（含 `ntdll.dll@32` 的有效例） |

返修中跨实现比对当场抓到一次真实分歧：PS 侧改页尾语义时先写了 `$err` 又被 `not_captured`
分支覆盖，报成 `partial`，Python 侧正确报 `page_tail_zero`，`A5_py_equals_ps` 失败；
修正分支顺序后两实现一致——这正是要求双实现的理由。

### 首版开发期失败（保留）

| 现象 | 原因 | 修正 |
|---|---|---|
| PS 核心抛"无法将 -1 转换为 UInt64" | PowerShell 把字面量 `0xFFFFFFFF` 解析为 Int32 `-1`，`[uint64]` 转换失败 | 改为 `[uint64]4294967295` |
| PS 写文件报"路径太长" | 局部变量 `$out` 与参数 `-Out` **大小写不敏感同名** | 局部改 `$results`，并在源码里注明原因 |
| 所有归属都判 `wrong_bitness` | `Attrib` 里 `foreach ($s in $m.sections)` 覆盖了参数 `$S` | 循环变量改 `$sec`，并注明原因 |
| 全部读返回 `not_captured` | 传给 PS 的 `-In` 是 `{"snapshot":"S1",...}`，不是快照本体 | 增加 `-Snap` 参数，两文件分开传 |
| 值字节序颠倒（`0x6a2b1234` 读成 `0x34122b6a`） | 快照 `hex` 是字节流，按大端写了 dword | 增加 `dw()`，统一按 little-endian 生成 |
| `f64` 解码成 `-2.4e-98` | 把整数 hex 当字节流喂给 `unpack('<d')` | 先 `pack('<Q', int(hex,16))` 再 `unpack('<d')` |
| E5 落在 64 位 ntdll 之外 | 地址少写一个 0（`0x7ffb001000` vs `0x7ffb00001000`） | 修正用例地址 |

首轮与中间轮的失败输出保留在 `rounds/r10/failed-runs/`（`FIXTURES-R10-20261118T041020Z.json`
19 条失败、`041120Z` 9 条、`041150Z` 3 条，分别对应字节序/`$S` 覆盖、`module_only` 缺失、`f64`
拆包三个阶段）；040853Z 那次在写 JSON 之前就因 PS 转换错误退出，只有控制台 traceback，未落盘。

自检首跑也不通过（`PLAN-R10-CHECK-20261118T041420Z.json`，6 项失败）：其中 2 项是检查自己写错了
变量名（`res` 写成 `out`）、1 项是矩阵把记录用例当成解码用例比较、1 项是计划里没写 D5 的排除、
1 项是 PS 注释里恰好写了被禁 API 的名字、1 项是计划缺 D5 说明。修正后全过（R10b 当时 36 项，
见 `PLAN-R10-CHECK-20261118T042711Z.json`）；R10A 把统一值规则、归属状态、实例区间验证、
旧/新实测与三入口一致性也变成机器检查，自检扩到 48 项全过
（见 `PLAN-R10-CHECK-20261118T045656Z.json`）；R10B 再把全表区间归属、范围先于名称、
顺序无关、同一目标 VA 的矩阵、旧误放行实测、以及 PowerShell 核心独立归属同为全表扫描
纳入检查，扩到 **58 项全过**（见 `PLAN-R10-CHECK-20261118T052754Z.json`）。R10B 自检首跑有一项因检查把
`verify_record_instance` 文档字符串里解释缺陷的 `` `pick[0]` `` 也当成可执行代码而误报，
改为检查赋值语句后通过，失败那份保留在 `failed-runs/PLAN-R10-CHECK-20261118T052754Z.json`。
R10C 把预处理无直接索引/无默认 32、未知字段状态保留、不可用区间、位宽未证、旧崩溃与旧
`verified` 实测、同类入口支持范围与 PS 伪证伪边界都变成机器检查，扩到 **68 项全过**
（见 `PLAN-R10-CHECK-20261118T061921Z.json`）。为避免 R10B 那类误报复发，R10C 特意把
解释缺陷的注释/docstring 措辞改成不含 `or 32` / `m["base"]` 字面量，让字符串检查只针对
可执行表达式。
R10D 把 PS 核心未知字段保留、全表可用性证明、读值与归属解耦、旧核心伪证伪实测、
稀疏表逐字段一致、完整表正反例与主用例集回归都变成机器检查，自检扩到 **77 项全过**
（见 `PLAN-R10-CHECK-20261118T065741Z.json`）。

## 9. 证据与校验

| 内容 | 位置 |
|---|---|
| 计划（含 R10b §9 / R10A §10 / R10B §11 / R10C §12 / R10D §13 返修记录） | `rounds/r10/PLAN-R10-INSTRUMENTS.md` |
| 快照 / 用例 / v13 记录 | `fixtures/snapshots/S{1,2}.json`、`cases/S{1,2}.cases.json`、`records/F*.csv`、`records/probe*.json` |
| R10D 完整表正反例快照与用例 | `fixtures/snapshots/S5-complete.json`、`S6-overlap.json`、`cases/S{5,6}-*.cases.json`、同轮 `control-*-{py,ps}.json` |
| R10D 旧 PowerShell 核心与旧实测（保留） | `fixtures/old-c6e43ec/r10_probe_core.ps1`、同轮 `old-r10d-S{3,4}-*-ps.json`、`r10d.old_runs` |
| R10C 稀疏快照与同类入口核对用例 | `fixtures/snapshots/S3-nobase.json`、`S4-nobits.json`、`cases/S{3,4}-*.cases.json`、同轮 `support-*-{py,ps}.json` |
| R10C 缺证据 probe（删 base / 删 bitness） | `records/probe-f15-nobase.json`、`probe-f15-nobits.json`；记录 `F21`–`F24-rec.csv` |
| R10C 旧实现与旧实测（保留） | `fixtures/old-a4611bc/{r10_decode.py,r10_snapshot.py}`、同轮 `old-r10c-F{15,22,23,24}.json`（F21 崩溃无输出）、`old_vs_new_r10c` |
| R10B 模块表（同一表 / 顺序反转 / 同名双实例 / 缺 size） | `records/probe-s2.json`、`probe-s2-swapped.json`、`probe-dup.json`、`probe-dup-swapped.json`、`probe-partial.json` |
| R10C 通过轮输出（两快照 × 两实现 + 支持范围） | `fixtures/runs/20261118T061921Z/{S1,S2}-decode-{py,ps}.json`、同轮 `F*-decode.json`、`support-*.json` |
| R10C 开发期中间轮与预跑（保留） | `fixtures/runs/20261118T060220Z/`、`fixtures/runs/20261118T061703Z/`（159 断言轮）、同轮 `PLAN-R10-CHECK-{prefill-probe,before-table-edit}.json`（两者 `ok=true`，分别对应占位版与证据表定稿前的 `report_sha256`） |
| R10B 通过轮输出（保留） | `fixtures/runs/20261118T052754Z/{S1,S2}-decode-{py,ps}.json`、同轮 `F*-decode.json` |
| R10B 旧/新实测（保留） | 同轮 `old-F13.json` / `old-F15.json`、`old-decode.json` / `old-F9.json`；`fixtures/old-daa4869/{r10_decode.py,r10_snapshot.py}` |
| R10B 开发期失败轮（保留） | `failed-runs/FIXTURES-R10B-20261118T052654Z.json`、`fixtures/runs/20261118T052654Z/` |
| R10A 通过轮与失败轮（保留） | `fixtures/runs/20261118T045656Z/`、`failed-runs/FIXTURES-R10A-20261118T045513Z.json` |
| R10b 通过轮输出（保留） | `fixtures/runs/20261118T042349Z/decode-{py,ps}.json` |
| 首跑 / 中间轮失败输出（保留） | `failed-runs/FIXTURES-R10-20261118T0410{20,120,150}Z.json` |
| 自检首跑失败（保留） | `PLAN-R10-CHECK-20261118T041420Z.json` |
| R10D 通过轮输出（两快照 × 两实现 + 控制/旧核心） | `fixtures/runs/20261118T065741Z/{S1,S2}-decode-{py,ps}.json`、同轮 `F*-decode.json`、`support-*.json`、`control-*.json`、`old-r10d-*.json` |
| 夹具汇总（43 例 / 24 记录 / 170 断言） | `FIXTURES-R10D-20261118T065741Z.json`（含 `r10d` 对照与旧实测） |
| 夹具汇总（R10C / R10B / R10A / R10b，保留） | `FIXTURES-R10C-20261118T061921Z.json`、`FIXTURES-R10B-20261118T052754Z.json`、`FIXTURES-R10A-20261118T045656Z.json`、`FIXTURES-R10-20261118T042349Z.json` |
| 缺口矩阵 | `R10-GAP-MATRIX-20261118T065741Z.json`（R10C `...061921Z`、R10B `...052754Z`、R10A `...045656Z`、R10b `...042416Z` 保留） |
| 自检（77 项全过） | `PLAN-R10-CHECK-20261118T065741Z.json`（R10C `...061921Z`、R10B `...052754Z`、R10A `...045656Z` 保留；历史失败轮见 `failed-runs/`，报告定稿前哈希版本见同轮 `fixtures/runs/`） |
| 树外清单校验 | `<WORKSPACE>/analysis/deepseek-render-audit-r10-offline/MANIFEST-CHECK-20261118T070354Z.json`（R10C `...063341Z`、R10B `...053610Z`、R10A `...050748Z` 等保留） |

冻结身份：`hwbp_cs12.ps1` = `90f48b8f…`、`orig_sample_r9.ps1` = `ebe8607c…`，本轮自检逐字节比对，
未修改。树外校验仍为 678 文件、missing 0 / extra 0、两代 freeze ok、`hash_mismatches=1`
（仅 `RESPONSE-R9-ACCEPTANCE.md`，裁决 B 的设计后果）；R10C 复跑为 `MANIFEST-CHECK-20261118T063341Z.json`、
R10D 复跑为 `MANIFEST-CHECK-20261118T070354Z.json`，两者 `ok=false` 仅因该唯一偏差
（`problems=1`），不是新增缺失或新增改写。

## 10. 边界声明

本轮不宣称：原版进程的任何一个值、任何一个模块归属、Present/WaitForVBlank 的符号名、
G10 读者已穷尽、G02/G04/G08/G10 已关闭。上述任何一条要成立，都必须等动态阶段放行并重新冻结
v13 之后，用真实运行取证。
