# 妄想级攻关与实证闭环（Delusional Sprint）

用于性能突破、代码激进瘦身、历史 bug 防复发、隐式不变量清扫。原则：**用极限目标逼出第一性原理方案，用可复现的实证结果锁死真伪。**

## 高野心目标起手式
- **性能极限**：`make this 100x faster`（或逼近硬件上限）→ 放弃局部微调，直指算法、数据结构、I/O 批次与无效计算。
- **激进瘦身**：`delete half the codebase without breaking anything` → 清理死代码、单调用方包装、过度防御与历史兼容层。
- **缺陷资产化**：`turn every bug we've ever fixed into a property test` → 从 `git log` 历史修复提炼通用性质，覆盖整类输入空间。
- **隐式风险清扫**：`find all implicit invariants, formally prove them or find counterexamples` / `find all implicit state machines` → 暴露未写死的前提，结构化锁死或构造可运行反例。

## 强制执行步骤
1. **先建一手基线**：性能任务先在真实规模数据上跑可复现 benchmark 与耗时分布（profile/火焰图）；瘦身/重构先补齐外部行为特征测试再删代码。
2. **跳出局部最优**：拒绝第一个顺手补丁；列出 2–3 个在架构或数据结构上有本质差异的方案，能实测分叉的直接做最小原型对比。
3. **实证验收与防造假**：附可复现命令与真实输出（前后对比数据、新属性测试在修复前失败 / 修复后通过、可运行反例）；禁止通过弱化断言、跳过边界或改测试输入换取达标。
4. **结构固化**：把根因与不变量写进类型系统、linter、属性测试或 CI 门禁，不写提醒文档。
