# R50C 记录身份、BasicTech 的三层事实、效果定义的搜索边界

- 基线：`edc05d1`（R50B 验收通过）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 证据：`rounds/r50c/fixtures/R50C-IDENTITY-20261129T020500Z.json`，sha256
  `6a3b41b8fccc2270c8ed1c9c854bb54c6835f3b723c7df20e6135020d458fafb`（14,362 字节），
  `r50c_identity.py` **72** 条断言全过后才写 JSON、重跑两次逐字节相同。
- 性质：**仅原版离线静态逆向**。只映射 PE、解码 `.text`、读 `.rdata` 里的 RTTI、按字节搜索该文件；
  未启动、附加或注入商业原版，未读游戏资源档，未读 `d3dx9_43.dll` 的方法体。

---

## 1. 结论先说

**本轮只动分级，不动链。链能到"这条记录"，到不了"这个实例"。**

1. **每一跳都有指令证据，但链的起点在镜像外**。两个 Draw 的记录是 `PreviewLayer` 某个方法的
   第 2 / 第 3 个实参，原样传到 `*(arg)` 再进 `[X+0x100]`；H1 六跳、H2 六跳，逐跳可核。
   但**送记录进来的那个调用点不在镜像的可达图里**：`0x4DADD0` 全镜像没有直接 `call`、没有
   `jmp`，唯一引用是虚表槽 `0x5C0E98`；而 22 处 `call [reg+0x44]` 没有一处压够 8 个实参
   （最多 5 个）。所以：**记录布局相容 = PROVEN，具体实例身份 = CONDITIONAL**。
2. **creator 自己就有两个 `ppEffect` 槽**：`0x49211F` 写 `edi+8`，`0x49218B` 写 `edi+0x28`。
   "`D3DXCreateEffect` 写进去的那条记录"在**单个 creator 内**都不唯一。
3. **`+0x100` 的定名仍 CONDITIONAL**，定名与 pass 语义的依赖在 §5 逐条列出；`+0x70` 只到"被压成
   `[X+0x100]` 的第 2 实参"，再往后是定名问题。
4. **BasicTech 拆成三层**：镜像里有这个字面量（PROVEN，1 处）；有创建路径用它（PROVEN，
   8 个 create 点里 5 个、分属 4 个函数）；**两个 Draw 是否用它 = UNKNOWN**（两处断点）。
   同一个字面量在镜像里还被 Bilinear、PostProcess 之类的兄弟路径分享，所以它**不是**这两个
   Draw 的识别符。
5. **效果定义：未定位（UNLOCATED）**。整文件 2,208,256 字节、ASCII 与 UTF-16LE 两种编码、
   5 个关键词，命中 0；但**零明文命中不能排除编译后的二进制块**——R50B 的
   "效果定义在镜像内 = REJECTED" 撤回。

| 分级 | 内容 |
|---|---|
| **PROVEN** | 两个 Draw 的记录由 `0x4DADD0` 的 arg2 / arg3 提供，逐跳经 `0x4900C0` 传到 `*(arg)` |
| **PROVEN** | 记录布局与 creator 的四处写入相容（`+0/+4/+8/+0xC`） |
| **PROVEN** | 两个 Draw 所经的 `this` 属于 `PreviewLayer`（`0x5C0E54` 的 RTTI 指向 `.?AVPreviewLayer@@`） |
| **PROVEN** | `BasicTech` 字面量在镜像内（`0x5BD470`，ASCII 1 处、UTF-16 0 处） |
| **PROVEN** | 8 个 `D3DXCreateEffect` 调用点里 5 个（4 个函数）取用 `BasicTech` |
| **CONDITIONAL** | H1 / H2 的记录**就是** creator 写过的那个实例 |
| **CONDITIONAL** | 五槽 = Begin / BeginPass / CommitChanges / EndPass / End；`+0x100` 第 2 实参 = pass 索引 |
| **UNKNOWN** | 两个 Draw 是否共用一个记录；两个 Draw 的 effect 是否 `BasicTech`；索引值；所选 pass 的混合状态 |
| **UNLOCATED** | 效果定义的字节位置（搜索有界，但未命中就等于不存在不成立） |
| **UNDECIDABLE** | 颜色合成公式 |

---

## 2. 范围与复用

路径不变：**mode 2、`t < 0.5`、首笔请求 `0x519767` 进入 `0x4900C0`**，两个首个 `DrawPrimitive`：
`0x48D16D`（helper `0x48C850`）与 `0x48DB48`（helper `0x48D210`）。

| 复用 | 用途 | 本轮动作 |
|---|---|---|
| R50B | 两来源分离、`+0x70` 来自 helper 自己的 `this` | 沿用，不重开 |
| R50B | `H1 的 X 与 creator 的 ppEffect 同一对象 = PROVEN` | **降为** 布局 PROVEN / 实例 CONDITIONAL |
| R50B | `这两个 Draw 的 technique 叫 BasicTech = PROVEN` | **降为** 创建路径 PROVEN / Draw 处 UNKNOWN |
| R50B | `效果定义在镜像内 = REJECTED` | **改为** 未定位（§7） |
| R48 / R50A | `record+8` 是 `g_Texture` token、五槽角色 | 沿用 |

---

## 3. 从创建到使用：哪几跳是实的

### 3.1 H1：从 arg2 到 `[X+0x100]`

```
0x4DAE21  mov  ebx,[ebp+0x140]   ; arg2 of 0x4DADD0  ← 记录在这里进入可证范围
0x4DAE5C  push ebx               ; → 0x4900C0 的第 3 实参
0x4DAE60  call 0x4900C0
0x4902C8  push [ebp+0x14]        ; → 0x48C850 的第 3 实参
0x4902CF  call 0x48C850
0x48D0A2  mov  esi,[esp+0x48]    ; = arg3 格（0x40 + 8，一个 push 之差）
0x48D152  mov  eax,[esi]         ; 记录 +0 = effect
0x48D158  mov  ecx,[eax]
0x48D15A  call [ecx+0x100]       ; 第 2 实参 = [edi+0x70]
```

### 3.2 H2：从 arg3 到 `[X+0x100]`

```
0x4DAE27  mov  eax,[ebp+0x144]   ; arg3 of 0x4DADD0
0x4DAE5B  push eax               ; → 0x4900C0 的第 4 实参
0x49033D  push [ebp+0x18]        ; → 0x48D210 的第 4 实参
0x490345  call 0x48D210
0x48D23B  mov  edi,[ebp+0x14]    ; = arg4
0x48DB2D  mov  eax,[edi]
0x48DB35  call [ecx+0x100]       ; 第 2 实参 = [esi+0x70]
```

两处 `0x4DADD0` 的帧不能用常规序言读：它的入口是
`push ebp; lea ebp,[esp-0x134]; sub esp,0x134`，所以 `[ebp+0x13C]` 才是 arg1、
`[ebp+0x140]` 是 arg2、`[ebp+0x144]` 是 arg3；函数以 `ret 0x20` 收尾（8 个实参）。
把 `0x4DADD0` 当成 `push ebp; mov ebp,esp` 去读会整体错位 0x134——本轮第一遍就是这么错的。

### 3.3 断点：谁给 `0x4DADD0` 送 arg2 / arg3

| 检查 | 结果 |
|---|---|
| `.text` 里的直接 `call`（按原始 `E8 rel32` 扫，不依赖解码） | **0 处** |
| `.text` 里的 `jmp`（`E9 rel32` 与 `EB rel8`） | **0 处** |
| 全镜像对该地址的 imm32 引用 | **只有 `0x5C0E98`**（虚表槽） |
| `call [reg+0x44]` 站点 | 22 处，压栈数最多 **5**，而 callee 要 **8** |
| 另一条直接调用 `0x4900C0` 的路径 | `0x4E7B02`，实参来自它自己的帧，是**另一个**提供者 |

结论：**记录的选择者未定位**。这不是"没有调用者"——虚表槽一定是被某处
`call [reg+0x44]` 调的；是**本镜像里找不到形态吻合的那一处**（也可能实参是用
`mov [esp+k]` 摊出来的，本轮的 push 计数不识别那种写法）。因此不能把
"记录 = creator 写过的那个实例"升成 PROVEN。

### 3.4 接收者的类：`PreviewLayer`

`0x5C0E54` 的 `vtable[-1]` 指向 `0x5C9A98`，COL 的 TypeDescriptor 在 `0x5E3E9C`，
名字是 **`.?AVPreviewLayer@@`**；这张表在 `0x49308D` 与 `0x4B5477` 两处被写进对象。
槽位：

| 槽 | 目标 | 实参 |
|---|---|---|
| `+0x20`（8） | `0x4900C0` | 9（`ret 0x24`） |
| `+0x44`（17） | `0x4DADD0` | 8（`ret 0x20`） |

类名是 PROVEN，但**"两个 Draw 的记录属于这个类的某个实例"没有证**——记录的来源仍是
那个没找到的调用点。这条只用来把 `this` 的身份说清楚（`+0x70` 是 `PreviewLayer` 的字段）。

---

## 4. 布局相容 ≠ 同一实例

### 4.1 四个偏移确实对齐

`0x492070` 以 `esi = edi+8` 为记录基址，写入：

| 记录偏移 | 内容 | 写入 | 读取 |
|---|---|---|---|
| `+0` | effect | `0x49211F` 的 `ppEffect` | 两个 Draw 的 `mov eax,[记录]` |
| `+4` | technique | `0x4921AF` | `0x4921B6` SetTechnique |
| `+8` | `g_Texture` token | `0x4921D2` | `0x49024A push [eax+8]` |
| `+0xC` | 第二个 token | `0x4921E4` | `0x490259 push [edi+0xC]` |

四处对得上，所以"**布局相容**"是 PROVEN。R50B 把这层证据写成"同一对象"，越了一级。

### 4.2 四个偏移之外还有字段

两个 Draw 还读了 `+0x18` / `+0x1C`（`0x48D0A8`、`0x48D2B6`、`0x48D2CD`），而 creator
**从不写**这两格。也就是说：四个偏移相同只说明前缀一致，**不构成类型同一**。这本身
就是"布局相容 ≠ 同一实例"的第二个理由。

### 4.3 两个 Draw 之间也不能合并

H1 消费 `0x4900C0` 的 arg3，H2 消费 arg4；两者的上游是两个不同的 load
（`0x4DAE21` / `0x4DAE27`）。要让它们指向同一条记录，需要额外证据（例如两格被同一
值写过），本轮没有找到，所以 `both_draws_use_the_same_record = UNKNOWN`。

### 4.4 creator 内有两个 `ppEffect` 槽

`0x492070` 的开头同时检查 `[edi+8]` 与 `[edi+0x28]`（`0x49209A` / `0x4920A3`），
两条创建路径分别写这两个槽：

```
0x49209E  lea esi,[edi+8]     ; 路径一
0x49211F  call D3DXCreateEffect   (ppEffect = esi)
0x49217A  lea eax,[edi+0x28]  ; 路径二
0x49218B  call D3DXCreateEffect   (ppEffect = edi+0x28)
```

所以连"这个 creator 只写一条记录"都不成立。路径二写出的 `edi+0x28` 后续被谁读，本轮没追。

---

## 5. 定名与 pass 语义各自依赖什么

### 5.1 `+0x100` 的方法定名

**CONDITIONAL**，依赖三条同时成立：

1. 一份 `ID3DXEffect` 的声明——本机没有（Windows Kits、DirectX SDK、mingw 全无
   `d3dx9effect.h`）；
2. 五槽实参剖面 3/2/1/1/1（25/29/9/30/30 个站点，无例外）；
3. `+0x100` 的第 2 实参在 29 个站点上都是小整数（`0x438B7C` 的 2、`0x48C7D9` 的 9）。

这三条证的是**协议一致**，不是名字。同槽号在 `IDirect3DDevice9` 上是
`GetClipStatus/GetTexture/SetTexture/GetTextureStageState/SetTextureStageState`
（1/3/3/4/4），实参个数不符，已否掉。

### 5.2 `+0x70` 作为 `BeginPass` 索引

**CONDITIONAL**，四段链：

| 段 | 内容 | 等级 |
|---|---|---|
| ① | 读的是 `[this+0x70]`（`0x48D154` / `0x48DB2F`） | PROVEN |
| ② | 这条 `push` 就是 `[X+0x100]` 的第 2 实参（`push eax` 在它之后，所以 effect 是 arg1、索引是 arg2） | PROVEN |
| ③ | `+0x100` 就是 `BeginPass` | CONDITIONAL（§5.1） |
| ④ | 第 2 实参就是 pass 索引 | CONDITIONAL（同上） |

`+0x70` 的结论只能取最弱一段：**"按索引激活一个 pass"这层语义随 ③④ 一起停在
CONDITIONAL**，不能因为 ①② 是 PROVEN 就往上抬。

---

## 6. BasicTech：三层事实

### 6.1 字面量在镜像里（PROVEN）

`0x5BD470` = `"BasicTech\0"`；整文件 ASCII 命中 **1** 次，UTF-16LE **0** 次。

### 6.2 有创建路径用它（PROVEN，但不唯一）

镜像里共 **8** 个 `D3DXCreateEffect` 调用点：

| create 点 | technique | 证据 |
|---|---|---|
| `0x437081` | **BasicTech** | `0x437089 push 0x5bd470` → `0x43709A` SetTechnique |
| `0x49211F` | **BasicTech** | 同一 creator，`0x4921A2 push 0x5bd470` → `0x4921B6` |
| `0x49218B` | **BasicTech** | 同上（第二个 `ppEffect` 槽） |
| `0x4C4A39` | **BasicTech** | `0x4C4A4C push 0x5bd470` → `0x4C4A54` |
| `0x4E1279` | **BasicTech** | `0x4E128C push 0x5bd470` → `0x4E1294` |
| `0x41641F` | Bilinear | `0x41643B push 0x5bd708` |
| `0x4D88D9` | PostProcess | `0x4D88EB push 0x5c09c8` |
| `0x4CD6BB` | — | 只返回 HRESULT |

即：**5 个 create 调用、4 个函数**取用 `BasicTech`。`SetTechnique`（`+0xE8`）全镜像
**11** 处：7 处直接压 `0x5bd470`，2 处用 `GetTechniqueByName` 得到的 token
（`0x43709A`、`0x4921B6`），1 处设 Bilinear（`0x416541`），1 处设 PostProcess
（`0x4D9CF1`）。

### 6.3 两个 Draw 用它（UNKNOWN）

两处断点，缺一不可：

1. **记录没接上**（§3.3）——不知道 Draw 读的是不是这个 creator 写的记录；
2. **当前 technique 不固定**——11 个 `SetTechnique` 站点没有一个被解析到具体对象；
   即使 creator 设过一次，之后也可能被改。

而且即使第 1 条补上，因为**5 个 create 调用共用同一个名字**，`BasicTech` 仍然不能
把这两个 Draw 与别的绘制区分开。R50B 的"这两个 Draw 的 technique 叫 BasicTech"因此
降为"创建路径层面成立，Draw 层面未知"。

---

## 7. 效果定义：实际查过的范围与"未定位"

### 7.1 搜索记录（照实列）

| 项 | 值 |
|---|---|
| 文件 | `AdvHD_CN.exe` |
| 字节范围 | 整个文件映像，**2,208,256 字节** |
| 编码 | ASCII、UTF-16LE |
| 关键词 | `technique`、`Technique`、`BlendEnable`、`AlphaBlendEnable`、`BeginPass` |
| 命中 | **0 / 0 / 0 / 0 / 0**（两种编码皆 0） |
| 对照词 | `BasicTech` 1、`g_Texture` 4、`g_texelSize` 2、`g_Color` 2（ASCII） |

### 7.2 结论改成"未定位"

零明文命中**不等于**镜像里没有效果定义：

- 编译后的效果块（二进制）不必带 `technique` 之类的源码关键词；
- `.arc` 资源档本轮仍未读；
- 运行时交给 `D3DXCreateEffect` 的块本身不在镜像里（`[[obj]+0x38]+4`，长度 `[[obj]+0x34`）。

所以本轮只声明：**在上述范围与形式下没有找到明文效果定义；位置未定位（UNLOCATED）**。
R50B 写的 `REJECTED`（"效果定义在镜像内"被否）超出了证据能支持的范围，撤回。

---

## 8. 两个 Draw 的混合状态

| 项 | `0x48D16D` | `0x48DB48` | 为什么还是未知 |
|---|---|---|---|
| 混合开关（27） | UNKNOWN | UNKNOWN | 所选 pass 不可见 |
| 源因子（19） | UNKNOWN | UNKNOWN | 同上（镜像内唯一写入 `0x4DC2CE` 不在此路径） |
| 目标因子（20） | UNKNOWN | UNKNOWN | 同上（`0x4DC2DB`） |
| 混合运算（171） | UNKNOWN | UNKNOWN | 同上 |
| 颜色公式 | UNDECIDABLE | UNDECIDABLE | 四项全未知 |

与 R50B 相比，**原因更靠前了一步**：不只是"pass 内容不在镜像里"，而是**连这两个 Draw
的 effect 是哪一个实例都没接上**。状态不可见的前提，是 effect 的身份也不可见。

---

## 9. 可用于 Runtime 记录的一句

> 两个首个 Draw 的记录都由 `PreviewLayer`（虚表 `0x5C0E54`，RTTI `.?AVPreviewLayer@@`）
> 的同一方法 `0x4DADD0` 的 arg2 / arg3 提供，逐跳原样传到 `*(arg)`；但送记录进来的调用点
> 在本镜像里找不到（无直接 call/jmp，唯一引用是虚表槽，22 处 `call [reg+0x44]` 都压不够
> 8 个实参），所以只能说**记录布局与 `D3DXCreateEffect` 写过的四个偏移相容**，不能说
> 是同一个实例。creator 本身还写两个 `ppEffect` 槽（`edi+8`、`edi+0x28`）。`BasicTech`
> 在镜像里有（1 处），5 个 create 调用、4 个函数共用它，但两个 Draw 是否用它仍未知。
> 效果定义在整文件 ASCII/UTF-16LE 下 5 个关键词零命中——**未定位，不是不存在**。

---

## 10. 自检与反例

`plan_r50c_check.py`：**179 项，0 失败**。规则集先跑正式表（0 违规），再跑 7 个反例；其中两条是本轮
要求必须能检出的：

- **仅凭记录布局便宣称两个 Draw 使用同一具体 effect 或 `BasicTech`**（三个变体：
  把 H1 的实例身份升成 PROVEN、把"两个 Draw 同一记录"升成 PROVEN、把"Draw 处用
  BasicTech"升成 PROVEN）；
- **仅凭关键词零命中便排除镜像内存在效果定义**（把 `location` 改成 `ABSENT`，或把
  `text_search_is_conclusive` 改成 True）。

另外三个反例沿用前轮：定名升 PROVEN、给某个 Draw 写死 pass 编号、把设备 vtable 说法留下。

---

## 11. 边界

- 仅原版离线静态：没有运行、没有抓帧、没有 hook，未读 `.arc`，未读 `d3dx9_43.dll` 方法体。
- 链路是**实参传递**级：每一跳都核对了指令与帧算术，但没有动态确认寄存器值。
- 实例身份**未证**，原因是记录选择者未定位；本轮没有因此下调布局结论。
- `PreviewLayer` 是 RTTI 里的类名，**不是**对 `0x4900C0` / `0x4DADD0` 语义的命名。
- `BasicTech` 的第三层（Draw 处）是 UNKNOWN，不是"否"。
- 效果定义是 UNLOCATED：搜索有界、可复现，但零命中不构成反证。

---

## 12. R50D 校正：`0x4900C0` 的两个记录槽各差一位

R50D 重核了 §3.1 / §3.2 的实参序号，本节记录更正（证据在 `rounds/r50d`）。

| 位置 | 本节原写法 | 更正 |
|---|---|---|
| §3.1 H1 | layer arg2（`0x4DAE21`）→ `0x4DAE5C` → 「`0x4900C0` 的 arg3」 | layer arg3（`0x4DAE27`）→ `0x4DAE5B` → arg4 → `0x4902C8` |
| §3.2 H2 | layer arg3（`0x4DAE27`）→ `0x4DAE5B` → 「`0x4900C0` 的 arg4」 | layer arg4（`0x4DAE15`/`0x4DAE33`）→ `0x4DAE56` → arg5 → `0x49033D` |

- **依据一**：`0x4900C0` 的序言是 `push ebp; mov ebp,esp`，所以 `[ebp+0x14]` 是第 4 个
  实参、`[ebp+0x18]` 是第 5 个；两处 `push` 的正是这两个位移。
- **依据二**：`0x4DAE60` 之前是 9 个连续压栈（`0x4DAE4C`–`0x4DAE5F`），`ebx`（layer arg2）
  落在 arg3、`eax`（layer arg3）落在 arg4；H1 读的是后者。
- **影响一**：直接边上两个 Draw 的记录是 layer arg3 / layer arg4，不是 arg2 / arg3。
  分级不变（仍是逐跳 PROVEN），变的是「哪个 layer 实参」。
- **影响二**：R48 用的记录（`0x490219` 的 `[ebp+0x14]`、`0x49024A` 的 `+8` token）与 H1
  读的是同一个 `arg4`，所以 §4 的布局结论不受影响。
- **另一件事**：同一条绘制代码还有第二个入边——effect 22 在 `0x519767` 的
  `call [eax+0x20]`。那条边上两个槽装的是 `*[scene]+8` 与 `0x46E910` 的第 2 个实参，
  所以 §1 的「两个 Draw 的记录是 `PreviewLayer` 方法的第 2 / 3 个实参」只对直接边成立。

不受影响：记录布局相容、实例身份 CONDITIONAL、五槽角色、索引值 UNKNOWN、效果定义
UNLOCATED、两个 Draw 的混合状态 UNKNOWN。
