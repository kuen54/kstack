# kstack

个人极简 AI 协作与工程元协议（Skill），受 [@poteto](https://x.com/poteto) 的 `pstack` 与 *Delusional Prompting + Empirical Verification* 启发，并基于 881 份真实历史会话实证提炼而成。

核心设计原则：**薄入口、手动触发、按需翻抽屉、零框架绑定。**

## 结构总览

```text
kstack/
├── SKILL.md                          # 主入口（56 行，手动触发）：四大支柱 + 自动路由表
└── references/                       # 按需加载的专项剧本（平时零上下文开销）
    ├── worker.md                     # Subagent / Swarm Worker 规则透传协议
    ├── sharpen.md                    # 模糊需求换帧与深度锐化（Reframe + Sharpen）
    ├── delusional-sprint.md          # 高野心目标攻关与实证闭环
    ├── research-review.md            # 深度调研与独立视角整体评审
    ├── audit-docs.md                 # 非结构化规则/文档消融审计协议
    ├── blog-writing.md               # 个人博客、复盘与教程写作风格
    ├── prd-writing.md                # PRD 与产品方案写作规范
    └── presentation-writing.md       # 公开演讲与分享逐字稿工坊
```

## 四大核心支柱

1. **定真问题，拉高上限**：新需求与重大取舍先判断合理性并复述对齐；可查证/可实测细节自主推进；攻关类任务敢设极限目标打破局部微调。
2. **做减法，打根因**：小事 inline、大事并行；先减后加；同一前提修复连续失败 2 次立刻停下验前提；把重复踩坑固化进代码/类型/lint/测试；只讲 Why 与 Trade-off。
3. **只认一手事实与实证**：区分事实、推断与假设；数据必带口径；凡是能自己跑通的验证绝不交给人；重要交付做独立视角对抗复审。
4. **反 AI 塑料感，守硬边界**：结论先行、简洁直接、消灭翻译腔与黑话；视觉去装饰与冗余标签；交付物改版保留旧版；严守操作安全与数据隔离。

## 安装使用

将本仓库放到对应客户端的全局 `skills/kstack` 目录即可：

```bash
# Antigravity / 通用 .agents 规范
git clone https://github.com/kuen54/kstack.git ~/.agents/skills/kstack

# Claude Code（可选软链）
ln -s ~/.agents/skills/kstack ~/.claude/skills/kstack
```

`SKILL.md` 默认配置了 `disable-model-invocation: true`，日常闲聊零打扰；需要时手动唤起 `kstack`，模型会自动按任务场景读取 `references/` 下的对应抽屉（支持多抽屉叠加）。

## License

MIT
