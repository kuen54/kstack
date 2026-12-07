# kstack

个人极简 AI 协作与工程元协议（Skill），受 [@poteto](https://x.com/poteto) 的 `pstack` 与 *Delusional Prompting + Empirical Verification* 启发，并基于 881 份真实历史会话实证提炼而成。

核心设计原则：**薄入口、手动触发、按需翻抽屉、零框架绑定。**

## 结构总览

```text
kstack/
├── SKILL.md                          # 主入口（≤65 行，手动触发）：四大支柱 + 自动路由表
├── agents/
│   └── openai.yaml                   # Codex 显式触发策略（allow_implicit_invocation: false）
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

1. **定真问题，拉高上限**：目标未明确的新需求与重大取舍先直说矛盾或更简路径、复述对齐再动手；可查证/可实测细节自主推进；攻关类任务敢设极限目标打破局部微调。
2. **做减法，打根因**：小事 inline、大事并行；先减后加；同一前提修复连续失败 2 次立刻停下验前提；把重复踩坑固化进代码/类型/lint/测试；只讲 Why 与 Trade-off。
3. **只认一手事实与实证**：区分事实、推断与假设；数据必带口径；凡是能自己跑通的验证绝不交给人；重要交付做独立视角对抗复审。
4. **反 AI 塑料感，守硬边界**：结论先行、简洁直接、消灭翻译腔与黑话；视觉去装饰与冗余标签；非 Git 独立交付物改版保留旧版、Git 仓库原位修改并保护未提交改动；严守操作安全与数据隔离。

## 安装、更新与触发

### 方式一：通过 `skills` CLI 安装与统一更新（推荐）

```bash
# 全局安装（支持 Antigravity / Claude Code / Codex / Cursor）
npx skills add kuen54/kstack -g

# 后续与其他 skills 统一检查并更新
npx skills check
npx skills update
```

### 方式二：通过 `git clone` 安装与更新

```bash
# Antigravity / Codex（通用 .agents 规范）
git clone https://github.com/kuen54/kstack.git ~/.agents/skills/kstack

# Claude Code（创建目录并软链）
mkdir -p ~/.claude/skills && ln -s ~/.agents/skills/kstack ~/.claude/skills/kstack

# 更新
git -C ~/.agents/skills/kstack pull --ff-only
```

> `kstack` 不在运行时静默联网自更新，保持 0 网络延迟与离线可用；更新统一交由 `npx skills update` 或 `git pull --ff-only` 完成。

不同客户端的手动触发方式（日常未显式点名时零打扰；加载后按场景自动路由并可组合读取 `references/` 下的专项剧本）：

| 客户端 | 安装路径 | 触发方式 | 防隐式触发机制 |
|---|---|---|---|
| **Antigravity** | `~/.agents/skills/kstack` | `/kstack` 或明确说出「用 kstack」 | `SKILL.md` `description` 严格门控 |
| **Claude Code** | `~/.claude/skills/kstack`（软链） | `/kstack` 或明确说出「用 kstack」 | `SKILL.md` `description` 严格门控 |
| **Codex** | `~/.agents/skills/kstack` | `$kstack` | `agents/openai.yaml`（`allow_implicit_invocation: false`） |

## 维护红线

- `SKILL.md` 保持 ≤65 行，能下沉为 lint/类型/测试或新模型已默认稳定做到的条目直接删除。

## License

MIT
