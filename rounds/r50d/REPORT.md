# R50D `0x4900C0` 的两条入边：直接调用交什么、`0x519767` 的虚调用交什么

- 基线：`4697629`（R50C 验收通过）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256
  `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 证据：`rounds/r50d/fixtures/R50D-EDGES-20261129T031500Z.json`，sha256
  `268916ecf270c32319a226165307bc90e68e696af4c5dd1d3b24c17c3fe7f9aa`（11,599 字节），
  `r50d_edges.py` **77** 条断言全过后才写 JSON、重跑两次逐字节相同。
- 性质：**仅原版离线静态逆向**。只映射 PE、解码 `.text`、读 `.rdata` 的 RTTI；
  未启动、附加或注入商业原版，未读 `.arc`，未读 `d3dx9_43.dll` 方法体。

---

## 1. 结论先说

**`0x4900C0` 有两个入边，它们把两个不同的表达式放进同两个实参槽 `arg4` / `arg5`，
再由同一段 helper 代码读成 H1 / H2 的记录。**

1. **记录位是 `arg4` / `arg5`，不是 `arg3` / `arg4`。** `0x4900C0` 的序言是
   `push ebp; mov ebp,esp`，所以 `[ebp+0x14]` 是第 4 个实参。H1 的 helper
   `0x48C850` 拿到的是 `0x4902C8 push [ebp+0x14]`，H2 的是 `0x49033D push [ebp+0x18]`。
   R50C 的 §3.1 / §3.2 各差一位，本轮修正（§6）。
2. **直接边**（`0x4DADD0` → `0x4DAE60` → `0x4900C0`）：`arg4` = layer 第 3 个实参
   （`0x4DAE27` → `0x4DAE5B`），`arg5` = layer 第 4 个实参（`0x4DAE15`/`0x4DAE33` →
   `0x4DAE56`）。六跳逐跳可核，**但只覆盖这条边**。
3. **虚调用边**（`0x519767 call [eax+0x20]`）：同一批 9 个实参，`arg4` = handler 第 3 个
   实参 = `*([0x5E4648]) + 8`，`arg5` = handler 第 4 个实参 = `[ebp-0x80]` =
   `0x4941B0` 第 3 个实参 = `0x46E910` 第 2 个实参（`[ebp+0xC]`）。**两处都停在指针 /
   栈槽表达式**，没有一条能接回 creator 写的记录。
4. **槽值静态可解**：`0x519767` 的接收者是 `*(scene+0x20)`，这个字段的唯一写入
   `0x498FEB` 存的是 `0x4E3730` 构造的对象，vptr `0x5C0FD4`（`?AVSnapLayer@@`），而
   `0x5C0FD4+0x20 = 0x4900C0`。镜像里**10 个 layer 类**（`LayerBase` 及 9 个派生）的
   `+0x20` 全部是 `0x4900C0`，所以「若该槽解析到 `0x4900C0`」不是孤例假设。
   **运行时的 vptr 仍是 UNKNOWN**（R47）。
5. **对照 `0x4E7B02`**：同一个被调函数，`arg4` = 它自己的第 4 个实参、`arg5` = 第 5 个，
   中间没有 layer 方法——说明这 9 个槽是**调用者自己填**的，不是某个固定来源。
6. **路径能力 ≠ 当帧使用**：两条已知路径都能把**某条**记录送进这两个槽；`pc36334` 的首笔
   请求是否用了其中哪一条，仍是 **UNKNOWN**（R45B）。

| 分级 | 内容 |
|---|---|
| **PROVEN** | `arg4` / `arg5` 是两个 Draw 的记录位（`0x4902C8` / `0x49033D` 的实参索引） |
| **PROVEN** | 直接边上 `arg4` = layer arg3、`arg5` = layer arg4，六跳逐跳可核 |
| **PROVEN** | `0x519767` 的 9 个实参分别来自哪个寄存器/栈槽（`0x519744`–`0x519766`） |
| **PROVEN** | `scene+0x20` 的唯一写入是 `0x498FEB` 的 SnapLayer；`0x5C0FD4+0x20 = 0x4900C0` |
| **PROVEN_IN_PATH** | 直接边能提供 H1 / H2 的记录（限它自己那条路径） |
| **CONDITIONAL** | 虚调用边能提供 H1 / H2 的记录（`*[scene]+8`、`0x46E910` arg2） |
| **UNKNOWN** | `0x519767` 处的运行时 vptr；`pc36334` 当帧是否用了这两条记录 |
| **REJECTED** | 两条入边提供「同一条记录」 |

---

## 2. 范围与复用

路径不变：**mode 2、`t < 0.5`、首笔请求 `0x519767`**，两个首个 `DrawPrimitive`：
`0x48D16D`（helper `0x48C850`）与 `0x48DB48`（helper `0x48D210`）。

| 复用 | 用途 | 本轮动作 |
|---|---|---|
| R46 | 9 槽模板、`arg6 = *(scene+0x20)`、`[arg6+4]` 是首笔的门 | 沿用，逐条重断言 |
| R42 / R43A | 分发点 `0x4956CC` 的 7 个实参表、`arg2 = P` | 沿用，作为映射的两个锚之一 |
| R46A | `[ebp-0x80]` = `0x4941B0` arg3 | 沿用，往下接一层 |
| R48 | 记录 `+8` 是 `g_Texture` token（`0x49024A`） | 用来确认 `arg4` 才是记录位 |
| R50C | `PreviewLayer` 的 RTTI、`0x4DADD0` 无调用者 | 沿用，但**限定到直接边** |

---

## 3. 两条入边

### 3.1 直接边：`0x4DADD0` → `0x4DAE60` → `0x4900C0`

`0x4DADD0` 是非标准序言 `push ebp; lea ebp,[esp-0x134]; sub esp,0x134`，以 `ret 0x20`
收尾（8 个实参），所以 `[ebp+0x13C]` 是 arg1、`0x140` 是 arg2、`0x144` 是 arg3、
`0x148` 是 arg4。调用点是 9 个连续压栈：

| 槽 | 压栈点 | 值 | 来源 |
|---|---|---|---|
| arg1 | `0x4DAE5F` | `esi` | `[ebp+0x13C]`（layer arg1） |
| arg2 | `0x4DAE5D` | `0` | 常量 |
| arg3 | `0x4DAE5C` | `ebx` | `[ebp+0x140]`（layer arg2） |
| **arg4** | `0x4DAE5B` | `eax` | `[ebp+0x144]`（**layer arg3**） |
| **arg5** | `0x4DAE56` | `[ebp-0x10]` | `0x4DAE15` 读 `[ebp+0x148]`、`0x4DAE33` 溢出（**layer arg4**） |
| arg6 | `0x4DAE55` | `ecx` | `[ebp+0x14C]`（layer arg5） |
| arg7 | `0x4DAE54` | `edx` | `[ebp+0x150]`（layer arg6） |
| arg8 | `0x4DAE4E` | `xmm0` | `0x4DAE4F` 覆写，取 `[ebp+0x154]` 的 float |
| arg9 | `0x4DAE4C` | `0` | 常量 |

`0x4900C0` 再把这两个槽转手：`0x4902C8 push [ebp+0x14]` 给 H1 的 helper `0x48C850`
当第 3 个实参，`0x49033D push [ebp+0x18]` 给 H2 的 helper `0x48D210` 当第 4 个实参。
两条链各 6 跳：

```
H1: 0x4DAE27 mov eax,[ebp+0x144]   ; layer arg3
    0x4DAE5B push eax              ; -> arg4 of 0x4900C0
    0x4902C8 push [ebp+0x14]       ; -> arg3 of 0x48C850
    0x48D0A2 mov esi,[esp+0x48]    ; 记录（[esp+0x40] 在 0x48C875 存的是 arg3 格，0x40-4=0x48-12=0x3C）
    0x48D152 mov eax,[esi]         ; 记录 +0 = effect
    0x48D15A call [ecx+0x100]      ; 第 2 实参 = [edi+0x70]

H2: 0x4DAE15 mov ecx,[ebp+0x148]   ; layer arg4
    0x4DAE33 mov [ebp-0x10],ecx    ; 溢出到局部格
    0x4DAE56 push [ebp-0x10]       ; -> arg5 of 0x4900C0
    0x49033D push [ebp+0x18]       ; -> arg4 of 0x48D210
    0x48D23B mov edi,[ebp+0x14]    ; 记录
    0x48DB35 call [ecx+0x100]      ; 第 2 实参 = [esi+0x70]
```

**这条边能支持什么**：`0x4DADD0` 是 `PreviewLayer`（虚表 `0x5C0E54`，RTTI
`.?AVPreviewLayer@@`）的 `+0x44` 槽，它把自己的第 3、第 4 个实参原样转给共享的绘制方法。
**它不能支持 `0x519767` 的实参**——那条边根本不经 `0x4DADD0`（§3.2）。

断点没变：送 `0x4DADD0` 进来的调用者仍找不到（无直接 `call`、无 `jmp`，唯一引用是虚表槽
`0x5C0E98`，22 处 `call [reg+0x44]` 都压不够 8 个实参）。

### 3.2 虚调用边：effect 22 在 `0x519767` 的 `call [eax+0x20]`

接收者的链条（R46 §2 的五步，本轮逐条重断言）：

```
0x494231 lea edx,[esi+0x20]     ; &scene+0x20
0x494234 mov [ebp-0xB4],edx
0x495656 mov eax,[ebp-0xB4]
0x49565C mov edx,[eax]          ; *(scene+0x20)
0x4956B3 push edx               ; handler arg6
0x5196F8 mov ebx,[ebp+0x1C]     ; ebx = arg6
0x519744 mov eax,[ebx]          ; eax = vptr
0x51974F mov ecx,[ebp+0x1C]     ; this = arg6
0x519767 call [eax+0x20]
```

**槽值静态可解**：`scene+0x20` 的唯一写入是 `0x498FEB mov [ebx+0x20],esi`，`esi` 来自
`0x4E3730` 的构造，vptr 在 `0x4E3745` 写成 `0x5C0FD4`（`.?AVSnapLayer@@`）。而
`0x5C0FD4+0x20 = 0x4900C0`。全镜像里 `+0x20` 等于 `0x4900C0` 的虚表共 **10** 张：
`LayerBase`、`PreviewLayer`、`SnapLayer`、`CStandardLayer`、`CRefLayer`、`LineLayer`、
`CGraphicLayer`、`CMovieLayer`、`CPNALayer`、`EmoteLayer`。所以「那个槽 = 共享绘制方法」
是这一族类的共同约定；**运行时 vptr 仍是 UNKNOWN**（R47），本轮只把它记成
CONDITIONAL。

9 个实参（`0x51974C`–`0x519766`，与 `ret 0x24` 对得上）：

| 槽 | 压栈点 | 值 | 指向哪个 handler 参数 |
|---|---|---|---|
| arg1 | `0x519766` | `esi` | `[ebp+8]`（arg1） |
| arg2 | `0x519764` | `0` | 常量 |
| arg3 | `0x519760` | `esi` | `[ebp+0xC]`（arg2 = R42 的 `P`，`0x519730` 读） |
| **arg4** | `0x51975F` | `edi` | `[ebp+0x10]`（**arg3**，`0x519749` 读） |
| **arg5** | `0x51975E` | `ebx` | `[ebp+0x14]`（**arg4**，`0x519746` 读） |
| arg6 | `0x51975B` | `[ebp+0x20]` | arg7 |
| arg7 | `0x519759` | `0` | 常量 |
| arg8 | `0x51974E` | `ecx`→`0x3F800000` | `0x519752` 覆写 |
| arg9 | `0x51974C` | `1` | 常量 |

于是两个记录槽在这条边上是：

| 槽 | 值 | 往回追到哪 | 等级 |
|---|---|---|---|
| **arg4**（H1） | `*([0x5E4648]) + 8` | `0x495697 mov eax,[esi]`、`0x49569C add eax,8`、`0x49569F` 存 `[ebp-0xB0]`、`0x4956BD push` | CONDITIONAL |
| **arg5**（H2） | `[ebp-0x80]` = `0x4941B0` arg3 = `0x46E910` arg2 | `0x4956BA push`、`0x494202`/`0x494205`、`0x46EAEF push [ebp-0x238]`、`0x46E953` 存 `[ebp+0xC]` | CONDITIONAL |

**H1 停在哪**：`esi` 是场景单例（`0x495631 mov esi,[ebp-0x78]`，而 `[ebp-0x78]` 在
`0x4941F3` 只写一次），`mov eax,[esi]` 取的是这个单例的第一个 dword。该字段在构造
（`0x4922E1 mov [ecx],0`）时被清零，而**按「装载场景寄存器后 25 条内直接写该寄存器基址」
的形式扫全 `.text`，命中 0**——所以这里只写到「指针表达式 `*[scene]+8`」，不往下猜它是
什么记录。这个扫描不覆盖「把 `this` 交给别的方法去写」，因此只能说**未定位写入者**，不能
说该字段恒为 0。

**H2 停在哪**：`[ebp-0x80]` 是 `0x4941B0` 的第 3 个实参，而 `0x4941B0` 的第 3 个实参在
`0x46EB02` 由 `push [ebp-0x238]` 传进来，`[ebp-0x238]` 在 `0x46E953` 取自
`0x46E910` 的 `[ebp+0xC]`（它的第 2 个实参）。链条完整，但终点是**另一个函数的实参**，
不是一条能核到底的记录。

两个锚说明映射没读错：`arg6` 的 `[arg6+4]` 正是 handler 在 `0x5196FF` 置 1、`0x4900C0`
在 `0x4900EA` 读的那道门；`arg3` 的 `[ebp-0x7C]` 正是 R42 证过的 `P`。

### 3.3 对照：`0x4E7B02` 是同一个被调函数、另一套来源

`0x4E74F0`（`ret 0x24`）自己压 9 个实参调 `0x4900C0`：

| 槽 | 压栈点 | 值 |
|---|---|---|
| arg3 | `0x4E7AFB` | `edi` = `[ebp+0x14]`（它自己的 arg4） |
| **arg4** | `0x4E7AF8` | `[ebp+0x14]`（同一个表达式） |
| **arg5** | `0x4E7AF5` | `[ebp+0x18]`（它自己的 arg5） |

所以「`arg4` / `arg5` 装记录」是 `0x4900C0` 的**协议**，不是某条路径的巧合；三个调用点
各填各的，`0x4E7B02` 连 `arg3` 和 `arg4` 都复用同一个值。

---

## 4. 记录读取点：同一段代码，两个来源

H1 的 helper 读的是它自己的第 3 个实参，H2 读第 4 个——这一点与哪条入边无关，
变的只是调用时填进去的值：

| Draw | helper | 记录位 | 直接边填的 | 虚调用边填的 |
|---|---|---|---|---|
| `0x48D16D` | `0x48C850` | arg3（`0x4902C8`） | layer arg3 | `*[scene]+8` |
| `0x48DB48` | `0x48D210` | arg4（`0x49033D`） | layer arg4 | `0x46E910` arg2 |

因此「H1 的记录」不是一个固定对象，而是**这次调用的 arg4**。R50C 的六跳链和
`PreviewLayer` 的 RTTI 只描述直接边那一列，不能挪到虚调用边那一列。

---

## 5. 路径能力与当帧使用是两件事

| 问题 | 答案 | 依据 |
|---|---|---|
| 某条已知调用路径能把手里的两条记录送进这两个槽吗 | 直接边：能（`PROVEN_IN_PATH`）；虚调用边：只能到表达式（`CONDITIONAL`） | §3.1 / §3.2 |
| `pc36334` 的首笔请求用了这两条记录吗 | **UNKNOWN** | ① 当帧是否跑 effect 22 未证（R45B）；② 首笔走的是虚调用边，它的两个槽停在表达式；③ 直接边是同一段绘制代码的**另一次**调用，它的 layer arg3 / arg4 说明不了这次请求 |

不能把第 1 问的「能」当成第 2 问的「用了」：直接边的记录是**另一次调用**的实参，
而首笔请求那次调用的实参由 `0x519767` 决定。

---

## 6. 对 R50C 的两处索引修正

| 位置 | R50C 的写法 | 本轮 | 依据 |
|---|---|---|---|
| §3.1 H1 | `0x4DAE21`（layer arg2）→ `0x4DAE5C` → 「`0x4900C0` 的 arg3」 | arg4：`0x4DAE27`（layer arg3）→ `0x4DAE5B` → `0x4902C8` | `0x4900C0` 是 `push ebp; mov ebp,esp`，`[ebp+0x14]` 是 arg4；9 个压栈里 `ebx` 是 arg3、`eax` 是 arg4，而进 `0x48C850` 的只有 `[ebp+0x14]` |
| §3.2 H2 | `0x4DAE27`（layer arg3）→ `0x4DAE5B` → 「`0x4900C0` 的 arg4」 | arg5：`0x4DAE15`/`0x4DAE33`（layer arg4）→ `0x4DAE56` → `0x49033D` | `[ebp+0x18]` 是 arg5；layer arg4 走 `[ebp-0x10]` 这个溢出格 |

两处的偏移与指令都没错，错的是「实参序号」这一层，而它正好决定「哪个 layer 实参是哪条
记录」。顺带说明为什么 R48 的结论不受影响：R48 用的记录就是 `0x4900C0` 的 `arg4`
（`0x490219` 的 `[ebp+0x14]`，`0x49024A` 读 `+8` token），与 H1 读的是同一槽。

---

## 7. 可用于 Runtime 记录的一句

> `0x4900C0` 有两个入边。直接边（`0x4DADD0` → `0x4DAE60`）是 `PreviewLayer` 的
> `+0x44` 方法把自己的 8 个实参转给共享绘制：`arg4` = layer arg3、`arg5` = layer arg4，
> 原样到 H1 / H2。另一条是 effect 22 的 `0x519767 call [eax+0x20]`：若该槽解析到
> `0x4900C0`（`0x5C0FD4+0x20`，SnapLayer 由 `0x4E3730` 构造、`0x498FEB` 存进
> `scene+0x20`），这次调用把 `*([0x5E4648])+8` 当 H1 记录、把 `0x46E910` 的第 2 个实参
> 当 H2 记录。两处都停在指针或栈槽表达式，都没接回 creator 的记录；`pc36334` 的首笔请求
> 是否用了它们仍 UNKNOWN。`0x4E7B02` 是对照：同一个被调函数，`arg4` / `arg5` 直接来自
> 调用者自己的帧。

---

## 8. 自检与反例

`plan_r50d_check.py`：**144 项，0 失败**。规则集先跑正式表（0 违规），再跑 7 个反例；
本轮要求必须检出的那一条是：

- **保留 `0x4DAE60` 那条直接调用链，把它无条件写成首笔路径上两个 Draw 的记录来源**
  ——把 `virtual.records.h1` / `h2` 同时换成 layer arg3 / arg4 且升成 PROVEN，规则
  `puts_the_direct_chain_on_the_virtual_path` 必须命中，且**只**命中它自己。

另外 6 个反例：只换 H1、只换 H2、把「当帧使用」升成 YES、把两条入边并成同一记录、
把直接边的槽退回 arg3、把运行时 vptr 写成已知值。每个都只命中自己那条规则。

---

## 9. 边界

- 仅原版离线静态：没有运行、没有抓帧、没有 hook，未读 `.arc`，未读 `d3dx9_43.dll` 方法体。
- 链路是**实参传递**级：每跳都核了指令与帧算术，没有动态确认寄存器值。
- `0x519767` 的运行时 vptr 未证；「槽 = `0x4900C0`」是 10 张虚表上的静态事实，不是运行时事实。
- `*[scene]+8` 的写入者未定位：扫描形式有限（见 §3.2），结论只到「指针表达式」。
- `pc36334` 当帧是否执行 effect 22 沿用 R45B（UNKNOWN），本轮不把它写成事实。

---

## 10. R50E 校正：把「归因」与「记录身份」拆开

- §1 的 `grades["the_two_edges_supply_the_same_records"] = "REJECTED"` 一个键回答了两个问题：
  ① 能否用直接边的实参链给首笔路径的 H1 / H2 归因——REJECTED（不变）；② 两条边对应的记录
  指针是否指向同一条记录——本轮的 REJECTED 顺带把它也否定了，这是越界。
- `grades["h1_record_identity"]` / `["h2_record_identity"]` 记成 CONDITIONAL，实际借的是槽前提
  （`[eax+0x20]` 是否 `0x4900C0`）的未证状态；身份不是能力问题，因此改为 UNKNOWN。
- 本 fixture 冻结不动（sha `268916ec…` 不变），§8 的 144 项仍成立；`plan_r50d_check.py` 里
  `grade_edges_rejected` 改为 `grade_key_kept_as_a_snapshot`（只断言该键存在），反例 n5 改为把
  direct 的 `records` 整段换成 virtual 的，仍只命中 `merges_the_two_edges`。
- 拆分后的两个命题、H1 / H2 各自的停点与 Runtime 说明见 `rounds/r50e/REPORT.md`。
