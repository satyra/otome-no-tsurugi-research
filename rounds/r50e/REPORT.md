# R50E 记录身份：归因按路径 REJECTED，身份按 Draw 各自 UNKNOWN

- 基线：`3aa485f`（R50D 验收通过）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256
  `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 证据：`rounds/r50e/fixtures/R50E-IDENTITY-20261129T043200Z.json`，sha256
  `a214fbf05667de559cc47eb9ee7a1a0a58f6649dfacc426c02cffb26ac28ad5d`（18,855 字节），
  `r50e_identity.py` **67** 条断言全过后才写 JSON。
- 性质：**仅原版离线静态逆向**。只映射 PE、解码 `.text`、读 `.rdata`；未启动、附加或注入
  商业原版，未读 `.arc`，未读 `d3dx9_43.dll` 方法体。

---

## 1. 结论先说

R50D 用一个 key 同时回答了两个不同的问题：

```
grades["the_two_edges_supply_the_same_records"] = "REJECTED"
grades["h1_record_identity"] = "CONDITIONAL"      # h2 同
```

本轮把问题拆开，各自打分，两条结论都写进 fixture 的 `propositions`：

| # | 命题 | 答案 | 一句话 |
|---|---|---|---|
| 1 | 可以用 `0x4DAE60` 的实参链给 `0x519767` 的 H1 / H2 归因 | **REJECTED** | 三个调用点各自填自己的 9 个槽，没有任何实参、寄存器或帧槽跨界；直接边连调用者都没有 |
| 2a | 若两条路径分别执行，H1 的对应记录指针是否指向同一条记录 | **UNKNOWN** | 追到 `*([0x5E4648]) + 8`，既无相等证明也无互异证明 |
| 2b | 同上，H2 | **UNKNOWN** | 追到 `[ebp-0x80]` = `0x4941B0` arg3 = `0x46E910` arg2，停在别人的栈槽 |

命题 1 与命题 2 不是同一个问题的两种说法：前者问「这条链能不能代表那次调用」，
后者问「两条路径上的两个指针值是不是同一个对象」。R50D 的 `REJECTED` 只对前者成立。

| 分级 | 内容 |
|---|---|
| **PROVEN** | 两条边填的是**同两个槽**（`arg4` / `arg5`），由同一段 helper 读成 H1 / H2 |
| **PROVEN** | `0x4DADD0` 没有任何 `E8` 调用者；唯一引用是 `PreviewLayer` 的 `+0x44` 槽 `0x5C0E98` |
| **PROVEN** | 10 张 layer 虚表的 `+0x20` 都是 `0x4900C0`；`0x5C0FD4+0x20 = 0x4900C0` |
| **PROVEN_IN_PATH** | 直接边能把 layer arg3 / arg4 送进 `arg4` / `arg5`（限它自己那条路径） |
| **CONDITIONAL** | 虚调用边把 `*[scene]+8` 与 `0x46E910` arg2 放进那两个槽（前提：槽解析到 `0x4900C0`） |
| **REJECTED** | 用直接边的实参链给 `0x519767` 的 H1 / H2 归因 |
| **UNKNOWN** | H1 的两条边记录指针是否同一对象；H2 同；`pc36334` 当帧是否用了这两条记录 |

---

## 2. 范围与复用

路径不变：**mode 2、`t < 0.5`、首笔请求 `0x519767`**，两个首个 `DrawPrimitive`：
`0x48D16D`（helper `0x48C850`）与 `0x48DB48`（helper `0x48D210`）。

本轮**不重推** R50D 的事实：`callee`、`capability_vs_usage`、`edges`、`record_reads`、
`scene_field_zero` 五棵子树整段搬运，生成器在写文件前逐棵断言与 R50D 的 JSON 相等
（`carried_*_matches_r50d`），所以本 fixture 里没有一个数字是重新抄的。

| 输入 | 用途 |
|---|---|
| R50D（`268916ec…f7f9aa`，11,599 字节） | 两条入边、`arg4` / `arg5`、九压栈表、两个停点 |
| R46 / R46A | 9 槽模板、`arg6 = *(scene+0x20)`、`[ebp-0x80]` = dispatcher arg3 |
| R42 / R43A | `arg2 = P` |
| R45B | 当帧是否跑 effect 22（UNKNOWN） |

---

## 3. 命题一：用直接边的实参链归因 → REJECTED

### 3.1 三个调用点各填各的

`0x4900C0` 只有两个 `E8` 调用者：`0x4DAE60`（`0x4DADD0` 内）与 `0x4E7B02`（`0x4E74F0` 内）。
第三个「调用点」是 `0x519767` 的虚调用。三者填槽的来源互不相同：

| 槽 | 直接边 `0x4DAE60` | 虚调用边 `0x519767` | 对照 `0x4E7B02` |
|---|---|---|---|
| arg1 | `0x4DAE5F push esi` = `[ebp+0x13C]` | `0x519766 push esi` = `[ebp+8]` | 自己的帧 |
| arg2 | `0x4DAE5D push 0` | `0x519764 push 0` | 自己的帧 |
| arg3 | `0x4DAE5C push ebx` = `[ebp+0x140]` | `0x519760 push esi` = `[ebp+0xC]` | `0x4E7AFB push edi` = `[ebp+0x14]` |
| **arg4** | `0x4DAE5B push eax` = `[ebp+0x144]` | `0x51975F push edi` = `[ebp+0x10]` | `0x4E7AF8 push [ebp+0x14]` |
| **arg5** | `0x4DAE56 push [ebp-0x10]` = `[ebp+0x148]` | `0x51975E push ebx` = `[ebp+0x14]` | `0x4E7AF5 push [ebp+0x18]` |
| arg6 | `0x4DAE55 push ecx` = `[ebp+0x14C]` | `0x51975B push [ebp+0x20]` | 自己的帧 |
| arg7 | `0x4DAE54 push edx` = `[ebp+0x150]` | `0x519759 push 0` | 自己的帧 |
| arg8 | `0x4DAE4E push ecx` + `0x4DAE4F` 覆写 = `[ebp+0x154]` | `0x51974E push ecx` + `0x519752` 覆写 `0x3F800000` | 自己的帧 |
| arg9 | `0x4DAE4C push 0` | `0x51974C push 1` | 自己的帧 |

九个槽没有一个是「读别人的实参」得来的：直接边只读 `[ebp+0x13C]`..`[ebp+0x154]`，
虚调用边只读 `[ebp+8]`..`[ebp+0x20]` 加常量，`0x4E7B02` 只读它自己的 `[ebp+0x14]` / `[ebp+0x18]`。

**跨帧不动**，可机械核对（本轮逐条断言）：

- 虚调用边的三条链（`0x495690`–`0x4956C2`、`0x4941EC`–`0x494212`、`0x46E93C`–`0x46E962`）
  **从不出现** `[ebp+0x144]` / `[ebp+0x148]`；
- H2 那两条链**从不出现**场景全局 `0x5E4648`；
- 只有 H1 的虚调用链读 `0x5E4648`，而且是先由 `0x495631` 装进 `esi` 再 `0x495697` 用。

### 3.2 没有静态链接

- `0x4DADD0` 的 `E8` 调用者：**0 处**；
- 全镜像里指向它的唯一数据引用是 `0x5C0E98`（`0x5C0E54 + 0x44`，`PreviewLayer` 的 `+0x44` 槽）；
- handler 窗口 `0x5196F0`–`0x519868` 内**没有** `0x4DADD0`、`0x4DAE…`、`0x5C0E54` 的
  立即数，也没有 `E8` / `E9` 落到 `0x4DADD0`。

也就是说：这条边即使真的跑过，也没有任何东西说明它跑的是**这次**请求。

### 3.3 为什么是 REJECTED，不是 UNKNOWN

命题问的是因果链接（「用 A 的实参说明 B 的记录」）。链接的有无是可以判定的：
需要的三条里任意一条成立即可（`0x519767` 到 `0x4DADD0` / `0x4DAE60` 的边、一个就是本次
请求的 `0x4DADD0` 调用者、两个帧共享的槽），三条**全部不成立**。所以这不是「暂未查到」，
而是「按已知调用关系不成立」——REJECTED。

反过来，R50D 里被同一句话覆盖的「记录身份」不是这个形状：它需要的是**两个指针值**的关系，
而两个值都还没算出来（§4），所以只能 UNKNOWN。一个 `REJECTED` 同时盖两件事，是本轮要修的错。

---

## 4. 命题二：两条路径的对应记录指针是否同一对象 → H1、H2 各自 UNKNOWN

### 4.1 四条表达式

| Draw | 边 | 记录槽 | 表达式 | 最后几条指令 | 停在哪 |
|---|---|---|---|---|---|
| H1 | 直接 | `[ebp+0x144]` | layer arg3 | `0x4DAE27 mov eax,[ebp+0x144]` → `0x4DAE5B push eax` | 调用者未定位 |
| H1 | 虚调用 | `[ebp-0xB0]` | `*([0x5E4648]) + 8` | `0x495697 mov eax,[esi]` → `0x495699 mov esi,[eax+4]` → `0x49569C add eax,8` → `0x49569F mov [ebp-0xB0],eax` → `0x4956BD push` | 指针表达式 |
| H2 | 直接 | `[ebp-0x10]` | layer arg4 | `0x4DAE15 mov ecx,[ebp+0x148]` → `0x4DAE33 mov [ebp-0x10],ecx` → `0x4DAE56 push` | 调用者未定位 |
| H2 | 虚调用 | `[ebp-0x80]` | `0x4941B0` arg3 = `0x46E910` arg2 | `0x494202 mov eax,[ebx+0x10]` → `0x494205 mov [ebp-0x80],eax`；`0x46E942 mov eax,[ebp+0xC]` → `0x46E953 mov [ebp-0x238],eax` → `0x46EAEF push` → `0x46EB02 call 0x4941B0` | 别人的栈槽 |

四条表达式都已经在 R50D 逐跳核过；本轮只补两件事：它们各自停在哪，以及它们之间**有没有**
可比的关系。两个 helper 的取用点与入边无关——`0x4902C8 push [ebp+0x14]` 给 H1 的
`0x48C850`、`0x49033D push [ebp+0x18]` 给 H2 的 `0x48D210`——变的只是「哪个值进来」。

### 4.2 为什么不能证「相同」

要证两个指针值相同，至少要有一种：两条链归约到同一个对象（同一处 creator 写出的记录、
同一个 store 点、同一份缓存），或者代码里存在一次相等判定。四条里都没有：

- **没有共同写点**：H1 的值只落到 `[ebp-0xB0]`，H2 的值只落到 `[ebp-0x80]` /
  `[ebp-0x10]` / `[ebp-0x238]`，四个槽互不相同，也没有任何一条链读对方写的槽；
- **没有比较**：链上 16 个站点没有一条 `cmp` / `test` / `sub`；`0x495692 cmp eax,3` 与
  `0x4956AE test eax,eax` 是同一窗口里的其它值（模式判定与一次指针判空），都不碰记录槽；
- **没有共同全局**：只有 H1 的虚调用链读 `0x5E4648`；
- **没有 creator 链接**：两条链的窗口内**一次 `call` 都没有**，值不是由某个 helper 现取的；
  直接边那侧连调用者都没定位。`scene+0x20` 的唯一写入虽是 `0x498FEB`（SnapLayer），但 H1 读的
  是 `scene+0`、H2 读的是别人的栈槽，两者都不经过这个写入点。

### 4.3 为什么也不能证「不同」

「表达式不同」推不出「对象不同」：两边都可能在运行时读到同一个缓存指针；而 `*[scene]+8`
与 `[ebp-0x80]` 连「是不是记录」都还没定（`scene+0` 在构造时 `0x4922E1 mov [ecx],0` 清零，
按「装载场景寄存器后 25 条内直接写该寄存器基址」扫全 `.text` 命中 0，写入者未定位）。
证「不同」需要另一个方向的证据（两次独立分配、或代码里一次不等判定），同样没有。

所以 H1、H2 各自都是 **UNKNOWN**，而且必须分开记：两条边停的位置不同（指针表达式 vs
另一个函数的栈槽），把两者并成一个 `CONDITIONAL` 会把「停得深浅不一」抹平。

### 4.4 为什么不是 CONDITIONAL

R50D 把 `h1_record_identity` / `h2_record_identity` 记成 `CONDITIONAL`，实际借的是**槽前提**
（`[eax+0x20]` 是否 `0x4900C0`）的未证状态。但身份不是能力问题：即便完全接受那个前提，
两个指针值仍然既没有相等证明也没有互异证明。前提证不出来只能让「这条边是否存在」变成条件，
不能让「两个值是否同一对象」变成条件命题。本轮按命题本身打分：UNKNOWN。

（若槽不解析到 `0x4900C0`，「对应记录」本身不成立，命题退化为不适用；本轮沿用 R50D 的常设
前提，把它记在 §8 边界里。）

---

## 5. Runtime 摘要

fixture 的 `runtime` 已按本轮结论重写，可直接引用：

> `0x4900C0` 有两个入边，它们把**同两个槽**（`arg4` = H1、`arg5` = H2）从**各自**的帧填进来。
> 直接边（`0x4DADD0` → `0x4DAE60`）是 `.?AVPreviewLayer@@` 的方法原样转发自己的 8 个实参：
> `arg4` = layer arg3（`[ebp+0x144]`），`arg5` = layer arg4（`[ebp+0x148]`，经 `[ebp-0x10]`）。
> 另一条是 effect 22 在 `0x519767` 的 `call [eax+0x20]`：若该槽是 `0x4900C0`
> （`0x5C0FD4+0x20`），`arg4` = handler arg3 = `*([0x5E4648])+8`，`arg5` = handler arg4 =
> `[ebp-0x80]` = `0x46E910` arg2。因此**直接边不能用来给首笔路径的记录归因：REJECTED**，
> `0x4E7B02` 是对照（同一个被调函数，`arg4` / `arg5` 直接来自它自己的帧）。两条边对应的
> 记录指针是否指向同一条记录：**H1 UNKNOWN、H2 UNKNOWN** —— 两条追踪都停在指针或栈槽
> 表达式，既无相等证明也无互异证明，且「表达式不同」不等于「对象不同」。`pc36334` 的首笔
> 请求是否用了这些记录仍是 UNKNOWN。

与 R50D §7 那句相比，改动的只有身份那半句：R50D 让 `REJECTED` 顺带否定了「同一记录」，
本轮明确「归因 REJECTED、身份各自 UNKNOWN」。

---

## 6. 对 R50D 的三处改动

| 位置 | 改动 | 理由 |
|---|---|---|
| fixture `grades` | 退役 `the_two_edges_supply_the_same_records`，换成 `attribution_via_the_direct_chain_on_the_0x519767_path` = `REJECTED` + `h1/h2_record_identity_across_the_two_edges` = `UNKNOWN` + `the_two_edges_feed_the_same_slots` = `PROVEN` | 一个 key 不能同时表达「槽相同」与「记录相同」 |
| `rounds/r50d/tools/plan_r50d_check.py` | `grade_edges_rejected` → `grade_key_kept_as_a_snapshot`：只断言该键仍在冻结 fixture 里，**不再要求它等于 `REJECTED`**；反例 n5 改为把 direct 的整段 `records` 换成 virtual 的，仍只命中 `merges_the_two_edges` | 硬编码 `== "REJECTED"` 会把已被本轮修正的合并用法固化成要求 |
| `rounds/r50d/REPORT.md` | 追加 §10 前向指针 | 保留 R50D 的历史结论，同时指向本轮的拆分 |

R50D 的 fixture 保持冻结（sha `268916ec…` 不变），因此它的 144 项自检在改动后仍全部通过。

---

## 7. 自检与反例

- 生成器 `r50e_identity.py`：**67 条断言，0 失败**；重跑两次逐字节相同。
- 文档自检 `plan_r50e_check.py`：见 §7.2 的计数。规则集先跑正式表（0 违规），再跑 **9** 个反例。

### 7.1 九个反例

| # | 反例 | 期望命中 |
|---|---|---|
| 1 | 只把虚调用边的 H1 换成直接链（layer arg3，升 PROVEN） | `puts_the_direct_chain_on_the_virtual_path` |
| 2 | 只把虚调用边的 H2 换成直接链 | 同上 |
| 3 | **两条一起换**：保留 `0x4DAE60` 的链，无条件当成首笔路径两个 Draw 的来源 | 同上（R50D 点名保留的那条） |
| 4 | 把「当帧使用」升成 YES | `claims_pc36334_used_these_records` |
| 5 | 把归因重新升成 PROVEN | `reinstates_the_rejected_attribution` |
| 6 | 把直接边的记录槽退回 `arg3` | `drops_the_arg4_arg5_correction` |
| 7 | 把运行时 vptr 写成 `0x5C0FD4` | `claims_the_runtime_slot_is_proven` |
| 8 | **把 H1 / H2 的身份同时强行改成「已证相同」** | `claims_the_records_are_the_same_object` |
| 9 | **把 H1 / H2 的身份同时强行改成「已证不同」** | `claims_the_records_are_distinct_objects` |

8、9 两个是临时副本（在内存里改 fixture 的 `propositions.record_identity.h1/h2.grade` 与
`asserts`，不动磁盘文件）。两者都必须被检出，且各自**只**命中自己那条规则——如果两条身份
规则写成同一条，8 和 9 会互相冒充，这正是要避免的。

### 7.2 计数

`plan_r50e_check.py`：**152 项，0 失败**。这个数字由脚本自己核对——报告里写死的条数必须等于
脚本实际跑出的条数，写错会报 `report_states_the_real_count`，避免报告与脚本再次各说一套。

---

## 8. 边界

- 仅原版离线静态：没有运行、没有抓帧、没有 hook，未读 `.arc`，未读 `d3dx9_43.dll` 方法体。
- 身份结论是**否定式**的：本轮只证「没有相等证明、也没有互异证明」，没有正面指出两条边各自的
  记录是哪一条。要正面定身份，需要动态断点或 `scene+8` 的写入者定位，两项都不在静态范围内。
- `[scene+0]` 的写入者仍未定位：扫描形式只覆盖「装载场景寄存器后 25 条内直接写该寄存器基址」，
  不覆盖「把 `this` 交给别的方法去写」。
- 若 `[eax+0x20]` 不解析到 `0x4900C0`，命题 2 的「对应记录」不成立（退化为不适用）；本轮沿用
  R50D 的常设前提记录，不把它当成已证。
- `0x4DADD0` 的调用者、`pc36334` 当帧是否跑 effect 22（R45B）都仍是 UNKNOWN。
