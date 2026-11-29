# R49 四个 `[T+0x68]` 是顶点缓冲，绘制点在 `+0x144`

- 基线：`f2d69da`（R48A）
- 样本：`AdvHD_CN.exe` 1.9.9.10，sha256 `f3826cfc878aec4fee75b624fd8b04245e5bd26b915f6ca78836dfa8ae9c59b1`，
  ImageBase `0x400000`，映射镜像 2,222,080 字节
- 性质：**仅原版离线静态逆向**。未启动、附加或注入商业原版；未操作模拟器 / ADB / APK；未修改运行时；
  未改 Rust / Android
- 证据：`rounds/r49/fixtures/R49-DRAW-SITES-20261124T021500Z.json`，sha256
  `95f8ef71de4830a3839de609d600bc000d593f44335c880706f2b0bef26f52e2`（9,741 字节），
  `r49_draw_sites.py` **153** 条断言全过后才写 JSON，重跑两次逐字节相同
- 前提（沿用，不重新论证）：R47/R48 的 `g_Texture` 纹理参数链；R48A 的
  `0x49019B = SetRenderTarget(0, 池化 RTT 的 level-0 表面)`；两者都是**接口层**结论，
  表面身份与像素效果仍 UNKNOWN

本轮只回答：首笔请求下游的四个 `[T+0x68]` 调用分别做什么，现有证据能否定位**实际发出绘制命令的静态调用点**。

---

## 1. 结论先说

**四个 `[T+0x68]` 全是 `CreateVertexBuffer`，是绘制前的资源准备；真正的绘制调用点是 `+0x144`，四处，
静态可定位。**

| 站点 | 所属 helper | 长度 | 输出槽 | 定性 | 首个消费者 | 同一分支的绘制点 |
|---|---|---|---|---|---|---|
| `0x48C8CC` | `0x48C850` | `0x30` | `0x2c` | 顶点缓冲（4×12 字节 XYZ） | `0x48CA55` Lock | `0x48D16D` / `0x48D1B9` |
| `0x48C8FA` | `0x48C850` | `0x20` | `0x24` | 顶点缓冲（4×8 字节 UV） | `0x48CB34` Lock | `0x48D16D` / `0x48D1B9` |
| `0x48D285` | `0x48D210` | `0x30` | `0x28` | 顶点缓冲（同上） | `0x48D41C` Lock | `0x48DB48` / `0x48DB94` |
| `0x48D2B3` | `0x48D210` | `0x20` | `0x24` | 顶点缓冲（同上） | `0x48D4FB` Lock | `0x48DB48` / `0x48DB94` |

四处**接收者是同一个对象**：`T ≡ P`。`P` 就是 R48A 在 `0x49013F` 取到的、做
`GetRenderTarget`/`SetRenderTarget`/`Clear` 的那个设备；本轮证明它在 `0x49026B` 又被装进 `esi`，
作为两个 helper 的**第 2 实参**传下去，helper 把它存进帧槽 `0x20`，随后对同一个槽做
`[+0x68]`（建缓冲）、`[+0x190]`（设流）、`[+0x144]`（绘制）。

| 问题 | 答案 | 分级 |
|---|---|---|
| 四处 `[T+0x68]` 是什么 | `CreateVertexBuffer`，6 实参 `(0x30/0x20, usage, 0, pool, &vb, 0)` | **PROVEN** |
| 它们是不是绘制 | 不是，是资源准备 | **PROVEN** |
| 接收者 `T` 与 R48A 的 `P` | 同一指针（`[ebp+0x10]` → `esi` → helper arg2） | **PROVEN** |
| 绘制调用点在哪 | `+0x144`，`(this, 5, 0, 2)` = `TRIANGLESTRIP`，4 顶点 | **PROVEN**（静态存在） |
| 该绘制点在同一分支上可达 | 是（`0x490345` 无条件到达；helper 内无跳转可绕过首个绘制） | **PROVEN** |
| 到绘制点时槽 0 是否仍绑着 RTT | 是，只要 `0x49013D` 的三字段谓词成立；**可被跳过**，不会被改写 | **CONDITIONAL** |
| `pc36334` 当帧是否执行 / 写出像素 | 不可判定 | **UNKNOWN** |

---

## 2. 接收者：`T` 与 R48A 的 `P` 是同一个指针

最短的地址链，全部是移动或压栈，没有别名假设：

```
0049026b  8b7510        mov esi,[ebp+0x10]   ; esi = P（R48A 在 0x49013f 取的就是这个槽）
004902cb  56            push esi             ; helper1 arg2
004902cc  ff750c        push [ebp+0xc]       ; helper1 arg1
004902cf  e87cc5ffff    call 0x48c850
0049032e  8bd6          mov edx,esi          ; edx = P
00490341  52            push edx             ; helper2 arg2
00490342  ff750c        push [ebp+0xc]       ; helper2 arg1
00490345  e8c6ceffff    call 0x48d210
```

`esi` 在 `0x49026B` 之后到 `0x490342` 之前**没有任何一条指令写它**（工具按操作数 0 + 寄存器名
逐条核对，跳过 `call`/`push` 这类只读用法，命中数为 0）。

两个 helper 的序言把 arg2 落到帧槽 `0x20`，之后所有设备调用都从这个槽取：

```
0048c890  8b4d0c        mov ecx,[ebp+0xc]     ; arg2
0048c89e  8b11          mov edx,[ecx]         ; 虚表
0048c8a2  894c2428      mov [esp+0x28],ecx    ; → 帧槽 0x20
...
0048c8c8  ff742438      push [esp+0x38]       ; 读到的正是帧槽 0x20 → this
0048c8cc  ff5268        call [edx+0x68]
```

```
0048d249  8b4d0c        mov ecx,[ebp+0xc]     ; arg2
0048d257  8b11          mov edx,[ecx]
0048d25b  894c2428      mov [esp+0x28],ecx    ; → 帧槽 0x20
0048d281  ff742438      push [esp+0x38]       ; 帧槽 0x20
0048d285  ff5268        call [edx+0x68]
```

`[esp+0x38]` 与 `[esp+0x28]` 差 0x10 而当时挂着 6 次 push（24 字节）——两者是**同一个槽**，
工具用「每次 `__stdcall` 调用后栈回到帧基线」的模型逐站点算出槽号（四处全部得 `0x20`）。

所以四个站点的接收者不是「另一个设备」，而是 R48A 那个 `P`。**R48A 的 `+0x94` 与本轮的 `+0x68`
落在同一个对象上**，这正是「槽 0 的绑定在绘制时仍然有效」的前提（第 7 节）。

---

## 3. 四个站点的实参：`CreateVertexBuffer`

四处字节同为 `ff 52 68`（`call [edx+0x68]`），压栈形状同为 7 条。按 D3D9
`CreateVertexBuffer(Length, Usage, FVF, Pool, ppVertexBuffer, pSharedHandle)` 的
右到左压栈顺序（COM 的 `this` 也在栈上，所以是 7 条，`ret 0x1c` 由被调方清理）：

| 位置 | 站点 1 `0x48C8CC` | 站点 2 `0x48C8FA` | 站点 3 `0x48D285` | 站点 4 `0x48D2B3` |
|---|---|---|---|---|
| `pSharedHandle` | `0` | `0` | `0` | `0` |
| `ppVertexBuffer` | `&[esp+0x2c]` → 槽 `0x2c` | `&[esp+0x28]` → 槽 `0x24` | `&[esp+0x28]` → 槽 `0x28` | `&[esp+0x28]` → 槽 `0x24` |
| `Pool` | `[0x5e45b8] ? 0 : 1` | 同 | 同 | 同 |
| `FVF` | `0` | `0` | `0` | `0` |
| `Usage` | `[0x5e45b8] ? 0x208 : 8` | 同 | 同 | 同 |
| `Length` | `0x30` | `0x20` | `0x30` | `0x20` |
| `this` | 槽 `0x20` = `P` | 槽 `0x20` = `P` | 槽 `0x20` = `P` | 槽 `0x20` = `P` |

`Usage`/`Pool` 由全局 `[0x5e45b8]` 二选一：非零时 `0x208 = D3DUSAGE_WRITEONLY|D3DUSAGE_DYNAMIC`
配 `D3DPOOL_DEFAULT`，为零时 `8 = D3DUSAGE_WRITEONLY` 配 `D3DPOOL_MANAGED`。
`FVF = 0` 说明顶点布局不写进缓冲，由外部顶点声明提供——这也解释了下面为什么出现**两条流**。

`0x30 = 48` 字节、`0x20 = 32` 字节，配合第 5 节的步长 `0xc` / `8`，
正好是 4 顶点 × 12 字节（XYZ）与 4 顶点 × 8 字节（UV）。

### 与 `0x43840A` 的同族对照，以及 R48A 的一处笔误

`0x43840A` 是 R48A 用来钉死「`+0x68` = 索引 26 = `CreateVertexBuffer`」的签名锚点，它的字节是：

```
004383fb  6a00          push 0                 ; pSharedHandle
004383fd  52            push edx               ; &out
004383fe  6a00          push 0                 ; Pool
00438400  6a00          push 0                 ; FVF
00438402  6808020000    push 0x208             ; Usage
00438407  6a30          push 0x30              ; Length
00438409  51            push ecx               ; this
0043840a  ff5068        call [eax+0x68]
```

即 `CreateVertexBuffer(0x30, 0x208, 0, 0, &out, 0)`。R48A 报告把它写成
「`(0x30, 0, 0x208, 0, &out, 0)`，第三个是 FVF」——**顺序标错了一位**：`0x208` 是第 2 个实参
`Usage`，第 3 个 `FVF` 是 `0`。`0x208` 作为 FVF 无意义，作为
`WRITEONLY|DYNAMIC` 恰好成立，与本轮四处完全一致。

这条更正**不动 R48A 的锚点结论**：`+0x68` 仍是 `CreateVertexBuffer`（6 实参、`Length=0x30`、
`Usage=0x208` 的签名组合在镜像里唯一），只是「哪个是 FVF」写错了。记为
`r48a_correction` 写进 fixture，`affects_the_anchor = false`。

---

## 4. 输出值的第一个消费者：`Lock` → 填顶点 → `Unlock`

每个输出槽在**创建后的第一条相关指令**就是 COM 槽 11（`+0x2C` = `Lock`），
形状是 `(vb, 0, 0, &ptr, flags)` 5 条压栈：

```
0048ca48  8b11          mov edx,[ecx]        ; ecx = [esp+0x2c] = 刚建的 vb1
0048ca4a  50            push eax             ; flags = [0x5e45b8] ? 0x2000 : 0
0048ca4b  8d442418      lea eax,[esp+0x18]   ; &pData
0048ca4f  50            push eax
0048ca50  6a00          push 0               ; SizeToLock
0048ca52  6a00          push 0               ; OffsetToLock
0048ca54  51            push ecx             ; this
0048ca55  ff522c        call [edx+0x2c]      ; Lock
```

`0x2000 = D3DLOCK_DISCARD`，同一个 `[0x5e45b8]` 决定——和 `Usage=0x208`（动态）配套，
说明这是每帧重填的动态顶点缓冲。

填完之后 `+0x30` 释放锁（`0x48CB12`、`0x48CDA6`、`0x48CE36`、`0x48D4D9`、`0x48D7EA`…），
再交给流绑定。**这条链是硬的**：`CreateVertexBuffer` 的输出指针没有被别处用过，
第一个读它的指令就是 `Lock` 的 `this`。

四个站点对应的锁点（每个 helper 有两条互斥的填充路径，按缩放分支走）：

| 站点 | 输出槽 | 路径 A 的 Lock | 路径 B 的 Lock |
|---|---|---|---|
| `0x48C8CC` | `0x2c` | `0x48CA55` | `0x48CD1D` |
| `0x48C8FA` | `0x24` | `0x48CB34` | `0x48CDC8` |
| `0x48D285` | `0x28` | `0x48D41C` | `0x48D761` |
| `0x48D2B3` | `0x24` | `0x48D4FB` | `0x48D80C` |

---

## 5. 同一条分支上最近的绘制调用：`+0x190` 设流，`+0x144` 绘制

两个 helper 在填充完成后做同一件事：把两条流绑上，然后发一次绘制。

```
0048d0d1  6a0c          push 0xc             ; Stride = 12
0048d0d3  6a00          push 0
0048d0d5  ff742434      push [esp+0x34]      ; 槽 0x2c = vb1
0048d0d9  8b01          mov eax,[ecx]        ; ecx = [esp+0x20] = P
0048d0db  6a00          push 0               ; OffsetInBytes
0048d0dd  51            push ecx             ; this = P
0048d0de  ff9090010000  call [eax+0x190]     ; SetStreamSource
...
0048d0e8  6a08          push 8               ; Stride = 8
0048d0ec  ff74242c      push [esp+0x2c]      ; 槽 0x24 = vb2
0048d0f2  6a01          push 1               ; StreamNumber = 1
0048d0f5  ff9090010000  call [eax+0x190]
...
0048d160  8b4c2420      mov ecx,[esp+0x20]   ; this = P
0048d164  6a02          push 2               ; PrimitiveCount = 2
0048d166  6a00          push 0               ; StartVertex = 0
0048d168  6a05          push 5               ; D3DPT_TRIANGLESTRIP
0048d16d  ff9044010000  call [eax+0x144]     ; DrawPrimitive
```

即 `DrawPrimitive(TRIANGLESTRIP, 0, 2)` —— 2 个三角形 = **4 个顶点**，正好是第 3 节算出的
4 顶点几何。`this` 仍是槽 `0x20`，与建缓冲时是同一个 `P`。

helper2 完全同构，只是槽号按它自己的帧排：`0x48DABD`（流 0，步长 `0xc`，取槽 `0x28`）与
`0x48DAD4`（流 1，步长 `8`，取槽 `0x24`），随后 `0x48DB48` 发同样的 `(5, 0, 2)`。

四个绘制点（每个 helper 两个，第二个由缩放字段守卫）：

| helper | 绘制点 | 守卫 | 参数 |
|---|---|---|---|
| `0x48C850` | `0x48D16D` | 无 | `(5, 0, 2)` |
| `0x48C850` | `0x48D1B9` | `0x48D189 cmp [edi+0x74],-1` / `jle 0x48D1D5` | `(5, 0, 2)` |
| `0x48D210` | `0x48DB48` | 无 | `(5, 0, 2)` |
| `0x48D210` | `0x48DB94` | `0x48DB64 cmp [esi+0x74],-1` / `jle 0x48DBB0` | `(5, 0, 2)` |

同一个绘制块里还有一批**不在设备上**的调用：`0x48D13D`（helper1）、`0x48DA5F`/`0x48DAA6`/`0x48DB18`（helper2）
那组 `[obj+0x88]`、`[obj+0xFC]`、`[obj+0x100]`、`[obj+0x108]`、`[obj+0x10C]` 落在效果记录对象上
（R48 已把这类对象记为「名字/token → 值」的设置槽，`+0x88` 是 token + float2、`+0xD0` 是 token + 纹理）。
它们既不是 `+0x94` 也不是 `+0xAC`，不改变渲染目标，本文不把它们算进绘制链。

---

## 6. 控制流：怎么到这里、有没有路绕过绘制

**到达 helper 的门（都在 `0x4900C0` 入口，R48A 已记录）**

```
004900ea  837b0400      cmp [ebx+4],0
004900ee  0f84f0030000  je  0x4904e4        ; 门 1：整体跳过
00490104  0f8bda030000  jnp 0x4904e4        ; 门 2（t 的比较，极性沿用 R48A）
```

**两条计数分支，都通向 helper2**

```
00490265  8b8324010000  mov eax,[ebx+0x124]  ; 元素个数
0049026e  85c0          test eax,eax
00490270  0f84ae000000  je  0x490324         ; 个数为 0 → 跳过 helper1，直接 helper2
0049027c  8d8b1c010000  lea ecx,[ebx+0x11c]  ; 数组基址
...                                          ; 每元素一次 call 0x48c850
004902e0  47            inc edi
004902e1  3bf8          cmp edi,eax
004902e3  729d          jb  0x490282
00490324  8b4528        mov eax,[ebp+0x28]
00490345  e8c6ceffff    call 0x48d210        ; 无条件
```

- helper1（`0x48C850`）在 `[ebx+0x124] != 0` 时按元素个数循环调用；
- helper2（`0x48D210`）**两条分支都到**，所以它内部的绘制点是这条路径上最稳的一个。

**helper 内部：没有早退，也没有跳过首个绘制的分支**

两个 helper 各自只有**一个** `ret`（`0x48D20C ret 0x24` / `0x48DBE7 ret 0x20`），
所以不存在中途返回；在首个绘制点之前，函数内**没有任何跳转的目标越过该绘制点**（工具逐条核对，
结果为空）。两条缩放分支在 `0x48D00D jmp 0x48D083` 与 `0x48D00F` 下落处汇合，
之后一路直行到 `0x48D16D`（helper2 同构：汇合于 `0x48DB18` 前）。

第二个绘制点之前恰好只有那一条守卫跳转，工具断言「两个绘制点之间只有一条守卫」。

---

## 7. 到绘制点时，槽 0 还绑着那张 RTT 吗

**绑定点**：`0x49019B SetRenderTarget(0, [ebp-0x1C])`（R48A）。
**绘制点**：`0x48D16D` / `0x48DB48`，接收者是同一个 `P`（第 2 节）。

三段核对：

1. **中间没有第二次设目标，也没有 `Clear`/`BeginScene`/`EndScene`**
   从 `0x4901BC` 到 `0x49034A`（两次 helper 调用之间）**没有** `[reg+0x94]`、`[reg+0xAC]`、
   `[reg+0xA4]`、`[reg+0xA8]`；两个 helper 的整个函数体里同样一个都没有。
   所以不存在「被后面的代码改写」。
   绘制块里的 `+0x98`（`0x48D097`、`0x48D0AE`、`0x48D0C7`、`0x48D9F5`…）是
   `GetRenderTarget`，只读。

2. **但整块是可以被跳过的**

   ```
   00490125  3b835c010000    cmp eax,[ebx+0x15c]   ; eax = [ebx+0x158]
   0049012b  7512            jne 0x49013f          ; 成立 → 做
   0049012d  83bbc801000000  cmp [ebx+0x1c8],0
   00490134  7509            jne 0x49013f          ; 成立 → 做
   00490136  83bb2002000000  cmp [ebx+0x220],0
   0049013d  747d            je  0x4901bc          ; 全不成立 → 整块跳过
   ```

   跳到 `0x4901BC` 意味着**既不 `GetRenderTarget`、也不 `SetRenderTarget`、也不 `Clear`**，
   但后面的绘制照样执行（`0x4901BC` 之后就是取视口、绑纹理、调 helper）。
   也就是说存在一条**画了、但没绑 RTT**的路径：那时绘制落在当时已绑定的目标上。

   还原侧用的是**同一个三字段谓词**（R48A 已核），跳过时 `[ebp-0x10]` 保持入口写的 0，
   `0x4904BD test ecx,ecx` 让释放变成空操作——跳过与不还原是配套的。

3. **同一个对象**：绑定与绘制都作用在 `P`（`esi`，槽 `0x20`）。若 `P` 不是同一对象，
   "槽 0 仍绑着"就不成立；第 2 节把这条链走完了。

因此：**槽 0 的目标在绘制点仍然有效——前提是 `0x49013D` 的谓词成立**。
这是 `CONDITIONAL` 而不是 `PROVEN` 的唯一原因：谓词依赖三个运行期字段。

---

## 8. 三级证据，分开写

| 问法 | 答案 | 依据 |
|---|---|---|
| 代码里有这个调用吗 | **有**，PROVEN | 字节 `ff 90 44 01 00 00`，`4 × (this, 5, 0, 2)` |
| 在指定条件下可达吗 | **可达**，PROVEN | helper2 在 `0x490345` 无条件调用；两个 helper 各只有一个 `ret`；首个绘制点之前无跳转越过；计数为 0 只是跳过 helper1，不影响 helper2 |
| `pc36334` 当帧实际执行 / 写出像素吗 | **UNKNOWN** | 需要运行期证据：入口两道门（`0x4900EE`、`0x490104`）、`[ebx+0x124]` 的个数、`0x49013D` 的谓词、以及第二个绘制的 `[+0x74] > -1` 守卫都依赖运行时状态；本轮没跑，也没有栅格化观察 |

上一行的 `UNKNOWN` 不因为「绘制点在静态上可达」而升级：**能到达**与**当帧确实到达**是两件事，
与 R48A 的「接口 PROVEN / 像素 UNKNOWN」保持同一条界线。

---

## 9. 四个站点的差异（接收者相同，其余逐项）

| 维度 | `0x48C8CC` | `0x48C8FA` | `0x48D285` | `0x48D2B3` |
|---|---|---|---|---|
| helper | `0x48C850`（9 实参） | `0x48C850` | `0x48D210`（8 实参） | `0x48D210` |
| 调用者 | `0x4902CF` | `0x4902CF` | `0x490345` | `0x490345` |
| 调用者分支 | `[ebx+0x124]` 循环内 | 同上 | 无条件（计数两条分支都到） | 同上 |
| 虚表装载 | `0x48C89E 8b11` | `0x48C8DB 8b10` | `0x48D257 8b11` | `0x48D294 8b10` |
| 接收者表达式 | `[ebp+0xc]`（arg2） | `[esp+0x20]`（槽 0x20） | `[ebp+0xc]`（arg2） | `[esp+0x20]` |
| Length | `0x30` | `0x20` | `0x30` | `0x20` |
| 输出槽 | `0x2c` | `0x24` | `0x28` | `0x24` |
| 槽号不同的原因 | helper1 的帧是 `0x100` | 同 | helper2 的帧是 `0xc0` | 同 |

实参序列（工具逐条比对，oldest push first）：

- helper1 `(0x48C850, ret 0x24)`：`[ebp+0x28] | ecx(float) | eax | [ebp+0x20] | [ebp+0x1c] | [ebp+0x18] | [ebp+0x14] | esi | [ebp+0xc]`
  → arg1 `[ebp+0xc]`、**arg2 `esi = P`**、arg3 `[ebp+0x14]`、arg4 `[ebp+0x18]`、arg5 `[ebp+0x1c]`、
  arg6 `[ebp+0x20]`、arg7 = `0x4902A9 call 0x425C00` 的返回值、arg8 = `[ebp+0x24]`(float)、arg9 `[ebp+0x28]`
- helper2 `(0x48D210, ret 0x20)`：`eax([ebp+0x28]) | ecx(float) | [ebp+0x20] | [ebp+0x1c] | [ebp+0x18] | edi | edx | [ebp+0xc]`
  → arg1 `[ebp+0xc]`、**arg2 `edx = esi = P`**、arg3 `edi = [ebp+0x14]`（`0x490318`）、
  arg4 `[ebp+0x18]`、arg5 `[ebp+0x1c]`、arg6 `[ebp+0x20]`、arg7 = `[ebp+0x24]`(float)、arg8 `[ebp+0x28]`

两者差一个实参：helper1 多出的 arg7 是 `0x425C00` 的返回值（按元素取的某种句柄），
helper2 没有这一项。这是两个 helper 唯一的签名差异，也是它们不能互相替代的原因。

`[ebp+0x28]` 同时充当模式位：`0x4901CB cmp [ebp+0x28],2` 决定是否走 1/x 缩放；
helper1 里 `0x48C946 cmp [ebp+0x28],1` 决定是否除以 `[0x5de0c8]`。

---

## 10. 自检、与 R48/R48A 的关系、最短证据链

自检（`plan_r49_check.py`）覆盖：fixture 身份（sha / 字节 / 断言数 / 基线 / 时间戳 / 样本 sha）、
文档内一致性（四处都是 `ff5268`、7 条压栈、槽 `0x20`、长度 `0x30`/`0x20`、输出槽 `0x2c`/`0x24`/`0x28`、
两个 helper 的实参序列、`esi` 未被改写、`T ≡ P`、`ret` 数量、无跳转越过首个绘制、
绘制点 `(5,0,2)`、流步长 `0xc`/`8`、槽 0 不被改写）、分级、冻结前序（R48A / R48 / R47 / R46E / R46A）、
报告节数与地址集、README 与忽略规则、范围族（只提交本轮、无草稿探针）。

与 R48A 的关系：**不推翻，只延长**。R48A 停在「`0x49019B` 是 `SetRenderTarget(0, surface)`」和
「四件事分开写」；本轮顺着同一分支往下走了一层，补的是「下游四个 `[T+0x68]` 是什么」「它们的
接收者与 `P` 同源」「第一个消费者是谁」「绘制点在哪」。R48A 的分级一字未改，
只新增一条对 `0x43840A` 实参顺序的**文字更正**（第 3 节），并注明不影响锚点结论。

**支持「绘制点是 `+0x144`」的最短证据链**（六步）：

1. `0x49026B 8b7510`：`esi = [ebp+0x10] = P`（R48A 的同一个设备）；
2. `0x4902CB 56` / `0x490341 52`：`P` 作为 helper1 / helper2 的**第 2 实参**压栈；
3. `0x48C89E 8b11` + `0x48C8CC ff5268`（helper2 同构 `0x48D257` / `0x48D285`）：对 `P` 调 `[+0x68]`，
   7 条压栈 = `CreateVertexBuffer(0x30/0x20, usage, 0, pool, &vb, 0)`；
4. `0x48CA55 ff522c`（`0x48CB34` 等）：建出来的缓冲第一个消费者是 `Lock`，填完 `0x48CB12 ff5130` 解锁；
5. `0x48D0DE` / `0x48D0F5 ff9090010000`：`SetStreamSource(0, vb1, 0, 12)`、`SetStreamSource(1, vb2, 0, 8)`；
6. `0x48D16D ff9044010000`：`push 2; push 0; push 5; push P; call [P.vt+0x144]` = `DrawPrimitive(TRIANGLESTRIP, 0, 2)`。

**限制这条判断的东西**：

- `+0x144` 的**方法名**是按「3 实参 + 参数取值 `(5,0,2)` + 与 `+0x190` 设流相邻」定性的，
  不是从导入表或符号读出来的；`+0x190` 同理。它们是**签名唯一**的那一类调用，但不是**站点唯一**：
  全镜像按 `call dword ptr [reg + 0x144]` 统计有 **26** 处、`[reg + 0x190]` 有 **43** 处，
  本路径各占 4 处。所以「这里是 `DrawPrimitive`」靠的是形状 + 相邻关系 + 索引落在已锚定的 43 之后，
  而不是「全局只有这一处」；
- 顶点声明（`FVF=0` 时真正描述布局的那个）本轮**没有追**，所以「流 1 就是 UV」是按步长 8 与
  4 顶点几何推的，不是证出来的；
- 槽 0 的有效性是 `CONDITIONAL`：谓词依赖 `[ebx+0x158]`、`[ebx+0x15c]`、`[ebx+0x1c8]`、`[ebx+0x220]`
  四个运行期字段；
- 当帧是否执行、是否写出像素仍是 `UNKNOWN`，与 R45B/R38 的分级一致。
