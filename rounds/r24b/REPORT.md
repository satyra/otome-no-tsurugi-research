# R24B · EXEC 覆盖与末尾采样：两处越界断言的收窄

本轮不改结论，只改**能从记录里读出什么**。复用 R24 的同一份日志
（`rounds/r24/fixtures/runs/20261119T040500Z/R24-TRANSITION-20261119T040500Z.log`，
1110 行，`log_sha256=e092606e02f0b3a926d4d6d1629569f4e704bcf2e544854c38ad6262ad344979`），
**没有新运行、没有重编译、没有重跑已通过实验**。额外输入只有现有的插桩补丁与冻结的 VM 源码
（`<WORKSPACE>/advhd` HEAD `0f9e35b`）。

R24 与 R24A 已经把"窗口边界 ≠ 对象边界"纠正过一次（R24A 的 C1/C2）。本轮处理剩下的两处：
它们在 R24 的 §5.3/§5.4 与 R24A 的 §1(C3)/§4/§5 里都还带着同一个形状的推论——
把**记录的缺席**当成了**对象的状态**。

## 1. 两处要收窄的断言

| | 原话 | 越界在哪 | 现在 |
| --- | --- | --- | --- |
| B1 | "`0x47` 只执行 1 次 ⇒ 窗口前后不存在第二个动画被启动"（列为"直接观测"） | `EXEC` 行带过滤条件，且 `0x47` **不是启动指令**。条数既受视野限制，也不是"启动次数"的度量 | 只记录：这 13 条 `EXEC` 里 `0x47`/`0x48`/`0x57` 各 1 次、`0x58` 0 次；按源码职责，段内登记一次、由 `0x48` 启动一次 |
| B2 | "第二个 timer wait 未报结束 ⇒ 动画在记录结束时仍在跑" | 完成时 `LAYER` 转储是**唯一**状态样本；`U697`/`U700` 两个 tick 不是帧采样点；`animation_wait_end` 描述的是等待通道，不是动画运行位 | 完成时 `anim=1`、之后 19 帧、末帧 `U694`；**记录结束时状态未采样**，终止与真实时长未证 |

两处都是把"日志里没有 X"升级成了"X 没发生"。B1 的缺席来自**视野**（过滤）与**谓词**（操作码职责）；
B2 的缺席来自**采样规则**（非采样 tick 本来就不出帧）。处理方式相同：把边界写清楚，不再补结论。

## 2. B1 之一：`EXEC` 到底覆盖了哪一段

`EXEC` 不是全量派发日志，它由 R24 插桩按两个条件打印
（`rounds/r24/instrumentation/r24-cumulative.patch:2402-2403`）：

```
origin.as_deref() == Some("ANNA_1_07") && (35670..=36060).contains(&location.pc)
```

本次记录里的实际情况：

| 量 | 值 |
| --- | --- |
| `EXEC` 行数 | **13** |
| `pc` 跨度 | **35682 … 35856** |
| `next → 下一条 pc` 闭合的链环 | **12 / 12** |
| 入口 | 35682 是第一条，但 35670…35681 **没有** `EXEC`；它从过滤范围之外或另一 origin 进来，入口前驱未记录 |
| 出口 | 35856 的 `next=35867` **从未派发**（`0x12` @ 35856 阻塞在计时器等待），此后无 `EXEC` |
| 操作码普查 | `0x64`×1、`0x37`×1、`0x65`×1、`0x45`×1、`0x09`×2、`0x47`×1、`0x48`×1、`0x57`×1、`0x11`×2、`0x12`×2 |

所以"覆盖完整"的只有 `35682 → 35856` 这一段连续执行流。35682 之前、`pc` 窗口之外、
其他 origin 的派发**都不在记录里**。这一条单独就足以否定"全记录只有一次启动"的**视野**前提。

## 3. B1 之二：三个操作码各自干什么

静态源码（`<WORKSPACE>/advhd` HEAD `0f9e35b`）：

| 操作码 | 职责 | 关键行 | 置 `running` |
| --- | --- | --- | --- |
| `0x47` | 在指定图层上**登记**通道／循环位移（写 segment） | `animation_session.rs:267`、`position_animation.rs:227/260` | **否** |
| `0x48` | 以 replay override **启动**动画；`wait_mode != 0` 时另登记等待 | `animation_session.rs:331`、`position_animation.rs:320/336` | **是** |
| `0x57` | 设该图层动画的**历史上限**（这里为 0） | `animation_session.rs:256`、`position_animation.rs:206` | 否 |
| `0x58` | 把指定动画从图层**移除** | `animation_session.rs:235/254` | 否 |

源码自己把三者当成一条命令序列：`animation_session.rs:624` 的
`(next.opcode, start.opcode, create.opcode) != (0x57, 0x48, 0x47)` 检查。
动画完成时是 `self.named.remove(name)`（`position_animation.rs:400-410`），**不是**置一个
`running=false` 的标志——这一点对 §4 很关键。

三条指令指向同一组名字：`0x47`@`35744` 与 `0x48`@`35789` 的 `nfnv` 都是
`ae570d191d08c9f9`、`afnv` 都是 `7beb980e790f27c7`，`0x57`@`35809` 指向同一 `nfnv`、
上限 0；`0x58` 在这段里没有出现。`0x48` 的 `wait_mode=0`、`flag=0`、`repeat_override=0`、
`cblen=0`，即它只启动、不登记等待。

## 4. B1 之后：分级，而不是"能／不能"一刀切

| 主张 | 等级 | 依据 |
| --- | --- | --- |
| 13 条 `EXEC` 里 `0x47`/`0x48`/`0x57` 各 1 次、`0x58` 0 次 | **直接记录** | 操作码普查 |
| `0x47` 只登记、`0x48` 才置 `running=true`；`0x57` 设上限；`0x58` 移除 | **静态源码** | §3 四行 |
| 在这段被覆盖的记录里，动画登记一次、由 `35789` 的 `0x48` 启动一次 | 记录 + 源码 | 两条合起来 |
| 窗口前后**没有第二个动画被启动** | **不能证明** | 视野只到 35682…35856；且 `0x47` 的条数不度量启动次数 |
| 两段 `motion` 属于同一实例 | **不能证明** | `motion` 行只有 `pc/wh/colors/first/fnv`，不带 `afnv`/`nfnv` |

"不能证明"的第一条是**两层**失败：视野不完整，谓词也选错了。即便视野完整，正确的度量也
应该是 `0x48`（启动）而不是 `0x47`（登记）。本轮因此**只记录指令事实**，不把缺席证据升级成结论。

## 5. B2：末尾两个 tick 不是采样点

记录尾部（完成标记在日志 848 行，之后的部分）：

| 观测 | 值 |
| --- | --- |
| 完成时 `st05` 的 `anim` | **1**（`st01` 是 0，它没动） |
| `LAYER` 转储 | **2** 条（日志 850、851 行），都在完成那一刻；之后**没有**再转储 |
| 完成后 `motion` | **19** 帧，落在窗口后第 `4, 8, …, 76` 个 tick |
| 末帧 | `U694`（日志 1103 行，`fnv=ba12d1e0d50e9720`，174739 色），窗口后第 **76** 个 tick |
| 窗口后 tick 总数 | **78** |
| `U695…U700` | `poll`、`poll`、`tick`、`poll`、`poll`、`tick`（最后两个是第 77、78 个 tick） |
| `animation_wait_end` | **1** 条（`U446`，`id=2^62+0`）；`2^62+1` 无记录 |

探针发 `motion` 的条件在 `advhd-probe/src/lib.rs:3145` 附近：

```rust
finished != 0
    || shake_finished
    || ((timer_wait_ticks % 4 == 0 || batch_ready)
        && (scene.animation_running() || ... ))
```

窗口后 19 帧恰好落在 `timer_wait_ticks % 4 == 0` 的 19 个 tick 上（4…76）。第 **77**、**78**
个 tick 满足 `77 % 4 = 1`、`78 % 4 = 2`，且记录里没有 `finished`、`shake_finished` 或
`batch_ready` 对应的更新——**无论动画是否还在跑，这两个 tick 都不会出帧**。

于是"**仍在跑**"与"**在 `U694` 处完成**"产生完全相同的尾部：两个非采样 tick 都不出帧，
之后也都没有 `LAYER` 转储。日志分不开这两种情况。

第二个等待没有 `end` 也补不上缺口：`animation_wait_end` 是"已发布的动画输入被取走"的信号
（`lib.rs:3169`，条件是 `published_animation_input.is_some() && vm.pending_animation_input().is_none()`），
没有输入时本来就不会出现；它描述的是**等待通道**，不是动画的运行位。何况 §3 已说明动画完成是
`named.remove(name)`，并没有一个"结束标志"要求被记录。

**结论**：完成时刻的 `LAYER` 转储是唯一一次状态采样；记录结束时的动画状态**未采样**，
终止与真实时长都标为**未证**。这不是"没找到证据"，而是"证据区间被预算截断"——前者要继续找，
后者只要把边界写清楚。

## 6. 顺带守住的一条：不升级为设备显示

`U460` 的 `fnv` 变化只说明探针离线渲染的这一帧像素与完成帧不同。桥接里 `motion` 呈现没有
对应消息（`bridge.rs:1566/1574` 只有 `C` 与 `V`），Android 是否另有刷新通道仍未验证。
机器证据里钉住 `display.level = 未证`，与 R24A §6 一致。本轮没有新增任何设备侧观测。

## 7. 同步了哪些文件

- `rounds/r24a/REPORT.md`：§1 的 C3 行改为"未采样"；§4 重写为 EXEC 覆盖 + 操作码职责 +
  不能证明分级；§5 重写为末尾采样规则。两处都加了指向本轮的更正说明。
- `rounds/r24a/tools/r24a_motion.py`：断言名从 `the_0x47_is_executed_exactly_once` 改为
  `the_0x47_appears_once_in_the_logged_exec_segment`，`identity` 与 `termination` 的说明文字
  同步收窄，输出补 `exec_lines`／`exec_pc_span`／`exec_filter`／`start_opcode_in_segment` 与
  `state_at_end_sampled`。
- `rounds/r24a/tools/plan_r24a_check.py`：`only_one_0x47_runs_in_the_record` 改为
  `only_one_0x47_in_the_logged_exec_segment`（并核 13 条与 pc 跨度），新增
  `the_segment_also_contains_the_0x48_that_starts_it`；文件范围检查改为对两个已提交的 R24A
  commit 做固定区间 diff，避免后续轮次改动让它自失效。
- `rounds/r24/REPORT.md`：§5.3／§5.4 重写、§5.5 的"仍在跑"改为"唯一采样值"、§11 证据等级表
  两行改口径并新增"是否存在第二个动画启动"、§12 更正链加本轮。R24 的 97 项自检与 R24A 的
  70 项自检复跑仍全过。
- `README.md`：R24 段末补 R24B 的更正口径。
- 新增：`rounds/r24b/REPORT.md`、`tools/r24b_scope.py`、
  `fixtures/R24B-EXEC-COVERAGE-20261119T061356Z.json`、`tools/plan_r24b_check.py`。

R24 的原始日志、`R24-TRANSITION-*.json`、插桩与示例**逐字节未动**。

## 8. 机器可读

- `fixtures/R24B-EXEC-COVERAGE-20261119T061356Z.json`：**43 条断言**全过，`ok=true`；
  `inputs` 记日志／插桩补丁／四个源码文件的 sha256，`exec_coverage` 给 13 条指令明细与链闭合，
  `opcode_roles` 给四码职责与锚点，`established` / `not_established` 分级，
  `tail_sampling` 给帧 tick 列表与采样规则，`display.level=未证`。
- `fixtures/R24B-CHECK-*.json`：本轮自检，独立重解析日志并逐行核对源码锚点。

## 9. 边界

- 只离线。原版 `AdvHD_CN.exe` 未启动、未附加、未注入；**原版动态仍为未证**。
- `0x37` 维持**部分支持**，本轮只在 `EXEC` 普查里数到它 1 次，未触及语义。
- 商业素材（像素、脚本正文、帧图像）留本机；本目录只有坐标、计数、摘要与哈希。
- `EXEC` 的过滤条件是 R24 插桩写死的；本轮**没有**改插桩、没有补跑，因此视野限制是结构性的，
  不能靠"再看一眼日志"解决。要证明"没有第二个动画启动"需要另做一次覆盖更宽的观测，本轮不做。
