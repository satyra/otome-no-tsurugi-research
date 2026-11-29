# R50B 接口定名、索引值与效果定义：三处都停在同一条边界上

- 基线：`4b7471d`（R50A 验收通过）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 证据：`rounds/r50b/fixtures/R50B-INTERFACE-PASS-20261129T011500Z.json`，sha256
  `87dfc21fef7332ad6166c0f5ad0b8c7a9c8e79beaa6bf94062a0727c8489f55d`（12,823 字节），
  `r50b_interface_pass.py` **80** 条断言全过后才写 JSON、重跑两次逐字节相同。
- 性质：**仅原版离线静态逆向**。只映射 PE、解码 `.text`、按字节搜索该文件；未启动、附加或注入
  商业原版，未读游戏资源档。

---

## 1. 结论先说

**三件事都往前挪了一点，但没有一件能跨过同一条边界：效果定义的字节不在镜像里。**

1. **两条来源分开了**。两个 Draw 的接收者 `X` 与 `+0x70` 字段值的提供者是**两个不同对象**：
   `X` 来自 `*(某个记录)`，`+0x70` 来自**两个 helper 自己的 `this`**（也就是 `0x4900C0` 的 `this`）。
   本轮顺带纠正 R50A 的一处：H1 的 `+0x70` **不是**第 4 实参，是 `this`——`edi` 在
   `0x48C968` 已被 reload 覆盖，R50 §4 原来的写法是对的。
2. **绑定分了两级**。H1 的 `X` 能证到「就是 `D3DXCreateEffect` 返回的那个对象」（PROVEN，靠四个字段
   偏移同一）；H2 的 `X` 只能到「同一套槽位、同一组实参形状」（CONDITIONAL），因为那条记录在
   `0x4900C0` 里从未被解引用。
3. **接口定名统一保留 CONDITIONAL**。本机没有可核验的 `d3dx9effect.h`（Windows SDK / DirectX SDK /
   mingw 全无），所以按用户要求：`BeginPass` 定名与「第二个实参是 pass 索引」都停在调用形状相容。
   但本轮**否掉了一个竞争假设**：这五个槽号在 `IDirect3DDevice9` 上是
   `GetClipStatus/GetTexture/SetTexture/GetTextureStageState/SetTextureStageState`（实参 1/3/3/4/4），
   而实测是 3/2/1/1/1——不可能是设备 vtable。
4. **索引值两个 Draw 都 UNKNOWN**。`0x438B7C` 的字面量 2、`0x48C7D9` 的字面量 9 都属于各自调用点，
   前者在 `0x438B60` 的括号里，后者在 `0x48C070..0x48C849` 这个 sibling 里（**不是** H1 内，
   R50A §7.1 把它记成「H1 内」是错的）。所以措辞改为「**所选 pass** 配了哪些状态」。
5. **效果定义没定位到**，但拿到了 technique 名：`BasicTech`。断点在创建点：
   源码字节由 `[[obj]+0x38]+4`（长度 `[[obj]+0x34`）在运行时传入，镜像里 `technique` /
   `BlendEnable` / `AlphaBlendEnable` 在 ASCII 与 UTF-16LE 两种形式下**都是 0 命中**。

| 分级 | 内容 |
|---|---|
| **PROVEN** | 两个 Draw 的 `+0x70` 都读自 helper 自己的 `this`；两处 this 都是 `0x4900C0` 的 this |
| **PROVEN** | H1 的 `X` 与 `D3DXCreateEffect` 的 `ppEffect` 同一对象（四字段偏移一致） |
| **PROVEN** | technique 名 `BasicTech`、参数名 `g_Texture` / `g_texelSize` / `g_Color` 在镜像内 |
| **CONDITIONAL** | H2 的 `X` 与同一 creator 同一对象的绑定（只有形状证据） |
| **CONDITIONAL** | 五槽 = Begin / BeginPass / CommitChanges / EndPass / End（无本机声明） |
| **CONDITIONAL** | `+0x100` 的第 2 实参是 pass 索引（形状已证，语义随定名） |
| **REJECTED** | 五槽是设备 vtable 的 63–67 号（实参个数不符） |
| **REJECTED** | 效果定义在镜像内（搜索 0 命中） |
| **UNKNOWN** | 两个 Draw 各自的索引值；所选 pass 配的混合开关 / 源因子 / 目标因子 / 运算 |
| **UNDECIDABLE** | 颜色合成公式 |

---

## 2. 范围与复用

路径不变：**mode 2、`t < 0.5`、首笔请求 `0x519767` 进入 `0x4900C0`**，两个首个 `DrawPrimitive`：
`0x48D16D`（helper `0x48C850`）与 `0x48DB48`（helper `0x48D210`）。

| 复用 | 用途 | 本轮动作 |
|---|---|---|
| R38 / R40 | `+0x70` 是对象字段、`this` 在 edi/esi、与 2/7 比较 | **重核栈帧**，补 cookie 锚点 |
| R48 | `[a4+8]` 是 `g_Texture` 的 token、`+0xD0` 收 (token, texture) | 用它反推记录布局 |
| R50 / R50A | 18 处普查、五槽角色、`+0x70` 传参 | 沿用，**本次不重开范围问题** |
| R50A | `H1 的 +0x70 来自第 4 实参` | **纠正**（§3.3） |

---

## 3. 两个 Draw 的两条来源

### 3.1 对照表

| 项 | `0x48D16D`（helper `0x48C850`） | `0x48DB48`（helper `0x48D210`） |
|---|---|---|
| 二级调用 | `0x48D15A` `call [ecx+0x100]` | `0x48DB35` `call [ecx+0x100]` |
| 接收者 `X` | `*(arg3)` | `*(arg4)` |
| 实参来自 | `0x4900C0` 的 `[ebp+0x14]`（`0x4902C8` 压栈） | `0x4900C0` 的 `[ebp+0x18]`（`0x49033D` 压栈） |
| 取 `X` 的三步 | `0x48D0A2 mov esi,[esp+0x48]` → `0x48D152 mov eax,[esi]` → `0x48D158 mov ecx,[eax]` | `0x48D23B mov edi,[ebp+0x14]` → `0x48DB2D mov eax,[edi]` → `0x48DB33 mov ecx,[eax]` |
| `+0x70` 提供者 | **helper 自己的 `this`**（入口 `ecx`） | **helper 自己的 `this`**（入口 `ecx`） |
| `this` 是谁 | `0x4900C0` 的 `this`（`0x4902BC mov ecx,ebx`） | `0x4900C0` 的 `this`（`0x490327 mov ecx,ebx`） |
| 字段读 | `0x48D154 push [edi+0x70]` | `0x48DB2F push [esi+0x70]` |
| `edi`/`esi` 从哪来 | `0x48C968` / `0x48D0B4` reload `[esp+0x34]`，格 `U+0x2C` | `0x48D322 mov esi,[esp+0x2c]`，格 `U+0x24` |

**一句话**：两个 Draw 的 `X` 来自被传进来的记录，`+0x70` 来自调用者自己；这两条链在同一个
`call [ecx+0x100]` 处汇合，但**上游是两套完全不同的对象**。

### 3.2 H2 的锚点：一写一读

`0x48D245 mov [esp+0x2c],ecx` 是 H2 全函数**唯一**一处写该位移，`0x48D322 mov esi,[esp+0x2c]`
是**唯一**一处把它读进寄存器——所以 `esi == this`，`[esi+0x70]` 就是 `[this+0x70]`。这一条 R40 做过，
本轮把「唯一」两侧都数了一遍（各 1 处）。

### 3.3 H1 的锚点：cookie 槽 + 唯一位移

H1 里位移 `0x34` 有**两处写**，落在两个不同的格：

```
0x48C86D  mov dword ptr [esp + 0x34], eax   ; esp = 帧顶，写 U+0x34，eax = [ebp+8]（arg1）
0x48C88C  mov dword ptr [esp + 0x34], ecx   ; esp = 帧顶-8，写 U+0x2C，ecx = this
```

要判定 reload 读哪一格，需要知道 reload 那一刻的 esp。三条锚点把它钉死：

1. **唯一位移锚**：`0x48C885 mov [esp+0x4c],eax` 是位移 `0x4c` 的唯一写（arg6 溢出格，
   `esp = 帧顶-8`）；`0x48C926 cmp [esp+0x4c],0` 是它唯一的读。两处位移相同⇒同一格⇒esp 相同。
2. **栈不动**：`0x48C926` 到 `0x48C968` 之间**没有任何 push/pop/add esp**（逐条枚举，0 条）。
   所以 reload `0x48C968 mov edi,[esp+0x34]` 的 esp 与 `0x48C926` 相同 ⇒ 读到 `U+0x2C`，
   即 `0x48C88C` 溢出的 **this**。
3. **cookie 锚**：`0x48C863` 把 cookie 写到 `U+0xFC`（`esp = 帧顶`），收尾 `0x48D1F9`
   用位移 `0x104` 把它读回——`0x104 - 0xFC = 8`，正好等于函数体里两处未弹出的保存
   （`push esi` / `push edi`）。这说明**函数体里 esp 恒为帧顶-8**：全函数 111 处 `push`、3 处 `pop`、
   38 处 `call`，参数都由 callee 弹掉。

`0x48D0B4` 的第二次 reload 同理：`0x48D0A1` push 一个实参、`0x48D0A2` 以位移 `0x48`（= `0x40+8`）
读回 arg3 格，`0x48D0A8`/`0x48D0AD` 再 push 两个实参、`0x48D0AE` 调用后 esp 回到帧顶-8，
`0x48D0B4` 的 `[esp+0x34]` 仍是 `U+0x2C`。

> 结论：H1 的 `edi` 在 `0x48C968` 之后等于 `this`；prologue 里 `0x48C882 mov edi,[ebp+0x14]`
> （第 4 实参）在字段被读之前就已经死了。**R50A 把这一处记成「第 4 实参」是错的。**

---

## 4. `X` 与 `D3DXCreateEffect` 的绑定

创建函数 `0x492070`（直接调用者 `0x49202A`、`0x493718`）做的事：

```
0x492098  mov edi,ecx                     ; 对象
0x49209E  lea esi,[edi+8]                 ; esi = &obj->field8 = ppEffect
0x49209A  cmp [edi+8],0                   ; 已创建就跳过
0x4920F8  mov ecx,[eax+0x38] / [ecx+4]    ; 源码块 = *(*([obj+0x38])+4)
0x49211A  push dword ptr [eax+0x34]       ; 长度
0x49211F  call dword ptr [0x5a4984]       ; D3DXCreateEffect，9 个实参，ppEffect = esi
0x4921A2  push 0x5bd470                   ; "BasicTech"
0x4921AA  call [eax+0x34]                 ; 取 technique
0x4921AF  mov [esi+4],eax                 ; 记录+4 = technique
0x4921B6  call [edx+0xe8]                 ; SetTechnique
0x4921C8  call [eax+0x24]  "g_Texture"    ; 记录+8 = token
0x4921D2  mov [esi+8],eax
0x4921DA  call [eax+0x24]  "g_texelSize"  ; 记录+0xC = token
0x4921E4  mov [esi+0xc],eax
0x4921E7  call [eax+0x24]  "g_Color"
```

由于 `esi = edi+8`，记录基址就是 `edi+8`，布局为：

| 记录偏移 | 内容 | 写入点 | 谁读 |
|---|---|---|---|
| `+0` | effect 指针 | `0x49211F` 的 `ppEffect` | 两个 Draw（`mov eax,[record]`） |
| `+4` | technique | `0x4921AF` | `0x4921B6` SetTechnique |
| `+8` | `g_Texture` token | `0x4921D2` | `0x49024A push [eax+8]` |
| `+0xC` | 第二个 token | `0x4921E4` | `0x490259 push [edi+0xc]` |

- **H1（PROVEN）**：H1 的接收者是 `0x4900C0` 的 `[ebp+0x14]`，同一表达式在 `0x49024A` / `0x490259`
  被读 `+8` / `+0xC` 当 token 用——这正是 creator 写 token 的两个偏移。四个字段同一，故其 `+0`
  就是 creator 写入的 effect。这是**布局级**证明：没有把 `0x4900C0` 的实参追到 creator 的
  `this+8`，指针等价本身未证。
- **H2（CONDITIONAL）**：第二条记录（`[ebp+0x18]`）在 `0x4900C0` 内**从未被解引用**，只被压栈
  传下去；H2 自己读 `[record]`、`record+0x18`、`record+0x1c`。所以只能靠「同一套槽位 + 同一组实参
  形状」推定，没有任何偏移同一可核。

---

## 5. 接口定名：能到哪、到不了哪

### 5.1 本机没有可核验的声明

| 查过的地方 | 结果 |
|---|---|
| `C:/Program Files (x86)/Windows Kits/10/Include` | 目录不存在 |
| `C:/Program Files (x86)/Microsoft DirectX SDK*` | 不存在 |
| `C:/msys64`、`D:/msys64`、`D:/app` | 无 `d3dx9*.h` |
| 全机 `find -iname d3dx9effect.h` | 0 命中 |

所以「按 32 位虚表布局计入继承方法、列出槽位与签名」这一步**无法做**——没有声明可对。
按 R50A 同一标准，`BeginPass` 定名与「第二个实参是 pass 索引」统一保留 **CONDITIONAL**。

### 5.2 用法证据（可以核的部分）

| 槽 | 站点数 | 实参个数 | 头几个实参 | 形状 |
|---|---|---|---|---|
| `+0xFC` | 25 | 3 | `(obj, 0, 0)` | 开括号，pass 计数传 NULL |
| `+0x100` | 29 | 2 | `(obj, 小整数)` | 按索引激活 |
| `+0x104` | 9 | 1 | `(obj)` | 无实参，紧跟在参数写入之后 |
| `+0x108` | 30 | 1 | `(obj)` | 无实参，关 pass |
| `+0x10C` | 30 | 1 | `(obj)` | 无实参，关括号 |

实参个数在 25–30 个独立站点上一律 3/2/1/1/1，没有任何例外——这比单个函数里的形状强得多，
但它证的是**协议一致**，不是**方法名**。

### 5.3 竞争假设：设备 vtable —— 否掉

这五个槽号在 `IDirect3DDevice9` 上正好是：

| 槽 | 设备方法 | 声明实参 | 实测实参 |
|---|---|---|---|
| `0xFC`(63) | `GetClipStatus` | 1 | 3 |
| `0x100`(64) | `GetTexture` | 3 | 2 |
| `0x104`(65) | `SetTexture` | 3 | 1 |
| `0x108`(66) | `GetTextureStageState` | 4 | 1 |
| `0x10C`(67) | `SetTextureStageState` | 4 | 1 |

**REJECTED**：callee 弹的字节数比调用者压的多，会直接踩坏 esp；商业版本不会这样跑。
而且 H1 里真正的设备来自另一个局部（`mov ecx,[esp+0x20]` 之后 `call [eax+0x190]` SetStreamSource
4 实参、`call [eax+0x144]` DrawPrimitive），并不经过记录字段 0。

### 5.4 定名结论

| 项 | 等级 | 缺什么 |
|---|---|---|
| 五槽 = `Begin/BeginPass/CommitChanges/EndPass/End` | **CONDITIONAL** | 一纸 `d3dx9effect.h`（或与之等价的声明） |
| `+0x100` 第 2 实参 = pass 索引 | **CONDITIONAL** | 同上；`BeginPass(UINT Pass)` 的签名 |

---

## 6. 索引值：两个 Draw 都 UNKNOWN

| Draw | 索引表达式 | 值 | 等级 |
|---|---|---|---|
| `0x48D16D` | `[this+0x70]`（`0x48D154`） | — | **UNKNOWN** |
| `0x48DB48` | `[this+0x70]`（`0x48DB2F`） | — | **UNKNOWN** |

- 从函数入口到 Draw，**没有任何写 `+0x70` 的指令**（`mov` 目标为 `[reg+0x70]` 的，两个函数各 0 处；
  只有 `[esp+0x70]` 这类栈槽写入被排除在外）。所以值是对象带进来的。
- 同一字段在同一函数里被比较：H1 `0x48C97D cmp [edi+0x70],2`、H2 `0x48DA22 cmp [esi+0x70],7`。
  这说明它是**模式选择量**，Draw 的 pass 跟着它走，但运行值静态不定。
- **字面量只属于各自调用点**：

| 字面量 | 站点 | 属于谁 | 能否用于两个 Draw |
|---|---|---|---|
| `2` | `0x438B7C` | `0x438B60` 那一对括号 | **不能**（另一个函数） |
| `9` | `0x48C7D9` | `0x48C070..0x48C849` 的 sibling（`ret 0x1c`） | **不能**（`0x48C7D9 < 0x48C850`） |
| `0xA` | `0x48E3F9` | `0x48E37B` 的括号 | **不能** |

> 因此「pass 2 配了哪些状态」这个说法本身不成立——被选中不是 2。措辞统一改为
> 「**所选 pass** 配了哪些状态」。

### 6.1 顺带纠正 R50A 的两处

| 位置 | R50A 原文 | 本轮读法 |
|---|---|---|
| §5 / §7 `mode_field_owner` | H1 的 `+0x70` 来自第 4 实参（`edi`） | 来自 `this`（`edi` 在 `0x48C968` 已 reload，见 §3.3） |
| §7.1 「H1 内，同一个 Begin 覆盖两个 pass」 | `0x48C734…0x48C807` 这段是 H1 的 | 属 `0x48C070..0x48C849`，H1 从 `0x48C850` 才开始 |

后者直接决定了字面量 9 的归属，所以不是措辞问题，是归属错误。

---

## 7. 效果定义：搜索范围与断点

### 7.1 实际查过的范围

| 项 | 值 |
|---|---|
| 字节范围 | **整个 `AdvHD_CN.exe` 文件映像，2,208,256 字节** |
| 形式 | ASCII 与 UTF-16LE 两种编码 |
| 关键词 | `technique`、`Technique`、`BlendEnable`、`AlphaBlendEnable`、`BeginPass` |
| 命中 | **全部 0** |
| 对照词（证明搜索有效） | `BasicTech` ASCII 1 处、`g_Texture` 4 处、`g_texelSize` 2 处、`g_Color` 2 处 |

### 7.2 没查过的东西（不等于干净）

- `.arc` 资源档（每个数 MB 到数百 MB，未读）；
- 运行时交给 `D3DXCreateEffect` 的那块字节（见下）；
- `d3dx9_43.dll` 内部的方法体。

### 7.3 断点

效果源码不是以文本形式存在镜像里的。创建函数从对象里取块：

```
0x4920F8  mov ecx,[eax+0x38]    ; 某个持有者
0x4920FF  mov ecx,[ecx+4]       ; 源码指针
0x49211A  push [eax+0x34]       ; 源码长度
0x49211F  call D3DXCreateEffect
```

同一路径上还带着 technique 名 `BasicTech` 与三个参数名（`g_Texture`、`g_texelSize`、`g_Color`）。
所以本轮能说的是：

- **PROVEN**：这两个 Draw 走的 effect，其 technique 叫 `BasicTech`；
- **BREAK**：`BasicTech` 里第 `[this+0x70]` 个 pass 配了哪些混合状态——写在源码块里，
  而源码块是运行时交进来的，本镜像没有它的字节。

要把这一跳补上，只有三条路：拿到对应的 `.fx` 源文件或编译结果；或者在运行时 hook
`D3DXCreateEffect` 把传入的字节 dump 出来；或者 hook `SetRenderState` 记录 `BeginPass` 前后的状态差。
前两条都要离开「仅静态」的范围。

---

## 8. 两个 Draw 的混合状态

| 项 | `0x48D16D` | `0x48DB48` | 依据 |
|---|---|---|---|
| 混合开关（27） | **UNKNOWN** | **UNKNOWN** | 范围内无写入；所选 pass 不可见 |
| 源因子（19） | **UNKNOWN** | **UNKNOWN** | 唯一写入 `0x4DC2CE` 不在此路径 |
| 目标因子（20） | **UNKNOWN** | **UNKNOWN** | 唯一写入 `0x4DC2DB` 不在此路径 |
| 混合运算（171） | **UNKNOWN** | **UNKNOWN** | 范围内 0 处写入 |
| 颜色公式 | **UNDECIDABLE** | **UNDECIDABLE** | 四项全 UNKNOWN |

原因不再是「不知道有没有设置」，而是**设置了也看不见**：状态由所选 pass 施加，`[reg+0xE4]`
扫描抓不到，而 pass 的内容不在镜像里。

---

## 9. 可用于 Runtime 记录的一句

> 两个首个 Draw 的 `+0x70` 都不是「传进来的记录」的字段，而是 helper 自己的 `this`（即
> `0x4900C0` 的 this）的字段；接收者 `X` 才是记录字段 0。H1 的 `X` 能证到 `D3DXCreateEffect`
> 的返回对象（technique `BasicTech`），H2 只到形状相同。五个槽 `0xFC/0x100/0x104/0x108/0x10C`
> 以 3/2/1/1/1 的实参形状在 25–30 个站点上一律出现，疑似 `Begin/BeginPass/CommitChanges/
> EndPass/End`，但本机没有声明可对，仍记 CONDITIONAL。两个 Draw 的索引值都是运行时字段，
> 静态 UNKNOWN，所以混合状态仍是 UNKNOWN、公式 UNDECIDABLE——断点在效果源码不在镜像内。

---

## 10. 自检与反例

`plan_r50b_check.py`：**139 项，0 失败**。规则集先跑正式表（必须 0 违规），再跑 7 个反例
（每个只能命中自己那条）。反例针对本轮的新断言：

1. 给某个 Draw 填一个具体 pass 编号（比如「H1 用 pass 2」）；
2. 把 H2 的接收者绑定升成 PROVEN；
3. 把五槽定名升成 PROVEN；
4. 说效果定义在镜像里找到了一部分；
5. 说这五槽是设备 vtable；
6. 把 `+0x70` 说成第 4 实参（退回 R50A 的错误）；
7. 把 `0x48C7D9` 的 9 算到 H1 头上。

---

## 11. 边界

- 结论仍属「仅原版离线静态逆向」：没有运行、没有抓帧、没有 hook，未读 `.arc`，未读
  `d3dx9_43.dll` 的方法体。
- H1 的绑定是**布局级**：四个字段偏移与 creator 的四处写入一一对应，但没有把 `0x4900C0`
  的实参追到 creator 的 `this+8`，因此「同一个指针值」未证。
- H2 的绑定只有形状证据，`[ebp+0x18]` 这条记录在 `0x4900C0` 内从未被解引用。
- 五槽的实参个数来自 25–30 个站点的逐站点计数；「形参是谁」仍是推断。
- technique 名 `BasicTech` 只证明**这条创建路径**指定了它；运行时是否被 `SetTechnique` 改过，
  本轮没有穷举 `+0xE8` 的全部写入者。

---

## 12. R50C 校正：把「同一对象」降成「布局相容」，把 REJECTED 改成「未定位」

R50C 重核了 §1 的三行与 §4 的两条结论，本节记录更正（证据在 `rounds/r50c`）。

| 位置 | 本节原写法 | 更正 |
|---|---|---|
| §1 / §4 H1 的绑定 | PROVEN，「与 `D3DXCreateEffect` 的 `ppEffect` 同一对象」 | 记录布局相容 PROVEN；**具体实例身份 CONDITIONAL** |
| §7.3 / §9 technique | PROVEN，「这两个 Draw 走的 effect，其 technique 叫 BasicTech」 | 创建路径 PROVEN；**两个 Draw 处 UNKNOWN** |
| §1 / §7.1 效果定义 | REJECTED，「效果定义在镜像内」被否 | **UNLOCATED**：只声明在给定范围与形式下未命中 |

- 依据一：`0x4DADD0`（记录的分发点）全镜像无直接 call / jmp，唯一引用是虚表槽 `0x5C0E98`；
  22 处 `call [reg+0x44]` 最多压 5 个实参，而该 callee 是 `ret 0x20`。记录的选择者未定位。
- 依据二：creator `0x492070` 自己写两个 `ppEffect` 槽（`0x49211F` → `edi+8`，
  `0x49218B` → `edi+0x28`），「写进去的那条记录」连唯一性都没有。
- 依据三：8 个 `D3DXCreateEffect` 调用点里 5 个（4 个函数）取用 `BasicTech`，
  另有 Bilinear、PostProcess 与一个不设 technique 的；名字不能当这两个 Draw 的识别符。
- 依据四：整文件 2,208,256 字节、ASCII + UTF-16LE、5 个关键词 0 命中；编译后的效果块
  不必带源码关键词，零命中不构成反证。

不受影响的部分：两来源分离、`+0x70` 来自 helper 自己的 `this`、五槽角色与实参剖面、
索引值 UNKNOWN、两个 Draw 的混合状态 UNKNOWN 与公式 UNDECIDABLE。
