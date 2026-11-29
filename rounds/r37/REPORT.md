# R37 效果 22 首笔绘制内容：`0x4E38D0` 正常非空 copy 路径

接 `963c5d6`（R36A）。R36A 的「跨调用顺序未证」口径验收通过。本轮回到效果 22 首笔绘制内容，
只查原版 `0x4E38D0` 的**正常非空 copy 路径**，针对 `0x495651` 与 `0x51973F` 两个既知入口，
定位数据来源 / 接收表面 / 操作范围的最短证据链，核对末参 3/0 的角色，区分对象字段写入与真正像素
传输。仅原版离线静态逆向：不操作模拟器 / ADB / APK，不启动、附加或注入商业原版。

## 1. 结论先说

- **末参 3/0 只写 stage，不在 copy 主体里选择不同处理**。`0x4E38D0` 整个函数对 `[ebp+0x18]`
  （末栈参）**只读一次**——尾部 `0x4E3E6D mov eax,[ebp+0x18]`，紧接
  `0x4E3E70 mov [ecx+0x2A0],eax` 写进 stage 字段。全函数 3 处 `[ebp+disp]` 读取分别是
  `[ebp+8]`、`[ebp+0x14]`、`[ebp+0x18]`；**body（`0x4E3900..0x4E3E6C`）内对末参 0 次引用**。
  决定「空 / 非空」的是另一个参数 `arg4 = [ebp+0x14]`（`0x4E38F8 test edi,edi` →
  `0x4E38FA je 0x4E3E76`），不是末参。R31 B4（「`0x4E38D0` 拿 stage 做什么、为何同一对象
  一处用 3 一处用 0」）在字节层闭合：拿它只当 stage 值写字段。
- **对象字段写入 ≠ 真正像素传输，两者都在正常非空路径上、但是两条不同的指令**。字段写入是尾部
  那一条 6 字节 `mov [ecx+0x2A0],eax`（记账）；真正像素传输在 **body**：SSE 逐像素格式转换
  `movups [edi],xmm3`（`0x4E3BAD` / `0x4E3C38`）、标量尾 `mov [edi-4],edx`（`0x4E3CB4`）、
  `memcpy`/`memset` 行块拷贝（`0x4E3D31` / `0x4E3D3F`），以及
  `D3DXSaveSurfaceToFileInMemory` / `D3DXCreateTextureFromFileInMemoryEx` 两个 D3DX IAT 调用。
  R32B 说「stage 写入不是像素刷新」继续成立；本轮**补上**「body 里确有真实像素传输指令」，
  但**不**把它推成任何具名表面的刷新，更不推成玩家首帧。
- **数据来源 / 接收表面 / 操作范围的最短链都止于间接调用**。26 条 body call 中 **19 条是
  vtable / 寄存器间接**（`call [reg+0x48/0x30/0x4c/0x50/0x80]`），源 / 目标缓冲指针由这些
  间接调用产出，**静态镜像没有把这些指针绑定到任何具名表面对象**。这就是本轮的
  **最后可证点**：能证「读了源像素、转换、写进目标缓冲、按行列矩形循环」，不能证「像素来自
  哪个对象、是当前帧还是上一帧、宽高实际值、哪个格式门被取」，更不能证「玩家首帧」。

## 2. 四种证据来源，分开记

| 来源 | 本轮内容 | 边界 |
| --- | --- | --- |
| 原版静态字节 | `AdvHD_CN.exe` 映射镜像（sha256 `f3826cfc…`），所有锚点先读字节再断言 | 商业二进制不入库 |
| 旧轮冻结证据 | R31 / R32B / R33A / R35 / R36 / R36A 的 fixture，只读、记录 sha | 冻结不改写 |
| 历史原版动态轨迹 | 两份 jsonl，只读；对这些静态位点 **0 命中** | 不能确认或否认本路径 |
| 宿主观测 | 本轮无 | 无模拟器 / ADB / APK，无启动 / 附加 / 注入 |

四类互不推导。可达静态路径不是 `pc36334` 的运行实测（R36A）。

## 3. `0x4E38D0` 的函数帧与正常非空路径

`0x4E38D0` 序言 `push ebp; mov ebp,esp; and esp,-8; sub esp,0x60`；`this` 走 `ecx`
（fastcall 风格），`0x4E38EC mov [esp+0xc],ecx` 保存；`0x4E3E86 ret 0x14` 清 20 字节
（5 个栈 dword）。函数内有**两个** `ret 0x14`：`0x4E39B9`（body 内早退）与 `0x4E3E86`（主返回）。

| 参数 | 来源 | 角色 |
| --- | --- | --- |
| `this` | `ecx` | 捕获对象，供 `+0x288/+0x28C/+0x290/+0x294/+0x298/+0x2A0` 字段 |
| `[ebp+8]` | 第 1 栈参 | arg1 |
| `[ebp+0xC]`/`[ebp+0x10]` | 两入口各 `sub esp,8` | 8 字节 inline block |
| `[ebp+0x14]` | 第 4 栈参 | **arg4 = 非空开关** |
| `[ebp+0x18]` | 末栈参 | **3 / 0 = stage 值** |

- **空路径**：`arg4 == 0` → `0x4E38FA je 0x4E3E76`，整段 body 与 stage store 都跳过（R32B C2）。
- **正常非空路径（本轮对象）**：`arg4 != 0` → 落入 `0x4E3900`，body 执行，到尾部
  `0x4E3E6D` 读末参、`0x4E3E70` 写 stage，再 `0x4E3E76` 取回 cookie →
  `0x4E3E7E call 0x52CED5`（cookie 校验，不是表面调用）→ `ret 0x14`。

## 4. 末参 3/0：只写 stage，不选择处理

`r37_copy_pixels.py` 对 `0x4E38D0..0x4E3E89` 逐指令枚举 `[ebp+disp]` 操作数，结果恰好 3 处：

```
0x004e38e4  mov  eax,[ebp+8]        ; arg1
0x004e38e9  mov  edi,[ebp+0x14]     ; arg4，非空开关
0x004e3e6d  mov  eax,[ebp+0x18]     ; 末参，全函数唯一一次
```

`0x4E38E9` 之后是 `test edi,edi` / `je 0x4E3E76`；`0x4E3E6D` 的下一条就是
`0x4E3E70 mov [ecx+0x2A0],eax`（`ecx` 由 `0x4E3E69 mov ecx,[esp+0xc]` 恢复的 `this`）。
`0x4E3900..0x4E3E6C` 全程**没有任何** `[ebp+0x18]` 引用；`[reg+0x2A0]` 的写在全函数
也只有这一条。因此：

- 3 / 0 只影响写进 `+0x2A0` 的**数值**，不影响 body 执行哪条分支；
- body 的格式门（`0x4E3946 cmp [esp+0x4c],1`、`0x4E3A45 cmp [esp+0x44],0x17`）、
  循环边界（`+0x294` / `+0x298`）、全局（`[0x5E45B8]`）都与末参无关；
- 「空 / 非空」由 `arg4` 决定，与末参是**两个不同的参数**，不可混为一谈。

两个入口的取值（复用 R31 §5 / R32B）：

| | `0x495651`（调用方） | `0x51973F`（handler step 1） |
| --- | --- | --- |
| 门 | `[scene+0x18]==3`（`0x495637 cmp eax,3` / `jne`） | `t<0.5` 前半每 tick |
| `this` | `[[ebp-0xB4]]`（`0x49564C mov ecx,[eax]`） | `[this+0xC]`（`0x519733 mov ecx,[edi+0xc]`） |
| 末参 | **3**（`0x49563C push eax`，eax 已证 ==3） | **0**（`0x519736 6a00 push 0`） |
| 其余栈参 | 8 字节块 + arg2 + arg4，逐项对应 | 同 |
| call | `e87ae20400 call 0x4E38D0` | `e88ca1fcff call 0x4E38D0` |

两者调用同一函数、同一 20 字节栈帧，实参集除末参外逐项对应；R31 B1 的「`this` 是否同一对象」
本轮**不合并、不判定**。

## 5. 三条最短证据链（都止于间接调用）

### 5.1 数据来源

`0x4E38E9 mov edi,[ebp+0x14]`（arg4 源对象）→ `0x4E3900 mov eax,[edi]`（取其 vtable）→
`0x4E390A call [eax+0x48]`、`0x4E3919 call [ecx+0x30]`（间接查询，产出 `[esp+0x24]` /
`[esp+0x44]`）→ `0x4E3A1A call [eax+0x4c]` / `0x4E3A42 call [edx+0x4c]`（间接 Lock 式，
产出缓冲描述 `[esp+0x34]` / `[esp+0x3c]` / `[esp+0x40]`）→
`0x4E3B03 movq xmm2,[eax]`（读源像素，16bpp）。

**可证**：body 从间接调用产出的缓冲读源像素并做 16bpp→32bpp 转换。
**最后可证点**：该缓冲指针具体属于哪个表面对象 / 资源 / 当前帧还是上一帧，由运行时 vtable
目标决定，静态镜像无赋值链可证。

### 5.2 接收表面

`this` 的 `+0x288 / +0x28C / +0x290` 作为表面字段被读（`0x4E3A21`、`0x4E39BC`、
`0x4E3964`）→ 同样的间接 Lock 调用把目标缓冲送进 `edi`（`0x4E3A52 mov edi,[esp+0x40]`）→
`0x4E3BAD movups [edi],xmm3` / `0x4E3C38 movups [edi+0x10],xmm3` /
`0x4E3CB4 mov [edi-4],edx`（**真正写目标像素**）。

**可证**：正常非空路径确实把转换后的像素写进一个目标缓冲。
**最后可证点**：该缓冲是不是 `scene+0x20` / `scene+0x30` / `arg6` / `[this+0xC]`，静态未绑定；
不得把它等同于玩家可见 framebuffer。

### 5.3 操作范围

`0x4E3946 cmp [esp+0x4c],1` 与 `0x4E3A45 cmp [esp+0x44],0x17` 是格式门（选 SSE 循环还是
memcpy/memset 行分支）→ `0x4E3A5A mov edx,[eax+0x294]` / `0x4E3A72 mov ecx,[eax+0x298]`
（两个尺寸字段）→ `0x4E3CE2 cmp eax,[edx+0x294]` / `0x4E3D8C cmp eax,[ecx+0x294]`（行循环界）
→ `0x4E3C43 jl 0x4E3B03`（内 / 列循环回边，8 像素 SSE 块 + 标量尾）→
`0x4E3CCE add edi,[esp+0x3c]` / `0x4E3CD2 add esi,[esp+0x34]`（目标 / 源 stride）→
`0x4E3D31 call 0x58082B`（`memcpy`）/ `0x4E3D3F call 0x58081F`（`memset`）按行块拷贝 / 清零。

**可证**：传输是逐行矩形，边界由对象两个尺寸字段给出，带显式 stride，8 像素 SSE 核心 +
memcpy/memset 替代分支。**最后可证点**：宽高运行时值、两个格式门哪个被取，静态未定。

## 6. 对象字段写入 vs 真正像素传输

| 类别 | 位点 | 内容 |
| --- | --- | --- |
| 对象字段写入 | `0x4E3E70` `8981a0020000` | `mov [ecx+0x2A0],eax`，单个 dword，stage 记账；全函数唯一 `[reg+0x2A0]` 写 |
| 真正像素传输（SSE） | `0x4E3BAD` / `0x4E3C38` / `0x4E3CB4` | `movups [edi],xmm3` / `movups [edi+0x10],xmm3` / `mov [edi-4],edx` |
| 真正像素传输（块） | `0x4E3D31`→`0x58082B` / `0x4E3D3F`→`0x58081F` | VCRUNTIME140 `memcpy` / `memset`（IAT `0x5A4608` / `0x5A45D8`） |
| 表面 / 纹理 | `0x4E3DEA` / `0x4E3E4B` | `D3DXSaveSurfaceToFileInMemory` / `D3DXCreateTextureFromFileInMemoryEx`（`0x5A492C` / `0x5A4980`） |

26 条 body call 的分布：**19 条 vtable / 寄存器间接、4 条 IAT 全局、3 条直接**
（`0x52CED5` cookie 校验、两个 thunk）。地址集合与 R32B 冻结的 26 条逐项一致。
IAT 目标可以从导入表**命名**，但它们的实参仍来自间接调用，所以「点名一个 API」不等于
「点名一个表面」。body 里那些 `[esp+0x..]` 写是栈局部 / 缓冲描述，不是具名表面字段。

**结论**：stage 写入与像素传输是不同位点的不同指令。确认 stage 值不能确认任何像素移动；
反过来，本轮确认 body 有真实像素写指令，也不等于确认某具名表面被刷新（R32B C1 保留）。

## 7. 间接调用与最后可证点

19 条 vtable / 寄存器间接调用是「像素来源无法静态判定」的根因。本轮**不扩扫**：不做全镜像
别名证明、不解析 vtable 目标、不新增调用点搜索；只核对既知的 `0x4E38D0` body 与两个入口。

**最后可证点（逐字）**：源像素在 `0x4E3B03 movq [eax]` 被读、经转换写进 `0x4E3BAD movups [edi]`，
循环由 `+0x294/+0x298` 与显式 stride 定界；源 / 目标缓冲指针由 `call [reg+0x48/0x30/0x4c/0x50/0x80]`
产出。

**不能证明**：像素属于哪个具名表面对象；缓冲是捕获对象自身、`arg6`、`[this+0xC]` 还是 D3DX
内存纹理；像素是当前帧还是上一帧；运行时矩形尺寸；哪个格式门被取；**任何关于玩家首帧的结论**。
两份历史动态 jsonl 对这些位点 0 命中，也不能补上这一环。

## 8. `pc36334` 脚本参数可证 vs 运行态未知（复用旧轮，不重跑）

**可证**（R33A / R34 / R31）：`0x64 @ pc36270` 写 `[scene+0x18]=1`（phase 1，不是 3）；
`pc36334` 是 `0x65`，effect 22 / mode 2 / primary 1.0 / `next_pc 36348`；primary 1.0 使
`0x463B5D` 不写 stage −1；`0x04 → LAYER_ORDER.ws2` 不写 phase / stage；mode 2 走 `0x5196F0`
两段式；其 step 1 正是 `0x51973F call 0x4E38D0`（末参 0）。

**运行态未知**：`pc36334` 那一帧是否真的到达 `0x46E910` / `0x4941B0` 并调用 `0x4E38D0`、
几次、什么顺序（R36A：跨调用顺序未证）；`[obj+0x2A0]` 运行时值与是否有中间 copy 改写 stage；
尺寸字段与格式门的运行时值；两个入口各自的 `this` 在该帧是否同一对象；玩家可见首帧。

## 9. 静态证据边界与复现

**B1** 无像素、无设备帧、无原版运行时；玩家首帧仍开放。
**B2** 末参「只写 stage」是静态路径结论；某一帧用了 3 还是 0、写在哪个 `this` 上，运行态决定。
**B3** 两入口 `this` 对象身份未合并（R31 B1），本轮不判同一表面。
**B4** 19 条 vtable / 寄存器间接调用未解析；像素源 / 目标对象身份、当前帧 vs 上一帧、运行时
矩形尺寸未证；未做全镜像别名证明。
**B5** IAT 目标（memcpy / memset / D3DX）由导入表命名，但其参数来自间接调用，命名 API ≠ 命名表面。
**B6** 可达静态路径不是 `pc36334` 运行实测（R36A 跨调用 UNPROVEN，R36 单次调用互斥保留）。
**B7** R31 / R32B / R33A / R34 / R35 / R36 / R36A / R27 冻结证据 sha256 全部未变，本轮追加不改写。
**B8** 未操作模拟器 / ADB / APK，未启动 / 附加 / 注入原版；商业二进制不入库。
**B9** 历史动态 jsonl 对这些静态位点 0 命中，不能确认或否认本 copy 路径。

复现（断言全过后才写 JSON，重跑两次逐字节相同）：

```bash
python rounds/r37/tools/r37_copy_pixels.py <AdvHD_CN.exe> <repo_root> \
  <call-return-trace-20261110.jsonl> <script-body-trace-20261110.jsonl> \
  rounds/r37/fixtures/R37-COPY-PIXELS-20261120T152239Z.json
python rounds/r37/tools/plan_r37_check.py
```

证据 `rounds/r37/fixtures/R37-COPY-PIXELS-20261120T152239Z.json`，sha256
`637681af168b1445657726bb2a702ff9c580f4468e82448396c79b5aab0aa9e8`（15,978 字节）；
`r37_copy_pixels.py` **560** 条断言全过；`plan_r37_check.py` 自检覆盖四类证据分离、
两入口、末参唯一性、三条最短链、字段 / 像素区分、最后可证点、复用旧轮 sha、README 与 freeze 规则。
