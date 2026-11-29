# R49A 绘制时槽 0 仍绑着那张 RTT 吗：HRESULT 被丢弃，范围内无再次设置

- 基线：`c58bd95`（R49）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`，
  ImageBase `0x400000`，映射镜像 2,222,080 字节
- 性质：**仅原版离线静态逆向**。未启动、附加或注入商业原版；未操作模拟器 / ADB / APK；未修改运行时；
  未改 Rust / Android
- 证据：`rounds/r49a/fixtures/R49A-BINDING-AT-DRAW-20261126T010500Z.json`，sha256
  `c95095266a0f83a468e7b451a8d5638da914967b7f84d186886bc49ccce3c5f4`（31,409 字节），
  `r49a_binding_at_draw.py` **69** 条断言全过后才写 JSON，重跑两次逐字节相同
- 校正：**R49B**（`rounds/r49b`）更正 §3 / §4 / §8 / §9 里关于 `(0, NULL)` 的 API 语义
  （`D3DERR_INVALIDCALL`、槽 0 保持原绑定），摘要见 §11
- 前提（沿用，不重新论证）：R48A 的 `0x49019B = SetRenderTarget(0, 池化 RTT 的 level-0 表面)`；
  R49 的「四个 `[T+0x68]` 是 `CreateVertexBuffer`、首个绘制点是 `+0x144` 的 `DrawPrimitive(5,0,2)`」；
  两者都是**接口层**结论

本轮只回答：在 `0x48D16D` 或 `0x48DB48` 发出绘制命令时，有哪些证据能确定槽 0 仍绑定
`0x49019B` 传入的那张池化 RTT level-0 表面。

---

## 1. 结论先说

**没有一条证据能把「设置成功」与「绘制时绑定有效」串起来：`SetRenderTarget` 的 HRESULT 在镜像里
从未被读、被比、被存，上游 `0x428290` 的返回值也同样被丢掉。静态能证的是「范围内没有再设目标」，
不能证「这一帧绑的就是那张表面」。**

| 问题 | 答案 | 分级 |
|---|---|---|
| `0x49019B` 的 HRESULT 第一次被读 | 从未被读 | **PROVEN** |
| 它第一次被检查 / 分支 | 从未被检查 | **PROVEN** |
| 它第一次被覆盖 | `0x4901A1 8b06 mov eax,[esi]`（纯写） | **PROVEN** |
| 设置失败时仍能到首个 Draw | 能，控制流与结果无关 | **PROVEN**（静态） |
| 上游失败时送给设备的请求 | `SetRenderTarget(0, NULL)` | **PROVEN**（静态） |
| 这个请求的结果 | `D3DERR_INVALIDCALL`：被拒，槽 0 保持原绑定 | **API-SPEC**（R49B 更正） |
| 到绘制点时槽 0 未被改写 | 三个扫描范围内没有任何 `[reg+0x94]` | **PROVEN**（范围内） |
| 绘制时槽 0 是那张 RTT | 依赖两个未检查的结果 | **CONDITIONAL** |
| `pc36334` 当帧执行 / 写出像素 | 不可判定 | **UNKNOWN** |

一句话版本见第 9 节末尾。

---

## 2. `0x49019B` 的 HRESULT：没有读者

调用点 6 字节，`ff 90 94 00 00 00`，返回值按 x86-32 约定在 `eax`：

```
00490193  ff75e4          push dword ptr [ebp - 0x1c]   ; arg2 = surface
00490196  8b06            mov  eax,dword ptr [esi]       ; 虚表
00490198  6a00            push 0                         ; arg1 = 0
0049019a  56              push esi                       ; this = P
0049019b  ff9094000000    call dword ptr [eax + 0x94]    ; eax <- HRESULT
004901a1  8b06            mov  eax,dword ptr [esi]       ; ★ 第一次接触：纯写
004901a3  6a00            push 0
004901a5  51              push ecx                       ; 占位，下一句就地改写
004901a6  c704240000803f  mov  dword ptr [esp],0x3f800000  ; 1.0f = Clear 的 Z
004901ad  6a00            push 0
004901af  6a07            push 7
004901b1  6a00            push 0
004901b3  6a00            push 0
004901b5  56              push esi
004901b6  ff90ac000000    call dword ptr [eax + 0xac]    ; Clear(0,NULL,7,0,1.0f,0)
```

`0x49019B` 与 `0x4901A1` 之间**没有任何指令** —— 返回值刚落地就被下一条指令覆盖。
工具对 `[0x4901A1, 0x4901B6)` 逐条检查 `eax` 的每一次使用（作为源操作数，或作为内存操作数的基址），
结果为空：既没有 `mov x,eax`，也没有 `test/cmp eax`，更没有条件跳转。

同一个形状在这个块里重复了四次，说明这不是某一条忘了检查，而是整块都不检查：

| 生产者 | 下一条指令 | 处理方式 |
|---|---|---|
| `0x49014B` `GetRenderTarget(0,&[ebp-0x10])` | `0x490151 mov eax,[0x5e4624]` | 覆盖（注意：紧跟的 `test eax,eax` 测的是**全局**，不是 HRESULT） |
| `0x49018E` `call 0x428290`（池） | `0x490193 push [ebp-0x1c]` | 丢弃（返回值是 0/1 成功标志） |
| `0x49019B` `SetRenderTarget(0,surface)` | `0x4901A1 mov eax,[esi]` | 覆盖 |
| `0x4901B6` `Clear(0,NULL,7,0,1.0f,0)` | `0x4901BC mov eax,[ebx]` | 覆盖 |

所以「调用返回成功」这一项在镜像里**不是未知，而是不可观测**：不存在任何一条静态路径会因为这个
结果而改变行为。这不是分级上的谨慎，是代码本身没有读它。

---

## 3. 上游还有一层静默失败：池的返回值被丢掉，且会送出一个被拒的 `(0, NULL)` 请求

`0x428290` 内部**是**检查 `CreateTexture` 的（`0x42848E test eax,eax` / `0x428490 jns`）：

```
0042848b  ff505c        call dword ptr [eax + 0x5c]    ; CreateTexture
0042848e  85c0          test eax,eax
00428490  7917          jns  0x4284a9                  ; 成功 → 继续
00428492  6a30          push 0x30
00428494  57            push edi
00428495  e8bd4d1000    call 0x52d257                  ; operator delete(entry)
0042849a  83c408        add  esp,8
0042849d  33c0          xor  eax,eax                   ; 返回 0
0042849f  5f            pop  edi
004284a0  5e            pop  esi
004284a1  5d            pop  ebp
004284a2  5b            pop  ebx
004284a3  83c40c        add  esp,0xc
004284a6  c21000        ret  0x10                      ; ★ 两个出参一个都没写
```

而它的两个出参在调用 `CreateTexture` **之前**就被清成 0：

```
00428461  c7472800000000  mov dword ptr [edi + 0x28],0   ; ppTexture
00428468  c7472c00000000  mov dword ptr [edi + 0x2c],0   ; ppSurface
```

调用方同样先把它们清零，再把**地址**传下去：

```
00490110  c745e000000000  mov dword ptr [ebp - 0x20],0   ; 纹理槽
00490117  c745e400000000  mov dword ptr [ebp - 0x1c],0   ; 表面槽
00490180  8d4de4          lea ecx,[ebp - 0x1c]           ; arg4 = &表面槽
00490183  51              push ecx
00490184  8d4de0          lea ecx,[ebp - 0x20]           ; arg3 = &纹理槽
00490187  51              push ecx
```

于是失败路径连成一条**可证的**链：

```
CreateTexture 失败 → 0x4284A6 ret 0x10（不写 arg3/arg4）
                  → [ebp-0x1c] 仍是 0x490117 写的 0
                  → 0x490193 push [ebp-0x1c] = push 0
                  → 0x49019B SetRenderTarget(0, NULL)
                  → 请求被拒（D3DERR_INVALIDCALL），槽 0 不动
```

`GetSurfaceLevel` 失败是第二条通往同一个请求的路：`entry+0x2c` 在 `0x428468` 被清 0，
`0x4284B4` 失败时不会写它，`0x4284B7` 又不检查返回值，于是同样压 0。

`SetRenderTarget` 在 `RenderTargetIndex = 0` 且 `pRenderTarget = NULL` 时**返回
`D3DERR_INVALIDCALL`**（Microsoft Learn，`IDirect3DDevice9::SetRenderTarget` 的 Return value；
R49B 核对，见第 11 节与 `rounds/r49b/REPORT.md`）。所以这条路径不是「成功解绑」，而是**请求被拒绝**：
槽 0 保持它原有的表面。这里要分三层：**「压进去的是 0」是镜像证据（可证）**，
**「该请求必定失败」是 API 契约（不是镜像证据，也不是运行期观测）**，
**「槽 0 里那张旧表面是谁」是 UNKNOWN**。`GetSurfaceLevel`
（`0x4284B4`）的返回值同样没被检查
（`0x4284B7 mov ecx,[esi]` 直接取输出），失败时 `entry+0x2c` 保持 0，落到同一个被拒请求。

这一条的边界要说清：**「失败会不会发生」是运行期的事，本轮没跑**；静态可证的是「一旦
`CreateTexture`/`GetSurfaceLevel` 失败，送给设备的是 `(0, NULL)`，而按规范这个请求不会成功、
也不会清空槽 0」。

---

## 4. 控制流：设置失败时仍然走到首个 Draw

绑定块的整体形状（R48A 已核，这里只补「结果无关」这一层）：

```
00490125  3b835c010000    cmp  eax,[ebx + 0x15c]     ; eax = [ebx+0x158]
0049012b  7512            jne  0x49013f             ; 任一成立 → 做绑定
0049012d  83bbc801000000  cmp  dword ptr [ebx + 0x1c8],0
00490134  7509            jne  0x49013f
00490136  83bb2002000000  cmp  dword ptr [ebx + 0x220],0
0049013d  747d            je   0x4901bc             ; 全不成立 → 整块跳过
...
004901bc  8b03            mov  eax,dword ptr [ebx]   ; 跳过时从这里继续
```

`0x49013D + 2 + 0x7D = 0x4901BC`，而 `0x4901BC` 正好是 `Clear` 之后的第一条指令：跳过就是
「不 `GetRenderTarget`、不 `SetRenderTarget`、不 `Clear`」，但后面的取视口、绑纹理、两次 helper
调用照旧。还原侧在 `0x490345` 之后（`0x49036E` / `0x490376`），跳过时 `[ebp-0x10]` 保持
`0x49011E` 写的 0，`0x4904BD test ecx,ecx` 让释放变成空操作。

关键在于：**从 `0x49019B` 到 `0x48D16D` / `0x48DB48`，没有任何一条条件跳转依赖 `eax`**（第 2 节）。
所以「这次绑定被接受」与「被拒」的**控制流完全一致**，两种情况下都会执行那两次
`DrawPrimitive`。差别只在设备状态，不在路径。

---

## 5. 从设置点到两个首个 Draw：范围内只有三类设备调用

扫描三段（复用 R49 的窗口，末端含首个绘制点本身）：

| 范围 | 起点 | 终点 |
|---|---|---|
| 主方法 | `0x49019B` | `0x490350` |
| helper1 | `0x48C850` | `0x48D173` |
| helper2 | `0x48D210` | `0x48DB4E` |

范围内**接收者是 `P`** 的调用只有 12 处，虚表偏移只有 5 种：

| 偏移 | 方法 | 站点 | 会不会改槽 0 |
|---|---|---|---|
| `+0x94` | `SetRenderTarget` | `0x49019B` | **是（唯一一处）** |
| `+0xAC` | `Clear` | `0x4901B6` | 否（写当前目标，不改绑定） |
| `+0x68` | `CreateVertexBuffer` | `0x48C8CC` `0x48C8FA` `0x48D285` `0x48D2B3` | 否 |
| `+0x190` | `SetStreamSource` | `0x48D0DE` `0x48D0F5` `0x48DABD` `0x48DAD4` | 否 |
| `+0x144` | `DrawPrimitive` | `0x48D16D` `0x48DB48` | 否（就是绘制） |

`P` 的取法在每一处都同源：主方法里是 `[ebp+0x10]`（`0x49013F mov esi,[ebp+0x10]`），
helper 里是 `[ebp+0xc]`（arg2，`0x48C890` / `0x48D249`）或已落地的 `[esp+0x20]`
（`0x48D0CD` `0x48D0E4` `0x48D160` `0x48DB3B`）。**`[reg+0xA4]`/`[reg+0xA8]`（深度模板）、
`Reset`、`Present` 在三段里一次都没有出现。**

两个 helper 的**整个函数体**里也没有任何 `call [reg+0x94]`：

- 全镜像 `call dword ptr [reg+0x94]` 共 **47** 处；
- 离 helper 区段最近的下方是 `0x48C816`，上方是 `0x48E3CE`；
- 也就是说 `[0x48C850, 0x48DBE7)` 整段落在这个空隙里，一处都没有。

因此「到绘制点时槽 0 没有被改写」在这个范围内是**可证的**，而且不只是「扫描窗口内没看到」——
主方法从绑定到第二次 helper 调用之间同样仅此一处。

但范围之外的东西不能顺手带上：`0x48C816` 之前和 `0x48E3CE` 之后的 45 处不在本轮范围内。

---

## 6. R49 §7 里按 `+0x98` 判为 `GetRenderTarget` 的站点：接收者不是 `P`

R49 §7 写过一句「绘制块里的 `+0x98`（`0x48D097`、`0x48D0AE`、`0x48D0C7`、`0x48D9F5`…）是
`GetRenderTarget`，只读」。**接收者这一半不成立**，需要更正。

三个站点（helper1）与三个站点（helper2）的接收者都要多一层间接：

```
0048d083  8b542444        mov  edx,dword ptr [esp + 0x44]   ; edx = X（第二个帧槽）
0048d08f  8b02            mov  eax,dword ptr [edx]          ; eax = *X = 接收者
0048d094  50              push eax                          ; this
0048d095  8b08            mov  ecx,dword ptr [eax]          ; 虚表
0048d097  ff9198000000    call dword ptr [ecx + 0x98]
```

对照同一块里真正的设备调用：

```
0048d160  8b4c2420        mov  ecx,dword ptr [esp + 0x20]   ; ecx = P（设备槽）
0048d16a  8b01            mov  eax,dword ptr [ecx]
0048d16d  ff9044010000    call dword ptr [eax + 0x144]      ; 接收者就是 P
```

六个 `+0x98` 站点全部读 `[esp+0x44]`（其一是 `[esp+0x48]`，因为当时挂了一次 `push`），
三次设流与两次绘制的全部站点都读 `[esp+0x20]`。两个帧槽在绘制块内（`0x48D083`–`0x48D16D`、
`0x48D9E1`–`0x48DB48`）**一次都没有被写入**（工具按「目标操作数是 `[esp+0x20]`/`[esp+0x44]` 的
存储」逐条核对，结果为空），所以同一时刻两个槽装的是两个不同的值：**接收者表达式不同**，
一个是 `*([esp+0x44])`，一个是 `[esp+0x20]`。

三点分开说，避免过度断言：

1. **不是同一个表达式**：`+0x98` 的接收者需要多一次解引用，`+0x190`/`+0x144` 不需要；
2. **不是同一个参数**：`[esp+0x44]` 在 helper 序言里由 arg6 落地（`0x48C885 mov [esp+0x4c],eax`，
   当时挂着两次 push），而 `P` 来自 arg2；在调用方 `0x4DAE30` 处，arg3 与 arg6 分别读
   `[ebp+0x144]` 与 `[ebp+0x14c]`，是两个独立的栈参数；
3. **形状上是查询不是设置**：六个站点的压栈都是 `(出参地址, 索引, this)` 三条，出参是局部或字段
   的**地址**（`lea edi,[esp+0xc0]`、`lea eax,[esi+0x78]`、`lea eax,[esi+0xb8]`），参数里没有任何
   表面指针。所以无论接收者是谁，它都**不可能**改写槽 0。

| 站点 | 接收者 | 实参（oldest push first） | 出参去哪 |
|---|---|---|---|
| `0x48D097` | `*([esp+0x44])` | `edi` / `[edx+0x14]` / `eax` | `[esp+0xc0]` |
| `0x48D0AE` | `*([esp+0x44])` | `esi` / `[esi+0x18]` / `eax` | 旧 `esi`（`&[edi+0x78]`） |
| `0x48D0C7` | `*([esp+0x48])` | `eax` / `[esi+0x1c]` / `ecx` | `[edi+0xb8]` |
| `0x48D9F5` | `*([esp+0x44])` | `edx` / `[edi+0x14]` / `eax` | `[esp+0x80]` |
| `0x48DA07` | `*([esp+0x44])` | `eax` / `[edi+0x18]` / `ecx` | `[esi+0x78]` |
| `0x48DA1C` | `*([esp+0x44])` | `eax` / `[edi+0x1c]` / `ecx` | `[esi+0xb8]` |

作为对照，R48A 的保存点**确实**在 `P` 上：`0x490148 push esi` 之后 `0x49014B call [eax+0x98]`，
`esi = [ebp+0x10]`。

因此更正为：**R49 §7 里「`+0x98` 是 GetRenderTarget」只对 `0x49014B` 成立；绘制块里的六个
`+0x98` 站点接收者不是 `P`，不能当作「设备目标被读过」的证据**。它们不改变本节结论——
「没有再次设置」靠的是第 5 节那 47/1 的统计，不是这六个站点。

---

## 7. 尚未解析、可能影响目标绑定的调用边界

三段里除了上面 12 处设备调用，还有 16 处直接调用与 36 处其它对象的间接调用。按「能不能碰到
`P` 的 `+0x94`」分三类：

**（a）直接调用，函数体已扫，体内没有 `[reg+0x94]`**

| 站点 | 目标 | 函数体 | 体内 `+0x94` |
|---|---|---|---|
| `0x4902A9` | `0x425C00` | `0x425C00`–`0x4262E4` | 无 |
| `0x48CE76` | `0x48AA10` | `0x48AA10`–`0x48B557` | 无 |
| `0x48D9DC` | `0x48B560` | `0x48B560`–`0x48C065` | 无 |

**（b）导入函数，只可能是算术**

`0x48C9BB`/`0x48C9EA`/`0x48D382`/`0x48D3B1` 是 `modf`（`api-ms-win-crt-math`）；
`0x48CF53`/`0x48CFF5` 是 `D3DXVec3TransformCoord`；`0x48CF39` 是 `D3DXMatrixRotationYawPitchRoll`；
`0x48D007` 是 `D3DXMatrixLookAtLH`；`0x48CECF` 是 `jmp [0x5A4730]` 的 thunk（12 字节）。

**（c）接收者不是 `P`、函数体未追的间接调用**

| 站点 | 接收者 |
|---|---|
| `0x4901C8` | `[ebx+0x10]`（本方法的 `this`） |
| `0x490243` | `[ebx+0xC]` |
| `0x490313` | `[ebx+0x30]` |
| `0x49024E` | `*([ebp+0x14])` 的虚表槽 `+0xD0`（先取方法指针再 `call esi`） |
| `0x49025F` | `*([ebp+0x14])` 的 `+0x88` |
| `0x48C97A` / `0x48CB52` | `*([ebp+0x14])` 的 `+0x14` / `+0x10` |
| `0x48D334` / `0x48D345` / `0x48D521` | 同族 |

这些调用**没有收到 `P`**（实参里没有从设备槽取的值），但它们体内是否通过全局指针拿到设备，
静态这一轮没有追。这就是断点：**「范围内没有第二次设置」是扫描结论，不是全程序结论**；
`0x48AA10` / `0x48B560` 也只查了一层，它们再往外调的东西没有展开。

---

## 8. 四种情形下能确认的目标面

（R49B 更正：原表把「池失败」写成「NULL（无颜色目标）」并把「设备拒绝」单列，两者其实是
**同一个被拒请求**。下表按 `rounds/r49b/REPORT.md` 第 3 节重写。）

| 情形 | 送给设备的请求 | 请求结果 | 绘制时槽 0 | 分级 |
|---|---|---|---|---|
| **跳过设置**（`0x49013D je 0x4901BC`） | 无 | 无 | 进入本方法之前已绑的表面，身份 UNKNOWN | 未发生绑定 **PROVEN** / 身份 **UNKNOWN** |
| **传入 NULL**（池没产出表面） | `(0, NULL)` | **`D3DERR_INVALIDCALL`** | 进入本方法之前已绑的表面（就是 `0x49014B` 存进 `[ebp-0x10]` 的那个句柄），身份 UNKNOWN | 请求 **PROVEN** / 被拒 **API-SPEC** / 状态不变 **API-SPEC** / 身份 **UNKNOWN** |
| **传入非空表面、返回值未检查** | `(0, surface)` | 未读 | 被接受 → 池化 RTT 的 level-0 表面；被拒 → 进入本方法之前的绑定 | **CONDITIONAL**（两者代码不可区分） |
| **设置成功且其间保持** | `(0, surface)` | 成功 | **池化 RTT 的 level-0 表面** | 接口 PROVEN / 身份 UNKNOWN / 范围内未被改写 PROVEN |

四种情形里，**只有「跳过设置」和「传入 NULL」能被静态定位到「没有改变槽 0」这一步**；
后两种都取决于一个没人读的 HRESULT。前两种的差别是：跳过时本方法什么都没做；传入 NULL 时
本方法发了一个**被规范拒绝**的请求，所以槽 0 里仍是原来那张表面 —— 不是空的，也不是被解绑的
（`[ebp-0x10]` 里那个句柄就是它，`0x490376` 还会把它再放回去）。

> **R49C 追加（时点）**：本表写的是 `0x49019B` 返回那一刻（T1）的结论。要把它说到
> `0x48D16D` / `0x48DB48`（T2），还需「其间绑定保持」这条前提，四行的 T2 分级都是 CONDITIONAL。
> 见 §12 与 `rounds/r49c/REPORT.md`。

---

## 9. 三级证据 + 一句结论

| 问法 | 答案 | 依据 |
|---|---|---|
| 代码里有没有这次绑定 | **有**，PROVEN | `0x49019B ff 90 94 00 00 00`，实参 `(P, 0, [ebp-0x1c])` |
| 进入绑定分支（谓词成立） | **CONDITIONAL** | 依赖 `[ebx+0x158]`/`[ebx+0x15c]`/`[ebx+0x1c8]`/`[ebx+0x220]` 四个运行期字段 |
| 调用返回成功 | **不可观测**；`(0, NULL)` 那条按规范**必定失败** | `0x4901A1` 直接覆盖 `eax`；块内四处 HRESULT 全被丢弃；`D3DERR_INVALIDCALL` 见第 11 节 |
| 绘制时绑定仍有效 | **CONDITIONAL** | 需要「被接受」+「未跳过」；「未被改写」已在此范围内证明 |
| 若绑定成功，则绘制时仍是它 | **PROVEN（范围内）** | 三段里 `[reg+0x94]` 只有 `0x49019B` 一处 |
| `pc36334` 当帧执行 / 写出像素 | **UNKNOWN** | 需要运行期证据 |

**可直接写进 Runtime 开发记录的一句：**

> 槽 0 在 `0x48D16D` / `0x48DB48` 上只有在这三条同时成立时才是 `0x49019B` 传入的池化 RTT
> level-0 表面：`0x49013D` 谓词成立、`0x49019B` 的请求被接受、三个扫描范围内无再次设置（已证）。
> 「请求被接受」在镜像里不可观测（`0x4901A1` 直接覆盖 HRESULT）；若上游 `CreateTexture` 或
> `GetSurfaceLevel` 失败，送进去的是 `(0, NULL)`，该请求按规范返回 `D3DERR_INVALIDCALL`、槽 0
> **保持原绑定**，所以这时绘制落在进入本方法之前的目标上 —— 不是空槽，也不是被解绑。运行时只能
> 记录「绘制时槽 0 未被改写」和「进绑定块时池是否拿到表面」。

---

## 10. 自检、与 R49 / R48A 的关系、最短证据链

自检（`plan_r49a_check.py`）覆盖：fixture 身份（sha / 字节 / 断言数 / 基线 / 时间戳 / 样本 sha）、
文档内一致性（`+0x94` 唯一、`+0xAC` 唯一、12 处设备调用的偏移集合、`+0x98` 六站点的接收者与
实参元组、`0x48D16D`/`0x48DB48` 的 `(5,0,2)`、47 处总体与上下边界、三处直接边界的函数体、
四个导入名）、分级、冻结前序（R49 / R48A / R48 / R47 / R46E）、报告节数与地址集、README 与
忽略规则、范围族（只提交本轮、无草稿探针）。

与 R49 的关系：**不改 R49 的四站点定性，只收紧 §7 的一句**。R49 说「绘制块里的 `+0x98` 是
`GetRenderTarget`，只读」——「只读」这半句仍然成立（形状是 `(索引, 出参)`），但「是设备的」这半句
在本轮被否掉：接收者是 `*([esp+0x44])`。R49 的 `CONDITIONAL` / `UNKNOWN` 分级不变。

与 R48A 的关系：**给它的「接口 PROVEN」加一个前提**——那个 `SetRenderTarget` 的返回值没有任何人看，
而且它拿到的表面可能是 `NULL`（第 3 节）；`NULL` 那条按规范会被拒（第 11 节）。R48A 的锚点、槽号、
表面来源一字未动。

**支持「绘制时槽 0 未被改写」的最短证据链**（五步）：

1. `0x49019B ff9094000000`：`SetRenderTarget(0, [ebp-0x1c])`，`eax` 是 HRESULT；
2. `0x4901A1 8b06`：下一条指令就把 `eax` 覆盖，块内再无任何 `eax` 读取或分支；
3. `0x4901BC`→`0x490345`：主方法里 `[reg+0x94]` 只有第 1 步那一处（工具按全 `.text` 统计，
   该区间命中 1 次）；
4. `0x48C850`–`0x48DBE7`：两个 helper 全体 0 次（最近的下方 `0x48C816`、上方 `0x48E3CE`）；
5. `0x48D160 8b4c2420` / `0x48D16A 8b01` / `0x48D16D ff9044010000`：绘制与绑定作用在**同一个**
   `[esp+0x20]`（helper2 同构 `0x48DB3B` / `0x48DB45` / `0x48DB48`）。

**限制**：

- 「成功」这件事静态不可观测（第 2 节），所以第 5 步只能支撑「没有被改写」，不能支撑「绑定的是
  那张 RTT」；
- 失败的上游后果可证（送给设备的是 `(0, NULL)`，按规范被拒、槽 0 不变），但「会不会失败」是运行期
  问题，本轮没跑；
- 六个 `+0x98` 站点的接收者身份（`*([esp+0x44])` 到底是什么对象）没有定名，只证了「不是 `P` 的
  同一个表达式」与「参数形状是查询」；
- 第 7 节（c）类间接调用的函数体没有追，所以结论的边界是「扫描范围」而不是「全程序」。

---

## 11. R49B 校正：`(0, NULL)` 是被拒请求，不是成功解绑

R49A 在 §3、§4、§8、§9 里按「`SetRenderTarget` 接受 `NULL`，解绑该槽，并返回 S_OK」推导，
把池失败路径的结果写成了「槽 0 是 NULL（无颜色目标）」。**这条 API 语义前提是错的**，R49B 按
Microsoft Learn 的 Return value 与参数说明更正：

> `IDirect3DDevice9::SetRenderTarget`：
> 「This method will return D3DERR_INVALIDCALL if either: pRenderTarget = NULL and
> RenderTargetIndex = 0; pRenderTarget is != NULL and the render target is invalid.」
> 参数 `pRenderTarget`：「If NULL, the color buffer for the corresponding RenderTargetIndex is
> disabled. **Devices always must be associated with a color buffer.**」
> 来源：`https://learn.microsoft.com/en-us/windows/win32/api/d3d9/nf-d3d9-idirectd3ddevice9-setrendertarget`

三步必须分开写：

| 步 | 断言 | 证据 | 分级 |
|---|---|---|---|
| 1 | 送给设备的请求是 `(RenderTargetIndex=0, pRenderTarget=NULL)` | `0x490198 6a00 push 0`（字面量） + `0x490193 ff75e4 push [ebp-0x1c]`，而该槽在 `0x490117` 被清 0、两条失败路线都不写它（`0x4284A6 ret 0x10`；`0x4284B7` 不检查 `GetSurfaceLevel`） | **PROVEN**（静态） |
| 2 | 该请求失败 | 上引 Return value 的两个条件之一 | **API-SPEC**（确定性，不是镜像证据） |
| 3 | 调用方丢弃 HRESULT 并继续 | `0x4901A1 8b06` 立即覆盖 `eax`；`[0x4901A1, 0x4901B6)` 无任何 `eax` 读取；其后三处 `test/cmp eax` 测的是 `[ebx+0x124]` 与循环计数器（`0x490265`/`0x4902E1`）；`0x4901CF`/`0x490270`/`0x49027A`/`0x4902E3` 四个条件跳转都不看它 | **PROVEN**（静态） |

结论上的三个改动：

1. **`(0, NULL)` ≠ 成功**：返回 `D3DERR_INVALIDCALL`，「解绑成功」这个说法作废；
2. **槽 0 不是空的**：被拒的请求不改变状态，槽 0 仍是进入本方法之前那张表面 —— 也就是
   `0x49014B` 用 `GetRenderTarget(0, &[ebp-0x10])` 存下来的句柄（`0x490376` 之后还会把它放回去），
   只是**表面身份 UNKNOWN**；
3. **「最坏分支是解绑」作废**：两条静默分支都保留原绑定，最坏情况是**想要的 RTT 没进槽 0**。

四种情形（跳过 / 传入 NULL / 传入非空但未检查 / 成功且保持）的完整表在
`rounds/r49b/REPORT.md` 第 3 节；§8 已按它重写。R49A 的 `hresult`、`upstream`、`window`、
`get_render_target_sites`、`boundaries` 五个块**一字未改**，`scenarios` 只有
`branch_a_pool_failed` 一格被更正，原措辞保留在 fixture 的 `amendments.corrections[].was` 里。

---

## 12. R49C 校正：§8 那张表是 T1 的答案

R49C（`rounds/r49c`）不重复本轮的扫描，也不改本轮的 fixture；它只指出 §8 那张表的适用时点：
表里「绘制时槽 0 / 目标面」一列，填的是 `0x49019B` 返回时（T1）的事实。从 T1 到
`0x48D16D` / `0x48DB48`（T2）还需要一条**保持前提**——其间没有 `SetRenderTarget(0, *)`。
这条前提在 §5 的三段范围内可证（`[reg+0x94]` 只有 `0x49019B` 一处，47 处，边界 `0x48C816` /
`0x48E3CE`），但 §7 里那些体内未追的间接调用没有排除，所以 T2 只能记 CONDITIONAL。

本轮不受影响的部分：`hresult` 块（HRESULT 从未被读）、`upstream` 块（两条失败路线都不写出参）、
`window` 块的 47/1 统计、`get_render_target_sites` 的六个 `+0x98` 接收者、`boundaries` 的未解析
清单，以及 §10 的最短证据链前四步。
