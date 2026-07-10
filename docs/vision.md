# Agent Radar：我的 AI Agent 情报系统初衷

## 背景

随着 AI Agent 领域快速发展，Claude Code、Codex、Cursor、OpenCode 等 coding agent 产品持续迭代，MCP、Agent Skill、Memory、Multi-Agent、Agent Harness、Evaluation 等方向也在快速演进。

对于一个长期研究和构建 AI Agent 产品的人来说，最大的挑战已经不是“获取信息”，而是：

> 如何从海量信息中筛选真正有价值的变化，并持续形成自己的认知体系。

当前 AI 领域的信息流存在几个问题：

1. 信息数量爆炸。

每天都有新模型、新 Agent 产品、新论文、新开源项目和大量社区讨论。

2. 热度和价值并不等价。

热门内容可能只是社区情绪；低热度的 changelog、release 或论文，可能反而影响未来产品方向。

3. 缺少长期知识沉淀。

很多信息消费停留在“今天看到一个新闻”，但真正重要的是：

> 这个变化如何影响我对 Agent 的长期判断？

因此，希望建立一个持续运行的 Agent Radar 系统。

---

# 核心目标

Agent Radar 不是 AI 新闻摘要工具。

它的目标是：

> 成为我的 AI Agent 研究助手，帮助我发现趋势、验证事实、筛选重点，并沉淀长期知识。

它需要解决四个问题：

## 1. 发现（Discovery）

持续发现 Agent 领域的重要变化：

- 官方产品更新
- 文章（公司官方写作 + 独立工程向长文）
- 开源项目变化
- 学术研究进展
- 社区热门讨论

## 2. 热度和事实分离

核心原则：

> 热度负责发现，事实负责判断。

社区讨论只是信号，不是事实。

Heat Signal 用于回答：

“大家是否关注？”

- **每日发现**：X、Hacker News（`community_discovery_sources`）
- **按需反馈搜索**：用候选关键词在 X / HN / Reddit 等平台搜（`community_feedback_platforms`）

Fact Signal 用于回答：

“这件事情是否真实发生？”

优先级：

```
官方文档
>
官方 changelog
>
GitHub release
>
论文
>
benchmark
>
社区讨论
```

## 3. 价值筛选

每条信息需要判断：

### Relevance

是否和 `interests.yml` 的 `core_topics` 相关（当前）：

- Coding Agent
- Agent Harness
- Memory / Context Engineering
- Loop Engineering
- Multi-Agent
- 自进化
- AI for Research
- AI for Science

### Authority

判断来源质量：

- 作者
- 机构
- 公司
- Repo
- Benchmark

### Actionability

判断是否值得：

- 阅读
- 试用
- 修改产品设计
- 更新 Skill
- 更新 Topic
- 长期跟踪

---

# 信息来源

## 官方产品

只盯这四个 coding agent 产品线，并区分开源 / 闭源：

| 产品 | 开源？ | 默认怎么盯 |
|------|--------|------------|
| Anthropic / Claude Code | 闭源（无可读核心代码） | 只盯官方 changelog / release notes / docs |
| OpenAI / Codex | 开源 | 官方 changelog + GitHub 代码/release |
| Cursor | 闭源 | 只盯官方 changelog / docs |
| OpenCode | 开源 | 官方 changelog + GitHub 代码/release |

重点（产品事实源）：

- changelog
- release notes
- 与产品能力直接相关的 docs 变更
- 开源产品额外看 GitHub release / 代码与架构变化

不把公司新闻稿、工程博文、研究报告算作「产品更新」。

## 文章

每日扫，但**不是产品更新**。含两类，名单在 `article_sources`：

1. **公司官方写作**：News / Engineering / Research / Blog（如 Anthropic、OpenAI、Cursor）
2. **独立工程向站点**：Simon Willison、Latent Space

用途：理解设计取舍、工程实践、研究方向。进日报「文章」节；不要和 changelog/release 混为一谈。

不加 The Batch / Ben's Bites / TLDR 等新闻摘要类 newsletter。

## 开源社区

默认只盯少量高兴趣开源 repo（名单在 `config/sources.yml` 的 `github_repos`）。

当前默认：

- `openai/codex`（开源产品镜像）
- `anomalyco/opencode`（开源产品镜像）
- `colbymchenry/codegraph`
- `NousResearch/hermes-agent`
- `openclaw/openclaw`

不默认扫 MCP servers、Aider/Cline/Roo/OpenHands、LangGraph/AutoGen、E2B/mem0 等。这些若变热，由社区趋势发现后再深挖；需要长期跟踪时再加进 config。

每个默认 repo 关注：

- GitHub release
- commit 活跃度
- issue/PR
- stars 增长（看 delta，不看总量）
- 架构变化

## 学术研究

默认平台：

- arXiv（正文与元数据的主源）

不默认扫 HuggingFace Papers / Papers With Code：它们大多是 arXiv 的社区层（热度、关联模型/代码），正文重复；若社区突然讨论某篇，再经 Community Trends 深挖即可。

Benchmark 并入本类（如 SWE-bench、Terminal-Bench），不单独成信息源类型。

论文主题重点：

- Coding Agent
- Agent Harness
- Memory
- Context Engineering
- Loop Engineering
- Multi-Agent
- 自进化（self-evolution / self-improving agents）
- AI for Research
- AI for Science

筛选松紧保持中等：相关 +（权威或 artifact 或热度）可进 watch；够分才进日报。

## 社区：发现源 vs 反馈搜索（平行，不是流水线）

社交媒体很重要，但「每天必扫的发现源」和「对候选按需搜反馈」是两回事。

### 每日社区发现源（`community_discovery_sources`）

每天主动扫、且名单要精简，只回答：今天社区里冒出了什么新信号？

- X（精简账号）
- Hacker News

不把官方账号当社区热度源（官方一手已在「官方产品 / 文章」）。

### 社区反馈（按需搜索，不维护源名单）

不需要单独的 feedback 源列表（不必配 subreddit / 账号名单）。

对**任意来源的候选**——官方产品、文章、GitHub、论文、benchmark、社区发现信号——在打热度/价值分或 deep dive 时：

1. 用候选标题、实体名、关键词
2. 在 `community_feedback_platforms` 指定的平台上搜索（如 X、HN、Reddit）
3. 看讨论热度与评价；社区意见与事实分开写

```text
任意候选（research / github / paper / official / 社区发现 …）
  → 一手源核验事实
  → 按关键词在反馈平台搜索热度与评价
  → 价值判断
```

社区信号永远不等于事实。

## 通用发现原则（所有类型）

默认只扫 config 里的 watchlist + 每日社区发现源。

不在默认名单里的东西不主动穷尽；一旦成为候选（无论从哪类源来），深挖时都可走：一手源 + 社区反馈搜索。

要把某项升级为长期默认跟踪：加进 `config/`，而不是改 skill。

---

# 长期知识沉淀

Agent Radar 最终价值不是日报。

日报只是输入。

真正重要的是长期知识库：

## Topic

沉淀领域判断：

- 当前理解
- 历史变化
- 产品启发
- 工程启发
- 未解决问题

## Entity

沉淀关键对象：

- 公司
- 产品
- Repo
- Paper

记录：

- 当前状态
- 能力演进
- 关键变化
- 对 Agent 产品的启发

---

# 最终希望形成的能力

长期运行后，Agent Radar 应该帮助我：

1. 不错过重要变化。

例如：

- Claude Code 能力升级
- Codex 新 Agent 能力
- Cursor / OpenCode 产品能力变化
- 新 Agent 架构出现

2. 不被信息噪音淹没。

避免：

- 低质量论文
- 跟风项目
- 未验证讨论
- 无关 AI 新闻

3. 建立自己的 Agent 认知地图。

最终形成：

```
信息
 ↓
事实验证
 ↓
价值判断
 ↓
长期知识
 ↓
产品决策
 ↓
工程实践
```

---

# 最终定位

Agent Radar 本质不是新闻机器人。

它是：

> 一个持续运行的 AI Agent 研究伙伴，帮助我管理注意力，并把每天的信息转化为长期认知资产。
