# 使用项目记忆

## 归纳任务进展

先从任务索引和别名定位现有任务，再读它的 `context.md` 与 `progress.md`。工作区与子仓库各有记忆时，单仓事项沿用所在仓库的任务入口，跨仓事项记在工作区。按记录所在项目的协议使用工具。v3 的 `memory.py` 写入本项目的 v3 Markdown 记录。

在本轮取得新进展时围绕任务原有目标更新现有区块，把聊天、调试过程和测试输出归纳成可供下一位 Agent 接手的内容。

- **结论与范围**。说明解决了什么，最新批准范围是什么，关键决定留在 `context.md`。
- **改动与证据**。在 `progress.md` 记录关键文件或入口、实际发生的改动、验证环境和结果。已有测试、报告或提交用引用定位。
- **未完成事项**。写明下一步、待验证与阻塞。任务入口、当前状态或检索所需的模块和别名改变时，更新索引。需要接手的新任务从模板建立对应文件和索引入口。

同一事项的新证据补在原区块中。结论改变时保留有追溯价值的原结论和改判依据。项目级、可跨任务沿用的决定和约束更新到 `.project-memory/memory.md`。

## 归纳可复用教训

收到明确纠正或验证了有复用价值的失误时，当轮在 `LESSONS.md` 按模块沉淀一条可执行的做法。用户改了需求或调整了目标，更新任务意图或决定。

1. **查找同类**。用模块、错误现象、原因和正确做法查找已有记录，可通过 `memory_index.py search --kind lesson` 检索并回查原文。
2. **写成可复用的条目**。用可检索的模块和短标题，写适用场景、错误做法、实际后果、下次的正确做法，以及日期和来源。源码、测试或复现记录可作来源。
3. **就地归纳**。同一成因和修正办法补充到原条目的区块，保留不同场景、关键边界和证据。修正办法被推翻时写明替代做法及依据。仅有相同现象而成因不同的情况分别记载。

## 维护项目专属规范

先核对具体规则的适用模块、来源及当前有效决定。用户要求、运行条件或检查门禁变化时，定位影响范围。当前任务获批的例外记录在该任务的 `progress.md`，写明批准来源、适用范围和何时结束。长期规则、跨任务例外或尚待确认的改法用决定区块记录。

长期调整经确认后，在 `.project-memory/memory.md` 使用新的 `D-` ID 记录生效规则、适用条件、改判理由和来源。将被替代的决定标为 `superseded` 并双向引用。原规则仍适用于其他范围时，保留它并注明新例外覆盖的场景。候选决定沿用 `candidate` 状态，供后续确认。

在同一轮同步更新 Agent 读取的当前规范，也就是 `AGENTS.md` 的项目专属部分或它引用的文档。涉及已记录的预防要点时，补上新的适用范围或正确做法，保留已发生案例的证据。

## 区块操作

在 `tasks/<id>/` 下通过 `save` 可创建新任务所需的 Markdown 文件。续接既有任务或架构决定时先读原文。

在 CONTEXT.md 的 aliases 区块中，每行用“派单 = 分派工作 | 用户确认，需求会原话……”保存已核实的等价词。使用短词查询时会扩展同组别名。决定区块将状态单列一行（例如“状态：active”），注明边界、来源及目标 ID；被替代时标记 superseded 并链接新 ID。检索返回的是候选，状态或依据缺失时回到原文。

例：先执行 `python .project-memory/tools/memory.py read .project-memory/tasks/T7/context.md G-002@v1`；得到 missing 后将确认原话与依据写入 draft.txt，再执行 `python .project-memory/tools/memory.py save .project-memory/tasks/T7/context.md G-002@v1 missing draft.txt`。保存同一事实不会重复写入。编辑已有区块时使用 read 返回的 token。冲突保存在 .project-memory/conflicts/，按当前目标和原始依据合并后重新读取 token 再写。

以下工具位于 .project-memory/tools/，从项目根目录运行，Python 3.9+。参数均可加 --help。文档和相对引用可直接阅读。

读取 memory.py read FILE ID，返回 body 和区块 token；区块不存在时 token 为 missing。把新正文放在 UTF-8 临时文件，执行 memory.py save FILE ID TOKEN INPUT。正文只包含该语义区块。读取后的 token 必须随保存传入；失败时查看报告的冲突副本并重新核对。不同区块可合并，重复内容零写入。命名普通区块如 scope、exploration、acceptance；作用域为文件。逻辑 ID 如 D-012、P-003 在项目内唯一。用 memory.py resolve ID 查找，Markdown 链接作为导航。G-001@v1 一类目标区块只可追加，下一版通过 --change-source 提供用户明确调整的依据，正文保留确认原话、新旧约定和影响范围。只允许把用户确认的原文写进 G 版本；候选写 exploration。不要把文件级快照覆盖回去。

工作中用 memory_index.py search 查询项目记忆（可选 --history），用 get REF 回查，用 rebuild 重建缓存。默认记忆文件和 README 参与检索。可在 .project-memory/sources.txt 每行列项目相对 Markdown 路径或 path.md#章节标题，添加指定规范。缓存可删除，不入 Git。源码定位使用 codebase-memory-mcp 的项目索引。普通小修无需创建任务。
