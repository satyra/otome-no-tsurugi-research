R12 报告：0x37 ClearLayer 的档案原始字节、运行时前后差分与静态标签放行路径

# 1. 结论摘要

R11 留了两处"推出来"的事实。R12 把它们变成"看到的"：

1. **编码形式已被实际观测确认，不再只是逆推。** `Rio.arc #85` 偏移 16、`Rio1.arc #1` 偏移 5 三个存储字节实测均为 `DC A8 00`，ROR2 后为 `37 2A 00`；R11 用 ROL2 逆推的预测值与实测逐字节相等。三个字节在文件绝对偏移处二次读取结果一致。
2. **Rust 侧做了真实前后差分，不是源码阅读。** 五类选择器在合成场景上跑通，得到 37 条断言；既有 9 个测试在当前 HEAD 上全部通过。
3. **静态标签确实不参与放行。** 全仓非测试代码只有 `advhd-cli` 的静态审计打印器消费 `RuntimeRequirement`，该打印器自带 `reachability=not_analyzed` 与 `execution_verified=false`；执行入口 `step_with_scene` 与 `runner.rs` 完全不读标签。因此"字面量分支乐观"不会导致错误放行，但会把审计报告读成"可执行"的人带偏。
4. **两处新的可测语义**（此前只在源码里，没有实测记录）：
   - 空选择器清空**全部图层**，但事件阶段只取消**名字为空**的事件；普通命名事件全部存活。清层与清事件的范围不一致。
   - 星号在关联检查之前短路，因此**带 `associated_name` 的图层可以被 `*` 清掉**，而同样的图层会让字面量选择器整条指令被拒收。

本轮的"实测"仅指当前 Rust 实现的行为；原处理器实际删除哪些对象、何时释放资源，仍未证。

# 2. 已定位条目的实际字节

两条条目都来自 R11/R9 系列已登记的样本，本轮只读本机档案：

| 项 | `Rio.arc` | `Rio1.arc` |
| --- | --- | --- |
| 档案字节 | 81,887 | 6,637,144 |
| 档案 SHA-256 | `c088a13645bf51ea5253e3df1a0ca7d9b80e810b2799dae914d8d50e8a157d8a` | `4ea5a0fe2b130f20b791ba15c9d170c5fb0311da3c52b74a34d673e6edbbc9c8` |
| 条目序号 | 85 | 1 |
| 条目名 | `REPLAY_EXE.ws2` | `anna_1_02.ws2` |
| 载荷偏移/长度 | 75,905 / 554 | 87,106 / 66,566 |
| 载荷 SHA-256（存储态） | `709380aaa9c397e9337dba7ac3b29d37841c6e1ea453490db9a2b436f45f5947` | `33ad6bab5de14ac8dfa1e617c664ea57835a65203f54e981be205ee10ccf8d8b` |
| 正文长度（去 8 字节尾部） | 546 | 66,558 |
| 正文 SHA-256（ROR2 后） | `8359772e1b1f8943f95c8da0f58328f611140ea08252243f4e8545a2c1ae2252` | `0d83957bea919869f517862270cc7ee4d75ba54913dae5f0883e94893a64eeb2` |
| 尾部 8 字节 | `0000000000000000` | `fb00000000000000` |
| 目标记录 PC → next | 16 → 19 | 5 → 8 |
| 该条目 `0x37` 数量 | 2（pc 16、52） | 83（前六个 pc：5、83、237、771、1763、2719） |
| 存储字节（实测） | `DC A8 00` | `DC A8 00` |
| 解码字节（ROR2 后） | `37 2A 00` | `37 2A 00` |
| 绝对文件偏移 | 75,921 | 87,111 |

## 2.1 正文 PC 的定位方式

用了两条互相独立的路径，必须同时成立：

1. **既有登记**：`WS2_NATIVE_LAYOUTS.md` 记 `37: S`、`Rio.arc #85 [16,19)`；`otohime-ws2-round4.md` 记 `Rio1.arc #1` 为 `37 [5,8)`。
2. **本轮重定位**：`NativeProgram::decode` 在同一正文上做线性边界扫描，`instructions()` 里确实存在 `pc=16` 与 `pc=5` 的记录，`opcode=0x37`，`next_pc` 分别为 19 与 8，操作数 `2a 00`。也就是说 PC 不是靠"文档说 16 就是 16"，而是解码器把 16 当作记录起点重新算出来的。

附带说明：R11 记录的四组 `PC 差 = 3`（5→8、1209→1212、1823→1826、1921→1924）来自另一条脚本；本轮这两条条目实测的差同样是 3，但**没有**复核 1209/1823/1921 那三处，不把两者混成同一批证据。

## 2.2 原始观察与逆推的分界

- **原始观察**：档案大小与 SHA-256；条目序号、名字、载荷偏移/长度、载荷 SHA-256；尾部 8 字节；正文长度与 SHA-256；偏移 16 与 5 处的三个存储字节；在绝对文件偏移处再读一次得到的同样三个字节；ROR2 之后的三个解码字节；记录起点与 PC 来自 Rust 线性解码。
- **逆推**：`ROL2(37 2A 00) = DC A8 00`。这是 R11 事先算出的预测，本轮只是拿它和观测比对，**观测本身不依赖这个预测**。
- 比对结论：两条条目上预测与实测逐字节相等，`ROR2(存储) = 解码`，长度恒为 3。编码形式因此从"数学上唯一"升级为"本机字节上实测"。

一条顺带的观察：尾部 8 字节不是恒定零。`REPLAY_EXE.ws2` 是 `[0, 0]`，`anna_1_02.ws2` 是 `[251, 0]`。其含义仍未知，本轮不解释，也不据此推断任何加载规则。

# 3. 两个读取器的一致性

Python 侧自己实现索引解析、尾部切分与 ROR2；Rust 侧用 `Footer8Envelope` 与 `NativeProgram::decode`。逐字段比对条目名、载荷偏移、载荷大小、正文长度、尾部字节、记录 pc/next、操作数、存储窗口、解码窗口，两条条目**全部一致**。这排除了"某一侧解析口径不同却得到同样结论"的可能。

# 4. Rust 实测：五类情形的前后差分

合成场景，无游戏资源。`before → after` 均为实际执行结果，不是从源码抄的期望值。

| 用例 | 选择器 | 静态标签 | 执行 | 层（前 → 后） | 事件（前 → 后） | Drop |
| --- | --- | --- | --- | --- | --- | --- |
| `A_literal_unassociated` | `st09` | `UnassociatedLiteralClearScene` | 前进 0→6 | `st09,xxst09yy,ST09,st01` → `ST09,st01` | `5:st09, 7:st09, 7:xxst09yy, 7:ST09, 7:st01` → `7:xxst09yy, 7:ST09, 7:st01` | `st09, xxst09yy` |
| `B_literal_with_association` | `root` | `UnassociatedLiteralClearScene` | **拒收** `UnsupportedLayerSelector{pc:0}` | `child,plain` → `child,plain` | 不变 | 无 |
| `C_empty_selector` | 空 | `UnassociatedLiteralClearScene` | 前进 0→2 | `a,b` → 空 | `5:a, 6:a, 7:b, 10:"", 11:* , 0:a` → `5:a, 6:a, 7:b, 11:*, 0:a` | `a, b` |
| `D_star_with_association_present` | `*` | `SceneStateHost` | 前进 0→3 | `a,b`（b 带 `associated_name=a`）→ 空 | `5:*, 6:*, 7:*, 5:a, 7:b` → `6:*, 5:a, 7:b` | `a, b` |
| `E_literal_exact_only` | `ab` | `UnassociatedLiteralClearScene` | 前进 0→4 | `ab,abc` → 空 | `7:ab, 7:abc, 10:ab` → `7:abc` | `ab, abc` |

`dirty` 在四个成功用例上均为 `true`，在被拒收的 B 上为 `false`；B 的 PC 停在 0，说明拒收没有推进程序计数器。

# 5. 从差分读出的四条语义

以下四条都标注了证据性质：

1. **字面量按子串清层、按精确名清事件**（Rust 实测，A 与 E）。`ab` 会同时清掉 `abc`；但事件只有名字完全等于 `ab` 的被取消，`abc` 的事件留下。这解释了为什么不能用"层被清了"推断"事件被清了"。
2. **空选择器清全部图层，但只取消空名事件**（Rust 实测，C）。`5:a`、`6:a`、`7:b`、`11:*`、`0:a` 全部存活。清层与清事件的范围不一致，是有意的两段处理，不是遗漏。
3. **星号绕过关联检查**（Rust 实测，D）。`*` 在 `selector == [42]` 处直接短路到 `clear_all_layers()`，早于 `associated_name` 扫描，因此带关联名的图层照样被清；同样场景换成字面量选择器就整条拒收。
4. **事件过滤只作用于 kind 5/7/10/11，且 `*` 在事件侧不是通配符**（既有测试 + 本轮 D）。`6:*` 存活就是证据：kind 6 不在四个 kind 里，哪怕名字正好是 `*` 也不动。

原版对应行为均未证：这四条是当前 Rust 实现的行为，不是原处理器的行为记录。

# 6. 静态标签到底有没有放行

按四个问题核对，全部有答案：

1. `coverage.rs` 的 `0x37` 字面量分支（星号分支之后、`0x37 => UnsupportedLayerSelector` 之前，8 行）**不出现** `associated_name`。所以它只按操作数字符集分类。
2. `runner.rs` 中出现 `RuntimeRequirement` 的次数为 **0**；`run_with_scene` 直接调 `step_with_scene`，后者按 opcode 分派，不查标签。
3. 全仓非测试代码里，`runtime_requirements()` 的消费者只有 `advhd-cli/src/coverage.rs`，由 `main.rs` 的 `audit-archive-runtime` 子命令调用。
4. 该消费者首行固定打印 `STATIC_RUNTIME_AUDIT profile=AdvHd19910Candidate reachability=not_analyzed nested_choices=parent_only execution_verified=false`。

结论：**没有任何执行路径依据静态标签放行**，所以 B 用例的"标签乐观"不会造成错误执行。但它会造成误读：审计输出把这条记录算作 `UnassociatedLiteralClearScene`，而实际运行会拒收。标签只描述"操作数形态"，不描述"这个输入在什么场景下会失败"。这一条应当写进使用说明，而不是靠读者自己发现。

# 7. Rust 实测与原版未证的分界

| 已由本轮实测确认（Rust 行为） | 仍需原版验证（未证） |
| --- | --- |
| 三个存储/解码字节与文件偏移 | 原处理器读取的是否就是这三个字节 |
| 记录边界 16→19、5→8 | 返回值语义（观测到返回 0，含义未知） |
| 五类选择器的层/事件前后差分 | 原版对带关联名图层是否存在"星号也拒绝"的分支 |
| 载荷在清层时被 Drop、顺序为层序 | 原版资源释放时机与引用计数行为 |
| 空选择器的清层/清事件范围不一致 | 原版是否同样只取消空名事件 |
| 静态标签不参与执行 | 原版是否存在独立的可达性判定 |
| `Rio1.arc #1` 有 83 条 `0x37` | 这 83 条各自的清理目标 |
| 尾部 8 字节不恒定 | 尾部两个字的引擎含义 |

`0x37` 的清理语义因此维持"部分支持"：结构、编码、选择器分类、事件过滤规则已经可复核；对象集合、子层、动画取消、释放时机、返回值仍是空白。

# 8. 证据与复现

| 文件 | 说明 |
| --- | --- |
| `rounds/r12/tools/r12_clear_layer_evidence.py` | 独立索引解析 + ROR2/ROL2 + 与 Rust 输出比对，37 条断言 |
| `rounds/r12/tools/r12_clear_layer_diff.rs` | Rust 差分夹具源码（临时放入工作树运行后删除） |
| `rounds/r12/fixtures/runs/20261118T074202Z/R12-RUST-HARNESS-20261118T074202Z.log` | Rust 夹具原始输出 |
| `rounds/r12/fixtures/runs/20261118T074202Z/R12-EXISTING-TESTS-20261118T074202Z.log` | 既有 9 个测试的输出 |
| `rounds/r12/fixtures/runs/20261118T074202Z/R12-CLEAR-LAYER-20261118T074202Z.json` | 本轮证据主文件 |
| `rounds/r12/PLAN-R12-CHECK-20261118T074202Z.json` | 自检报告 |

复现：

```
# 1. 临时把夹具放进工作树
cp rounds/r12/tools/r12_clear_layer_diff.rs \
   <WORKSPACE>/advhd/crates/advhd-vm/tests/r12_clear_layer_diff.rs

# 2. 用 R12_ARCHIVE_DIR 指向本机游戏目录，编译并运行
cd <WORKSPACE>/advhd
R12_ARCHIVE_DIR=<本机游戏目录> cargo test -p advhd-vm --test r12_clear_layer_diff \
  --offline --locked -- --nocapture

# 3. 运行既有测试
cargo test -p advhd-vm --test scene --test clear_layer_events --offline --locked

# 4. 删除夹具，确认工作树干净，再生成证据与自检
rm crates/advhd-vm/tests/r12_clear_layer_diff.rs
python rounds/r12/tools/r12_clear_layer_evidence.py --log <上面的 log> --out <证据 json>
python rounds/r12/tools/plan_r12_check.py
```

夹具二进制：`target/debug/deps/r12_clear_layer_diff-7375e323bfc10e75.exe`，SHA-256 `d3525a260198d1ba98cef60d59b03eaa5f47d763bf9927f4c6442c3501153144`（本轮重新编译，非既有产物）。绑定源码：上述 10 个文件在 HEAD `0f9e35b7` 上的 SHA-256 记录在证据 JSON 的 `runtime_source.files`。

规模：37 条断言全过；既有测试 9 个全过；自检见 `PLAN-R12-CHECK-20261118T074202Z.json`。

# 9. 边界与后续

- 树外冻结清单校验 `MANIFEST-CHECK-20261118T074202Z.json`：678 文件、missing 0 / extra 0、`hash_mismatches=1`，唯一偏差仍是 `RESPONSE-R9-ACCEPTANCE.md`（尺寸 19,665 → 29,600）。裁决 B 保持开放，不重定基线。
- 仓库内只保存偏移、长度、哈希、opcode、PC 与三个字节的选择器窗口；脚本正文、条目正文、资源字节、内存转储全部留在本机。
- `advhd` 仓库工作树在运行前后均为干净状态；夹具已删除，未进入任何提交。
- 原版动态阶段继续待审。下一步若要继续推进 `0x37`，最小增量是对"带关联名图层在 `*` 分支下的原版行为"取一次实际调用证据，而不是继续扩大合成场景。
