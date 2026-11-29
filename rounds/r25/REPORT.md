# R25 · 从登记到启动：一个命名动画实例的状态、三锚点与首个终止边界

本轮是**一次新的离线运行**，不是对 R24/R24A/R24B 日志的再解读。沿 R24 的同一 Rust
正常入口（`StoryEntry::Scene { selection: 1, permanent_flags: vec![1100] }`、
`ProbeScope::through_composited_transitions()`、`delegate_audio_playback: true`、
`transferred_text_limit: Some(2000)`），把 `0x47 @ 35744` 登记、`0x48 @ 35789` 启动的
目标动画实例直接跟到首个可记录的终止边界。日志
`rounds/r25/fixtures/runs/20261119T092846Z/R25-ANIMATION-TRACE-20261119T092846Z.log`
共 **8033 行**，`log_sha256=16c4ac97cb5c9de7638f96e72292fcb8e3f416fa57e480b32f5ab450c9604100`。

只对本次运行作结论。R24/R24A/R24B 的报告、机器证据、原日志与插桩**逐字节未动**；
R24B 关于"R24 记录结束时状态未采样"的收窄在其自己的记录范围内继续成立，本轮不改写它，
也不把本轮新采到的样本回填成 R24 的结论。

## 1. 为什么必须新增一次运行

R24B §5 的结论是**对 R24 那份日志**说的：完成时 `anim=1` 是唯一一次状态采样，`U697`/`U700`
是非采样 tick，`animation_wait_end` 描述等待通道而不是运行位，所以"记录结束时动画仍在跑"
与"在 `U694` 完成"产生相同尾部，分不开。要回答"这个实例在三锚点是什么状态、之后到哪里结束"，
缺的不是再读一遍旧日志，而是**一次能对实例本身采样的新观测**。R25 因此：

- 在 VM 侧加一个只读观察通道 `r25_trace.rs`（名字只以 FNV digest 输出，不参与控制流）；
- 给 `PositionAnimationBank` 加 `r25_snapshot()` / `r25_names()`，直接读私有 `named` map；
- 每次 `advance_animations` 生成一条权威 `R25|STATE`，锚点处由 example 读 `last_state()`；
- 停止边界从 R24 的 `n<700` 预算放宽到 `cap_updates=6000` / `cap_sim_ms=20000`，
  并以"首次自然完成 / 替换 / 取消 / 脚本退出 / 明确采集上限"中最早者为准。

隔离副本 `<WORKSPACE>/r25-rust/` 由 R24 副本整树复制后再改，冻结的 `<WORKSPACE>/advhd`
（HEAD `0f9e35b`）未动。增量补丁 `instrumentation/r25-delta.patch` 相对 R24 副本只有
4 个改动文件 + 2 个新增文件，在干净副本上 `patch --dry-run -p1 -l` 六段全过。

## 2. 两个不能混用的口径

| | 含义 | 本轮取值 |
| --- | --- | --- |
| `lbfnv` / `abfnv` | 对**原始操作数字节**做 FNV | `ae570d191d08c9f9` / `7beb980e790f27c7` |
| `lufnv` / `aufnv` | 对**解析后的 `Vec<u16>` 名字**做 FNV | `5abc9c82d3b0504f` / `0cda2b83d7b9d553` |
| `sim_ms` | VM `advance_animations(delta)` 的累计，动画时钟 | 终止时 10544 |
| `pres_tick_ms` | 呈现侧 `U\|tick` / `effect_tick` / `animation_tick` 累计 | 终止时 15280 |
| `ctlpc`（`STATE`） | 该次 advance 时 `self.control.pc` | 末次 39417 |
| `ctlpc`（`TERMINAL`） | 触发终止的 `0x47` 指令 PC（`from`） | 44955 |

R24 的 `PARAM` 用 `r20_fnv_bytes()`，`LAYER` 用 `r20_fnv_units()`，两者本就不是同一族摘要；
本轮把四者并列输出，避免把 `ae570d191d08c9f9` 与 `5abc9c82d3b0504f` 当成矛盾。
`R24|LAYER|i=0|nfnv=5aaf0482d3a4c3ab` 与 `R25|REG|pc=36634|lufnv=5aaf0482d3a4c3ab`
正是同一族，可交叉核对。

`sim_ms` 与 `pres_tick_ms` 也不是同一时钟：659 个 `STATE`（每个是一次 advance，
659×16=10544）对应 955 个呈现 tick（955×16=15280）。R24A 的 `94×16=1504` 是转场窗口内的
模拟推进量；本轮 `U445` 的 `sim_ms` 恰为 **1504**，`pres_tick_ms` 为 2512，两者都记录、不相减。

最后两行 `ctlpc` 同名不同义，是本轮插桩的**命名局限**：`set_terminal` 在 `0x47`/`0x58`
调用点收到的是 `from`（指令 PC），在 `natural_complete` 调用点收到的是 `self.control.pc`，
而 `STATE` 恒为 `self.control.pc`。本轮终止走的是 `0x47` 分支，所以 `ctlpc=44955`
正是任务要求记录的"对应 PC"（触发重建的 `0x47` 指令地址），而同一 `sim_ms` 的末次
advance 控制 PC 是 39417。**不改写已校验的日志**，此处把两种含义分别写明，报告与机器证据
按此解读；`R25|DONE|last_pc=39417` 也单独保留。

## 3. 从登记到启动：可稳定核对的图层与动画标识

```
R25|REG|pc=35744|sim_ms=0|lbfnv=ae570d191d08c9f9|abfnv=7beb980e790f27c7|
  lufnv=5abc9c82d3b0504f|aufnv=0cda2b83d7b9d553|llen=4|alen=8|group=1|curve=0|
  repeat=0|dur_ms=10000|delay_ms=0|reg_kind=create|present_before=0|present_after=1|
  running=0|segments=2|channels=2|named_count=1|target_set=1|target=1
R25|START|pc=35789|sim_ms=0|（四个 digest 同上）|wait_mode=0|flag=0|
  repeat_override=0|cblen=0|start_kind=first|present_before=1|running_before=0|
  present_after=1|running_after=1|replays=0|segments=2|channels=2|named_count=1|
  wait_registered=0|target=1
R25|HIST|pc=35809|sim_ms=0|lbfnv=ae570d191d08c9f9|lufnv=5abc9c82d3b0504f|limit=0
```

目标实例锁定在任务点名的 `pc 35744` 的 `0x47`（`target_set=1`），不是"随便遇到的第一个
`0x47`"。登记是一次 `create`（`present_before=0`），`0x48` 是 `first` 启动并置
`running=1`，`wait_mode=0` 所以**没有登记等待**。`REG` 与 `START` 的四个 digest 全部一致；
`0x57`（`HIST`）只带图层 digest，`lbfnv=ae570d191d08c9f9` /
`lufnv=5abc9c82d3b0504f`，与登记的图层同一组名字。

`0x57 @ 35809` 的上限为 0；静态源码 `position_animation.rs:206-211` 说明 `limit=0` 是
no-op，不会移除动画。R24B §3 的四码职责在此沿用：`0x47` 只登记、`0x48` 才置 `running`、
`0x57` 设历史上限、`0x58` 移除。

同名不一定同实例：`pc=36634` 的登记 `lbfnv=ae5711191d08d0c5`（另一图层）却带相同的
`abfnv=7beb980e790f27c7`，`target=0`。所以**实例身份是 (图层, 动画) 二元组**，只看动画名
digest 会把别的图层上的同名动画误算成目标。

## 4. 三锚点的实例状态

`R25|ANCHOR` 在每个锚点读取"该更新之前最近一次 `R25|STATE`"，三处的 `anchor_sim_ms`
与状态行 `sim_ms` 完全相同（1504 / 2720 / 2736），即状态是**当下采样**，不是过期快照。

| | U445 | U694 | U700 |
| --- | --- | --- | --- |
| `tag` | `motion` | `motion` | `tick` |
| `sim_ms` | 1504 | 2720 | 2736 |
| `pres_tick_ms` / `ticks` | 2512 / 157 | 3728 / 233 | 3760 / 235 |
| `ctlpc` | 35842 | 35867 | 35867 |
| `present` / `running` | **1 / 1** | **1 / 1** | **1 / 1** |
| `named_count` | 1 | 1 | 1 |
| `channels` / `segments` | 2 / 2 | 2 / 2 | 2 / 2 |
| `done` / `started` / `active` | `0..0` / 2 / 2 | `0..0` / 2 / 2 | `0..0` / 2 / 2 |
| `looping` / `finish_req` | 0 / 0 | 0 / 0 | 0 / 0 |
| `acc` 位型 | `00000000..c170a3d7` | `00000000..c1d9999a` | `00000000..c1dae148` |
| `acc` 解码（f32，大端位型） | `-15.04` | `-27.20` | `-27.36` |
| `anim_wait` / `anim_wait_blocks` | 0 / 0 | 0 / 0 | 0 / 0 |
| `anim_input` / `events` | 1 / 0 | 1 / 0 | 1 / 0 |

`acc` 恰为 `-sim_ms/100`，是一条单调推进的线性轨迹；三处 `present=1|running=1` 是本次运行
对"实例仍在 `named` 中且在运行"的**直接采样**。这与 R24B 的"未采样"不冲突：那是另一份日志，
且本轮不把新样本回填到 R24。

R24 前段对照：R25 的前 **700** 条 `R24|U|` 行与 R24 原日志**逐字节相同**，
`sha256=b81513f71ff7cb7045b415fb89474d1c05f4f24cc3cd66cb8945420ce48e9c4e`；
`U445`/`U694` 仍是 `motion`、`U700` 仍是 `tick`，`U447` 仍是 `animation_wait`、
`U460` 仍是首个变化画面。example 因此保留 R24 的 `U` 行编码，新增上下文单独走
`R25|UCTX`，不破坏逐行对照。

## 5. 命名动画状态与等待通道分开

任务要求对照 R24 前段更新区分这两条线，本轮把它们做成互不替代的两组字段：

| 命名动画状态（`r25_snapshot`） | 等待／输入通道（VM + 呈现侧） |
| --- | --- |
| `present`、`running`、`replays` | `anim_wait`（`waiting.is_some()`） |
| `channels`、`segments`、`done` | `anim_wait_blocks`（是否阻塞派发） |
| `started`、`active`、`looping`、`finish_req` | `anim_input`（`pending_animation_input`） |
| `acc`（活跃标量 `accumulated()` 位型） | `events`、`R25|WAITREG`、`R25|WAITRELEASE` |
| `named_count`、`named_anim_ufnv` | `R24|U` 的 `animation_wait` / `animation_wait_end` |

659 条 `STATE` 里 `anim_wait=0`、`anim_wait_blocks=0`、`anim_input=1` 恒成立；目标实例的
`0x48` 是 `wait_mode=0`，`wait_registered=0`。所以**目标实例从未登记等待**，等待通道在本次
运行中从未阻塞派发。

- 3 条 `R25|COMPLETE` 全部 `target=0`（属于 `f9ccca8b291ed2d3` 与 `5aaf0482d3a4c3ab`
  两个其它图层），没有一条属于目标。
- `R25|REMOVE` **0 条**：`0x58` 在这段执行流里从未派发。
- 3 条 `R25|WAITRELEASE` 全部 `target=0|waiting_before=0|matched_wait=0|waiting_after=0`，
  是其它动画的事件排空，不是目标等待被释放。
- 全 run 有 7 条 `animation_wait` 与 7 条 `animation_wait_end` 的 `R24|U` 更新
  （`U1367` 是其中一条，`U1578` 是另一条）；按 R24B §5，它们是"已发布的动画输入被取走"的
  呈现侧信号，**不是运行位**。
- 唯一一条 `R25|WAITREG` 在 `pc=45000|wait_mode=2`，它属于 `pc=44955` 重建后的**新实例**，
  不是原目标的等待通道。R24B 关心的"第二个 timer wait 未报结束"不能用来推断原实例在
  `U700` 是否活跃；本轮用实例状态字段直接回答了这一点。

## 6. 从三锚点到首个终止边界

`R25|STATE` 的完整签名变化只有 3 次：

| 时刻 | `present` | `named_count` | `layer_missing` | `ctlpc` |
| --- | --- | --- | --- | --- |
| `sim_ms=16` 起（376 个样本） | 1 | 1 | 0 | 35842 → 36013 |
| `sim_ms=6032` 起（126 个样本） | **0** | **0** | 0 | **36732** |
| `sim_ms=8048` 起（157 个样本） | — | — | **1** | 38217 → 39417 |

- 末次 `present=1`：`sim_ms=6016`、`ctlpc=36013`、`done=0..1`（三条段里已完成一条）、
  `acc=-60.16`。
- 首次 `present=0`：`sim_ms=6032`、`ctlpc=36732`、`named_count=0`、`layer_missing=0`
  —— 图层**还在**，但它的整个 `named` map 被清空了。
- 之后 `sim_ms=8048` 图层本身也查不到（`layer_missing=1`）。

这中间没有目标的 `R25|COMPLETE`，也没有任何 `R25|REMOVE`。静态源码给出能静默清空
`named` 的生产路径：`scene.rs:163` 的 `clear_all_layers()`（由
`clear_primary_layers_and_events` / `callback_session.rs:129` 调用，`scene.rs:97` 的
`remove_layer` 直接 `drop(layer)`），以及 `graphics.rs` 的 `StandardGraphic::new` 里
`animations: Default::default()` —— 新图层自带空动画库。派发记录里紧邻的是
`0x29 @ 36013`、`0x15 @ 36023`、`0x14 @ 36026`，呈现侧在 `U1383…U1577` 出现
`capture` / `picture` / `captured_start` / `captured_progress` / `transition_presentation`
一整段转场呈现。但**本轮没有给这些清层路径加挂点**，所以"具体哪条指令、哪条路径清掉了
这个实例"是**未证**；只能记录"实例在两次相邻采样之间离开 `named`，伴随一次场景／图层重建"。

**首个可记录的终止边界**（探针的 `set_terminal`，最早者胜出）：

```
R25|REG|pc=44955|sim_ms=10544|...|reg_kind=create|present_before=0|present_after=1|
  running=0|segments=2|channels=2|named_count=1|dur_ms=1000|curve=2|target=1
R25|TERMINAL|reason=replaced|ctlpc=44955|sim_ms=10544
R25|START|pc=45000|sim_ms=10544|...|wait_mode=2|start_kind=first|wait_registered=1|target=1
R25|WAITREG|pc=45000|sim_ms=10544|...|wait_mode=2|target=1
R25|STOP|kind=terminal|u=3267|sim_ms=10544|reason=replaced|ctlpc=44955|sim_ms=10544
R25|DONE|returned=false|updates=3267|ticks=955|pres_tick_ms=15280|sim_ms=10544|
  last_pc=39417|audio=224|texts=60|stop=terminal|reason=replaced|ctlpc=44955|sim_ms=10544
```

| 项目 | 值 |
| --- | --- |
| 原因 | `replaced`（**收窄见下**） |
| 模拟时间 | `sim_ms=10544`，第 `U3267` 条更新（`poll_cancellation`） |
| 对应 PC | `44955`，触发重建的 `0x47` 指令；末次 advance 控制 PC 为 `39417` |
| 停止类型 | 终止事件，**不是** `cap_updates=6000`／`cap_sim_ms=20000` 上限，也不是脚本退出（`returned=false`） |
| 自然完成 / 取消 / 脚本退出 / 上限 | **均未出现** |

## 7. 把"替换"收窄

`reason=replaced` 是探针的操作化定义：目标曾 `present=1`（`EVER_PRESENT`），之后观察到
同一 (图层, 动画) key 上 `present_before=0 → present_after=1` 的 `create`。直接记录到的
只有**一次同 key 重新登记事件**，不是"原实例在 `pc 44955` 被替换"这个对象级结论：

- 同一 key 早在 `sim_ms=6032` 就已离开 `named`，到 `sim_ms=8048` 连图层都不在；
  重建发生在 **4512 sim-ms 之后**（10544 − 6032）。
- 重建的参数与原实例不同：`dur_ms` 10000 → **1000**，`curve` 0 → **2**，`group` 1 → 1。
- 前次实例的移除原因**未在本观测点直接记录**（§6）；`0x58` 取消与 `advance_layer`
  自然完成都会各自留下 `REMOVE` / `COMPLETE` 事件，两条都没有。

因此报告口径是：**"观察到同 key 重建事件，前次移除原因未证"**，而不是"动画被替换/
取消/自然完成"。同理，`0x47` 声明的 `dur_ms=10000` 不能与 `sim_ms=6016` 相减推出
"动画只跑了 6 秒"：`sim_ms` 是 VM 动画时钟推进量，离开 `named` 也不等于测到了动画结束
（R24A §5 的同一条边界，本轮继续守住）。

另外两处 `target=1` 的 `0x47`/`0x48` 曾让初版误判为替换，现已按源码职责更正：
`pc=35915` 是 `reg_kind=augment`（`register_channels` 用 `entry().or_default()` +
`segments.push()`，**追加段**，`present_before=1`，实例始终在）；`pc=35960` 是
`start_kind=restart`（合法零 override 重启）。两者都不构成替换或取消。

## 8. 分级

| 主张 | 等级 | 依据 |
| --- | --- | --- |
| `0x47`@35744 与 `0x48`@35789 四个 digest 全同；启动置 `running=1` 且不登记等待 | **直接记录** | §3 三行 |
| U445/U694/U700 目标 `present=1|running=1`，轨迹单调推进，等待通道为空 | **直接记录** | §4、§5 |
| 前 700 条 `U` 行与 R24 逐字节相同 | **直接记录** | §4 摘要 |
| 末次 `present=1` 在 6016；首次 `present=0` 在 6032；图层自 8048 缺失 | **直接记录** | §6 签名表 |
| 首个终止边界是 `pc=44955` / `sim_ms=10544` 的同 key `create`，未到任何上限 | **直接记录** | §6 |
| 完成走 `named.remove(name)` 并产生完成事件；`0x58` 产生 `REMOVE`；清层路径两者都不产生 | **静态源码** | `position_animation.rs`、`scene.rs`、`graphics.rs` |
| 原实例在 `sim_ms=6032` 的移除原因 | **未证** | 无目标 `COMPLETE`/`REMOVE`，清层路径未插桩 |
| 原动画"自然完成"或"被取消" | **未证** | 两种事件均未记录；采到的缺席不是归因 |
| 原实例在 `pc=44955` 被替换 | **不能证明（已收窄）** | 同 key 已缺席 4512 sim-ms，参数也不同 |
| 动画跑了 10 秒 / 只跑了 6 秒 | **不能证明** | 两种时钟不同量纲；离 map ≠ 测到结束 |
| 设备显示 / 原版动态 | **未证** | 全为离线探针渲染；`AdvHD.exe`/`AdvHD_CN.exe` 未启动、未附加、未注入 |

## 9. 机器可读与交付物

- `fixtures/R25-ANIMATION-TRACE-20261119T092846Z.json`：**70 条断言**全过，`ok=true`；
  `inputs` 记日志／补丁／五个冻结源码文件的 sha256，`identifiers` 给四族 digest，
  `anchors` 给三锚点全字段，`named_state_vs_wait_channel` 给两组字段与事件计数，
  `disappearance` / `terminal` 给两次边界与收窄，`display.level=未证`。
- `tools/r25_evidence.py`：独立重解析本轮日志与 R24 原日志，产出上述 JSON（两次复跑幂等）。
- `fixtures/R25-CHECK-20261119T092846Z.json` 与 `tools/plan_r25_check.py`：本轮自检。
- `instrumentation/r25-delta.patch`、新建的 `r25_animation_trace.rs` 与 `r25_trace.rs`。
- `fixtures/runs/20261119T092846Z/`：本轮原始日志（只有坐标、计数、摘要与 FNV 哈希，
  无像素、脚本正文、帧图像、音频字节；名字只以 digest 出现）。
- `README.md`、`.gitattributes`、`.gitignore`：新增 R25 段落与放行规则。

## 10. 边界

- 只离线。原版动态**仍为未证**；`0x37` 维持**部分支持**（本轮 `EXEC` 普查里仍只 1 次，
  未触及语义）。
- 商业素材仅留本机；独立研究仓库只放坐标、计数、摘要与哈希。
- 运行时仓库 `<WORKSPACE>/advhd` HEAD `0f9e35b` 且工作区干净；本轮插桩只在隔离副本
  `<WORKSPACE>/r25-rust/`，未提交、未注入任何进程。
- 保留 `rounds/r9h/REPORT.md` 的既有 ` M`，不暂存、不改写；R24 及之前各轮文件未动。
- 树外冻结口径仍为 `678/678 missing=0 extra=0 mismatch=1`（`RESPONSE-R9-ACCEPTANCE.md`
  尺寸差异已接受）。
- 只对本次运行作结论。提交后结束，不回调、不操作其他窗口、不发通知。
