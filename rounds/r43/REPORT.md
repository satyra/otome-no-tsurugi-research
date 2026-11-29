# R43 回调对象如何进入 `0x4C8BB0`，以及 `0x46E910` 的第一实参由谁提供

- 基线：`8b1a74d`（R42A）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`
- 性质：**仅原版离线静态逆向**。未启动、附加或注入商业原版；未操作模拟器 / ADB / APK；
  未修改运行时；模型保持当前。
- 证据：`rounds/r43/fixtures/R43-CALLBACK-ARGS-20261121T170000Z.json`，sha256
  `d4bef691b0d00520dc0fd07bb2643617f66ef1b73df0192fbea4c9e9db45e12b`（11,853 字节），
  `r43_callback_args.py` **93** 条断言全过后才写 JSON、重跑两次逐字节相同。

本轮把两个对象分开：`0x476327` 组装的那个东西到底是什么、怎么传进 `0x4C8BB0`；
`0x46E910` 又属于谁、它的第一实参由谁给。结论是它们**没有调用关系** —— R42 把它们读成
「同一个类型的第 11 槽」是地址算术的巧合。

---

## 1. 结论摘要

### ① 传递方式：按值放在调用者的出参区（PROVEN）

`0x476327` 到 `0x47633A` 就是全部：

```
0x476327  83 ec 28              sub  esp,0x28          ; 在出参区留出 0x28 字节
0x47632A  8b cc                 mov  ecx,esp           ; ecx = 对象基址
0x47632C  56                    push esi               ; arg2 = [edi+0x1aa8]
0x47632D  c7 01 a0 ea 5b 00     mov  dword [ecx],0x5beaa0
0x476333  89 79 04              mov  [ecx+4],edi
0x476336  50                    push eax               ; arg1 = 0x47E250 的返回
0x476337  89 49 24              mov  [ecx+0x24],ecx    ; 自指针
0x47633A  e8 71 28 05 00        call 0x4c8bb0
```

对象地址虽然在调用前就放在 `ecx` 里（`0x47632A mov ecx,esp`），但它既没有作为显式实参
压栈，也不是被调方的 `this` —— `0x4C8BB0` 用 `[ebx+0x34]`（即对象 `+0x24` 的自指针）
把它找回来。这不是「传指针」，是**按值放在出参区**。

### ② 被调方三处访问点与 `ret 0x30`（PROVEN）

| 位置 | 指令 | 含义 |
|---|---|---|
| `0x4C8BBD` | `8b 6b 04` `mov ebp,[ebx+4]` | `ebx+4` 是返回地址（cookie 种子用它），故 `ebx+8` 起才是实参 |
| `0x4C8BF1` | `8b 43 08` → `[ebp-0xF0]` | **arg1** |
| `0x4C8BFA` | `8b 43 0C` → `[ebp-0xF4]` | **arg2** |
| `0x4C8D7F` / `0x4C9167` | `8b 4b 34` | `ebx+0x34` = 对象 `+0x24`，即自指针 |
| `0x4C919C` | `c2 30 00` `ret 0x30` | `0x30 = 0x28`（对象）`+ 8`（两个实参），调用者之后没有再动 `esp` |

`0x47633F` 紧跟 `mov ecx,edi`，**没有** `add esp,0x28`，所以这 0x28 字节只能由被调方清 ——
和 `ret 0x30` 对上。这是「按值」的独立第二重证据，与自指针无关。

### ③ 这个对象是 `std::function` 的实现类，不是「2-dword 值类型」

它的 vftable 在 `0x5BEAA0`，**六个槽**（`0x00`–`0x14`，最后一个代码槽在 `0x5BEAB4`），
逐槽的字节语义与 MSVC `_Func_impl_no_alloc` 完全对应：

| 槽 | 函数 | 体 | 对应 |
|---|---|---|---|
| `+0x00` | `0x489000` | `mov [dest],0x5BEAA0; [dest+4]=[src+4]` | `_Copy` |
| `+0x04` | `0x489000` | 同上 | `_Move` |
| `+0x08` | `0x488EF0` | 往隐藏返回槽写，读 `[this+4] → [[this+4]+0x6C]` | `_Do_call` |
| `+0x0C` | `0x488FF0` | `mov eax,0x5E2938; ret` | `_Target_type` |
| `+0x10` | `0x488EB0` | `if (flag) operator delete(this,8); ret 4` | `_Delete_this` |
| `+0x14` | `0x488ED0` | `lea eax,[ecx+4]; ret` | `_Get` |

RTTI 也对得上：`0x5BEA9C` 是一条 COL（`0x5C90E0`），其类型描述符 `0x5E3B08` 的名字是

```
.?AV?$_Func_impl_no_alloc@V<lambda_3fccaca80e07cd1610d7d6e315c8c578>@@
     V?$basic_string@_WU?$char_traits@_W@std@@V?$allocator@_W@2@@std@@ABV23@@std@@
```

即 `std::_Func_impl_no_alloc<lambda_3fccaca8…, std::wstring, std::wstring const&>` ——
一个 `std::function<std::wstring(const std::wstring&)>`。`_Do_call` 的实测参数形状
（`lea edx,[ebp-0x74]` 隐藏返回槽 + `push edi`=`[esi+0x40]` 的 `const&`）与它一致。

R42 说它是「2-dword 值类型」只因为拷贝构造只写 `[0]` 与 `[+4]`；那两笔之所以只有两个 dword，
是因为 `_Copy/_Move` 的目标就是这两笔，不是因为对象只有两个 dword。

### ④ `0x46E910` 不在这个 vftable 里：`0x5BEACC` 是相邻类的 `+0x10`

`0x5BEAA0 + 0x2C = 0x5BEACC` 这个加法没错，但结构上：

```
0x5BEAA0 .. 0x5BEAB4   回调 vftable，6 个代码槽
0x5BEAB8               0x5C916C —— 这是「下一条 vftable 的 RTTI 定位器」
0x5BEABC ..            下一条 vftable 从 0x5BEABC 开始
0x5BEACC               = 0x5BEABC + 0x10，下一条 vftable 的 slot 4
```

这两条 vftable 的类型名（都用 `vftable-4 = COL` 读出）：

| vftable | COL | 类型描述符 | 名字 |
|---|---|---|---|
| `0x5BEAA0` | `0x5BEA9C → 0x5C90E0` | `0x5E3B08` | `std::_Func_impl_no_alloc<lambda_3fccaca8…, …>` |
| `0x5BEABC` | `0x5BEAB8 → 0x5C916C` | `0x5E3748` | `.?AVLegacyGame@@`（基类 `.?AVTaskBase@@`） |

所以 `0x46E910` 是 **`LegacyGame` 的 slot 4**，不是回调的第 11 个方法。
两条旁证：

- `0x46E910` 作 `this` 用 `[edi+0x1A40]`（`0x46E993`）与 `[edi+0x1A34]`（`0x46E999`），
  远超 0x28 字节的栈临时；
- `LegacyGame` 的 vptr 只由 `0x46CC48`（构造）与 `0x46DEFC`（析构）写入，实例是
  `0x417687 push 0x1EC0 / call 0x52D288` 出来、`0x4176CA call 0x46CB70` 构造的 0x1EC0 字节对象。

### ⑤ 注册 / 保存 / 实际调用，三者分开

| 环节 | 回调对象（`0x476327`） | `0x46E910` |
|---|---|---|
| **注册** | 无「注册」动作：对象在栈上现造现传，vftable `0x5BEAA0` 由 `0x47632D` 直接写入 | 整个映像里 `0x46E910` **只出现 1 次**（`0x5BEACC`）；持有它的 vftable 只被 `0x46CC48` / `0x46DEFC` 写进对象 |
| **保存** | 保存 `{vftable, owner=edi, self}` 三项；六个槽里没有 `0x46E910` | 保存在 `LegacyGame` 实例的首 dword；实例由 `0x417687` 的 `operator new(0x1EC0)` 产生 |
| **实际调用** | **已证**：`0x4C8D91 call [eax+8]`（`_Do_call`）与 `0x4C917C call [edx+0x10]`（`_Delete_this`），全函数只有这两处经 vftable 的调用 | **未证**：没有任何静态可绑定的 `call [reg+0x10]` 指向这个实例 |

`0x4C8BB0` 的整个函数体（`0x4C8BB0..0x4C919C`，0x5EC 字节）里，带基址寄存器的间接调用
**只有 2 处**，位移分别是 `+8` 与 `+0x10`；`+0x2C` 一次也没有。

### ⑥ 撤回 R42 的第 6 跳

R42 的链是：`… → 0x4956C3 push [ebp-0x7c] → 0x46E93F mov ecx,[ebp+8]`，据此断言
「`0x4941B0` 的 arg2 = `0x46E910` 的 arg1」。这个连接靠的是把 `0x4956CC call eax` 当成
`0x46E910`，但两者对不上：

| 项 | 实测 |
|---|---|
| 站点压参 | `0x4956B2`–`0x4956C6` 连续 **7** 个 `push`，随后 `0x4956CC ff d0` `call eax` |
| `0x46E910` 的帧 | `0x46ED0D c2 0c 00` = `ret 0xC` → **3** 个栈参 |
| `0x46E910` 的 `this` | 读 `+0x1A34` / `+0x1A40`，0x28 字节的临时装不下 |
| 目标身份 | `eax` 来自 `[ecx+eax*4+0x8C]` 的运行期取值，静态不定 |

7 个实参填不进 3 个形参的帧。因此「`P` = `0x46E910` 的 arg1」**没有证据**；
`[ebp-0x7C]` 只能证到「某个动态 `call eax` 的 arg2」，目标未定。

### ⑦ 已证参数来源

| 目标 | 来源 | 等级 | 用法 |
|---|---|---|---|
| `0x4C8BB0` arg1 | `0x47E250` 的 `eax`（`ecx=edi`；`[edi+0x6C]==0` 时返回 0，`0x47E285`） | 来源 PROVEN / 类型 UNKNOWN | 只与 0 比较（`0x4C8CA0`、`0x4C8D9B`） |
| `0x4C8BB0` arg2 | `[edi+0x1AA8]`（`0x47631A`） | PROVEN | `0x4049B0` / `0x404B00` 的 `this` |
| `0x4C8BB0` arg3 | 栈上 0x28 字节临时（`0x476327`–`0x476337`） | PROVEN | 类型 `0x5BEAA0`、owner `edi`、自指针 |
| `_Do_call` arg1 | `&[ebp-0x74]`（`0x4C8D8C`） | PROVEN | `std::wstring` 隐藏返回槽 |
| `_Do_call` arg2 | `[esi+0x40]`（`0x4C8C63` → `0x4C8D8F`） | PROVEN | `const std::wstring&`，`0x4C8D4C` 的 `_wcsicmp` 也读它 |
| `_Delete_this` 实参 | `self != &temp`（`0x4C9170`–`0x4C9175`） | PROVEN | 本处为 0（栈临时），故不释放 |
| `0x46E910` arg1 | **未知** | UNKNOWN | `[ebp+8]` → `[ebp-0x240]`，再作 `[eax+0xAC]` 的 `this` |

### ⑧ 分级

| 级别 | 内容 | 状态 |
|---|---|---|
| 寄存器 / 栈账 | 对象按值入栈、自指针、`ret 0x30`、三处访问点 | **PROVEN** |
| 类型身份 | `std::function<std::wstring(const std::wstring&)>` 的 `_Func_impl_no_alloc` | **PROVEN**（六槽 + RTTI + `_Do_call` 形状） |
| `0x46E910` 的归属 | `LegacyGame` vftable `0x5BEABC` 的 slot 4 | **PROVEN** |
| 回调 vs `0x46E910` | 无调用关系（`0x4C8BB0` 只走 `+8` / `+0x10`） | **PROVEN** |
| `0x46E910` arg1 的提供者 | 虚分发调用方，未连上 | **UNKNOWN** |
| R42 第 6 跳 | 7 参 vs 3 参，不成立 | **WITHDRAWN** |
| 首笔像素、覆盖/叠加 | 不升级 | **UNKNOWN** |
| R42A 的按路径分级 | A PROVEN / B 跳过 PROVEN / B 循环 CONDITIONAL | **保留不动** |

---

## 2. 基线与复用证据

- `HEAD = 8b1a74d`；工作树仅既有 `M rounds/r9h/REPORT.md`，未暂存、未回退。
- 工具链：`/d/app/python/python.exe` + `pefile 2024.8.26` + `capstone 5.0.7`（`CS_MODE_32`、
  `detail=True`）；镜像按节 `max(VirtualSize, SizeOfRawData)` 重建（2,222,080 字节）。
- 复用冻结证据（sha256 由本轮工具重新核对，全部未变）：R38、R39、R39A、R40、R40A、R40B、
  R41、R41A、R42、R42A 十份 fixture。本轮不改写任何一份。
- 不重算：`k1/k2` 组合、`+0x68` 的四处归属、`[this+0x70]` 的 `CONDITIONAL`/`UNRESOLVED` 评级。

---

## 3. 传递机制的栈账

调用者一侧（`0x476327`）与被调方一侧（`0x4C8BB0`）是同一笔账的两种读法：

```
调用者: esp = B（= 对象基址 = ecx）
        push esi        → esp = B-4
        push eax        → esp = B-8
        call            → 压返回地址，esp = B-12
被调方: push ebx        → esp = B-16 = ebx
        [ebx+4] = 返回地址，[ebx+8] = eax，[ebx+0xC] = esi，[ebx+0x10] = B
```

被调方要拿对象时用 `[ebx+0x34] = [B+0x24] = B`（自指针），要判「是不是栈临时」时用
`lea eax,[ebx+0x10]` 与它比较。`ret 0x30` 一次清掉 `B-8..B+0x28` 共 0x30 字节 —— 与
「0x28 对象 + 8 字节实参」严格相等。三处独立读数（`[ebx+8]`、`[ebx+0xC]`、`[ebx+0x34]`）
与一次清栈宽度互相印证，没有一处依赖调用约定猜测。

`0x4C8BB0` 的直接指令里，经 `ebx` 触碰对象一共六处：`+4`（返回地址）、`+8`（arg1）、
`+0xC`（arg2）、`+0x34` 两次、`+0x10` 一次（`lea`，只为与自指针比较）。换算到对象内部，
就是 `[0]`（vftable）与 `[+0x24]`（自指针）两处；`+4..+0x20` 一处也没读 —— owner 是
`_Do_call` 自己从 `[this+4]` 读的（`0x488EF0`），不是 `0x4C8BB0` 读的。

---

## 4. 回调类型的六个槽

vftable `0x5BEAA0` 的槽值全部落在 `.text`，第 7 个 dword（`0x5BEAB8`）是 `0x5C916C`，
不是代码 —— 这就是表的边界。逐槽体已列在 §1③。

两处「被用到」的槽：

- `0x4C8D8A 8b 01`（`eax=[self]`）→ `0x4C8D8C lea edx,[ebp-0x74]` → `0x4C8D8F 57`（`push edi`，
  `edi=[esi+0x40]`）→ `0x4C8D90 52` → `0x4C8D91 ff 50 08`。隐藏返回槽 + 一个 `const&`，
  正是 `_Do_call` 的 `std::wstring` 返回形态。
- `0x4C9167 8b 4b 34` → `0x4C916E 8b 11` → `0x4C9170 8d 43 10` → `0x4C9173 3b c8` →
  `0x4C9175 0f 95 c0` → `0x4C917C ff 52 10`。判 `self != &temp` 后调 `_Delete_this`；
  `0x488EB7 6a 08` 说明它释放的是 8 字节，而栈临时不释放（标志为 0），两者不矛盾。

`_Copy/_Move` 在本函数里**没有**被调用 —— 对象是原地构造的，没有发生拷贝。

---

## 5. 相邻 vftable 与 `LegacyGame`

`0x5BEABC` 起 39 个代码槽（0x9C 字节，slot 38 = `0x442CA0`，slot 39 位置已是数据），
slot 0 是 `0x4554C0`：`mov eax,0x5BEBC0; ret` —— 返回的是 UTF-16 名字串 `L\0E\0G\0…`。
`0x46E910` 在 slot 4。

实例侧只有一条路：

```
0x417687  68 c0 1e 00 00   push 0x1ec0
0x41768C  e8 f7 5b 11 00   call 0x52d288        ; operator new
...
0x4176CA  e8 a1 54 05 00   call 0x46cb70        ; ecx = 新对象
```

`0x46CB70` 内部在 `0x46CC48` 写 `mov [edi],0x5BEABC`。同一函数 `0x46D232` 再调
`0x46C6D0`（`init`，带一个栈参），说明构造与初始化是两步。

`0x46E910` 自己的帧：`0x46E93F 8b 4d 08` 取 arg1，`0x46E945`–`0x46E96F` 压 7 个实参后
`call [eax+0xAC]`，其中 arg1 既作 `ecx`（`this`）又作最后一个栈参；
`0x46E969` 把它存到 `[ebp-0x240]`。`0x46E993` / `0x46E999` 读 `this` 的 `+0x1A40` / `+0x1A34`。

---

## 6. `0x46E910` 的调用方为什么连不上

三条否定都指向同一处：

1. `0x46E910` 作为 4 字节值全映像只出现 1 次（`0x5BEACC`），所以不存在第二张「注册表」；
2. 持有它的 vftable `0x5BEABC` 只以立即数出现在 `0x46CC4A` 与 `0x46DEFE` 的立即数字段
   （即 `0x46CC48` / `0x46DEFC` 两条 `mov`），没有任何 `call [reg+0x10]` 的基址能静态回溯到它；
3. 唯一实例在 `0x41768C` 产生后，在本轮解码到的窗口里只进过 `[ebp-0xF8]`，随即以
   `0x417706 call [eax+4]`（slot 1）被调用一次，未见存入任何全局变量；调用方也就没有
   「从全局取对象」这一条线可查。

于是 `call [reg+0x10]` 的 104 个站点里，没有任何一个能在本轮窗口内被**绑定**到这个实例。
按用户口径，这里就停：`0x46E910` 的 arg1 提供者记为 UNKNOWN，边界是「`LegacyGame` slot 4 的
虚分发调用方」。不往上编造「runner 传入」。

---

## 7. 撤回与保留

**撤回**（R42 §1② 第 6 跳、§1⑤ 的边界叙述）：

- 「`0x5BEACC` 是 `0x5BEAA0` 的第 11 槽」→ 该表只有 6 个代码槽；
- 「`arg1` 来自那个 functor / runner 一侧」→ 回调对象与 `0x46E910` 无调用关系；
- 「`P` = `0x46E910` 的 arg1」→ 唯一候选站点是 7 参，帧是 3 参。

**保留**（逐条重新核过字节，未变）：

- `esi` 的 9 处写、`0x49026B` 为最后一笔、`[ebp+0x10]` 全函数 0 写；
- 两个压栈站点与 arg2 位置（A 9 参 / B 8 参）；
- `0x519760`、`0x4956C3`、`0x49420B` 三个单写槽（作为**值**的传递仍然成立，
  只是不再接到 `0x46E910` 上）；
- R42A 的按路径分级：A（`0x4902CB`）PROVEN、B 跳过路径 PROVEN、B 循环路径 CONDITIONAL；
- `0x48D154` 仍 UNRESOLVED、四处 `[this+0x70]` 仍 CONDITIONAL、R38 候选入口限定；
- 首笔实际值与覆盖/叠加的评级。

---

## 8. 未闭合项

1. `0x46E910` arg1 的提供者（`LegacyGame` slot 4 的调用方）；
2. `0x4C8BB0` 的业务语义：它遍历 `[0x5DFC10]` 的链表、用 `_wcsicmp`（`0x5A48C8`）比较
   `[esi+0x40]` 与局部宽字符串，再调 `_Do_call` 取一个 `std::wstring` —— 形状可证，
   「这是筛选什么」不可证；
3. `0x476327` 的 owner `edi` 的类：字段 `+0x1A78` / `+0x1AA8` / `+0x194` 与 0x1EC0 的实例尺寸
   **相容**，但本轮没有把它证成 `LegacyGame`，不作断言；
4. 首笔像素、覆盖或叠加。

---

## 9. 交付与自检

- `rounds/r43/tools/r43_callback_args.py`：93 条断言（样本 sha、镜像长度、十个构造站点字节、
  栈账恒等式、vftable 边界、两条 COL/RTTI 链、实例分配点、引用计数、`ret 0x30`、
  两个 vtable 调用点、R42 站点的 7 压栈），全过才写 JSON。
- `rounds/r43/fixtures/R43-CALLBACK-ARGS-20261121T170000Z.json`：11,853 字节，
  sha256 `d4bef691b0d00520dc0fd07bb2643617f66ef1b73df0192fbea4c9e9db45e12b`，重跑两次逐字节相同。
- `rounds/r43/tools/plan_r43_check.py`：读回 fixture 与本报告，逐项复核本轮的每条结论与
  每条撤回，并核对十个旧轮 fixture 的 sha。
- `rounds/r42/REPORT.md` 追加 §10 勘误（纯追加，§1–§9 原文不动）。

---

## 10. R43A 勘误（基线 `7c360c7`）

本节由 R43A 追加，§1–§9 原文不改，`R43-CALLBACK-ARGS-20261121T170000Z.json`（`d4bef691…`）
不改写。逐项证据见 `rounds/r43a/REPORT.md` 与
`R43A-EDGE-AUDIT-20261121T173000Z.json`（`1ea3acb5…`）。
回调对象的栈上构造、按值传入、两条分发指令、`LegacyGame` slot 4 的归属**全部保留**；
被更正的是 §1⑥ 的撤回理由，以及 §6 第 1 条的边界。

### 10.1 §1⑥：撤回的理由不成立（结论改由别的证据支持）

**原文**：「`0x4956CC call eax` 压 7 个实参，`0x46E910` 是 `ret 0xC`（3 参），
7 个实参填不进 3 个形参的帧。因此 `P = 0x46E910` 的 arg1 没有证据。」

**更正**：两个数字都对，配错了对。

- `0x4956CC` 的 7 个 `push` 描述的是**被调方**的实参，被调方来自
  `*(this + 0xB0 + 4*idx)` 的 43 项函数指针表；
- `0x46E910` 的 `ret 0xC` 描述的是**它自己**的帧，而它是 `0x4941B0` 的**调用者**
  （`0x46EB02 e8a9560200`）；
- 两者差着一整层：`0x46E910 → 0x4941B0 → 表分发`。

拿上层函数的帧宽去否下层的实参个数，方向也反了。R43 §1⑥ **整条撤回**：
「`P` = `0x46E910` 的 arg1」在**出边**意义上由 R43A §4 重新证成
（三个站点、同一槽位、`ret 0x40 = 6×4 + 0x28`）；
`0x46E910` arg1 的**提供者**（入边）仍是 UNKNOWN —— 也就是说，R43 的最终评级碰巧没变，
但支撑它的推理必须换掉，否则下一个站点会被同一套算法误判。

### 10.2 §6 第 1 条：「只出现 1 次 ⇒ 不存在第二张注册表」越界

**更正**：`0x46E910` 作为 4 字节小端值在全映像出现 1 次（`0x5BEACC`），
排除的只是**字面量**登记（含 vftable 副本）。虚槽调用走 `[vptr+0x10]`，
一个字节都不需要这个字面量出现；按索引访问表（`[vt + 4*n]`）同样不需要。
R43A §3.3 改为按编码枚举 104 个 `call [reg+0x10]` 并逐点复核，再给出有界否定。

附带一条方法修正：同一批指令，从 `0x401000` 线性 `disasm` 只得 4 条，
字节枚举 + 单点复核得 104 条 —— 线性扫遇数据即失步。

### 10.3 §6 第 3 条：实例不止 `[ebp-0xF8]` 一条去处

**原文**：「唯一实例在 `0x41768C` 产生后……随即以 `0x417706 call [eax+4]`（slot 1）被调用一次，
未见存入任何全局变量」。

**更正**：`0x4176DB cmp [game+0x24],0` 有两条分支：

| 分支 | 动作 |
|---|---|
| `[game+0x24] != 0` | `0x417706 ff 50 04` 走 slot 1（`0x46DD50` 删析构）→ 释放 |
| `[game+0x24] == 0` | `0x41772A push 0x3c` 新建任务对象，vptr `0x5C16D0`，`0x4177A6 mov [esi+0x34],eax` |

就「全局」而言原文没错，但 `+0x34` 这条字段保存被漏掉了，而它正是入边唯一该追的线。

### 10.4 §5 的 `[ebp-0x7c]`：读点远不止两处

原文只提到 `0x49420B` 的写与「`0x4956C3` 的 push」。实测该槽在
`0x4941B0..0x495B94` 内 **1 写 24 读**（`0x495088`、`0x4952B2`、`0x495447` … 直到 `0x495A9B`），
`0x4956C3` 只是其中之一。单写仍然成立，但「单写」不等于「单用」，
后续凡引用该槽都要说清是哪一次读。

### 10.5 保留

- `0x476327` 的 0x28 字节栈上构造、`[ecx+0x24]` 自指针、`ret 0x30` 的按值算术；
- 六槽 vftable `0x5BEAA0` 与 `_Func_impl_no_alloc` 的类型名；
- `0x4C8D91 call [eax+8]` 与 `0x4C917C call [edx+0x10]` 两条分发指令；
- `0x5BEACC` = `0x5BEABC + 0x10`，`0x46E910` 是 `LegacyGame` slot 4；
- `0x46E910` 无 `E8` 调用者、字面量只 1 处；
- `0x4941B0` 的 `[ebp-0x7c]` 单写、`ret 0x40`、三站点 arg2 同槽；
- R42A 按路径分级、`0x48D154` UNRESOLVED、四处 `[this+0x70]` CONDITIONAL、R38 候选限定。

---

## 11. R44 勘误（基线 `53f033f`）

本节由 R44 追加，§1–§10（含 R43A 的 §10）原文均不改，
`R43-CALLBACK-ARGS-20261121T170000Z.json`（`d4bef691…`）不改写。
逐项证据见 `rounds/r44/REPORT.md` 与
`R44-SLOT4-CALLER-20261121T180000Z.json`（`971bb930…`）。

### 11.1 §10.3 的最后一句要撤回

**原文**（R43A 追加的 10.3）：`[game+0x24]==0` 分支里「`0x4177A6 mov [esi+0x34],eax`
这条字段保存……正是入边唯一该追的线」。

**更正**：`eax` 来自 `0x4177A1 call 0x4551E0`，那是 `0x5E4688` 处 0x20 字节
声音状态记录的惰性取用；唯一读者 `0x4F6720`（`SoundControl` 第 10 槽）只走声音槽表。
`+0x34` 与 `LegacyGame` 无关，这条线**不是**入边。

入边的实际路径是任务表：

| 环节 | 地址 |
|---|---|
| 游戏注册 | `0x4178CC push [ebp-0xf8]` → `0x4178E1 call 0x4F5800`（`ecx=[0x5DFC30]`，标记 4） |
| 节点布局 | `0x4F5879 mov [eax+0x10],ecx`（任务对象） |
| 帧遍历 | `0x417B1A` / `0x417B31` / `0x417B39` / `0x417B40` |
| 实参 | `arg1 = edi = [0x5DFCCC]`（`0x417B25`），`arg2 = 0x5DFE68`，`arg3 = [0x5DFCD0]` |
| 分发 | `0x417B4C ff 50 10` → `0x5BEACC` → `0x46E910` |

### 11.2 不受影响

§6 的「`0x46E910` 无 `E8` 调用者、字面量只 1 次」仍然成立，
但它**不能**再被读成「没有调用点」——调用点是 `0x417B4C`，走的是虚槽而不是字面量。
§10.1（`0x5BEACC` 不是回调第 11 槽）、§10.2（字面量计数只排除字面量登记）、
§10.4（`[ebp-0x7c]` 一写多读）均不受影响。
