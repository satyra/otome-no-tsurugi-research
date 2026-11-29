# R46E 未到达原因的跨调用约束：`arg5` 为空只能两侧同时

- 基线：`33096b6`（R46D）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`，
  ImageBase `0x400000`，映射镜像 2,222,080 字节
- 性质：**仅原版离线静态逆向**。未启动、附加或注入商业原版；未操作模拟器 / ADB / APK；未修改运行时
- 证据：`rounds/r46e/fixtures/R46E-REASON-CONSTRAINTS-20261122T104500Z.json`，sha256
  `31840f8ffb0055e44bde0914fab0f99311413715c6cd95379fd550185c3772d1`（9,068 字节），
  `r46e_reasons.py` **90** 条断言全过后才写 JSON、重跑两次逐字节相同；定向自检见 §8

R46D 的**九组到达结果与九个判定原样保留**，本轮只改一件事：未到达一方**允许哪些原因**。此前每侧
一律列三个出口（`arg5_null` / `cookie_mismatch` / `format_unsupported`），这对单侧未到达是错的。

---

## 1. 结论先说

### 1.1 一句话

`arg5` 为空**不是某一侧的原因**。两次 copy 读的是同一个槽值，空值检查又是整个 copy 里最早的一次
判断，所以值一为空，两次都在同一处退出。

| 情形 | 允许的原因 | 不允许 |
|---|---|---|
| 单侧未到达（`B/N`、`A/N`、`N/B`、`N/A`） | `cookie_mismatch`、`format_unsupported` | **`arg5_null`** |
| 两侧都未到达（`N/N`） | 每侧三项，但**对偶受限**（见 §1.3） | `arg5_null` 与 cookie / 格式配对 |
| 两侧都到达（四行） | 无原因字段 | 不适用 |

### 1.2 依据只有两条

1. **同一个值**：`[ebp-0x9C]` 只有一处写（`0x49420E`），call 1 的 `arg5` 与 call 2 的 `arg5` 都由
   它读出（`0x49563D`、`0x4956B4`），两次读之间没有写者 ⇒ 两次传入的 `arg5` 是同一个值 `V`（§2）。
2. **空值检查最早**：`0x4E38E9 mov edi,[ebp+0x14]` 之后 `edi` 不再被写；`0x4E38F8 test edi,edi` /
   `0x4E38FA je 0x4E3E76` 位于描述查询 `0x4E3900`、cookie 比较 `0x4E3930`、门 `0x4E3946`
   **之前**（§3）。

于是 `V = 0` ⇒ 两次都在 `0x4E38FA` 离开；`V ≠ 0` ⇒ 两次都不可能从那里离开。前者排除「一侧为空」，
后者排除「单侧未到达是空值」。

### 1.3 `N/N` 的五个对偶

| # | 第一次原因 | 第二次原因 | 说明 |
|---|---|---|---|
| 1 | `arg5_null` | `arg5_null` | 同一空值，唯一允许出现空值的一行 |
| 2 | `cookie_mismatch` | `cookie_mismatch` | 两次各查自己的 cookie 对 |
| 3 | `cookie_mismatch` | `format_unsupported` | 一侧 cookie、一侧 A 路格式 |
| 4 | `format_unsupported` | `cookie_mismatch` | 同上镜像 |
| 5 | `format_unsupported` | `format_unsupported` | 两次都走 A 路且格式都不支持 |

对偶表**不是** 3×3：`arg5_null` 与 cookie / 格式的四组被 §1.2 排除，剩 **五个**。

### 1.4 cookie 与格式为什么仍按次记录

`+8`、cookie 对与格式码都在每次 copy 开头重新查询（`0x4E390A call [eax+0x48]`、`0x4E3919 call
[ecx+0x30]`、`0x4E3951` 读 `S+0x44`），比较时用的又是各自的 `this`（`0x4E3920 mov ecx,[eax+0x298]`
的 `eax` 是本次的接收者）。**本轮不约束它们，也不主张它们独立**：两次可能读到相同值，也可能不同，
哪一次命中哪个出口仍是运行时值。约束只删掉「不可能发生的组合」，没有把「未知」改成「已知」。

---

## 2. 两次 copy 拿到同一个 `arg5`（只复核，不重推）

```
0049420e  898564ffffff   mov [ebp-0x9c],eax    ; 唯一写入
0049563d  ffb564ffffff   push [ebp-0x9c]       ; call 1 的 arg5（0x495651 call 0x4e38d0）
004956b4  ffb564ffffff   push [ebp-0x9c]       ; handler 调用的第 5 实参
004956cc  ffd0           call eax              ; → 0x5196f0
005196f8  8b5d1c         mov ebx,[ebp+0x1c]    ; 第 6 实参在 +0x1C ⇒ 第 5 个在 +0x18
00519738  ff7518         push [ebp+0x18]       ; handler 内 copy 的 arg5（0x51973F call 0x4e38d0）
```

三条都复核过：

- `0x49563D` 与 `0x4956B4` 的字节完全相同（`ffb564ffffff`），即同一个 `[ebp-0x9C]`；
- 两者之间扫描 `898564ffffff`（写该槽的唯一编码形式）**0 命中**；再把 `0x49420E..0x4956B4`
  整段按「目标为 `[ebp-0x9C]` 的存储指令」扫一遍，**只有 `0x49420E` 一处**（不依赖编码形式，
  `mov` / `and` / `or` 之类的写入都会被抓到）；
- `0x4956B4` 之前 7 条 `push`，它是**从末尾数第 5 条** —— 正对 `arg5`（`+0x18`），与 handler 读
  `[ebp+0x1c]` 作第 6 实参相互印证。

⇒ 两次 copy 的 `arg5` 是同一个值 `V`。**PROVEN**（沿用 R46C，本轮只把链路复核到指令级）。

---

## 3. 空值检查只看这个值，而且最早

```
004e38e9  8b7d14           mov edi,[ebp+0x14]   ; edi = arg5
004e38ec  894c240c         mov [esp+0xc],ecx    ; 以下三条只写栈，不改 edi
004e38f0  89442410         mov [esp+0x10],eax
004e38f4  897c241c         mov [esp+0x1c],edi
004e38f8  85ff             test edi,edi
004e38fa  0f8476050000     je 0x4e3e76          ; → 0x4e3e86 ret 0x14（共用收尾）
```

- `edi` 在 `0x4E38E9` 之后到 `0x4E38F8` 之前**没有写者**（逐条扫目标寄存器）；
- `0x4E3E76` 在全函数**唯一**入边就是这条 `je`；
- 顺序：`0x4E38FA` < `0x4E3900`（`mov eax,[edi]` 起描述查询）< `0x4E3930`（cookie 比较）
  < `0x4E3946`（门）< `0x4E3A1A`（源 Lock）。

所以空值判断的**唯一输入**是 `arg5`，且没有任何按次读取在它之前。`V` 相同 ⇒ 结论相同。

---

## 4. 约束落到九行上

| # | 第一次 | 第二次 | 判定（不变） | 未到达侧允许的原因 |
|---|---|---|---|---|
| 1 | B | B | `PROVEN_EQUAL` | — |
| 2 | B | A | `UNKNOWN` | — |
| 3 | B | N | `ONLY_FIRST_REACHED` | 第二次：cookie / 格式 |
| 4 | A | B | `UNKNOWN` | — |
| 5 | A | A | `UNKNOWN` | — |
| 6 | A | N | `ONLY_FIRST_REACHED` | 第二次：cookie / 格式 |
| 7 | N | B | `ONLY_SECOND_REACHED` | 第一次：cookie / 格式 |
| 8 | N | A | `ONLY_SECOND_REACHED` | 第一次：cookie / 格式 |
| 9 | N | N | `NO_POINTER` | 两侧三项，对偶限于 §1.3 的五个 |

**判定与结果一个字没动**：这九行的 `(call1_result, call2_result)`、`verdict`、接口指针表达式都还是
R46D 的。变的只是第 3、6、7、8 行少了 `arg5_null`，第 9 行多了一张对偶表。

---

## 5. 改动与就地更正

| 位置 | 原文 | 现在 |
|---|---|---|
| R46D 报告 §1.4 | 「一次 `arg5` 为空、另一次格式不支持 → 两次都未到达，但原因不同」 | **删除**（该组合不可能），换成「一次 cookie 不匹配、另一次格式不支持」，并加 `> R46E 更正` 说明为什么不可能 |
| R46D 报告 §5 反例表 | 同一行「一次 `arg5` 空、一次格式不支持」 | **删除**，表下注明删除理由；撤回仍成立（cookie 与格式可交叉） |
| R46D 报告 §1.3 / §4.5 | 三个出口、按次记录 | 各加一段 R46E 限定：出口是存在性结论，不是可自由组合 |
| R46D fixture | 单侧 N 列三个出口 | 只留 cookie / 格式；`N_N` 加 `allowed_reason_pairs`（五个）；新增 `reason_constraint` 段；`deltas.after_r46e` 记新 sha |
| R46C fixture | 同上 | 同样收窄；新增 `revision_r46e`（记 R46D 交付时的 sha） |
| R46C / R46D 证据工具与自检 | 「每个 N 侧都列出三个出口」 | 换成约束断言（单侧排除 `arg5_null`、`N_N` 五个对偶） |

**为什么连 R46C 的 fixture 也改**：R46D 的口径是「错误长在条件表里，留着会让同一仓库存在两张互相
矛盾的表」。这次单侧 N 的三出口列表同时存在于 R46C 与 R46D 两份 fixture 与两套自检里，只改一份
等于留下一条仍在断言旧规则的自检。

**没动的**：九个结果、九个判定、四个 `S+n` 站点、callee-cleanup 前提、两条像素链、三个冻结
fixture（R46 / R46A / R46B 的 sha 不变）。

---

## 6. 自检直接判定「实际结果组合」

`plan_r46e_check.py` 不再逐条比对固定字符串，而是**从每行的两个结果推**：

| 检查 | 做法 |
|---|---|
| 行 ID | 必须等于 `"<call1_result>_<call2_result>"` |
| 判定 | 用 `(call1_result, call2_result)` 查九项表，必须与行内 `verdict` 相同 |
| 接口指针 | 每侧按自己的结果查表（B → `arg5`，A → `*(thisN+0x28C/0x290)`，N → 空） |
| 原因字段 | N 侧必须有 `callN_not_reached_by`；到达侧**不得有** |
| 单侧 N | 必须**精确等于** `["cookie_mismatch","format_unsupported"]`，且不得有对偶表 |
| `N/N` | 五个对偶、成员都在三出口内、`arg5_null` 只与自身配对、每侧集合等于对偶并集 |

前两项直接对应「交换两行结果」这类错误：ID 与判定都是从结果查出来的，改结果而不改 ID 必然自相
矛盾。后四项对应「给单侧 N 加 `arg5_null`」。

### 6.1 两项临时反例

两项都在系统临时目录的副本上做（不写仓库、不提交），用 `--fixture <副本> --skip-identity` 只跑表内
判定，避免 sha 校验掩盖语义错误：

| 反例 | 改动 | 检出（实际输出） |
|---|---|---|
| ① 交换结果 | `B_B` 与 `B_A` 的 `call1_result` / `call2_result` 互换，`id` 与 `verdict` 保留（`B_B` 变 `(B,A)`、`B_A` 变 `(B,B)`） | 6 条失败：两行的 `id_is_its_result_pair`、`verdict_looked_up_from_results`、`iface_follows_results` |
| ② 单侧加空值 | `B_N` 的 `call2_not_reached_by` 追加 `arg5_null` | 2 条失败：`row_B_N_single_side_allows_cookie_and_format`、`row_B_N_single_side_excludes_arg5_null` |

两次都以退出码 1 结束并打印 `detected:` 列表（表内判定 65 项，失败 6 / 2）。正式 fixture 复跑
281 项 0 失败（§8）。反例只改结果与原因，不动判定，所以旧式的「逐条比对字符串」查不出来——这正是
本轮把自检改成「按结果组合判」的原因。

---

## 7. 分级与未闭合

| 项 | 级别 |
|---|---|
| 两次 copy 的 `arg5` 同值 | **PROVEN**（一写两读、无中间写者、push 序号对位） |
| 空值检查只依赖 `arg5` 且最早 | **PROVEN**（`edi` 无写者；`0x4E38FA` 早于三处按次读取） |
| `arg5_null` 只能两侧同时 | **PROVEN** |
| 单侧 N 的原因排除 `arg5_null` | **PROVEN** |
| `N/N` 的五个对偶 | **PROVEN**（由前两条直接推） |
| cookie / 格式是否跨调用相关 | **UNKNOWN**（本轮不约束、不主张独立） |
| 每次实际从哪个出口离开 | **UNKNOWN**（运行时描述块） |
| 九个结果与九个判定 | R46D 的，**未动** |

未闭合与 R46D 相同，未增加：接收者同一性（决定 A/A 能否升级）、`+0x4C` 是否 `ret 0x14`、两次各自
读到的 `+8` / cookie 对 / 格式码、本次 copy 是否走到像素写。

---

## 8. 交付与复现

```
python rounds/r46e/tools/r46e_reasons.py <AdvHD_CN.exe> <repo_root> <out.json>
python rounds/r46e/tools/plan_r46e_check.py
# 反例：先把 fixture 复制到临时目录改坏，再只跑表内判定（不提交副本）
python rounds/r46e/tools/plan_r46e_check.py --fixture <temp_copy>.json --skip-identity
```

| 项 | 内容 |
|---|---|
| 报告 | 本文件（8 节） |
| 证据工具 | `tools/r46e_reasons.py` — **90** 条断言，全过才写 JSON |
| 冻结证据 | `fixtures/R46E-REASON-CONSTRAINTS-20261122T104500Z.json` — 9,068 字节，sha256 `31840f8ffb0055e44bde0914fab0f99311413715c6cd95379fd550185c3772d1`，重跑两次逐字节一致 |
| 定向自检 | `tools/plan_r46e_check.py` — **281** 项；表内判定 / 原因约束 / 两份更正 / 回归 / 范围 |
| 就地更正 | R46D 报告与 fixture、R46C 报告与 fixture、两份证据工具与两份自检 |
| 配置 | `README.md` / `.gitignore` / `.gitattributes` 纯追加 |

断言覆盖：

- 样本 sha、镜像大小；R46 / R46A / R46B 三个冻结 fixture 的 sha 不变；
- `arg5` 链路：`0x49420E` 的写、`0x49563D` / `0x4956B4` 的两次读、两读之间 0 处写、
  `0x49420E..0x4956B4` 全段对该槽只有一处写、`0x4956CC call eax` 前 7 条 push 里 `0x4956B4`
  是倒数第 5 条、handler 的 `[ebp+0x1c]` 与 `0x519738 push [ebp+0x18]`；
- 空值检查：`0x4E38E9` 装载、`edi` 到 `0x4E38F8` 前无写者、`85ff` / `0f8476050000`、目标
  `0x4E3E76` 唯一入边、`0x4E3E86 ret 0x14`、早于 `0x4E3900` / `0x4E3930` / `0x4E3946` / `0x4E3A1A`；
- 三份 fixture 的每一行都按自己的结果重新求一遍原因，逐行比对；两份前置 fixture 的行集合与
  本轮一致；九个判定必须是 R46D 的；
- 自检层：行 ID、判定、接口指针都由 `(call1_result, call2_result)` 推出；N 侧有原因字段、到达侧
  没有；单侧 N 精确等于两项；`N_N` 五个对偶且 `arg5_null` 只与自身配对。
