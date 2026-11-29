# R49C 绑定结论的适用时点：四情形 × 两个时点，T2 每一格都是 CONDITIONAL

- 基线：`5bd9318`（R49B）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`，
  ImageBase `0x400000`，映射镜像 2,222,080 字节
- 性质：**仅原版离线静态逆向**。未启动、附加或注入商业原版；未操作模拟器 / ADB / APK；未修改运行时；
  未改 Rust / Android
- 证据：`rounds/r49c/fixtures/R49C-TWO-TIME-POINTS-20261128T100249Z.json`，sha256
  `0a6a3b268599b5bd7dd0dc429600009db767f232e2845d2a5a62c9852b750e79`（13,112 字节），
  `r49c_two_time_points.py` **54** 条断言全过后才写 JSON，重跑两次逐字节相同
- 前提（沿用，不重新论证）：R49B 的 `(0, NULL)` → `D3DERR_INVALIDCALL`；R49A 的「HRESULT 在 `0x4901A1`
  被覆盖、从未被读」与三个扫描范围；R49 的两个首个 `DrawPrimitive`；R48A 的
  `0x49019B = SetRenderTarget(0, ·)`

本轮只修正**绑定结论的适用时点**。请求是什么、设备怎么回、HRESULT 有没有人读，全部沿用已验收的结论。

---

## 1. 结论先说

R49B 的四情形表只有一列「绘制时槽 0」，却用只在一个更早的瞬间成立的证据去填它。**绑定是一条关于
区间的陈述，不是关于某个瞬间的陈述。** 修正的办法不是改结论，而是把同一张表拆到两个时点：

| 时点 | 位置 | 能看到什么 | 看不到什么 |
|---|---|---|---|
| **T1** | `0x49019B` 返回时；或设置块被跳过时（`0x49013D je 0x4901BC`） | 本方法对槽 0 做了什么：没做、发了个被拒的请求、或成功绑上 | `0x4901BC` 之后的一切，包括两个 helper |
| **T2** | 到达 `0x48D16D` / `0x48DB48` 时 | 设备这一刻真正会读的槽 0 | 为什么它是这个值——那要回到 T1 去问 |

四情形 × 两时点 = **八个格子**。结果非常整齐：

- **T1 的四个格子里有三个是确定的**：跳过 → 本方法没改绑定；传入 NULL → 请求被拒、状态没变；
  设置成功 → 槽 0 就是传进去的那张 RTT。第四个（非空但返回值没人看）**在 T1 就已经是有条件的**。
- **T2 的四个格子全部是 CONDITIONAL**。原因不是设备行为不确定，而是从 T1 走到 T2 需要一条额外前提
  ——「其间没有重新设置」——而这条前提只在三个扫描范围内可证，不是全程序结论。

一句话：**T1 回答「槽 0 里是什么」，T2 回答「Draw 用的是不是它」，两者之间隔着一条必须明说的保持前提。**

---

## 2. 为什么必须分成两个时点

这是一条逻辑上的区分，不是措辞上的谨慎：

1. `SetRenderTarget` 的效果是**对设备状态的一次写**。写成功或被拒，都是发生在这一条 `call` 返回的
   那一刻（T1）。「被拒」的含义就是「这次写没有发生」，所以 T1 的结论是确定的。
2. `DrawPrimitive` 读的是**当时**的槽 0。它不关心这个值是 T1 写的、更早写的、还是中途被别人改过。
   所以「Draw 用的是哪张表面」是另一个问题（T2）。
3. 两个问题之间唯一的桥梁是「T1 到 T2 之间没有人改槽 0」。这条桥梁不是自动成立的，它本身需要证据。

R49B 的表把桥当成了免费的东西：`skipped` 行直接写「进入本方法之前已绑的表面」，`succeeded_held`
行直接写「池化 RTT 的 level-0 表面」，都跳过了「到 Draw 时还是它吗」这一步。

两个时点在代码里的落点是明确的：

```
0049013d  747d            je   0x4901bc          ; 跳过：直接到 T1
...
0049019b  ff9094000000    call dword ptr [eax+0x94]   ; 设置：返回即 T1
004901a1  8b06            mov  eax,dword ptr [esi]    ; HRESULT 当场被覆盖
004901b6  ff90ac000000    call dword ptr [eax+0xac]   ; Clear
004901bc  8b03            mov  eax,dword ptr [ebx]    ; 两条路在这里汇合
```

跳过分支与执行分支在 `0x4901BC` 汇合，所以「本方法处理完槽 0」这件事对两种情形是**同一个瞬间**，
T1 可以是同一个时点。T2 则是 `0x48D16D` / `0x48DB48`：`0x48D160 mov ecx,[esp+0x20]` /
`0x48D16A mov eax,[ecx]` / `0x48D16D call [eax+0x144]`（helper2 同构 `0x48DB3B` / `0x48DB45`）。

---

## 3. T1：四个格子里三个是确定的

| 情形 | 本方法在 T1 之前做了什么 | T1 时槽 0 | 分级 |
|---|---|---|---|
| **跳过设置** | 什么都没做：不 `GetRenderTarget`、不 `SetRenderTarget`、不 `Clear` | 进入本方法时就在里面的那张表面 | **本块没有改绑定 PROVEN** / 身份 **UNKNOWN** |
| **传入 NULL** | 发了一个 `(0, NULL)` 请求，设备拒绝 | 调用前那张表面，即 `0x49014B` 存进 `[ebp-0x10]` 的句柄 | 请求 **PROVEN** / 被拒 **API-SPEC** / 状态不变 **API-SPEC** / 身份 **UNKNOWN** |
| **非空、返回值没人看** | 发了一个 `(0, surface)` 请求，结果没人读 | 二选一：池化 RTT level-0，或调用前的绑定 | **CONDITIONAL —— 在 T1 就已经有条件** |
| **非空、设置成功** | 发了一个 `(0, surface)` 请求，设备接受 | **就是传进去的那张池化 RTT level-0 表面** | 接口 **PROVEN**（R48A）/ 身份 **UNKNOWN** |

三点要写成断言，不能写成感想：

1. **空值路径的确定事实是「该请求被拒、没有改变调用前的绑定」**。这里没有任何「解绑」「空槽」
   「S_OK」的位置——那三种说法在 R49B 已被否定，本轮沿用。注意这个事实是**关于 T1 的**，它说的是
   「请求返回时槽没变」，不是「Draw 用的是哪张」。
2. **非空且设置成功的路径，返回时就可以确认槽 0 已绑定传入的 RTT**。这是 T1 能给出的最强结论：
   接口层已证、身份 UNKNOWN。它同样**没有**说这个绑定能活到 Draw。
3. **跳过设置只证明该设置块没有改变绑定**。它不证明「进入本方法前那张表面是什么」，更不证明
   「Draw 落在它上面」——后者需要 T2 的前提。

第四个情形值得单独说一句：它的不确定性**不是**在 T2 才出现的。HRESULT 在 `0x4901A1 8b06` 被覆盖，
所以 `0x49019B` 一返回，代码就失去了区分「被接受」与「被拒」的能力。R49B 把它记在「绘制时」，
其实是把 T1 的性质误标成 T2 的性质。

---

## 4. T2：四个格子全部 CONDITIONAL

要把 T1 的结论带到 `0x48D16D` 或 `0x48DB48`，必须显式加上一条前提：

> **保持前提**：T1 到 T2 之间没有 `SetRenderTarget(0, *)`，也没有 `Reset` / `Present`。

| 情形 | T1 结论 | 加上保持前提后，T2 的槽 0 | T2 分级 |
|---|---|---|---|
| **跳过设置** | 本块没改绑定 | 仍是进入本方法前那张表面（**不是**本方法的 RTT） | **CONDITIONAL** / 身份 UNKNOWN |
| **传入 NULL** | 请求被拒，状态没变 | 同上。前提的作用是把「T1 没变」升级成「这次 Draw 不用本方法的 RTT」 | **CONDITIONAL** / 身份 UNKNOWN |
| **非空、返回值没人看** | 二选一 | 还是那二选一——**前提并不能解决这个二选一** | **CONDITIONAL** |
| **非空、设置成功** | 槽 0 是传进去的 RTT | 仍是那张 RTT | **CONDITIONAL** / 身份 UNKNOWN |

为什么第四行也降级？因为保持前提本身只到「范围内 PROVEN」：

- 三个扫描范围里 `call [reg+0x94]` **只有 `0x49019B` 一处**（全镜像 47 处，最近的下界 `0x48C816`、
  上界 `0x48E3CE`），范围内也没有 `+0xA4`/`+0xA8` 深度模板、`Reset`、`Present`；
- 但 R49A §7 列的间接调用（`0x4901C8`、`0x490243`、`0x49024E`、`0x49025F`、`0x490313`、
  `0x48C97A`、`0x48CB52` 等）**接收者不是 `P`，函数体没有追**，原文写的是
  「a global device pointer cannot be excluded」；直接边界 `0x48AA10` / `0x48B560` 也只查了一层。

所以「区间内没人改」这句话，对**范围内已解码的指令**是 PROVEN，对**整个区间**是 CONDITIONAL。
T2 的分级不能超过它的前提，于是四行统一为 CONDITIONAL，具体到某一次 Draw 的表面仍然 UNKNOWN。

这也解释了为什么 `0x490376` 的还原不能救场：`0x49036E push [ebp-0x10]` / `0x490376 call [eax+0x94]`
把旧表面放回去，但它**在两个 Draw 之后**，对 T2 没有帮助，只说明「本方法结束时会把原样还回去」。

---

## 5. 保持前提的证据与未闭合的两端

| 项 | 值 | 来源 |
|---|---|---|
| 三个范围内 `[reg+0x94]` | 只有 `0x49019B` | R49A §5 / R49B `window` |
| 全镜像 `[reg+0x94]` | 47 处 | 同上 |
| 最近的下界 / 上界 | `0x48C816` / `0x48E3CE` | 同上 |
| 深度模板 / Reset / Present | 三段内一次都没有 | R49A §5 |
| 还原点位置 | `0x490376`，在两个 Draw 之后 | R49B `save_restore` |
| 未追体内的间接调用 | 7 处（`body_scanned: false`） | R49A §7 |
| 只查一层的直接边界 | 2 处（`0x48AA10`、`0x48B560`） | R49A §7 |

这张表就是「范围内 PROVEN、整段 CONDITIONAL」的全部依据，没有新增扫描，也没有把 R49A 的边界
偷偷收窄或放宽。

---

## 6. 三个反例：两个旧的，一个新的

自检（`plan_r49c_check.py`）里有一组规则，跑在四情形上必须**零违规**，跑在三个刻意写错的表上必须
被抓到。前两个是 R49B 已有的「成功解绑」反例，本轮保留；第三个是本轮新增的定向反例。

| # | 反例 | 错在哪 | 应命中的规则 |
|---|---|---|---|
| 1 | 把 `(0, NULL)` 写成 `S_OK`、写成「这次调用把槽解绑了」 | API 语义错 | `rejected_request_read_as_a_successful_unbind`（连带 `rejected_request_marked_as_a_state_change`） |
| 2 | 保留 `D3DERR_INVALIDCALL`，但把 T1 的槽写成 `NULL -- no colour target` | 设备状态错 | `rejected_request_empties_slot_zero` |
| 3 | **HRESULT 正确、请求后的状态也正确，但删掉「其间绑定保持」的前提，直接断言 Draw 使用旧表面** | **时点错**：用 T1 的证据下 T2 的结论 | `t2_without_the_hold_premise` |

第三个反例的形状值得抄在这里，因为它正是 R49B 那张表犯的错，只是更露骨：

```json
"t1": {"hresult": "D3DERR_INVALIDCALL", "state_change": "none -- the request is rejected", ...},
"t2": {"slot0": "the surface that was bound before this method", "graded": "PROVEN"}
```

`t1` 每一个字段都对。`t2` 的结论很可能也是真的。**但它没有说为什么可以从 T1 推到 T2。**
规则集检查的不是结论真假，而是「你有没有把前提写出来、有没有让 T2 的分级低于前提的强度」。
所以第三个反例只在 `t2` 上失败，一条不多、一条不少。

把 R49B 的 `succeeded_held` 行**原样**喂进同一套规则（把 `slot0_at_the_draw` 当作 T2、且没有 hold
字段），得到的正是 `t2_without_the_hold_premise`。也就是说，这套规则抓到的不只是人造反例，还包括
本轮要修的那张真实的表。

规则集共 5 条：

1. `rejected_request_not_marked_rejected`：`(0, NULL)` 的 `hresult` 必须是 `D3DERR_INVALIDCALL`；
2. `rejected_request_marked_as_a_state_change`：`state_change` 必须以 `none` 开头；
3. `rejected_request_read_as_a_successful_unbind`：T1 的 hresult/state/slot/graded 不得出现 `S_OK`
   或 `successful unbind`；
4. `rejected_request_empties_slot_zero`：T1 的槽不得出现 `NULL`、`empty`、`no colour target`；
5. `t2_without_the_hold_premise` / `t2_graded_above_the_hold_premise` /
   `t2_names_a_surface_without_the_premise`：T2 必须写明保持前提，分级不得高于前提。
   另有 `skip_claims_more_than_no_rebind` 守「跳过只证明本块没改绑定」。

---

## 7. 对 R49B / R49A 的更正

三条，原措辞逐字保留在 R49C fixture 的 `corrections.corrections[].was` 里，而且这三段引文是
**运行时从 R49B fixture 里读出来再写进去的**，不是手抄——引文与被指控的文件不可能各说各话。

| id | R49B 的原措辞 | 更正后 | 类型 |
|---|---|---|---|
| `the_four_case_table_answered_t2_from_t1_evidence` | 表只有一列「绘制时槽 0」，四行全填；空值行填的是「the surface bound before this method…」 | 拆成 T1/T2 两列；T1 填确定事实，T2 填「事实 + 保持前提」，四行都是 CONDITIONAL | 时点错 |
| `the_fourth_case_bundled_success_with_holding` | 情形名 `succeeded_held`，`slot0_at_the_draw` 直接写「the pooled RTT's level-0 surface」 | 改名 `nonnull_accepted`：T1 是「传进去的那张」（接口 PROVEN）；T2 才是「若前提成立仍是它」，CONDITIONAL | 前提被折叠 |
| `the_skip_row_named_the_draw_surface` | 跳过行的 `slot0_at_the_draw` 写「the surface bound before this method」，grade 写「PROVEN that no bind happened」 | 跳过只在 T1 证明「本块没改绑定」；要在 T2 点名表面，同样需要保持前提 | 过度断言 |

R49B 里**未改动**的部分：`D3DERR_INVALIDCALL`、HRESULT 被 `0x4901A1` 覆盖且从未被读、47/1 的
目标扫描与两个边界、`0x49014B` 保存 / `0x490376` 还原、两个 Draw 的地址与实参、R49A §7 的未解析
边界。R49A 的 `hresult`、`upstream`、`window`、`get_render_target_sites`、`boundaries` 也一字未动，
只在报告里加了一节指向本轮。

两份报告的更正方式：R49B §6 表头加「这张表是 T1 的答案」的提示、§9 的 Runtime 句替换、新增 §11；
R49A §8 表下加一段说明并新增 §12。**已验收的 fixture 一个字节都没有改**——R49C 不改别人的证据，
只改别人的措辞。

---

## 8. 分级与一句条件结论

| 问法 | 答案 | 依据 |
|---|---|---|
| 请求是 `(0, NULL)` | **PROVEN** | R49B：`0x490198 6a00` + `0x490193 ff75e4` |
| 该请求被拒 | **API-SPEC** | R49B：Return value 第一条 |
| T1：被拒后槽 0 | **不变（API-SPEC）** / 身份 **UNKNOWN** | 被拒 = 没有写 |
| T1：设置成功后槽 0 | **接口 PROVEN**（R48A）/ 身份 **UNKNOWN** | `0x49019B` 的实参就是它 |
| T1：跳过时槽 0 | **本块没改绑定 PROVEN** / 身份 **UNKNOWN** | `0x49013D je 0x4901BC` |
| T1：返回值没人看时 | **CONDITIONAL** | `0x4901A1 8b06` 当场覆盖 |
| 保持前提（范围内） | **PROVEN** | 三段只有 `0x49019B`；47 处，边界 `0x48C816`/`0x48E3CE` |
| 保持前提（整段） | **CONDITIONAL** | R49A §7：间接调用体内未追，全局设备指针不能排除 |
| T2：任一情形的槽 0 | **CONDITIONAL** | 分级不得超过前提 |
| 某一次 Draw 的具体表面 | **UNKNOWN** | 需要抓帧 / Debug 层 |
| 当帧执行 / 写出像素 | **UNKNOWN** | 需要运行期证据 |

**可直接写进 Runtime 开发记录的一句（条件式）：**

> 槽 0 的绑定结论只在 T1（`0x49019B` 返回时）成立：`(0, NULL)` 是被拒请求、槽 0 保持调用前的绑定；
> 设置成功时槽 0 是传入的池化 RTT level-0。要把它用到 `0x48D16D` / `0x48DB48`（T2），必须额外成立
> 「其间没有重新设置」——这条前提在三个扫描范围内可证（仅 `0x49019B` 一处 `[reg+0x94]`），但 R49A §7
> 的未解析间接调用没有排除，所以 Draw 处只能记「有条件：池化 RTT level-0，或原绑定（若请求被拒或
> 跳过）」，具体表面与像素仍是 UNKNOWN。

这条**取代 R49B §9 的那一句**。旧句把「槽 0 保持原绑定」和「这两个 Draw 的目标」写在同一句里，
读起来像同一条结论；新句把它们拆成两个时点，并点明中间那条前提。

---

## 9. 方法与可复现性

本轮**没有重新反汇编**：样本不在本机，而本轮要做的只是把已验收的证据搬到第二个时点。工具的输入是
四个冻结的 fixture，`sha256` 在运行前逐个核对，任何一处不匹配就直接退出、不写 JSON。

| 来源 | 用到什么 | sha256 |
|---|---|---|
| R49B（`rounds/r49b`） | `(0, NULL)` 的请求与拒绝、47/1 扫描、两个 Draw 地址、保存/还原 | `bcd1af05…` |
| R49A | 三个范围、`[reg+0x94]` 统计与两个边界、§7 的未解析边界 | `c9509526…` |
| R49 | 两个首个 `DrawPrimitive(5,0,2)` 与 `[esp+0x20]` 接收者 | `95f8ef71…` |
| R48A | `0x49019B` 的接口定性（槽号、实参、接收者） | `60f9ff8f…` |

这样做有一个额外好处：`was` 引文是从源文件读出来的，所以「更正谁」这件事本身可验证。连续跑两次
输出逐字节相同（`0a6a3b26…`、13,112 字节、54 条断言）。

---

## 10. 最短证据链、限制与自检覆盖

**支持「T1 确定、T2 有条件」的最短链（五步）：**

1. `0x49013D 747d je 0x4901BC` 与 `0x4901B6` 之后的汇合点：两条路在同一个瞬间结束对槽 0 的处理；
2. `0x490198 6a00` + `0x490193 ff75e4` + `0x4284A6 c21000` / `0x4284B7`：空值路径送的是 `(0, NULL)`；
3. `0x49014B`（`GetRenderTarget(0,&[ebp-0x10])`）：T1 之前槽 0 已有一张表面，句柄在栈上；
4. `0x4901A1 8b06`：HRESULT 当场被覆盖，之后 `0x490265`/`0x49026E`/`0x490278`/`0x4902E1` 的
   `test/cmp` 测的是元素个数与循环计数器，不是它——所以「成功」不可观测；
5. 三段范围内 `[reg+0x94]` 只有 `0x49019B`（最近下界 `0x48C816`、上界 `0x48E3CE`），
   `0x48D160`/`0x48D16A`/`0x48D16D`（helper2 `0x48DB3B`/`0x48DB45`/`0x48DB48`）读的是同一设备——
   **这条只覆盖已解码指令，所以 T2 停在 CONDITIONAL**。

**限制：**

- 「请求被拒」是规范结论，不是本镜像的观测；要坐实需要 Debug 运行时或抓帧，本轮未跑；
- 旧表面与池化 RTT 的**身份**都还是 UNKNOWN，本轮只讨论「哪一张」的归属，不讨论「是哪个纹理」；
- 保持前提止于三个扫描范围，R49A §7 的间接调用没有追，**不外推为全程序结论**；
- 本轮不重新反汇编：所有指令字节与地址都来自四个冻结 fixture，样本本身不在本机；
- T2 的分级是「有条件」，不是「已知」；把它当已知需要运行期证据。

**自检覆盖**：fixture 身份（sha / 字节 / 54 条断言 / 基线 / 时间戳 / 样本 sha）、四个来源的 sha 与
结构、两个时点的站点与规则句、保持前提的六项证据与两个未闭合边界、四情形的 T1/T2 字段、八个格子的
分级、三条更正及其引文回查、规则集在正式表（0 违规）与三个反例（各自命中、且只命中自己的规则）、
冻结前序（R49B / R49A / R49 / R48A / R48 / R47）、报告节数与地址集、README 与忽略规则、
前四轮自检的回归、范围族（只提交本轮、无草稿探针、既有工作树修改未动）。
