# R19 · `U133`/`U134`/`U136` 的实测类型：`GalleryFlags`，不是取消

一次离线运行：R18 的正常入口、R18 的 scope、R18 的 160 条窗口。夹具只改一处——通配臂把
`other` 打成 `other|kind=<Variant>`。探针插桩沿用 R18 那一份（R16 四行、R17 六行、R18 两行），
未改一行。新增 1 个示例、2 个补丁文件、1 份日志；设备与桥接仍未参与。

## 1. 摘要

| 问题 | 结果 |
| --- | --- |
| `U133`/`U134`/`U136` 是什么变体 | **`GalleryFlags`**（实测，三条都是） |
| 是否 `TransitionCanceled` | **否**。全窗 160 条更新里 `TransitionCanceled` 为 **0**，`UnstartedCapturedTransition` 也为 **0** |
| 投影能否对齐 R18 | 能。203 行逐行比对，**只差 1 行**：`R17\|WAIT-END` 的 `wall_us`（2066 → 2315） |
| 缓存账 | 桥接交付且 `quiet=false` 时：**写 2、读 1**；三条 `GalleryFlags` 贡献 0/0 |

一句话：R18B 里「三条未分类槽位各可能多一次清空写」这个上界，本轮由**类型实测**收掉——
它们走 `GAL`，不带帧、不碰 `capturedFrame`。剩下的不确定只有 `quiet` 与交付，不是类型。

## 2. 运行与投影

### 2.1 与 R18 同一入口、同一窗口

```rust
StoryEntry::Scene { selection: 1, permanent_flags: vec![1100] }
ProbeScope { retain_history_checkpoints: false, delegate_audio_playback: true,
             transferred_text_limit: Some(2000), ..through_composited_transitions() }
// 窗口：回调返回 n < 160
```

日志 203 行、`updates=160`、`captures=3`、`pictures=4`，与 R18 记录同形。

### 2.2 投影口径

新日志的 `U` 行前缀是 `R19`，通配臂多一个字段。投影规则两条：

1. `R19|` → `R18|`（仅行首）；
2. 把 `^R18\|U\|\d+\|other\|kind=...$` 折回 `R18|U|n|other`。

投影后与 R18 日志逐行比对：**203 行里 202 行完全相同**，唯一差异是 `R17|WAIT-END` 的
`wall_us`（2066 → 2315），属墙钟采样，不影响任何顺序或内容。

### 2.3 窗口内逐条

| 更新 | R19 实测 | 桥接事件（静态） |
| --- | --- | --- |
| `U132` | `Capture #2`，`fnv=81faffa9fa536325` | `C` |
| `U133` | `other` → **`GalleryFlags`** | `GAL`（无帧） |
| `U134` | `other` → **`GalleryFlags`** | `GAL`（无帧） |
| `U135` | `Picture pc=35591`，`fade=none` | `V\t35591\t0\t0` |
| `U136` | `other` → **`GalleryFlags`** | `GAL`（无帧） |
| `U137` | `Capture #3`，同摘要 | `C` |
| `U138` | `Picture pc=35690`，`dur=1500 delay=0` | `V\t35690\t1500\t0` |

序号、`pc`、帧摘要都与 R18 一致：`U132/U135/U137/U138` 的正文逐字节相同，三条
`GalleryFlags` 正好落在 R18 打 `other` 的三个位置。

## 3. 实测类型分布

160 条更新里 153 条走通配臂，按变体计数：

| 变体 | 次数 |
| --- | --- |
| `PollCancellation` | 70 |
| `EffectTick` | 63 |
| `PollAnimationWait` | 7 |
| `Tick` | 6 |
| `GalleryFlags` | 4（`U2`、`U133`、`U134`、`U136`） |
| `AnimationWait` | 1 |
| `Motion` | 1 |
| `ShortcutRestrictions` | 1 |

两点值得记：

- **`PollCancellation` 出现 70 次**，说明并行边界这一段确实在跑。`TransitionCanceled` 的发布
  需要「并行派发把活着的转场收掉」（`lib.rs:3497/3499`），结构上可及；但本窗口内一次都没有。
- `GalleryFlags` 共 4 次，其中 `U133`/`U134`/`U136` 三条挤在 `35362` 的捕获与 `35591` 的
  零时长转场之间——这正好解释 R18B 为什么看不出它们是什么：三条都不是画面事件。

## 4. 桥接映射与缓存账

### 4.1 三类更新各自的去向（静态，`HEAD=0f9e35b`）

| 更新 | 桥接 | 事件 | 帧 | 对 `capturedFrame` |
| --- | --- | --- | --- | --- |
| `GalleryFlags` | `bridge.rs:1374-1381` | `GAL\t<flags>` | 无（`None`） | 无影响；Kotlin 只 `recordGalleryFlags`（`MainActivity.kt:2445`） |
| `Capture` | `bridge.rs:1566` | `C` | 每事件一帧 | 写（`MainActivity.kt:2289`） |
| `Picture` | `bridge.rs:1574` | `V\t pc \t duration \t delay` | 无 | `duration==0` 不读不写；`!=0` 读（`MainActivity.kt:2092`） |

`capturedFrame` 的写点仍只有两个：`C`（`MainActivity.kt:2289`）与 `VCANCEL`（`MainActivity.kt:2292`）。本轮没有 `VCANCEL`
的来源——`TransitionCanceled` 零次。

### 4.2 账

在「桥接消费这些更新、且 `C`/`V` 那四处 `quiet=false`」的前提下：

| 更新 | 写 | 读 |
| --- | --- | --- |
| `U132` `C` | 1 | 0 |
| `U133` `GAL` | 0 | 0 |
| `U134` `GAL` | 0 | 0 |
| `U135` `V(0)` | 0 | 0 |
| `U136` `GAL` | 0 | 0 |
| `U137` `C` | 1（覆盖 #2） | 0 |
| `U138` `V(1500)` | 0 | 1（#3） |
| **合计** | **2** | **1** |

`quiet` 在个别点翻转时的边界：`C` 被丢则少一次写，`V(1500)` 被丢则少一次读，所以写 ∈
{0,1,2}、读 ∈ {0,1}。`GAL` 不在 `quiet` 丢弃表里（`quiet_events.rs:147-170`），三条
`GalleryFlags` 无论 `quiet` 与否都不改变缓存。

### 4.3 证据等级

- **实测**：三条槽位的变体名、全窗变体分布、160 条更新的顺序与帧摘要。
- **静态**：`GAL`/`C`/`V` 的桥接映射与 Kotlin 分支、`capturedFrame` 的写点集合。
- **未证**：桥接是否运行、事件是否发出、Kotlin 是否收到、设备上看到什么。本轮不链接桥接，
  也没有设备。

## 5. `superseded`

| 目标 | 旧 | 新 |
| --- | --- | --- |
| R18B §5 整窗写区间 | `[2,5]`（三条槽位各可能多一次清空写） | 三条实测为 `GalleryFlags`，走 `GAL` 不碰缓存；桥接前提下整窗写就是 **2**，读 1 |
| R18B §7「三条的实际类型」 | 未证 | 实测 `GalleryFlags`；全窗 0 条 `TransitionCanceled`、0 条 `UnstartedCapturedTransition` |
| R18B §4.3「取消是否发生」 | 未观测 | 本窗口内不发生；并行边界确实在跑（`PollCancellation` 70 次），「可能」成立、「发生」不成立 |

R18B 文件不动，更正只写在这里。

## 6. 保留项

- `U132 < U135 < U137 < U138` 的顺序、`U137`/`U138` 相邻、三次捕获 `pc 35284/35362/35682`、
  两条 `Picture` 的 `pc 35591/35690`。
- 三帧摘要：`81faffa9fa536325`（两次捕获与 `35591`）、`8fcca7183713bda2`（`35690`）。
- `V(0)` 在 UI 侧不读不写；`U138` 读到 `#3`。
- R18A §8 的不可生成性结论（不依赖这三条的类型）。
- R18/R18A/R18B 的既有读数与文件。

## 7. 未证

- 桥接是否消费这些更新、`C`/`V`/`GAL` 是否发出、Kotlin 是否收到：本轮不链接桥接。
- 设备上的可见结果：无设备、无截图、无录屏。
- 本窗口之外（其它恢复点、其它 pc）是否出现 `TransitionCanceled`：未观测。
- 原版在这些 pc 上的行为：未证。

## 8. 核对

- 证据 `tools/r19_evidence.py`：**36 条断言，0 失败**。分四组：运行侧（203 行、投影逐行、
  唯一差异是 `wall_us`、四条正文与摘要）、类型侧（三条 `GalleryFlags`、全窗 0 取消、
  直方图逐项）、夹具侧（五个具名臂未变、通配臂一行、`kind` 覆盖全枚举、入口/窗口未变、
  两个补丁的范围）、账侧（七行、`2/1`、`GAL` 行 0/0、`quiet` 边界）。
- 自检 `tools/plan_r19_check.py`：**84 项，0 失败**。把报告里的每个数字与证据 JSON 对齐，
  核对 13 条引用行号落点、两个补丁能否重放出同一份源码（含与 `r19-rust` 构建树逐文件哈希），
  并检查 R18/R18A/R18B 未被改动、`r9h` 既有改动仍在、运行时 HEAD 未变、冻结清单未变。

## 9. 复现

```bash
# 隔离副本（无 .git / 无 target），保持 LF
rm -rf <WORKSPACE>/r19-rust && mkdir -p <WORKSPACE>/r19-rust
git -C <WORKSPACE>/advhd -c core.autocrlf=false archive HEAD | tar -x -C <WORKSPACE>/r19-rust
mkdir -p <WORKSPACE>/r19-rust/crates/advhd-probe/examples
cd <WORKSPACE>/r19-rust
git -c core.autocrlf=false apply -p1 --unsafe-paths \
  <WORKSPACE>/otome-no-tsurugi-research/rounds/r19/instrumentation/r19-cumulative.patch

export PATH="<USER_HOME>/AppData/Local/RustGNU/rustup/toolchains/stable-x86_64-pc-windows-gnu/bin:$PATH"
export CARGO_HOME=<USER_HOME>/AppData/Local/RustGNU/cargo
export CARGO_TARGET_DIR=<WORKSPACE>/advhd/target
cargo build --offline --locked -p advhd-probe --features lua-menu --example r19_update_types

export R19_SAMPLE_DIR="<game dir>"
<WORKSPACE>/advhd/target/debug/examples/r19_update_types.exe > r19.log 2>&1
```

`r19-cumulative.patch` = R18 累计补丁（探针与 `advhd-vm` 原样）+ 新建示例文件；
已有 `r18-rust` 副本时也可只打 `r19-delta.patch`（从 `r18_resume_capture.rs` 到
`r19_update_types.rs`，只动示例）。两者都能重放出同一份源码，自检逐文件核对哈希。
`StoryEntry::Scene` 必须带 `--features lua-menu`；`CARGO_TARGET_DIR` 复用是为绕开本机
GNU 工具链缺 `dlltool` 的问题。

## 10. 边界

- 仅离线：未启动、附加或注入原版进程；未回调、未操作其他窗口、未发通知。
- 只对这一次 Rust 运行作结论；原版动态仍待审。
- `0x37` 维持「部分支持」；G02/G04/G08/G10 与 G06 仍 `partial`。
- 报告与证据只给偏移、行号、长度、哈希与摘要；日志保留解码器与夹具的原样输出
  （与 R16/R17/R18 同例）。
- 树外冻结：678 文件、missing 0 / extra 0、`hash_mismatches = 1`
  （仍只 `RESPONSE-R9-ACCEPTANCE.md`，裁决 B 开放）。
- `rounds/r9h/REPORT.md` 的既有工作区改动保持原样，未暂存、未回滚、未提交。
