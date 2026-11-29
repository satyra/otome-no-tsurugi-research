# R49B `(0, NULL)` 是被拒请求：`D3DERR_INVALIDCALL`，槽 0 保持原绑定

- 基线：`c7ac378`（R49A）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`，
  ImageBase `0x400000`，映射镜像 2,222,080 字节
- 性质：**仅原版离线静态逆向**。未启动、附加或注入商业原版；未操作模拟器 / ADB / APK；未修改运行时；
  未改 Rust / Android
- 证据：`rounds/r49b/fixtures/R49B-NULL-TARGET-20261128T171243Z.json`，sha256
  `bcd1af05dfac9d8bd1154eca2532ab9b352592f72957cd14db879e952c0ee924`（11,393 字节），
  `r49b_null_target.py` **44** 条断言全过后才写 JSON，重跑两次逐字节相同
- 前提（沿用，不重新论证）：R49A 的「HRESULT 在 `0x4901A1` 被覆盖、从未被读」；R49 的四个
  `CreateVertexBuffer` 与两个 helper 的首个 `DrawPrimitive`；R48A 的 `0x49019B = SetRenderTarget(0, ·)`
- 本轮只回答：池失败路径送到设备的是什么请求，按 API 规范它的结果是什么，以及两个首个 `Draw`
  执行时槽 0 里到底是什么

---

## 1. 结论先说

R49A 按「`SetRenderTarget` 接受 `NULL`，解绑该槽，并返回 `S_OK`」推导，把池失败路径写成
「槽 0 是 `NULL`（无颜色目标）」。**那个 API 前提是错的。** 按 Microsoft Learn 的 Return value，
`RenderTargetIndex = 0` 且 `pRenderTarget = NULL` 时返回 **`D3DERR_INVALIDCALL`**：请求被拒绝，
槽 0 保持原有表面。

三步必须分开，混在一句话里就会得出相反的结论：

| 步 | 断言 | 证据类型 | 分级 |
|---|---|---|---|
| 1 | 送给设备的是 `(RenderTargetIndex=0, pRenderTarget=NULL)` | 镜像 | **PROVEN**（静态） |
| 2 | 这个请求**失败**（`D3DERR_INVALIDCALL`），不改变设备状态 | API 规范 | **API-SPEC** |
| 3 | 调用方覆盖 HRESULT，控制流照旧走到两个 Draw | 镜像 | **PROVEN**（静态） |

于是两个首个 `Draw` 执行时：

| 问法 | 答案 | 分级 |
|---|---|---|
| 槽 0 是空的吗 | **不是**。被拒的请求不动状态 | **API-SPEC** |
| 槽 0 是那张池化 RTT 吗 | 只有「请求被接受」那条才是；`(0, NULL)` 那条不是 | 请求 **PROVEN** / 拒绝 **API-SPEC** |
| 槽 0 里到底是哪张表面 | 进入本方法之前已绑的那张，也就是 `0x49014B` 存进 `[ebp-0x10]` 的句柄；**身份 UNKNOWN** | 存在 **PROVEN** / 身份 **UNKNOWN** |
| 这一帧执行了 Draw 并写出像素 | 不可判定 | **UNKNOWN** |

一句话版本见第 9 节末尾。

---

## 2. 规范原文

来源：<https://learn.microsoft.com/en-us/windows/win32/api/d3d9/nf-d3d9-idirectd3ddevice9-setrendertarget>

> **Return value**
> If the method succeeds, the return value is D3D_OK. This method will return D3DERR_INVALIDCALL
> if either:
> - pRenderTarget = **NULL** and RenderTargetIndex = 0
> - pRenderTarget is != **NULL** and the render target is invalid.

> **pRenderTarget**
> Pointer to a new color buffer. If **NULL**, the color buffer for the corresponding
> RenderTargetIndex is disabled. **Devices always must be associated with a color buffer.**
> The new render-target surface must have at least D3DUSAGE_RENDERTARGET specified.

两条要点：

1. 索引 0 + `NULL` 是**显式列出的失败条件**，不是「合法的解绑」；
2. 「设备必须始终关联一个颜色缓冲」——所以索引 0 也不可能被这个调用清空。

这不是镜像证据，也不是运行期观测，而是 API 契约。工具把它作为 `api_contract` 块整体记录，
`provenance` 字段写明 `external API contract (Microsoft Learn), NOT image evidence`，
以免以后被当成反汇编发现。

---

## 3. 第一步：请求确实是 `(0, NULL)`

### 3.1 索引是字面量 0

```
00490196  8b06            mov  eax,dword ptr [esi]      ; 虚表
00490198  6a00            push 0                        ; ★ RenderTargetIndex = 0
0049019a  56              push esi                      ; this = P
0049019b  ff9094000000    call dword ptr [eax + 0x94]
```

`0x490198` 是 `push imm8`，`6a 00`，不是从栈槽或循环变量取的（R48A 的「槽号是常量 0」在此
得到第二次确认）。

### 3.2 表面实参是那个被清 0 的槽

```
00490117  c745e400000000  mov  dword ptr [ebp - 0x1c],0
...
0049018e  e8fd80f9ff      call 0x428290                  ; 池
00490193  ff75e4          push dword ptr [ebp - 0x1c]     ; ★ pRenderTarget
```

调用方在池调用**之前**把 `[ebp-0x1c]` 清 0（`0x490110`/`0x490117` 把两个出参槽都清），
池只在成功时才写它。有两条路线让它保持 0：

**路线 A：`CreateTexture` 失败**

```
0042848b  ff505c        call dword ptr [eax + 0x5c]
0042848e  85c0          test eax,eax
00428490  7917          jns  0x4284a9                 ; 成功才去取 level-0
004284a6  c21000        ret  0x10                     ; ★ 两个出参一个都不写
```

失败块内没有任何内存写（工具对 `[0x42848E, 0x4284A6)` 逐条核对 `mov [mem],…`，结果为空），
所以 `entry+0x28`/`entry+0x2c` 仍是 `0x428461`/`0x428468` 清的那个 0。

**路线 B：`GetSurfaceLevel` 失败**

```
004284ab  8d772c        lea  esi,[edi + 0x2c]          ; &entry+0x2c
004284ae  56            push esi
004284b4  ff5048        call dword ptr [eax + 0x48]     ; GetSurfaceLevel(tex,0,&out)
004284b7  8b0e          mov  ecx,dword ptr [esi]        ; ★ 直接取输出，不看 HRESULT
```

`entry+0x2c` 在 `0x428468` 被清 0，失败时不会被写，于是同样压 0。**两条路线汇合到同一个请求。**

---

## 4. 第二步：请求失败，状态不变

按第 2 节的 Return value，`(0, NULL)` 命中第一个失败条件，返回 `D3DERR_INVALIDCALL`。
「失败」在 D3D9 里意味着**请求没有被应用**：设备状态保持调用前的值。再叠加参数说明里的
「设备必须始终关联一个颜色缓冲」，可以确定：

- 槽 0 **不会**变成空；
- 槽 0 **不会**被「解绑」；
- 槽 0 里仍是调用前那张表面。

这一步的每一句都来自 API 契约（**API-SPEC**），镜像里没有、也不可能有对应指令——它描述的是
设备实现的行为，不是这段代码的行为。要把它变成运行期事实，需要 Debug 层或 PIX 抓帧，本轮没做。

---

## 5. 第三步：HRESULT 被覆盖，两个 Draw 照旧执行

```
0049019b  ff9094000000    call dword ptr [eax + 0x94]    ; 返回值在 eax
004901a1  8b06            mov  eax,dword ptr [esi]       ; ★ 下一条就覆盖
```

`[0x4901A1, 0x4901B6)` 内没有任何指令把 `eax` 当源操作数、当内存基址、或喂给 `test/cmp`
（工具逐条检查全部操作数，结果为空）。所以不管返回的是 `D3DERR_INVALIDCALL` 还是 `D3D_OK`，
这段代码都不会分支。

后面确实有三处 `test/cmp eax`，但它们的主语不是 HRESULT：

```
00490265  8b8324010000    mov  eax,dword ptr [ebx + 0x124]  ; 元素个数
0049026e  85c0            test eax,eax
00490278  85c0            test eax,eax
004902e1  3bc7            cmp  edi,eax                     ; 循环计数器
```

主方法里 `[0x4901A1, 0x490350)` 只有四个条件跳转（`0x4901CF jne`、`0x490270 je`、
`0x49027A je`、`0x4902E3 jb`），没有一个依赖绑定返回值。因此：

- `0x490270 je 0x490324` 只跳过 helper1，helper2 在 `0x490345` 无条件到达（helper1 的调用点是
  `0x4902CF`，只在 `[ebx+0x124] != 0` 时到达）；
- 两个 helper 各只有一个 `ret`，首个 Draw 之前没有任何跳转越过它；
- **请求被拒与请求被接受的控制流完全一致**，差别只在设备状态。

---

## 6. 两个首个 `Draw` 的目标绑定：四情形

`0x48D16D`（helper1）与 `0x48DB48`（helper2）都是
`DrawPrimitive(5 TRIANGLESTRIP, 0, 2)`，`this` 来自 `[esp+0x20]`（即 `P`；序列是
`0x48D160 mov ecx,[esp+0x20]` / `0x48D16A mov eax,[ecx]`，helper2 同构 `0x48DB3B` / `0x48DB45`）。

范围内（`0x49019B`–`0x490350` 与两个 helper 全体）`call [reg+0x94]` 只有 `0x49019B` 一处；
全镜像 47 处，离 helper 区段最近的上下界是 `0x48C816` 与 `0x48E3CE`。所以绘制时槽 0 没有被
再次设置——这一条沿用 R49A 的三段扫描，不外推为全程序结论。

| 情形 | 送给设备的请求 | 请求结果 | 绘制时槽 0 | 分级 |
|---|---|---|---|---|
| **跳过设置** `0x49013D je 0x4901BC` | 无 | 无 | 进入本方法之前已绑的表面 | 未发生绑定 **PROVEN** / 身份 **UNKNOWN** |
| **传入 NULL**（池没产出表面） | `(0, NULL)` | **`D3DERR_INVALIDCALL`** | **进入本方法之前已绑的表面**，即 `0x49014B` 保存的句柄 | 请求 **PROVEN** / 拒绝 **API-SPEC** / 状态不变 **API-SPEC** / 身份 **UNKNOWN** |
| **传入非空表面、返回值未检查** | `(0, surface)` | 未读 | 被接受 → 池化 RTT 的 level-0 表面；被拒 → 原绑定 | **CONDITIONAL**（代码不可区分） |
| **设置成功且其间保持** | `(0, surface)` | 成功 | **池化 RTT 的 level-0 表面** | 接口 **PROVEN** / 身份 **UNKNOWN** / 范围内未改写 **PROVEN** |

第二行与第四行的差别只在设备状态，不在代码路径；第一行与第二行的差别是「什么都没做」 vs
「发了一个被拒的请求」——**两者的槽 0 是同一张表面**，但第二种情况下这段代码自以为绑成了。

> **时点提示（R49C 追加）**：本表最后一列「绘制时槽 0」其实是 **T1 的答案**——即 `0x49019B` 返回时
> （或设置块被跳过时）槽 0 里是什么。要把它说到 `0x48D16D` / `0x48DB48`，还必须显式加上一条
> **保持前提**（其间没有 `SetRenderTarget(0, *)`），而这条前提只在三个扫描范围内可证，不是全程序
> 结论。所以延到 Draw 时，四行的分级都降为 **CONDITIONAL**。详见 `rounds/r49c/REPORT.md` 第 4 节。

「传入非空表面被拒」这一分支不是凑数：Return value 的第二个条件（`pRenderTarget != NULL` 且
目标无效）就是它，例如深度模板与颜色缓冲不匹配（同一页的 Remarks 列了三条限制）。

---

## 7. 那张「旧表面」为什么可证存在

```
00490142  8d4df0        lea  ecx,[ebp - 0x10]
00490145  51            push ecx                     ; &保存槽
00490146  6a00          push 0                       ; 索引 0
00490148  56            push esi                     ; this = P
00490149  8b06          mov  eax,dword ptr [esi]
0049014b  ff9098000000  call dword ptr [eax + 0x98]  ; GetRenderTarget(0,&[ebp-0x10])
```

进入绑定块时，这段代码**先把槽 0 的当前表面取出来存进 `[ebp-0x10]`**。这证明：

1. 槽 0 在 `0x49019B` 之前**已经有**一张表面（设备必须有关联的颜色缓冲，`GetRenderTarget`
   返回的就是它）；
2. 那张表面的句柄在栈上可寻址，`0x490376` 之后还会用它：

```
0049036e  ff75f0        push dword ptr [ebp - 0x10]
00490371  8b06          mov  eax,dword ptr [esi]
00490373  6a00          push 0
00490375  56            push esi
00490376  ff9094000000  call dword ptr [eax + 0x94]  ; SetRenderTarget(0, 旧表面)
```

两个首个 Draw 都在 `0x49036E` **之前**，所以绘制发生时槽 0 里是：被接受 → 新 RTT；
被拒或跳过 → 这张旧表面。两种情况下都**不是空**。

身份仍然 UNKNOWN：镜像里没有任何别名证据说明这张旧表面属于哪个纹理（R48A 对「资源身份」的
分级不变）。

---

## 8. 对 R49A / R48A 的更正

三条更正，原措辞逐字保留在 R49A fixture 的 `amendments.corrections[].was` 里：

| id | 原措辞（R49A） | 更正后 | 类型 |
|---|---|---|---|
| `null_request_is_not_success` | 「`SetRenderTarget` 接受 `NULL`（解绑该槽），按 API 语义这次调用还会返回 `S_OK`」 | 索引 0 + `NULL` 返回 `D3DERR_INVALIDCALL`，请求被拒 | API 语义错误 |
| `null_request_does_not_empty_slot_zero` | 「槽 0 是 `NULL`（无颜色目标）」，graded PROVEN | 槽 0 是进入本方法前的表面，身份 UNKNOWN；PROVEN 只适用于「压进去的是 0」 | 设备状态错误 |
| `the_worst_branch_is_not_an_unbind` | 「最坏的分支是把槽 0 解绑」 | 两条静默分支都保留原绑定；最坏情况是想要的 RTT 没进槽 0 | 风险表述错误 |

R49A 里**未改动**的部分：`hresult` 块（HRESULT 从未被读）、`upstream` 的失败不写出参、
`window` 的 47/1 统计、`get_render_target_sites` 的六个 `+0x98` 接收者、`boundaries` 的
未解析清单。R48A 的锚点、槽号、表面来源同样一字未动。

---

## 9. 分级与一句结论

| 问法 | 答案 | 依据 |
|---|---|---|
| 请求是 `(0, NULL)` | **PROVEN**（静态） | `0x490198` 字面量 0；`0x490193` 压的是 `0x490117` 清 0 且两条失败路线都不写的槽 |
| 该请求失败 | **API-SPEC** | Return value 的第一个条件 |
| 失败后状态不变 | **API-SPEC** | 同上 + 「设备必须始终关联一个颜色缓冲」 |
| 槽 0 里旧表面存在 | **PROVEN** | `0x49014B GetRenderTarget(0,&[ebp-0x10])` |
| 旧表面的身份 | **UNKNOWN** | 无别名证据 |
| 代码里有这两个 Draw | **PROVEN** | `0x48D16D` / `0x48DB48`，`(5,0,2)` |
| 在指定条件下可达 | **PROVEN** | helper2 无条件；单出口；首个 Draw 前无绕过跳转 |
| 当帧执行 / 写出像素 | **UNKNOWN** | 需运行期证据 |

**可直接写进 Runtime 开发记录的一句：**

> `0x49019B` 在池失败时请求的是 `SetRenderTarget(0, NULL)`，按 D3D9 规范返回
> `D3DERR_INVALIDCALL`——请求被拒、槽 0 保持进入本方法前的那张表面（不是空槽，也没有被解绑）。
> **这半句是 T1（返回那一刻）的结论。** 调用方丢弃 HRESULT 后照常执行 `0x48D16D` / `0x48DB48`，
> 所以这两个 Draw 的目标要么是新绑的池化 RTT level-0，要么是原来那张不可命名的表面，静态无法
> 区分，需要抓帧才能定。

这条**取代 R49A §9 的那一句**。Runtime 开发记录里若已抄入旧句（「上游 `CreateTexture` 失败会把它
绑成 `NULL`」），请整句替换：旧句里的「解绑」「空槽」「S_OK」三种说法全部作废。

> **R49C 追加**：上面第二句（两个 Draw 的目标）属于 **T2**，需要「其间绑定保持」这一前提，因此它的
> 分级是 CONDITIONAL，不能与第一句并列成同一条结论。条件式的替换版见 `rounds/r49c/REPORT.md`
> 第 8 节。

---

## 10. 自检、最短证据链、限制

自检（`plan_r49b_check.py`）覆盖：fixture 身份（sha / 字节 / 断言数 / 基线 / 时间戳 / 样本 sha）、
`api_contract` 的三条原文与来源、三步的地址与分级、两条 NULL 路线、`test eax` 的真实主语、
四情形表、保存/还原站点、范围内唯一 `+0x94`、冻结前序（R49A / R49 / R48A / R48 / R47）、
报告地址集与结论句、README 与忽略规则、范围族。

**回归检测**（本轮新增，写给以后改坏的人）：

- 把 `(0, NULL)` 标成成功（`hresult` 不是 `D3DERR_INVALIDCALL`，或出现 `S_OK`）→ 失败；
- 把该失败请求标成「槽 0 已解绑 / 空槽」（live 字段出现 `NULL`、`no colour target`）→ 失败；
- 把四情形压回三种、或丢掉任一条 → 失败。

**支持「槽 0 不是空的」的最短证据链**（五步）：

1. `0x490198 6a00`：索引是字面量 0；
2. `0x490193 ff75e4` + `0x490117`：表面实参是一个被清 0、且两条失败路线都不写的槽；
3. `0x4284A6 c21000` / `0x4284B7`：`CreateTexture` 与 `GetSurfaceLevel` 失败都不会写它；
4. `0x4901A1 8b06`：HRESULT 被覆盖，`0x49026E`/`0x490278` 的 `test eax` 测的是 `[ebx+0x124]`；
5. `0x490142`/`0x49014B` + `0x49036E`/`0x490376`：这段代码自己把槽 0 的旧表面存下来又放回去。

**限制**：

- 「请求被拒」是规范结论，不是本镜像的观测；要坐实需要 Debug 运行时或抓帧，本轮未跑；
- 旧表面的**身份**仍然 UNKNOWN，本轮的更正只是把「空」改成「有，但不可命名」；
- 四条情形里「非空但被拒」的具体触发条件（例如深度模板不匹配）本轮没有逐条核对；
- 第 5 节「范围内无再次设置」沿用 R49A 的三段扫描，不外推为全程序结论。

---

## 11. R49C 校正：这张四情形表给的是 T1 的答案

R49C（`rounds/r49c`）只修一件事：**§6 那张表的适用时点**。表里最后一列叫「绘制时槽 0」，
但填进去的都是 `0x49019B` 返回那一刻的事实；要把它们说到 `0x48D16D` / `0x48DB48`，中间还差一条
「其间没有重新设置」的前提。

三条改动，原措辞逐字保留在 R49C fixture 的 `corrections[].was`（运行时从本轮的 fixture 读出）：

| 项 | 本轮写法 | 改动 |
|---|---|---|
| 表的列 | 单列「绘制时槽 0」，四行全填 | 拆成 T1 / T2 两列；T2 每行都是 CONDITIONAL |
| 第四行 | 情形名 `succeeded_held`，直接写「池化 RTT 的 level-0 表面」 | 改名 `nonnull_accepted`：T1 是「传进去的那张」，T2 才谈保持 |
| 第一行 | 跳过行直接点名「进入本方法之前已绑的表面」 | 跳过只在 T1 证明「本块没改绑定」 |

不动的部分：`(0, NULL)` 的请求与 `D3DERR_INVALIDCALL`、`0x4901A1` 覆盖 HRESULT、47/1 的目标扫描
与两个边界、`0x49014B` 保存 / `0x490376` 还原、两个 Draw 的地址与实参。**本轮的 fixture 与工具
一个字节未改**，R49C 只改措辞与报告，不改证据。
