# Agent Radar Runbook

## Daily Run

Trigger:

```text
/agent-radar-daily
```

The skill should:

1. Load config/state.
2. Collect official, GitHub, research, benchmark, and community signals.
3. Build evidence cards.
4. Separate heat from fact.
5. Score and classify.
6. Write raw JSONL.
7. Generate daily report.
8. Update topics/entities/decisions.
9. Update state.

## Manual Review

After a daily run, check:

- `agent-radar/daily/YYYY/YYYY-MM-DD.md`
- `agent-radar/topics/`
- `agent-radar/entities/`
- `agent-radar/decisions/backlog.md`

## Source Maintenance

If Source Health shows repeated failures:

1. Check if the site moved.
2. Replace URL in `config/sources.yml`.
3. Lower tier if the source produces noise.
4. Remove if it is consistently irrelevant.

## Weekly Review

Once per week, ask:

```text
Use agent-radar-daily outputs from this week to synthesize Agent Radar Weekly.
```
