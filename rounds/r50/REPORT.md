# R50 效果 22 两个首个 DrawPrimitive 的颜色混合状态

- 基线：`6e02f31`（R49C 验收通过）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 证据：`rounds/r50/fixtures/R50-BLEND-STATE-20261128T123500Z.json`，sha256
  `23c3cfc385488f8fbfd170a9d025899190fd974c3370c290eab118d7e8f0b73a`（10,392 字节），
  `r50_blend_state.py` **50** 条断言全过后才写 JSON、重跑两次逐字节相同。
- 性质：**仅原版离线静态逆向**。只映射 PE 镜像并解码 `.text`；未启动、附加或注入商业原版，
  未操作模拟器 / ADB / APK。

---

## 1. 结论先说

**这两个首个 Draw 的颜色混合状态，静态一项也定不下来；能定下来的只有「本段代码没有设置它」。**

三条事实（都可按地址复核）：

1. `0x4900C0`、`0x48C850`、`0x48D210` 三个函数体内 **没有任何** `call [reg+0xE4]`（D3D9
   `IDirect3DDevice9::SetRenderState`）。全镜像这样的调用点只有 **18** 处，全部在这三段之外。
2. 这 18 处用到的状态编号只有 **7 / 14 / 19 / 20 / 22 / 137**（`ZENABLE` / `ZWRITEENABLE` /
   `SRCBLEND` / `DESTBLEND` / `CULLMODE` / `LIGHTING`）。**没有 27（`ALPHABLENDENABLE`）、
   没有 171（`BLENDOP`）、没有 168（`COLORWRITEENABLE`）**；也没有 `CreateStateBlock` /
   `BeginStateBlock`（各 0 处），没有 `D3DXCreateSprite` / `D3DXCreateFont` 导入。
3. 全镜像唯一写混合因子的两处在 `0x4DC2CE` / `0x4DC2DB`：`DESTBLEND = D3DBLEND_ONE`、
   `SRCBLEND = D3DBLEND_SRCALPHA`。它们在 `0x4DC030`（vtable `0x5C0EA0` 的 slot 3）里，
   **不在这两个 Draw 的静态路径上**——三段窗口里没有任何直接调用指向它，它是虚调用目标。

| 分级 | 内容 |
|---|---|
| **PROVEN** | 两个 Draw 的窗口内没有 `SetRenderState`（18 处不在窗口内，窗口内也没有两步式变体） |
| **PROVEN** | 全镜像从不写 27 / 171 / 168；唯一写 19 / 20 的是 `0x4DC2CE` / `0x4DC2DB` |
| **PROVEN** | 两个 Draw 共享同一段六调用括号：`0x88 → 0xfc → 0x100 → Draw 0x144 → 0x108 → 0x10c` |
| **UNKNOWN** | 这两个 Draw 时槽 0 目标面上的混合开关、源因子、目标因子、混合运算 |
| **UNDECIDABLE** | 源色与目标原颜色的合成公式 |

---

## 2. 范围与复用

只回答一条路径：**mode 2、`t < 0.5`、首笔请求 `0x519767` 进入候选方法 `0x4900C0`**，以及它下面
两个 helper 的首个 `DrawPrimitive`：`0x48D16D`（`0x48C850`）与 `0x48DB48`（`0x48D210`）。

| 复用 | 用途 | 本轮是否重读 |
|---|---|---|
| R38 `R38-DRAW-ARGS-…` | `0x519767` 的接收对象、`+0x70` 是对象字段而非栈参 | 只引结论 |
| R39 / R39A | `+0x70` 条件性初值 1、运行时值未知 | 只引结论 |
| R40 / R40A | `+0x70` 的五个读取点、`[vptr+0x100]` 静态不可解析、R40A 撤销「设置类调用」定性 | 只引结论 |
| R49 | 四个 `[T+0x68]` 是 `CreateVertexBuffer`、绘制点是 `+0x144`、`DrawPrimitive(5,0,2)` | 只引结论 |
| R49A / R49B / R49C | 槽 0 的绑定与适用时点 | 只引结论 |

本轮**新增**的只有状态层：全镜像 `SetRenderState` 普查、两个 Draw 前后的调用括号、以及唯一
混合写入点的定位。不复用任何旧轮的「blend 6 是加法」一类说法（R40A 已撤销）。

---

## 3. 全镜像状态普查：18 处，没有混合开关

`call dword ptr [reg + 0xe4]` 在 `.text` 内共 **18** 处，形态一致：`push value; push state;
push device; call [device->vtable+0xE4]`。逐处解析出状态号与值：

| # | 站点 | 状态 | 值 | 语义 |
|---|---|---|---|---|
| 1 | `0x40EC08` | 22 | 1 | `CULLMODE = 1` |
| 2 | `0x40EC15` | 7 | 0 | `ZENABLE = 0` |
| 3 | `0x416E22` | 137 | 0 | `LIGHTING = 0` |
| 4 | `0x416E34` | 22 | 1 | `CULLMODE = 1` |
| 5 | `0x4182BA` | 137 | 0 | `LIGHTING = 0` |
| 6 | `0x4182CC` | 22 | 1 | `CULLMODE = 1` |
| 7 | `0x42C146` | 14 | 0 | `ZWRITEENABLE = 0` |
| 8 | `0x42C153` | 7 | 0 | `ZENABLE = 0` |
| 9 | `0x4523B2` | 14 | 0 | `ZWRITEENABLE = 0` |
| 10 | `0x4523BF` | 7 | 1 | `ZENABLE = 1` |
| 11 | `0x4523CC` | 22 | 3 | `CULLMODE = 3` |
| 12 | `0x4527BD` | 22 | 1 | `CULLMODE = 1` |
| 13 | `0x4527CA` | 7 | 0 | `ZENABLE = 0` |
| 14 | `0x4CD473` | 14 | 0 | `ZWRITEENABLE = 0` |
| 15 | `0x4CD480` | 7 | 1 | `ZENABLE = 1` |
| 16 | `0x4CD48D` | 22 | 3 | `CULLMODE = 3` |
| 17 | `0x4DC2CE` | 20 | 1 | `DESTBLEND = D3DBLEND_ONE` |
| 18 | `0x4DC2DB` | 19 | 2 | `SRCBLEND = D3DBLEND_SRCALPHA` |

三点直接读出来的结论：

- **`ALPHABLENDENABLE` 从未被写**。18 处里没有 27，也没有 206 / 207 / 208 / 209
  （分离 alpha 混合那一组）。也就是说这份镜像里没有任何一行代码把颜色混合打开。
- **`BLENDOP` 从未被写**（没有 171 / 209）。若混合真的开着，运算就是设备默认的 `ADD`——
  但这是 API 默认，不是本镜像的读数。
- **`D3DRS_COLORWRITEENABLE` 从未被写**（没有 168）。通道掩码只能按默认全通道记，不能给具体掩码。

补两个「不是通过这条路径」的可能，并逐一排除或保留：

- **状态块**：`CreateStateBlock`（`+0xEC`）0 处、`BeginStateBlock`（`+0xF0`）0 处。没有句柄就
  没有可 `Apply` 的状态块，所以不可能用状态块改混合。
- **D3DX 助手**：导入表里有 `d3dx9_43.dll` 的 29 个符号，但**没有** `D3DXCreateSprite` /
  `D3DXCreateFont`；这两个是唯一会在内部改混合的常用助手。
- **另一条独立形式**：`0x42FDCA mov edx,[edx+0xE4]; call edx` 是寄存器间接的两步式，但它后面是
  `test al,al`（布尔返回），不符合 `SetRenderState` 的 HRESULT 形态，且不在任何窗口内。记在
  `census.two_step_e4_variants`，不计入 18。

---

## 4. 两个 Draw 之前最近的「状态形」调用

### 4.1 现场

`0x48C850`（H1）第一笔：

```asm
0x48D132  8b06             mov  eax,[esi]        ; X = 另一个对象的首 dword
0x48D134  50               push eax
0x48D13B  8b08             mov  ecx,[eax]        ; ecx = [X]，接收者的表
0x48D13D  ff9188000000     call [ecx+0x88]       ; 三个实参：顶点指针、[esi+0x10]、X
0x48D143  8b06             mov  eax,[esi]
0x48D145  6a00             push 0
0x48D147  6a00             push 0
0x48D149  50               push eax
0x48D14C  ff91fc000000     call [ecx+0xfc]       ; (0, 0)
0x48D152  8b06             mov  eax,[esi]
0x48D154  ff7770           push [edi+0x70]       ; 模式值
0x48D157  50               push eax
0x48D158  8b08             mov  ecx,[eax]
0x48D15A  ff9100010000     call [ecx+0x100]      ; (X, [this+0x70])
0x48D160  8b4c2420         mov  ecx,[esp+0x20]   ; 设备 P
0x48D164  6a02 6a00 6a05   push 2, 0, 5
0x48D16C  51               push ecx
0x48D16D  ff9044010000     call [eax+0x144]      ; DrawPrimitive(5, 0, 2)
0x48D178  ff9108010000     call [ecx+0x108]      ; (X)
0x48D183  ff910c010000     call [ecx+0x10c]      ; (X)
```

`0x48D210`（H2）第一笔同构，只是 this 在 `esi`、另一对象在 `edi`：

```asm
0x48DB2D  8b07             mov  eax,[edi]
0x48DB2F  ff7670           push [esi+0x70]
0x48DB32  50               push eax
0x48DB33  8b08             mov  ecx,[eax]
0x48DB35  ff9100010000     call [ecx+0x100]
0x48DB48  ff9044010000     call [eax+0x144]
```

### 4.2 共享依据

两条路径共享的**不是**「同一段代码」，而是**同一串槽位与同一组立即数**，字节级可核：

| 项 | H1 | H2 | 判定 |
|---|---|---|---|
| 前置「递交四边形」调用 | `0x48D13D [ecx+0x88]` | `0x48DAA6 [ecx+0x88]` | 同槽 |
| 清零调用 | `0x48D14C [ecx+0xfc](0,0)` | `0x48DB27 [ecx+0xfc](0,0)` | 同槽同参 |
| 模式调用 | `0x48D15A [ecx+0x100](mode)` | `0x48DB35 [ecx+0x100](mode)` | 同槽 |
| 绘制 | `0x48D16D [eax+0x144](5,0,2)` | `0x48DB48 [eax+0x144](5,0,2)` | 同槽同参 |
| 收尾 | `0x48D178 [ecx+0x108]`、`0x48D183 [ecx+0x10c]` | `0x48DB53 [ecx+0x108]`、`0x48DB5E [ecx+0x10c]` | 同槽 |

差异只有两处，且都不是状态：

1. **模式字段的来源**：H1 是 `[edi+0x70]`（this 在 `edi`），H2 是 `[esi+0x70]`（this 在 `esi`）。
   紧邻的第二次绘制用同样的形状，取的是 `+0x74`（`0x48D1A6` / `0x48DB81`），且第二次绘制有
   守卫：`0x48D189 cmp [edi+0x74],-1 / jle`、`0x48DB64 cmp [esi+0x74],-1 / jle`。
2. **该调用挂在哪个对象上**：H1 用 `[esi]`、H2 用 `[edi]`——都是「另一个对象」的首 dword，
   `ecx` 再从 `[[other]]` 取表。两种写法在字节上是同一模式，只是寄存器分配相反。

### 4.3 这段是什么，不是什么

- 它是**四个自定义槽** `0x88 / 0xfc / 0x100 / 0x108 / 0x10c` 上的调用，接收者不是设备：
  设备调用在这几行里长得完全不同（`mov ecx,[esp+0x20]` 取 P、`mov eax,[ecx]`、`push ecx`、
  `call [eax+0x144]`）。所以 `ecx` 那一路不可能是 `IDirect3DDevice9`——若按设备 vtable 读，
  `0xfc/0x100/0x108/0x10c` 分别是 `GetClipStatus/GetTexture/GetTextureStageState/
  SetTextureStageState`，实参数目（2/1/0/0）逐项对不上。
- 因此「最近的状态设置」这一条**不存在**：最近的两个调用都不在设备接口上，且它们的 callee
  静态不可解析（R40A §1 ③：`ecx` 装的是 `[P]`，不是 `P`）。

---

## 5. `+0x70` 的链条：止于一次不可解析调用

R40/R40A 已把这条链读到底：

```
[this+0x70]  --cmp--> 2 / 7          （0x48C97D / 0x48D348 / 0x48DA22）
[this+0x70]  --push--> [X+0x100]     （0x48D154 / 0x48DB2F）
```

本轮只补两件事：

- 这条链**没有任何分支通向 18 处 `SetRenderState` 之一**：三处比较只决定走哪条算术/常量路径，
  `push` 的落点是一个自定义槽，不是设备槽。全镜像也没有把 `+0x70` 送进 `[reg+0xE4]` 的站点。
- 首笔之前 `+0x70` 的值仍是 R39 的结论：构造链上条件性初值 **1**，运行时值**未知**；handler
  `0x5196F0..0x519767` 区间对它 **0 次写**，四处写（置 6 / 复位 0）全在首笔之后。

所以：**不能给 `+0x70` 赋予任何混合语义**。它是「被比较、被传参的模式整数」，仅此而已。

---

## 6. 唯一写混合因子的地方，以及它到不了这两个 Draw

`0x4DC2CE` / `0x4DC2DB` 在函数 `0x4DC030`（`ret 0x1c`）内：

```asm
0x4DC2A5  6a01             push 1               ; D3DBLEND_ONE
0x4DC2AB  6a14             push 0x14            ; D3DRS_DESTBLEND
0x4DC2AD  56               push esi
0x4DC2AE  8b06             mov  eax,[esi]
0x4DC2CE  ff90e4000000     call [eax+0xe4]
0x4DC2D6  6a02             push 2               ; D3DBLEND_SRCALPHA
0x4DC2D8  6a13             push 0x13            ; D3DRS_SRCBLEND
0x4DC2DA  56               push esi
0x4DC2DB  ff90e4000000     call [eax+0xe4]
```

- **语义确定**：`dst = src × srcAlpha + dst × 1`，即预乘加色合成。这是全镜像**唯一**的一对
  混合因子写入，其余 16 处都是 Zenable/Zwrite/Cullmode/Lighting。
- **可达性未定**：`0x4DC030` 没有任何直接调用点；它是 vtable `0x5C0EA0` 的 **slot 3**，只能经
  虚调用进入。三段窗口的直接调用表里没有它（`0x4900C0` 的 11 个、H1 的 3 个、H2 的 2 个都不
  指向它）。所以「这一对因子在这两个 Draw 时是否有效」是 **UNKNOWN**，不是「是」。

**若**要把它当作这两个 Draw 的设置点，需要同时成立：

1. 这个合成 pass 在本帧、在 `0x48D16D` / `0x48DB48` 之前执行过；
2. 其后没有任何东西改写 19 / 20；
3. `ALPHABLENDENABLE` 为真——而这份镜像从不写它。

三条都无法在静态字节里闭合，所以它只能记作「最后可证的混合写入点」，不能记作「这两个 Draw 的
状态」。

---

## 7. 逐 Draw 回答

| 项 | `0x48D16D`（`0x48C850`） | `0x48DB48`（`0x48D210`） |
|---|---|---|
| 能确定的混合状态 | **无**（开关/源因子/目标因子/运算四项皆无写入） | **无**（同） |
| 能否写出合成公式 | **不能** | **不能** |
| 缺的具体状态 | 27（开关）为首；19、20、171 在本路径上也缺 | 同 |
| 槽 0 表面 | 沿用 R48A/R49B/R49C：池化 RTT level-0 或原绑定，`CONDITIONAL` | 同 |
| 本帧是否执行 / 像素 | `UNKNOWN` | `UNKNOWN` |

### 7.1 如果混合确实是关的，覆盖范围是什么

这一条**不是本轮结论**，只是把「开关为假」这一假设下的边界写清楚，便于将来抓帧对照：

- **颜色通道**：`COLORWRITEENABLE` 从未被写，只能按 API 默认 `0xF`（RGBA 全通道）记；没有任何
  证据支持「只写 RGB、不写 A」或相反。
- **几何覆盖**：绘制是 `DrawPrimitive(TRIANGLESTRIP, 0, 2)` = 4 顶点 2 三角形，覆盖的是这个
  四边形，**不是整张目标面**。要覆盖整面，得另有证据证明这四个顶点铺满视口——本轮没有。
- **合成行为**：混合关闭时该 Draw 只写源色、不读目标原色；这与「叠加到已有画面」是相反的行为，
  所以不能拿它去解释淡入淡出。

---

## 8. 最后可证点

> `0x519767` 以 `this = arg6 = [scene+0x20]` 进入 `0x4900C0`；`0x4900C0`、`0x48C850`、`0x48D210`
> 三个函数体内没有 `SetRenderState`（全镜像 18 处，都在别处，且从不写 27 / 171 / 168）。两个首个
> Draw 前最近的调用是自定义槽序列 `[X+0xfc](0,0)` → `[X+0x100]([this+0x70])`，其 callee 静态
> 不可解析。全镜像唯一写混合因子的两处是 `0x4DC2CE`（`DESTBLEND=ONE`）与 `0x4DC2DB`
> （`SRCBLEND=SRCALPHA`），位于 `0x4DC030`，只能经 vtable `0x5C0EA0` slot 3 进入，三段窗口里
> 没有到它的直接调用。因此这两个 Draw 的混合开关、因子、运算都只能记 UNKNOWN，合成公式不可写。

**明确不可证**：

1. 两个 Draw 时 `ALPHABLENDENABLE` 的真值（镜像内无写入，可能是设备默认，也可能由镜像外的模块写）；
2. `[X+0x100]` 的 callee 是否最终改写设备状态，以及 `+0x70` 在该 callee 里被当作什么；
3. `0x4DC030` 这一对因子是否在本帧、本 Draw 之前生效；
4. 槽 0 的具体表面身份（沿用 R48A：接口 PROVEN、身份 UNKNOWN）；
5. 本帧是否执行、像素输出（沿用 R49：UNKNOWN）。

---

## 9. 可写进 Runtime 开发记录的一句（条件式）

> 效果 22 mode 2、`t < 0.5` 的两个首个 Draw（`0x48D16D` / `0x48DB48`）之前，`0x4900C0` 与两个
> helper 体内没有任何 `SetRenderState`；全镜像 18 处状态写入里也从不包含 `D3DRS_ALPHABLENDENABLE`
> 或 `D3DRS_BLENDOP`。所以这两个 Draw 用的是**继承来的**混合状态：能证的只有「本段代码没有设置
> 它」，源因子、目标因子、混合运算与开关四项都缺，合成公式不可写。若要写公式，先抓帧或 hook
> `SetRenderState` 取这四项，并证明 `[X+0x100]`（实参 `+0x70`）不会在两次 Draw 之间改动它们。

---

## 10. 边界

- 18 处普查的口径是 `call dword ptr [reg+0xE4]`，这是 D3D9 vtable 第 57 槽的唯一直接形式；
  另行检查了 `mov r,[o+0xe4]; call r` 的两步式，全镜像仅 `0x42FDCA` 一处且不在窗口内、返回布尔。
- 18 处的接收者按「`push value; push state; push device`」的 D3D9 形态认定为设备；未逐个回溯
  这些函数的 this 来源。若其中某个不是 `IDirect3DDevice9`，只会削弱「全镜像从不写 27」，
  不会影响「三段窗口内没有状态写入」——后者是按窗口统计的。
- 导入 `AdvHD_CN.dll` 与 `d3d9.dll`；本镜像之外的模块仍可能写设备状态，这属于本轮边界之外。
- 未做全镜像 CFG、未解析任何虚调用目标；R40A「`[vptr+0x100]` 不可解析」的边界原样沿用。

---

## 11. R50A 校正：§3 与 §1 的结论要带范围

R50A（`rounds/r50a`）不重做本轮的普查，只给 §1 / §3 的三句话加上适用边界。原文逐字保留在本轮
fixture（sha `23c3cfc3…` 未变），校正写在那里与本轮报告 §4。

| 位置 | 本轮原文 | 读法 |
|---|---|---|
| §1 第 2 条、§3 标题 | 「全镜像从不写 27 / 171 / 168」 | **已解码 `.text`（`0x401000`–`0x5A3800`）+ 已识别调用形式（`call [reg+0xE4]`，含一处两步式）+ 已解析立即数实参（18/18）** 内不写；`.detour`、`.rsrc`/`.arc`、其它模块不在内 |
| §3 最后一条 | `0x4DC2CE` / `0x4DC2DB` 是「全镜像唯一」的 19/20 写入 | 是**扫描范围内**唯一的一对；范围外的写入没有被排除 |
| §4.3、§7 | 「窗口内没有设置混合状态」 | 只对**体内指令**成立；三个体各 9 / 33 / 34 处间接调用的 callee 可以写任何状态 |

还有一条不是措辞而是结论边界：**`BeginPass` 之后由 D3DX 状态管理器施加的 pass 状态不经过
`[reg+0xE4]`**。所以「范围内没有 27」并不能推出「混合是关的」；R50A §7 已把这条升为结论的一部分
（`+0x104` = 提交、`+0x100` = 按索引激活 pass，四处同型调用）。

不受影响的部分：18 处的地址与状态号、两个 Draw 的地址与实参、六调用括号、`+0x70` 的读取点、
以及「合成公式不可写」这一结论——它在新范围下依然成立，只是理由从「没有写入」变成「写入看不见」。
