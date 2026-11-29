# R44 谁给 LegacyGame slot 4 递第一个参数

- 基线：`53f033f`（R43A）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 性质：**仅原版离线静态逆向**。未启动、附加或注入商业原版；未操作模拟器 / ADB / APK；
  未修改运行时；模型保持当前。
- 证据：`rounds/r44/fixtures/R44-SLOT4-CALLER-20261121T180000Z.json`，sha256
  `971bb930d14b357bf5a3014233a1ba0b5d08d0c7ba43f0ae5dd9b8bba24ed5b7`（8,535 字节），
  `r44_slot4_caller.py` **137** 条断言全过后才写 JSON、重跑两次逐字节相同。

本轮只追一个问题：**谁在调用 `0x46E910` 时提供第一个参数。**
结论先说：**帧函数 `0x417A50` 的任务分发段**，
`0x417B25 mov edi,[0x5dfccc]` → `0x417B49 push edi` → `0x417B4C call [eax+0x10]`。
R43A 指的那条 `[task+0x34]` 线索**不成立**，因为该字段存的不是游戏指针。

---

## 1. 结论摘要

### ① 一句话答案（PROVEN，静态）

`LegacyGame` 在 `0x4178E1` 被注册进 `[0x5DFC30]` 的任务表；帧函数 `0x417A50` 在
`0x417B1A..0x417B4C` 遍历该表，对每个节点做 `call [task_vptr+0x10]`，
**第一个实参是 `edi = [0x5DFCCC]`**（渲染设备对象），第二个是静态地址 `0x5DFE68`，
第三个是 `[0x5DFCD0]`。对 `LegacyGame`，`[vptr+0x10]` = `0x5BEACC` = `0x46E910`。

### ② R43A 的 `+0x34` 线索被推翻（REFUTED）

| 事实 | 字节 |
|---|---|
| `0x4177A6 mov [esi+0x34],eax`，而 `eax` 来自 | `0x4177A1 call 0x4551E0` |
| `0x4551E0` 是**惰性单例取用**，返回 `0x5E4688` 处的 0x20 字节记录 | `0x455207 mov eax,[0x5e4688]` / `0x45529B mov [0x5e4688],edi` / `0x4552B8 ret` |
| 该记录的唯一读者是 `0x4F6720`（`SoundControl` 第 10 槽），读 `+0x34` 后走声音槽表 | `0x4F6720 53 8b 59 34` |

所以 `[task+0x34]` 是**声音状态**，不是 `LegacyGame*`；顺着它永远到不了 slot 4。

### ③ 游戏指针真正的去处（PROVEN）

`0x4178CC push [ebp-0xf8]`（`[ebp-0xf8]` = 构造函数 `0x46CB70` 的返回，`0x4176D5` 存入）
→ `0x4178E1 call 0x4F5800`，`ecx = [0x5DFC30]`，`push 4` 是节点标记。
`0x4F5800` 新建 0x14 字节节点，`0x4F5879 mov [eax+0x10],ecx` 把任务对象写进节点。

### ④ 分发不按标记过滤（PROVEN，静态）

`0x417B40 mov ecx,[esi+0x10]` 之后没有任何 `cmp [esi+0xC],…`；
所有登记的任务都会收到这次 slot 4 调用。同一张表还分别发 slot 9（`0x418309`）
与 slot 14（`0x4F58E8`）。

### ⑤ 第一个参数的角色（PROVEN 角色 / CONDITIONAL 类名）

`[0x5DFCCC]` 在同一帧里被用于 `+0xA4`（BeginScene）、`+0x94`（SetRenderTarget）、
`+0x9C`（SetDepthStencilSurface）、`+0xAC`（Clear）、`+0x15C`（SetVertexDeclaration）、
`+0x190`（SetStreamSource）；`0x417B8C..0x417BA9` 与 `0x46E945..0x46E96F` 两处
Clear 的 7 个栈 dword 形状一致（显式 `this` + `Count,pRects,Flags,Color,Z,Stencil`）。
角色是**渲染设备**；类名只能说「与 `IDirect3DDevice9` 兼容」。

### ⑥ 分级

| 项 | 级别 | 依据 |
|---|---|---|
| `+0x34` 存的是游戏指针 | **REFUTED** | 存的是 `0x4551E0` 的返回 |
| 0x3C 任务对象 = `.?AVSoundControl@@` | **PROVEN** | vptr `0x5C16D0` + RTTI |
| 游戏注册进任务表 | **PROVEN** | `0x4178CC` / `0x4178E1` / `0x4F5879` |
| slot 4 的调用点 = `0x417B4C` | **PROVEN**（静态） | 列表遍历 + `ff 50 10` |
| 第一个参数 = `[0x5DFCCC]` | **PROVEN** | `0x417B25` / `0x417B49` |
| 第一参数角色 = 渲染设备 | **PROVEN** | 六处设备偏移 + Clear 形状 |
| 第一参数类名 = `IDirect3DDevice9` | **CONDITIONAL** | `0x1F8` 越界，类名未闭合 |
| 本次运行真的走到该调用 | **CONDITIONAL** | 帧门卫 + 效果 22 表索引 |
| 首笔像素 / 覆盖叠加 | **UNKNOWN** | 沿用 R38–R43 |
| R42A 按路径分级 | **保留** | 不动 |

---

## 2. 基线与复用证据

- `HEAD = 53f033f`；工作树仅既有 `M rounds/r9h/REPORT.md`，未暂存、未回退。
- 工具链：`/d/app/python/python.exe` + `pefile 2024.8.26` + `capstone 5.0.7`
  （`CS_MODE_32`、`detail=True`）；镜像按节 `max(VirtualSize, SizeOfRawData)` 重建
  （2,222,080 字节）。
- 复用冻结证据 12 份（R38…R43A），sha256 由本轮工具重新核对，全部未变，本轮不改写任何一份。
- **不重跑**：`0x46E910` 与 `0x4941B0` 的出边（R43A §4）、43 项处理器表与
  `0x4956CC` 的表绑定（R43A §5）、`esi` 的 9 处写与 A/B 两个压栈站点（R42/R42A）。
  本轮只新增一处 `push [ebp-0x240]` 的字节复核（三个站点仍在），不重新论证。

---

## 3. 前提更正：`+0x34` 存的不是游戏指针

### 3.1 存储现场

```
004177A1  e8 3a da 03 00     call 0x4551e0        ; ← eax = 本函数的返回值
004177A6  89 46 34           mov  [esi+0x34],eax  ; esi = 0x3c 字节任务对象
```

`esi` 在 `0x417731 mov esi,eax` 处被换成 `push 0x3c` / `new` 的返回（`0x41772A`），
`0x417778 c7 06 d0 16 5c 00` 写入 vptr `0x5C16D0`。
**`eax` 是 `0x4551E0` 的返回，不是 `[ebp-0xF8]` 里的游戏指针。**

### 3.2 `0x4551E0` 是什么

```
00455207  a1 88 46 5e 00     mov  eax,[0x5e4688]
0045520C  85 c0              test eax,eax
0045520E  0f 85 94 00 00 00  jne  0x4552a8      ; 已存在 → 直接返回
00455214  6a 20              push 0x20
00455216  e8 6d 80 0d 00     call 0x52d288    ; operator new(0x20)
...
0045529B  89 3d 88 46 5e 00  mov  [0x5e4688],edi
004552A6  8b c7              mov  eax,edi
004552B8  c3                 ret
```

它构造/返回的是一条 **0x20 字节记录**：`+0` 指向 `0x4EECA0` 造出的 0x208 对象，
`+4` 是一条 0x88 字节的环形表，`+0xC` 是 `[[+0]]`，`+0x14 = 1.0f`。
这是**声音/混音状态**，不是 0x1EC0 字节的 `LegacyGame`。

### 3.3 唯一读者

`0x4F6720`（`0x5C16D0 + 0x28`，即 `SoundControl` 的第 10 槽）：

```
004F6720  53              push ebx
004F6721  8b 59 34        mov  ebx,[ecx+0x34]
004F6724  85 db           test ebx,ebx
004F672C  83 7b 1c 00     cmp  dword ptr [ebx+0x1c],0
004F6739  8b 3b           mov  edi,[ebx]
004F6740  83 c7 08        add  edi,8
...
004F675E  e8 2d a2 ff ff  call 0x4f0990       ; 逐个声音槽
```

它以 `[ebx]` 为基址走 0x80 个槽，调用 `0x4F0990`；函数体内**没有** `call [reg+0x10]`，
也不含 `0x46E910` 的字面量（本轮断言 `fe_not_in_sound_slot10`）。

### 3.4 任务对象的身份

vptr `0x5C16D0` → COL `0x5C16CC` → TypeDescriptor `0x5E4128`
→ `.?AVSoundControl@@`。所以 R43A 记的「0x3C 任务对象」本身没错，
错在把它的 `+0x34` 当成了游戏指针。

### 3.5 小结

`+0x34` 这条线**到此为止**：它指向声音状态，读者只走声音槽表。
「谁持有这个 0x3C 对象」的答案（`[0x5DFE88]` 只有两处引用：`0x4178AB` 存、`0x417904` 送入任务表）
也不再是入边的关键，因为**游戏是单独登记的**。

---

## 4. 游戏指针的注册

### 4.1 两条分支

```
004176CA  e8 a1 54 05 00     call 0x46cb70      ; 全映像唯一构造
004176CF  8b f0              mov  esi,eax
004176D5  89 b5 08 ff ff ff  mov  [ebp-0xf8],esi
004176DB  83 7e 24 00        cmp  dword ptr [esi+0x24],0
004176DF  74 49              je   0x41772a
```

`[game+0x24] == 0` 才进入 `0x41772A` 这一段；本轮的注册就在这一段里。

### 4.2 `AddTask` 调用

```
004178CA  6a 04              push 4                    ; 节点标记 = 4
004178CC  ff b5 08 ff ff ff  push [ebp-0xf8]           ; 游戏指针
004178D6  8b 0d 30 fc 5d 00  mov  ecx,[0x5dfc30]       ; TaskManager
004178E1  e8 1a df 0d 00     call 0x4f5800
```

同一段里还有两次：`0x417904 push [0x5dfe88]`（SoundControl，标记 0，`0x41790A` 调用）与
`0x417917 push [0x5dfe8c]`（0x48 字节对象，标记 0，`0x41791D` 调用）。三者进同一张表。

### 4.3 节点布局（被调方）

```
004F583D  8b 06              mov  eax,[esi]        ; esi = manager，[+0] = 哨兵
004F5842  8b 18              mov  ebx,[eax]        ; ebx = 哨兵->prev
004F5874  66 0f d6 40 08     movq [eax+8],xmm0     ; +8 = 计数，+0xC = 标记
004F5879  89 48 10           mov  [eax+0x10],ecx   ; +0x10 = 任务对象
004F5888  89 18              mov  [eax],ebx        ; +0 = prev
004F588A  89 48 04           mov  [eax+4],ecx      ; +4 = next
004F588D  89 43 04           mov  [ebx+4],eax
004F5890  89 01              mov  [ecx],eax
004F58A5  c2 08 00           ret  8
```

`0x4F5879` 的 `ecx` 来自 `[ebp+8]`，即 `0x4178CC` 压进来的游戏指针。
这是「游戏指针进入容器」的唯一一条可证路径。

---

## 5. 调度：帧函数把 slot 4 发出去

### 5.1 帧函数与调用者

`0x417A50`（`0x417A50..0x417D6A`，0x31A 字节），两个直接调用者
`0x4149BB`、`0x415E6F`；`0x4149BB` 前面有四个门卫
（`[0x5DFCCC]!=0`、`[0x5E45D0]!=0`、`[0x5DFC80]==0`、`[0x5DFC40]!=0`）。

函数体：

```
00417ADA  a1 cc fc 5d 00     mov  eax,[0x5dfccc]
00417AE2  ff 91 a4 00 00 00  call [ecx+0xa4]      ; BeginScene
00417B00  ff 91 94 00 00 00  call [ecx+0x94]      ; SetRenderTarget
```

### 5.2 遍历任务表

```
00417B1A  a1 30 fc 5d 00     mov  eax,[0x5dfc30]   ; TaskManager
00417B31  8b 00              mov  eax,[eax]        ; 哨兵
00417B39  8b 30              mov  esi,[eax]        ; 尾节点
00417B40  8b 4e 10           mov  ecx,[esi+0x10]   ; ← 任务对象
00417B43  52                 push edx
00417B44  68 68 fe 5d 00     push 0x5dfe68
00417B49  57                 push edi
00417B4A  8b 01              mov  eax,[ecx]        ; vptr
00417B4C  ff 50 10           call [eax+0x10]       ; slot 4
```

循环尾部 `0x417B55 mov esi,[esi]`（prev）、`0x417B5D cmp esi,[eax]`（回到哨兵）。
**没有按 `[esi+0xC]` 过滤**——登记过的都会收到。

### 5.3 三个实参

| 位置 | 指令 | 值 |
|---|---|---|
| arg3 | `0x417B43 push edx` | `edx = [0x5DFCD0]`（`0x417B1F`） |
| arg2 | `0x417B44 push 0x5dfe68` | 静态地址 |
| arg1 | `0x417B49 push edi` | `edi = [0x5DFCCC]`（`0x417B25`） |

压栈顺序与 `0x46E910` 的 `ret 0xC` 严格对上：三个 dword。

### 5.4 为什么 104 个 `[reg+0x10]` 站点里只有这一个

| 口径 | 数量 |
|---|---|
| 全 `.text` 的 `call [reg+0x10]`（字节枚举 + 单点复核） | 104 |
| 其中落在「引用 `0x5DFC30` 的函数」内的 | **2**：`0x416091`、`0x417B4C` |
| `0x416091` 的对象 | `0x416089 mov eax,[0x5dfccc]`，是设备的 `+0x10`（GetAvailableTextureMem），不是任务 |
| `0x417B4C` 的对象 | `[esi+0x10]`，列表节点里的任务 |

R43A 的入边否定只用了「函数是否引用 `0x5E4678`」这一个口径（35 个函数，与 73 个含站点的函数交集为空，
本轮复核仍为 0）。那个口径看不到**容器**：游戏指针进了任务表之后，
调用方读的是**节点**，不是全局。这就是上一轮漏掉 `0x417B4C` 的机械原因。

---

## 6. 第一个参数回溯

### 6.1 装载与压栈

```
00417B25  8b 3d cc fc 5d 00     mov edi,[0x5dfccc]
00417B49  57                    push edi
```

`edi` 在循环体里不再被改（`0x417B61` 是调用后的重载），所以 arg1 就是 `[0x5DFCCC]`。

### 6.2 唯一写入点

按编码扫 `0x5DFCCC` 的全部写形式（`A3`、`89 0D/15/1D/25/2D/35/3D`、`C7 05`），
只有两处：

| 地址 | 字节 | 含义 |
|---|---|---|
| `0x416A6B` | `89 0d cc fc 5d 00` | `mov [0x5dfccc],ecx`，而 `ecx = [0x5DFCC4]`（`0x416A65`） |
| `0x417185` | `c7 05 … 00 00 00 00` | 关闭时清零 |

`0x5DFCC4` 是 D3D 设备创建调用的**出参**：`0x4169C3` / `0x4169E7` / `0x416A0A`
三次 `push 0x5dfcc4`，对应 `0x4169DA` / `0x4169FD` / `0x416A23` 三次
`call [eax+0x50]`（参数形状：adapter 0、device type 1/1/2、hwnd、behavior 0x86/0x26/0x86、
present params `0x5DFCE0`、`&device`）。

### 6.3 角色判定

同一指针在同一帧里的用法（全部是 `mov ecx,[0x5dfccc]` / `mov eax,[0x5dfccc]` 之后取 vptr）：

| 偏移 | 调用点 | 语义（D3D9 布局） |
|---|---|---|
| `+0xA4` | `0x417AE2` | BeginScene |
| `+0x94` | `0x417B00` | SetRenderTarget |
| `+0x9C` | `0x417B14` | SetDepthStencilSurface |
| `+0xAC` | `0x417BA9`、`0x46E96F` | Clear |
| `+0x15C` | `0x417BBD` | SetVertexDeclaration |
| `+0x190` | `0x417BFB` | SetStreamSource |

两处 Clear 的栈形状完全同构：

```
应用层 0x417B8C..0x417BA9: (this, 0, 0, 7, 0xFF000000, 1.0f, 0)
槽 4   0x46E945..0x46E96F: (this, 0, 0, 7, 0,          1.0f, 0)
```

7 个 dword = 显式 `this` + `Clear(Count, pRects, Flags, Color, Z, Stencil)`；
`Flags = 7` 正是 `D3DCLEAR_TARGET|ZBUFFER|STENCIL`。所以 `0x46E910` 拿到的是**渲染设备**。

### 6.4 为什么类名只到 CONDITIONAL

`0x416A5F` 对同一个 `[0x5DFCC4]` 调了 `[eax+0x1F8]`。`0x1F8` 超出 `IDirect3DDevice9`
的 119 项（末项 `0x1D8`），说明它至少是「基接口 + 追加方法」的形态；
二进制里确实存在 `Direct3DCreate9Ex` 字符串（`0x5BD818`），与 Ex 形态相容。
但本轮没有把 `0x5DFCC4` 的类型静态闭合，所以：
**角色（渲染设备）PROVEN，类名 CONDITIONAL。**

---

## 7. 静态指令与本次执行

| 层次 | 状态 |
|---|---|
| `0x417B4C` 这条 `call [eax+0x10]` 存在 | 静态 PROVEN |
| 它对 `LegacyGame` 解到 `0x46E910` | 静态 PROVEN（`0x5BEACC`） |
| 游戏确实在该表里 | 静态 PROVEN（`0x4178E1`） |
| 本次运行进入了帧函数并走到该循环 | **CONDITIONAL**（`0x417A91`/`0x417AA4` 门卫；调用者 `0x4149BB` 另有四个条件） |
| 本次运行 `[game+0x24] == 0` | **CONDITIONAL**（`0x4176DF`，否则走删析构分支、不注册） |
| 效果 22 在某一帧的首笔绘制 | **CONDITIONAL**（R43A：需 `*(manager+0x24)==22`） |
| 首笔像素、覆盖或叠加 | **UNKNOWN** |

本文所有地址都是**静态指令地址**；没有任何运行时观测。

---

## 8. 保留、修正与未闭合

### 8.1 保留

- R43A 的栈账、六槽 vftable、`0x4C8BB0` 的两条分发、`0x46E910` = `LegacyGame` slot 4；
- R43A 的出边（三个站点 `0x46EAFB` / `0x46EC79` / `0x46ECD8` 仍在，本轮只做字节复核）；
- R42A 的 A/B 分级、`0x48D154` UNRESOLVED、四处 `[this+0x70]` CONDITIONAL、R38 候选入口；
- 首笔像素 UNKNOWN。

### 8.2 修正

| 位置 | 原文 | 更正 |
|---|---|---|
| R43A §3.5 / §5 | `0x4177A6` 存的是「游戏指针」 | 存的是 `0x4551E0` 的返回（`0x5E4688` 声音状态） |
| R43 §10.3（R43A 追加） | 「`+0x34` 正是入边唯一该追的线」 | 该线止于声音状态，入边在任务表 |
| R43A §8.1 | 「下一步从 0x3C 任务对象被谁持有入手」 | 已执行：持有者是 `[0x5DFC30]` 任务表；但游戏是**另行**登记的 |

### 8.3 未闭合

1. `[0x5DFCCC]` 的静态类名（`0x1F8` 越界，未闭合到 `IDirect3DDevice9Ex`）。
2. `0x5DFE68`（arg2）与 `[0x5DFCD0]`（arg3）的语义：前者是静态零初始化区，
   后者是对象指针（关闭时 `0x418036` 清零前会 `call [eax+8]`）。
3. `*(manager+0x24)` 的写者（R43A 遗留）。
4. 本次运行是否真的走到 `0x417B4C`、是否真的画出首笔。

---

## 9. 交付与自检

- `rounds/r44/tools/r44_slot4_caller.py`：137 条断言（样本 sha、镜像长度、vptr/COL/TD 与
  `ret 0xC`、`+0x34` 的生产者与读者、注册三件套、节点布局、帧函数边界与门卫、
  三个实参、唯一写入点、六处设备偏移、两处 Clear 形状、104 站点与三个有界否定、
  12 份旧轮 fixture 的 sha），全过才写 JSON。
- `rounds/r44/fixtures/R44-SLOT4-CALLER-20261121T180000Z.json`：8,535 字节，
  sha256 `971bb930d14b357bf5a3014233a1ba0b5d08d0c7ba43f0ae5dd9b8bba24ed5b7`，重跑两次逐字节相同。
- `rounds/r44/tools/plan_r44_check.py`：读回 fixture 与本报告，逐项复核结论、每条更正与每个数字。
- `rounds/r43a/REPORT.md` 追加 §11、`rounds/r43/REPORT.md` 追加 §11（均纯追加）。
