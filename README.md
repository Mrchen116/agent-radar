# Agent Radar

面向 AI Agent 产品经理和研究者的每日信息雷达。

它不是泛 AI 新闻日报，而是一个长期运行的「研究注意力分配系统」：

1. 发现信号：官方更新、GitHub release、论文、benchmark、X/HN/Reddit 热点。
2. 核验事实：把社区热度和一手证据分开。
3. 判断价值：按相关性、事实可信度、行动价值、权威度、热度打分。
4. 分类落盘：raw JSONL、daily Markdown、topics 长期判断、entities 实体档案。
5. 长期沉淀：形成持续刷新的 agent research/product knowledge base。

## 目录结构

```text
agent-radar/
├── docs/                   # 愿景与设计说明
├── config/                 # 信息源、兴趣、权威、评分和输出规则
├── state/                  # 去重、运行状态、source health、entity index
├── inbox/raw/              # 每日原始 JSONL
├── daily/                  # 每日精选报告
├── weekly/                 # 每周趋势复盘
├── topics/                 # 长期主题判断
├── entities/               # 公司/工具/repo/论文实体档案
├── decisions/              # 从情报推导出的产品/skill/架构行动
└── skills/                 # agent-radar-daily skill
```

## 每日使用

在 workspace 中触发：

```text
/agent-radar-daily
```

或者直接对 agent 说：

```text
使用 agent-radar-daily，跑今天的 Agent Radar。
```

Skill 路径：`agent-radar/skills/agent-radar-daily/SKILL.md`

## 添加新的社区发现账号（X）

编辑：

```text
agent-radar/config/sources.yml
```

在 `community_discovery_sources.x_accounts` 下追加（每日必扫）。社区反馈不配账号/subreddit 名单，只在 `community_feedback_platforms` 里写要搜哪些平台。

```yaml
- handle: example
  tier: A
  tags: [coding-agent, devtools]
  mode: trend_signal
```

## 添加新的 GitHub repo

编辑：

```text
agent-radar/config/sources.yml
```

在 `github_repos` 下追加：

```yaml
- repo: owner/name
  tier: A
  tags: [coding-agent, mcp]
```

## 添加新的关注方向

编辑：

```text
agent-radar/config/interests.yml
```

新增 topic、weight、keywords。

## 核心判断原则

热度不是事实。

- **每日社区发现**：X / HN（`community_discovery_sources`）
- **按需社区反馈**：用关键词在 X / HN / Reddit 等平台搜（`community_feedback_platforms`）
- **事实源**：官方 changelog / GitHub release / docs / paper / benchmark

高热度会触发 deep dive，但不会自动进入 Top 5。

最终纳入标准：

```text
relevance > fact > actionability > authority > heat
```

相关性只看 `interests.yml` 的 `core_topics`。
## 第一版边界

不引入数据库、不做 UI、不写复杂 crawler。

只用：

- Markdown
- YAML
- JSONL
- Skill
