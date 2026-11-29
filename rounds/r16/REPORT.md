# R16：在正常入口直接记录第 4 条 Capture 的脚本与指令起点 PC

## 1. 摘要

R15A 把捕获来源降为"候选"，缺口是一件事：`SceneUpdate::Capture` 不带脚本名也不带 pc，
所以"这一次捕获是哪条指令发的"只能靠排除法，而排除法在本脚本不闭合。R16 用隔离副本在
正常派发路径上加了 4 处只读日志，直接在**同一次运行内**把这两个位置打印出来。

| 问题 | 本轮读数 | 等级 |
| --- | --- | --- |
| 第 4 条更新（Capture）的执行脚本 | `ANNA_1_07` | **实测** |
| 该 Capture 的指令起点 PC | `35284`（`opcode=0x64`，`request.id=0`） | **实测** |
| 第 5 条更新（Picture）的执行位置 | `ANNA_1_07`，`pc 35348`，`fade=1000:0` | **实测** |
| 进入场景脚本的那一步 | `REPLAY_EXE` 的 `pc 88` → `ANNA_1_07` | **实测** |

一句话：**R15A 的"最强候选 35284"在本轮变成实测**——但只对这一次 Rust 运行成立。

## 2. 为什么必须动 Rust，以及怎么动

`SceneUpdate::Capture { render, replace_active_source }` 的字段里没有脚本名与 pc，
这不是日志缺行，而是接口形状。只要不动这一处，来源结论就只能靠排除法。因此本轮：

- 用 `git -c core.autocrlf=false archive HEAD` 从 `<WORKSPACE>/advhd`（HEAD `0f9e35b`）导出一份
  **纯源码副本**到 `<WORKSPACE>/r16-rust`：无 `.git`、无 `target/`，`lib.rs` 与 HEAD 的 blob
  字节相等（`566df9af21bd6002866869a51d805602`）；
- 只在该副本 `crates/advhd-probe/src/lib.rs` 插入 4 处 `eprintln!`：**新增 33 行、删除 0 行、
  改动 0 处判断**（补丁 `instrumentation/probe-lib.patch`，sha256 `15e68539…`）；
- 原仓库 `<WORKSPACE>/advhd` 的源码与 HEAD 不动；`git status` 在本轮构建与运行之后仍为空。

四处插桩点：

| 标记 | 位置 | 打印内容 |
| --- | --- | --- |
| `R16\|TRANSFER` | 脚本转移后（补丁 `@@ -3701`） | 来源脚本、来源 pc、目标脚本 |
| `R16\|CAP-REQ` | `SceneCaptureRequested` 分支、`assert_eq!` 之后（`@@ -5519`） | 脚本、pc、opcode、捕获 id |
| `R16\|CAP-EMIT` | `SceneUpdate::Capture` 发布之前（`@@ -5558`） | 脚本、pc、`replace` |
| `R16\|PICTURE` | `SceneUpdate::Picture` 发布之前（`@@ -5142`） | 脚本、pc、fade ticks |

`CAP-REQ` 与 `CAP-EMIT` 分开，是为了区分"VM 请求了捕获"和"这个捕获真的变成了更新"：
只有后者才对应观测流里的第 4 条。

## 3. 第 4 条更新：三行原文

日志 `fixtures/runs/20261118T231500Z/R16-INSTRUMENTED-RUN-20261118T231500Z.log`：

```
R16|CAP-REQ|origin=Some("ANNA_1_07")|pc=35284|opcode=Some(100)|id=0
R16|CAP-EMIT|origin=Some("ANNA_1_07")|pc=35284|replace=false
R16|U|4|capture#1|replace_active=false|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
```

- `opcode=Some(100)` 是十进制，等于 `0x64`，与分支里 `assert_eq!(instruction.opcode, 0x64)`
  一致；`pc` 是该指令的起点（同分支断言的就是 `vm.active_instruction()`）。
- `CAP-EMIT` 紧接在 `U|4` 上一行：这一行只在 `if !update(SceneUpdate::Capture { … })` 之前
  执行，因此"打印 = 真的发布了这条更新"，不是"请求了但被谓词挡掉"。
- 全程只出现 **1 条 `CAP-REQ`、1 条 `CAP-EMIT`、1 条 `capture#1`**，不存在"第 4 条是第几条捕获"
  的歧义。

## 4. 第 5 条更新：两行原文

```
R16|PICTURE|origin=Some("ANNA_1_07")|pc=35348|fade=1000:0
R16|U|5|picture#2|pc=35348|dur=1000|delay=0|wh=1280x720|colors=1|first=ff000000|fnv=81faffa9fa536325
```

插桩行与更新行同 pc、同 fade（`1000:0` 即 1000 ticks、0 delay），且相邻。此前
"`pc 35348` 属于 `ANNA_1_07`"只能靠"`REPLAY_EXE` 正文只有 546 字节"来排除，现在是直接读数。

## 5. 入口链

```
R16|TRANSFER|from_origin=Some("MAINMENU")|from_pc=704|to="REPLAY_EXE"
R16|TRANSFER|from_origin=Some("REPLAY_EXE")|from_pc=88|to="ANNA_1_07"
```

`REPLAY_EXE` 的 `pc 88` 就是 R15 解码日志里的那条 `0x07`（操作数 `ANNA_1_07`）；本轮把它从
"解码结果"升为"运行时发生的事实"。两次转移之间夹着 `pc 38` 的 Picture（`fade=none`），
与 R15 一致。

## 6. 未扰动核对

插桩是只读的 `eprintln!`，但仍要证明它没改变运行：

- 归一化掉本轮新增的计数后缀（`capture#1` / `picture#2` / `fade=some`）后，**前 25 条更新
  与 R15 未插桩那次逐字节相同**（0 mismatch）；
- 三帧摘要不变：`pc38`、`capture`、`pc35348` 仍全为 `fnv=81faffa9fa536325`、`colors=1`、
  `first=ff000000`；
- `STREAMED_RESOURCE` 七行与 R15 相同（同一批档案、同一批 payload 字节数）。

## 7. 与 R15A 的关系

- R15A 驳回的是"排除法"这条路：文件序≠执行序（`pc 32` 的 `0x06` 一跳跨过 `40`），
  "捕获后有转场"≠"会发 Picture"（`0x65@104` 主时长 0.0）。这两条**仍然成立**，本轮没有推翻；
  本轮只是不再需要它们。
- 35284 在 R15A 里是"最强候选"，本轮成为实测。**但只对这一次 Rust 运行成立**：换入口、
  换脚本、换版本都要重测。
- 本轮没有回答、也不改变等级的三项：原版在这些 pc 上的行为、设备上 1000 ticks 的观感、
  捕获缓冲是否取自屏幕（三帧全黑对这一点没有判别力，R15A 已记）。

## 8. 仍然未证

| 项 | 状态 |
| --- | --- |
| 转场是否跑完 | **未证**。夹具跑到第 40 条更新仍未返回（`returned=false`），6–40 全是其他类型，没有第二条 Capture、也没有第二条 Picture；因此"1 秒等待走完"仍未观察到 |
| 等待走哪条路径 | **推断**（同上轮：`mode0 \|\| callback_session` 直接续，否则断言 `WaitingForTransition` 并 16 ms 步进；日志两者都不打印） |
| 实际经过时间 | **未记录**（无时间戳、无 tick 计数） |
| 原版动态 | **未证**，仍待审 |
| 设备显示 | **静态**契约，本轮无设备 |

`pc 35348` 的参数（效果 0 / 样式 0 / 主 1.0 s / 次 0 / 模式 2）不因本轮改动：本轮只加了
"谁发的"，没有重算参数。

## 9. 复现

```bash
# 1) 导出与 HEAD 字节相等的源码副本
git -C <WORKSPACE>/advhd -c core.autocrlf=false archive HEAD | tar -x -C <WORKSPACE>/r16-rust
# 2) 打补丁并放入夹具
git -C <WORKSPACE>/advhd apply --directory=. --unsafe-paths \
    <WORKSPACE>/otome-no-tsurugi-research/rounds/r16/instrumentation/probe-lib.patch
cp rounds/r16/instrumentation/r16_capture_pc.rs \
   <WORKSPACE>/r16-rust/crates/advhd-probe/examples/
# 3) 构建（复用既有依赖缓存；见下节说明）
CARGO_TARGET_DIR=<WORKSPACE>/advhd/target \
  cargo build --offline --locked -p advhd-probe --features lua-menu --example r16_capture_pc
# 4) 运行
R16_SAMPLE_DIR=<本机游戏目录> <WORKSPACE>/advhd/target/debug/examples/r16_capture_pc.exe
```

构建环境说明：本机 GNU 工具链的 `bin/` 里没有 `dlltool.exe`，**全新建 target 会在
`parking_lot_core` 处失败**；本轮改为复用 `<WORKSPACE>/advhd/target` 中已编译的依赖产物。
该目录不被 git 跟踪，运行前后的 `git status` 均为空、HEAD 未变。这是构建缓存共享，
源码与运行仍是隔离副本。

## 10. 等级与边界

| 等级 | 本轮内容 |
| --- | --- |
| 实测 | 上述四条：Capture 脚本 `ANNA_1_07`、Capture pc `35284`、Picture `ANNA_1_07@35348 fade 1000:0`、转移 `REPLAY_EXE@88 → ANNA_1_07` |
| 推断 | 等待路径；`started:true`（由 `fade=Some` 与源码规则推出） |
| 候选 | 本轮无新增候选；R15A 的 35284 候选已升级 |
| 静态 | Android 侧 `C` → `V\t35348\t1000\t0` → `startCrossfade` 的契约 |
| 未证 | 原版行为、设备观感、转场是否跑完、缓冲来源 |
| 驳回 | R15A 记下的两条排除法前提，本轮仍驳回 |

边界：

- 结论只覆盖**这一次 Rust 运行**（HEAD `0f9e35b`、场景入口 `selection=1`、
  `permanent_flags=[1100]`、`through_composited_transitions`）。
- 未启动、未附加、未注入原版进程；夹具日志保留解码器原样输出（含资源名），报告与证据
  JSON 只给 pc、计数、哈希、等级。
- 旧轮次产物未改；`rounds/r9h/REPORT.md` 的既有工作区改动保持原样，未暂存、未回滚。

## 11. 产物

| 文件 | 说明 |
| --- | --- |
| `PLAN-R16-DIRECT-CAPTURE-PC.md` | 范围、插桩点、什么算直接证据 |
| `instrumentation/probe-lib.patch` | 4 处插桩的最小补丁（+33 / −0） |
| `instrumentation/r16_capture_pc.rs` | 夹具源码（与 R13A 同一条正常入口） |
| `fixtures/runs/20261118T231500Z/R16-INSTRUMENTED-RUN-*.log` | 运行日志（57 行） |
| `fixtures/runs/20261118T231500Z/R16-DIRECT-PC-*.json` | 证据，40 条断言 |
| `tools/r16_evidence.py` | 证据生成器（含与前 25 条更新的比对） |
| `tools/plan_r16_check.py` | 自检，独立复算并核对补丁与日志 |
