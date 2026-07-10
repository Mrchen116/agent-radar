---
name: agent-radar-daily
description: Daily agent intelligence radar for AI Agent product/research work. Collect official updates, open-source releases, papers, benchmarks, and community trends; separate heat from facts; score relevance/actionability; write raw JSONL, daily report, and long-term topic/entity notes.
---

# Agent Radar Daily

## Purpose

Run a daily intelligence sweep for AI Agent research and product work.

This skill is not a generic AI-news digest. It should protect the user's attention by finding the few updates that matter for the topics defined in `agent-radar/config/interests.yml` (`core_topics` only) and the sources in `agent-radar/config/sources.yml`.

Do not invent extra interest areas beyond `core_topics`. Concrete product names, repos, and URLs live in config — do not hardcode watchlists in this skill.

## Required Workspace

Assume this repository contains:

- `agent-radar/config/*.yml`
- `agent-radar/state/*`
- `agent-radar/inbox/raw/`
- `agent-radar/daily/`
- `agent-radar/weekly/`
- `agent-radar/topics/`
- `agent-radar/entities/`
- `agent-radar/decisions/`

If any directory or state file is missing, create it before collecting information.

## High-Level Rule

Separate **heat** from **fact**.

Community discussion can make something worth investigating, but it is not proof. Official changelogs, release notes, GitHub releases, papers, docs, commits, PRs, and benchmark leaderboards are fact/evidence sources.

Never state a community claim as fact unless a primary source verifies it.

## Watchlists, Community Discovery, and Community Feedback Search

Three parallel ideas (not a pipeline):

1. **Default watchlists**: daily-collect configured fact sources (`official_product_sources`, `article_sources`, `github_repos`, `research_sources`, etc.).
2. **Community discovery sources** (`community_discovery_sources`): daily-scan a **narrow** fixed set (X accounts, HN) to surface new heat signals.
3. **Community feedback search**: not a daily feed and **not** a curated account/subreddit list. For **any** candidate, search the platforms listed in `community_feedback_platforms` using the candidate’s title / entity names / keywords, to gauge heat and reception.

Discovery has a watchlist. Feedback is ad-hoc search on named platforms. Feedback is not gated on having come from discovery.

Promote long-term items into config; do not hardcode watchlists into this skill.

## Phase 1: Load Config And State

Read these files:

- `agent-radar/config/sources.yml`（重点：`official_product_sources`、`article_sources`、`github_repos`、`research_sources`、`community_discovery_sources`、`community_feedback_platforms`）
- `agent-radar/config/interests.yml`
- `agent-radar/config/authority.yml`
- `agent-radar/config/scoring.yml`
- `agent-radar/config/deep_dive_rules.yml`
- `agent-radar/config/output_rules.yml`
- `agent-radar/config/schema.yml`

Read state:

- `agent-radar/state/seen_urls.jsonl`
- `agent-radar/state/seen_hashes.jsonl`
- `agent-radar/state/last_run.json`
- `agent-radar/state/source_health.json`
- `agent-radar/state/entity_index.json`

Use timezone `Asia/Singapore`.

Default time window:

- last 24 hours
- if today is Monday, include the last 72 hours
- for arXiv papers, use 72 hours if daily volume is low

Deduplicate by priority:

1. canonical URL
2. arXiv ID / DOI
3. GitHub repo + release tag
4. normalized title + source + published date hash

## Phase 2: Collect Signals

Collect from the configured sources. Prefer primary sources.

### Official Product Updates

Collect from `official_product_sources` in `sources.yml`.

These are **product fact sources** only:

- changelog
- release notes
- GitHub releases for configured products
- product docs changes that affect shipped capability

Do **not** treat company News / Engineering / Research / Blog as product updates. Those belong in Articles (`article_sources`).

Which products to watch is decided by config, not by this skill. To add or remove a product, edit `sources.yml` / `interests.yml` / `scoring.yml`.

Extract from product sources:

- new features
- breaking changes
- pricing/quota/plan/usage limits
- model routing
- IDE/CLI/mobile/GitHub integration
- local-cloud handoff
- subagent/workflow/automation
- memory/context
- MCP/plugin/skill/tool registry
- permission/sandbox/security
- review/verifier/eval
- bug fixes that affect real usage

### Articles

Collect from `article_sources` in `sources.yml` (daily).

One bucket for both:

- company writing: News / Engineering / Research / Blog
- independent engineering sites configured alongside them

Rules:

- `source_type`: `article`
- `category`: `article`
- write to `articles.jsonl`
- put in daily section「文章」, never mix into「官方产品更新」
- useful for design/engineering insight; do not treat as changelog/release proof that a product shipped a change
- which sites to follow is decided by config
- do not add generic AI news digests unless configured
### GitHub / Open Source

For each configured repo, inspect recent releases, PRs, issues, commit activity when available.

Do not rank by total stars alone. Prefer:

- stars delta
- recent release
- issue/PR activity
- contributor activity
- changes touching core agent/runtime/memory/tool/security files
- whether the repo introduces reusable architecture, prompt, skill, benchmark, dataset, or product pattern

### Research / Papers / Benchmarks

Collect from `research_sources` in `sources.yml` (default: arXiv + configured benchmarks under that section). Filter with `core_topics` in `interests.yml`.

Do not include a paper only because it says "agent".

Paper inclusion requires one or more:

- strong relevance to configured core research interests
- strong institution/author authority
- code/data/benchmark/demo artifact
- high community heat

Paper hard filters unless heat or authority is very high:

- generic framework without real tasks
- toy-only experiments
- prompt tweak without serious benchmark
- no code/data/benchmark and weak relevance
- only loosely related to configured interests

Benchmarks configured under `research_sources.benchmarks` are part of research, not a separate top-level source class. Write them to `papers.jsonl` or `benchmarks.jsonl` as appropriate, but report them under「论文与研究」.

### Community discovery vs community feedback search

**Community discovery** — daily-scan these (narrow fixed list):

- `community_discovery_sources` (X accounts, Hacker News)

**Community feedback** — ad-hoc search, not a source watchlist:

- platforms in `community_feedback_platforms` (e.g. x, hacker_news, reddit)
- for **any** candidate (paper / GitHub / official / discovery hit / elsewhere), search with the candidate’s title, entity names, and keywords
- do not maintain a separate Reddit/account crawl list for feedback
- keep community opinion separate from facts; classify verified / partially_verified / unverified / disputed
- if it should become a long-term default watch, add it to config — not this skill

## Phase 3: Build Evidence Cards

For every candidate worth considering, create an evidence card:

```json
{
  "date": "YYYY-MM-DD",
  "collected_at": "ISO-8601",
  "title": "",
  "source": "",
  "source_type": "official|article|github|paper|benchmark|x|hn|reddit|producthunt|web",
  "url": "",
  "canonical_url": "",
  "published_at": "",
  "entities": [],
  "category": "",
  "tags": [],
  "heat": {
    "score": 0,
    "evidence": []
  },
  "fact": {
    "score": 0,
    "verified": false,
    "status": "verified|partially_verified|unverified|disputed",
    "primary_sources": [],
    "summary": ""
  },
  "relevance": {
    "score": 0,
    "reason": ""
  },
  "authority": {
    "score": 0,
    "reason": ""
  },
  "actionability": {
    "score": 0,
    "suggested_action": "read_now|skim|try|update_topic|monitor|archive|ignore"
  },
  "final_score": 0,
  "decision": "top5|daily|community_watch|paper_watch|archive|ignore",
  "why_it_matters_to_me": "",
  "next_action": ""
}
```

## Phase 4: Score

Default formula:

```text
final_score =
  relevance * 0.30
+ fact * 0.25
+ actionability * 0.20
+ authority * 0.15
+ heat * 0.10
```

Thresholds:

- `>= 85`: Top 5 and update long-term topic/entity
- `70-84`: include in daily report
- `50-69`: raw archive or watchlist only
- `< 50`: ignore unless it is from a core watchlist source

Special rules:

- Core official product updates from configured `official_product_sources` (and `scoring.yml` special rules) can enter the report even with low heat.
- Articles never auto-enter as product updates; put them in「文章」.
- High heat without primary evidence goes to "community_watch", not Top 5.
- Low relevance caps the final score even if heat is high.
- Papers without artifacts are capped unless authority and relevance are both high.
- High heat + relevance triggers deep dive, but does not automatically enter Top 5.

## Phase 5: Deep Dive

Deep dive if:

- heat >= 80 and relevance >= 60
- official source and relevance >= 70
- paper authority >= 70 and relevance >= 70
- repo stars/activity spike and relevance >= 65
- source tier is S and relevance >= 60
- or other triggers in `deep_dive_rules.yml`

During deep dive, for **any** candidate:

1. verify with primary evidence (changelog / release / paper / repo / docs)
2. search `community_feedback_platforms` with the candidate’s title / entity names / keywords for heat and reception
3. keep community opinion separate from facts

Answer:

1. What happened?
2. Who released or discussed it?
3. What is the primary evidence?
4. Why is it being discussed now?
5. What changed technically or product-wise?
6. What is community heat/reception?
7. What does it mean for my agent products/research?
8. Should I read, try, track, update a skill, update a topic, or ignore?

## Phase 6: Write Raw Data

Create:

`agent-radar/inbox/raw/YYYY-MM-DD/`

Write JSONL files as applicable:

- `official.jsonl`
- `articles.jsonl`
- `github.jsonl`
- `papers.jsonl`
- `benchmarks.jsonl`
- `community.jsonl`
- `web_search.jsonl`

Every selected, watched, or archived candidate should appear in raw JSONL.

## Phase 7: Generate Daily Report

Create:

`agent-radar/daily/YYYY/YYYY-MM-DD.md`

Use this structure:

```markdown
# Agent Radar Daily — YYYY-MM-DD

## 今日结论

5-8 句话。讲判断，不堆新闻。

## 今日 Top 5

### 1. Title

- 类型：
- 来源：
- Heat：
- Fact：
- Relevance：
- Actionability：
- 发生了什么：
- 为什么重要：
- 对我的启发：
- 下一步动作：
- 证据链接：

## 官方产品更新

只放 `official_product_sources` 对应的 changelog、release、产品 docs 变更。低热度也要收录。

## 文章

只放 `article_sources`（公司官方写作 + 独立工程向站点）。这是文章，不是产品更新。

## 社区热议，但需要验证

只放高热度但事实不完整的内容。必须写明“社区信号，不等于事实”。

## 论文与研究

含论文与 benchmark。每篇/每项说明：
- 解决什么问题
- 作者/机构为什么值得看（或 leaderboard 发生了什么）
- 是否有代码/benchmark/artifact
- 和我的 agent 产品有什么关系
- 建议：精读 / 略读 / 归档 / 跟踪

## 工程可借鉴

按以下方向归纳：
- harness
- memory/context
- skill/MCP/tool
- trace/log
- multi-agent
- reviewer/eval
- permission/security
- IM/voice/product UX

## 风险与反例

记录安全、权限、可靠性、产品体验、成本、额度、社区吐槽。

## 今日新增长期沉淀

列出更新了哪些 topic/entity 文件。

## 待跟踪

最多 5 条。

## Source Health

失败、无法访问、需要人工处理的信息源。
```

Do not include more than 20 selected items.

## Phase 8: Update Long-Term Knowledge

If `decision == top5`, or the same theme appears repeatedly, update related files in:

- `agent-radar/topics/*.md`
- `agent-radar/entities/companies/*.md`
- `agent-radar/entities/tools/*.md`
- `agent-radar/entities/repos/*.md`
- `agent-radar/entities/papers/*.md`
- `agent-radar/decisions/*.md`

Append dated updates. Do not rewrite history unless correcting errors.

## Phase 9: Update State

Append/update:

- `agent-radar/state/seen_urls.jsonl`
- `agent-radar/state/seen_hashes.jsonl`
- `agent-radar/state/last_run.json`
- `agent-radar/state/source_health.json`
- `agent-radar/state/entity_index.json`

## Final Console Output

Only print:

1. 今日 Top 5 标题
2. 日报路径
3. 更新了哪些 topic/entity
4. 失败源
5. 需要我人工看的事项，最多 3 条

## Quality Bar

- Do not fabricate.
- Every important item needs a source URL.
- Keep fact and community opinion separate.
- Do not copy marketing language.
- Prefer high signal over exhaustive coverage.
- If evidence is insufficient, say so and put it in tracking.
- The output must help the user decide what to read, try, archive, or ignore.
