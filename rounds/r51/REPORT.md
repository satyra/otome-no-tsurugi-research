# R51 H1 记录绑定：`[scene]+8` → `0x492070` → `Effect.arc/bltBasic.fx`；pass 状态止于两处断点

- 基线：`b883ba4`（R50E 验收通过）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256
  `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 证据：`rounds/r51/fixtures/R51-BIND-20261129T093000Z.json`，sha256
  `9099bbccb9c8d0d156d133115a5dbb653b88c3c23039efee81487ce6fc762f13`（7,870 字节），
  `r51_bind.py` **78** 条断言全过后才写 JSON。
- 性质：**仅原版离线静态逆向**。映射 PE、解码 `.text`、读导入表；只读解析 `Effect.arc`
  的索引与一个条目、一个 FXO 头。未启动、未附加、未注入，未 hook，未把任何资源写盘。

---

## 1. 结论先说

| # | 问题 | 答案 | 一句话 |
|---|---|---|---|
| 1 | H1 的记录能否绑定到具体 creator | **能** | `[scene]+0` 就是 `0x492070` 的 `this`：场景构造时写 `0x4927C1`，值来自 `0x5E466C`，而 `S = new(0x50)` 在 `0x49279B`、由 `0x491F90` 初始化并在 `0x49202A` 调 creator |
| 2 | 效果定义定位到了哪里 | **`Effect.arc` 条目 27 `bltBasic.fx`** | 归档偏移 `0x1E17A`，43,016 字节，FXO `0xFEFF0901`，technique `BasicTech`，20 个 pass 名 `P0`–`P19` |
| 3 | 现有证据能否确定 H1 所选 pass 的混合开关 / 源因子 / 目标因子 / 运算 | **不能** | 两处断点：pass 索引 `[layer+0x70]` 运行时值 UNKNOWN；FXO 的 pass 状态块编码未解出 |

| 分级 | 内容 |
|---|---|
| **PROVEN** | H1 的记录基址 = creator 的 `this`（`[0x5E4648]+0` = S，唯一写入点 `0x4927C1`） |
| **PROVEN** | 记录首 dword（`S+8`）由 `0x49211F` 的 `D3DXCreateEffect` 的 `ppEffect` 写入 |
| **PROVEN** | H1 用的是 `+8`（`bltBasic.fx`）而不是 `+0x28`（`bltPremultiplied.fx`） |
| **PROVEN** | `Effect.arc` 里 `bltBasic.fx` 的条目偏移、长度、sha256（字节可复核） |
| **PROVEN** | technique 句柄来自 `0x4921AA` 的 `GetTechniqueByName("BasicTech")`，存 `S+0xC` |
| **CONDITIONAL** | `BasicTech` 是**当前** technique（`0x4921B6` 的 `+0xE8` 按形状读作 SetTechnique，无本机声明） |
| **CONDITIONAL** | 归档条目就是喂给 `D3DXCreateEffect` 的那段字节（名字与长度对得上，加载器 `0x4068B0` 体未反） |
| **UNKNOWN** | H1 的 pass 索引值（`[layer+0x70]`） |
| **UNDETERMINED** | 该 pass 的 `ALPHABLENDENABLE` / `SRCBLEND` / `DESTBLEND` / `BLENDOP` |
| **UNKNOWN** | H2 记录身份（沿用 R50E，未改） |

---

## 2. 范围与复用

路径不变：**mode 2、`t < 0.5`、首笔请求 `0x519767` 进入 `0x4900C0`**，首个 `DrawPrimitive`
`0x48D16D`（helper `0x48C850`）。本轮只回答 H1。

| 输入 | 用途 |
|---|---|
| R50D / R50E | `[scene]+8` 这条四跳链、H2 的分级（原样保留） |
| R50A §6 | `ppEffect = edi+8`、`0x49211F` 是 `D3DXCreateEffect`（本轮补上**基址是谁**） |
| R40 / R39 | `[this+0x70]` 的读取点与初值（本轮只引，不重推） |
| R48 | `[a4+8]` 是 `g_Texture` 的 token（与 `S+0x10` 吻合） |

本轮**新增**：场景构造里 `[scene]` 的写入点、单例 S 的分配/初始化、两个 `ppEffect` 槽的
区分、`Effect.arc` 索引与条目的定位、FXO 头与 pass 名列表。

---

## 3. 七步绑定链

```
[0x5E4648] = scene            new(0x558) @0x46D7CD → ctor 0x4922A0 → 存 @0x46D7F1
   scene+0 = S                @0x4927C1 ← eax = [0x5E466C]
   S = new(0x50)              @0x49279B（ctor 内按需）
   0x491F90(this=S, device)   @0x4927B1
     0x49202A call 0x492070   this 仍是 S
        0x49211F D3DXCreateEffect(..., ppEffect = S+8)
H1:  *([0x5E4648]) + 8        @0x495697 → 0x49569C → 0x49569F → 0x4956BD
```

逐条指令（全部由生成器断言，任一不符即失败）：

| # | 地址 | 指令 | 作用 |
|---|---|---|---|
| 1 | `0x46EAF5` | `mov ecx, dword ptr [0x5e4648]` | dispatcher 的 `this` = 场景 |
| 2 | `0x46EB02` | `call 0x4941b0` | 进入 dispatcher |
| 3 | `0x4941F3` | `mov dword ptr [ebp - 0x78], esi` | 场景存进 `-0x78` |
| 4 | `0x495697` | `mov eax, dword ptr [esi]` | `eax = [scene] = S` |
| 5 | `0x49569C` | `add eax, 8` | `eax = S+8`（跳过 `S+4`，另见 `0x495699`） |
| 6 | `0x49569F` | `mov dword ptr [ebp - 0xb0], eax` | 记录落栈槽 |
| 7 | `0x4956BD` | `push dword ptr [ebp - 0xb0]` | 作为第 5 个 push（arg3） |
| 8 | `0x4902C8` | `push dword ptr [ebp + 0x14]` | `0x4900C0` 的 arg4 → H1 的第 3 实参 |
| 9 | `0x48D152` | `mov eax, dword ptr [esi]` | H1 解引用记录 → effect |
| 10 | `0x48D15A` | `call dword ptr [ecx + 0x100]` | 在这个 effect 上开 pass |

反方向（创建侧）：

| # | 地址 | 指令 | 作用 |
|---|---|---|---|
| 11 | `0x46D7CD` | `push 0x558` + `0x46D7D2 call 0x52d288` | 分配场景（1368 字节） |
| 12 | `0x46D7E6` / `0x46D7EC` | `mov ecx, eax` / `call 0x4922a0` | 构造（`ret 4` @`0x4927E4`） |
| 13 | `0x46D7F1` | `mov dword ptr [0x5e4648], eax` | 场景单例落地 |
| 14 | `0x4922E1` | `mov dword ptr [ecx], 0` | 构造时 `scene+0` 清零（R50E 的观察点） |
| 15 | `0x492788` | `mov eax, dword ptr [0x5e466c]` | 读共享单例 |
| 16 | `0x49279B` | `push 0x50` + `call 0x52d288` | 分配 S（80 字节） |
| 17 | `0x4927B1` | `call 0x491f90` | 初始化 S（`this` = S，arg = device） |
| 18 | `0x4927B6` | `mov dword ptr [0x5e466c], eax` | 存回全局 |
| 19 | `0x4927C1` | `mov dword ptr [edi], eax` | **`scene+0 = S`（唯一写入点）** |
| 20 | `0x491FA6` / `0x491FDE` | `mov esi, ecx` / `mov [esi+8], 0` | 初始化前先把 `S+8` 清零 |
| 21 | `0x492028` / `0x49202A` | `mov ecx, esi` / `call 0x492070` | 原样把 `this` 转发给 creator |
| 22 | `0x492035` | `mov dword ptr [esi], 1` | 成功后写 ready 标志（`S+0`） |
| 23 | `0x49209E` | `lea esi, [edi + 8]` | `ppEffect = S+8` |
| 24 | `0x4920D8` / `0x4920D3` | `push 0x5bd52c` / `push 0x5c002c` | `"Effect.arc"` / `"bltBasic.fx"`（UTF-16） |
| 25 | `0x4920E6` | `call 0x4cb740` | 资源封装：`+0x34` 长度、`+0x38→+4` 数据指针 |
| 26 | `0x49211F` | `call dword ptr [0x5a4984]` | `d3dx9_43.dll!D3DXCreateEffect` |

**基址核对**：第 4 步的 `[esi]` 与第 23 步的 `edi` 是同一个对象——第 19 步把 S 写进
`scene+0`，第 4 步从 `scene+0` 读回；中间没有第二个写入点。这是一条**闭合**的环，不是
「布局相容」的猜测：

- 写侧：`0x4927C1` 是唯一把值写进 `[scene]` 的指令（`edi` 从 `0x4925B1` 起一直是 `this`）；
- 读侧：`0x495697` 读的就是 `[scene]`；
- 语义侧：H1 把 `*(记录)` 当 effect 用（`0x48D152` → `0x48D15A` 的 `+0x100`），
  所以 `[scene]` 只能是「首 dword 为 ID3DXEffect* 的块」，与 `S+8` 唯一吻合。

---

## 4. 创建器两个 `ppEffect` 槽的对照

`0x492070` 在同一个 `this` 上建两个 effect：

| 槽 | 创建点 | 条目 | 技术名 | 读法 |
|---|---|---|---|---|
| `S+8` | `0x49211F`（`lea esi,[edi+8]` @`0x49209E`） | `Effect.arc:bltBasic.fx` | `BasicTech`（`0x4921A2` → `0x4921AF` 存 `S+0xC`） | **H1 用的是这个** |
| `S+0x28` | `0x49218B`（`lea eax,[edi+0x28]` @`0x49217A`） | `Effect.arc:bltPremultiplied.fx` | 同一次循环第二轮的 `BasicTech` 句柄 | 不是 H1 的记录 |

两者都由 `0x492070` 开头的 `cmp [edi+8],0` / `cmp [edi+0x28],0` 守卫（`0x49209A` / `0x4920A3`）：
任一非空即直接返回——所以这两个槽是**同一种资源的两份**，不是「一个 effect 一个别的什么」。
H1 的 `+8` 一步落在第一条上，`+0x28` 与它无关。

`0x492070` 的字段布局（相对 `S`，`esi = S+8`）：

| 偏移 | 内容 | 写入点 |
|---|---|---|
| `+8` | effect A（`bltBasic.fx`） | `0x49211F` |
| `+0xC` | technique（`BasicTech`） | `0x4921AF` |
| `+0x10` | `g_Texture` token | `0x4921D2` |
| `+0x14` | `g_texelSize` token | `0x4921E4` |
| `+0x18` | `g_Color` token | `0x4921F6` |
| `+0x1C` | `g_world` token | `0x492208` |
| `+0x28` | effect B（`bltPremultiplied.fx`） | `0x49218B` |

（上表偏移都以 `S` 为基；R50A §6 的 `+4`/`+8` 是以 `S+8` 为基，两者差 8。）

---

## 5. 效果定义：`Effect.arc` 条目 27

### 5.1 归档结构（只读解析）

`Effect.arc` 225,206 字节，sha256 `65c988002dfb79ac0a8f1f92cfd90ed9ace82ef0bcf3be66fca502e3b0a9c6ca`。

```
0x00  u32 count = 33
0x04  u32 index_bytes = 0x556
0x08  记录[0]：u32 size, u32 offset, UTF-16 name + NUL
      …
0x55E 数据区起点（= 0x08 + 0x556）；条目 offset 均相对此点
```

33 条记录首尾相接、无空洞（生成器逐对断言 `offset_k + size_k == offset_{k+1}`）。

### 5.2 条目指纹

| 项 | 值 |
|---|---|
| 索引 | 27 |
| 名称 | `bltBasic.fx` |
| 归档内绝对偏移 | `0x1E17A`（123,258） |
| 长度 | 43,016 |
| sha256 | `e3e856355343fefcba26017735e2f6bb362084ad8b8286c000ac5536441b3521` |
| 头 4 字节 | `01 09 FF FE` = FXO `0xFEFF0901` |
| 后继条目 | `bltFilter.fx` 正好从 `0x1E17A + 43016 = 0x28982` 开始 |

### 5.3 FXO 头与 technique

- 头第 2 个 dword = `0x1484`，减 4 得 technique 名字符串偏移 `0x1480`；该处即 `"BasicTech"`。
  同一个规律在 `basic3D.fx`（`0x434` → `0x430`）上复现，不是巧合。
- technique 名之前有 20 个 pass 名 `P0`–`P19`（`0x7F0`…`0x1478`），名字前各有
  `len+1` 的 dword；最后一个 `P19` 的名字紧接 `0x0A`（`"BasicTech"` 的长度）与名字本体。
- 参数名与创建器的取用一致：`g_Texture`、`g_texelSize`、`g_Color`、`g_world`
  （另有 `g_textureSize`、`g_viewing`、`g_projection` 等）。

### 5.4 传输分级

`0x4920F8` 取 `[r+0x38]`，`0x4920FF` 再取 `[+4]` 作 `pSrcData`；`0x49211A` 压 `[r+0x34]`
作 `SrcDataLen`。`r` 由 `0x4CB740(new(0x3C), "Effect.arc", "bltBasic.fx", 0, 0)` 得到。

名字与长度都对得上，但 `0x4CB740` 内部转发到的加载器 `0x4068B0`（`0xAD8` 栈帧）本轮没有反，
所以「归档条目就是喂给 D3DX 的那段字节」记 **CONDITIONAL**，不写 PROVEN。

---

## 6. technique 与 `+0x70`

- `0x4921A2 push 0x5BD470`（`"BasicTech"`）→ `0x4921AA call [eax+0x34]`（按形状是
  `GetTechniqueByName`）→ `0x4921AF mov [esi+4], eax`（`S+0xC`）→ `0x4921B6` 把句柄交给
  `[edx+0xE8]`（effect 作 `this`）。
- 「`+0xE8` 是 `SetTechnique`」是**按形状**的命名（句柄作第 1 实参、effect 作 `this`），
  本机没有可读的 `d3dx9effect.h`，与 R50A 对 `0xFC`/`0x100`/`0x104`/`0x108`/`0x10C` 的
  命名同级，记 CONDITIONAL。所以「`BasicTech` 是 H1 画之前的当前 technique」也是 CONDITIONAL：
  `0x48D14C` 的 `+0xFC`（Begin）与 `0x48D15A` 的 `+0x100`（BeginPass）作用在「当前 technique」上。

**pass 索引**：H1 在 `0x48D154` 压 `[edi+0x70]`（`edi` = helper 的 `this`，即层对象；
R50B 已把归属订正到 caller this）。这个字段：

- 构造路径初值 = 1（R39）；
- 同族代码里与 2、7 比较（R40：`0x48C97D`、`0x48D348`、`0x48DA22`）；
- 本轮没有为「这次 Draw 之前的写入」找到可证的点，R40 已记「运行时值未知」。

所以 **pass 索引值 UNKNOWN**。这是第一处断点。

---

## 7. 混合状态：两处断点

要回答「H1 所选 pass 的混合开关 / 源因子 / 目标因子 / 运算」，需要同时拿到
「pass 索引」和「该 pass 的状态块」。两处都缺：

1. **索引**：`[layer+0x70]` 运行时值未知（§6）。
2. **状态块编码**：本轮试了两种最直接的编码，都不成立——
   - 打包 dword（`state | value<<16`，如 `ALPHABLENDENABLE(27)=1`、`SRCBLEND(19)=5`、
     `DESTBLEND(20)=6`、`BLENDOP(171)=1`）：全 blob 0 命中；
   - 紧邻的 `state,value` dword 对：也未出现。
   FXO 的 pass 状态块用的是别的编码，本轮没有解出。

因此四项分别记：

- `ALPHABLENDENABLE` —— **UNDETERMINED**
- `SRCBLEND` —— **UNDETERMINED**
- `DESTBLEND` —— **UNDETERMINED**
- `BLENDOP` —— **UNDETERMINED**

不按「推测值」写。**`BasicTech` 不因此归给这个 Draw 的混合状态**：能归给 Draw 的只有
「这个 effect、这个 technique 句柄」；pass 内的状态没有证据。

---

## 8. 对既有结论的三处校正

| 位置 | 原写法 | 本轮 |
|---|---|---|
| R50A §8 / §12 | 效果源码「运行时从资源块交给 `D3DXCreateEffect`，镜像内没有」 | 资源块定位到 `Effect.arc` 条目 27 `bltBasic.fx`，并给出偏移/长度/sha256；「镜像内没有」应改为「exe 内没有，归档内有编译后的 FXO」 |
| R50A §6 | `ppEffect = edi+8` 证明「记录首 dword 是 D3DX 返回的 effect」 | 补上基址：`edi = [scene] = S`，而 H1 的 `*([scene])+8` 正是同一个 `S+8`；`S+0x28` 是第二个 effect（`bltPremultiplied.fx`） |
| R50E §4.3 / §8 | `[scene+0]` 的写入者未定位 | 写入者是场景构造函数本身：`0x4927C1`，值来自 `0x5E466C`（`S`） |

H2 的分级**原样保留**：记录 = `[ebp-0x80]` = `0x4941B0` arg3 = `0x46E910` arg2，
身份 UNKNOWN、入边 CONDITIONAL。本轮没有对 H2 做新的绑定尝试。

---

## 9. Runtime 一句

> H1 的记录可以绑定到具体创建器：`[0x5E4648]+0` 是场景构造时写入的共享单例 S
> （`0x4927C1`，值来自 `0x5E466C`；S = `new(0x50)` @`0x49279B`），`0x491F90(this=S)` 在
> `0x49202A` 调 `0x492070`，后者在 `0x49211F` 以 `ppEffect = S+8` 调 `D3DXCreateEffect`，
> 源是 `Effect.arc` 的 `bltBasic.fx`（条目 27，偏移 `0x1E17A`，43,016 字节，sha256
> `e3e85635…`）。H1 的 `*([0x5E4648])+8` 正是该槽，所以记录首 dword 就是这次的 effect；
> technique 句柄来自 `0x4921AA` 的 `GetTechniqueByName("BasicTech")`，在 `0x4921B6` 交给
> `+0xE8`。但 H1 的 pass 索引是 `[layer+0x70]`（`0x48D154`），运行时值 UNKNOWN，FXO 的
> pass 状态块编码也未解出，因此混合开关、源因子、目标因子、运算均 UNDETERMINED。

---

## 10. 自检与反例

- 生成器 `r51_bind.py`：**78 条断言，0 失败**（PE 映射、33 条归档记录、条目指纹、FXO 头、
  pass 名、26 个指令文本、导入表、UTF-16 字符串）。两次重跑输出逐字节相同。
- 文档自检 `plan_r51_check.py`：见 §10.2 的计数；正式表必须 0 违规，再跑 8 个反例。

### 10.1 八个反例

| # | 反例 | 期望命中 |
|---|---|---|
| 1 | 把记录基址改成 `S+0x28`（用第二个 `ppEffect`） | `uses_the_second_ppeffect_for_h1` |
| 2 | 说 H1 的基址与 creator 的 `this` 不是同一个对象 | `breaks_the_base_identity` |
| 3 | 把 pass 状态写成已确定（例如 `SRCBLEND=SRCALPHA`） | `claims_the_pass_state_is_determined` |
| 4 | 给 `[layer+0x70]` 写一个具体值 | `fixes_the_pass_index_value` |
| 5 | 把归档条目的传输写成 PROVEN | `claims_the_transport_is_byte_proven` |
| 6 | 把 `+0xE8` 直接写成 `SetTechnique`（不带 CONDITIONAL） | `names_the_slot_unconditionally` |
| 7 | 改掉 H2 的身份分级 | `drops_the_h2_grading` |
| 8 | 把 `BasicTech` 归给 Draw 却不接 `0x4921AA`/`0x4921AF`/`0x4921B6` | `basistech_without_the_technique_link` |

反例都在内存副本上做（不动磁盘 fixture），每个只能命中自己那条规则。

### 10.2 计数

`plan_r51_check.py`：**35 项，0 失败**。这个数字由脚本自己核对——报告里写死的条数必须等于
脚本实际跑出的条数，写错会报 `report_states_the_real_count`。

---

## 11. 边界

- 仅原版离线静态：没有运行、没有抓帧、没有 hook；`Effect.arc` 只读解析索引 + 一个条目 +
  一个 FXO 头，未把资源落盘。
- 「归档条目就是喂给 D3DX 的字节」是 CONDITIONAL：加载器 `0x4068B0` 体未反。
- `+0xE8` / `+0x34`（GetTechniqueByName）等槽名是形状命名，无本机声明。
- `S+4` 的用途未定（`0x495699` 取它作第 7 个实参），本轮不展开。
- `[layer+0x70]` 的写入者未穷举；只确认「本轮没有找到这次 Draw 之前的可证写入」。
- FXO 的 pass 状态块未解出；本轮只排除了两种编码，不构成「没有状态」的证明。
- H2、`pc36334` 当帧是否执行 effect 22（R45B）都沿用既有分级。
