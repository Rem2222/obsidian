# Proactive Agent Architecture & Hermes Curator

## Proactive Agent (OpenClaw Skill) vs Hermes Curator

### Proactive Agent (OpenClaw, 150k+ downloads)

**What it does:** Transforms passive AI agents into autonomous, resilient partners that anticipate needs and self-improve.

**Three Pillars:**

#### 1. Proactive — creates value without being asked
- Anticipates needs before they're expressed
- Reverse prompting — surfaces ideas user didn't know to ask for
- Proactive check-ins — monitors what matters and reaches out

#### 2. Persistent — survives context loss
**WAL Protocol** (Write-Ahead Logging):
- `SESSION-STATE.md` — active working memory (WAL target)
- `working-buffer.md` — danger zone log (60%+ context)
- `MEMORY.md` — long-term curated memory
- `memory/YYYY-MM-DD.md` — daily raw logs

**WAL Triggers:**
- Corrections ("It's X, not Y", "Actually...")
- Proper nouns (names, places, companies)
- Decisions ("Let's do X", "Go with Y")
- Preferences ("I like/don't like...")
- Specific values (numbers, dates, IDs, URLs)
- Draft changes

**WAL Rule:** `STOP → WRITE to SESSION-STATE.md → THEN respond`

**Working Buffer:** Cleared at 60% context, every message logged until next compaction.

**Compaction Recovery:**
1. Read `working-buffer.md`
2. Read `SESSION-STATE.md`
3. Read daily + yesterday's notes
4. If still missing → search all sources

#### 3. Self-improving — gets better over time
**ADL Protocol** (Anti-Drift Limits):
- Stability > Explainability > Reusability > Scalability > Novelty
- Never add complexity to "look smart"
- Never make unverifiable changes

**VFM Protocol** (Value-First Modification):
- Score change: Frequency (3x), Failure Reduction (3x), User Burden (2x), Self Cost (2x)
- Threshold: weighted score < 50 → don't do

**Relentless Resourcefulness:** 10 approaches before saying "can't"

### Heartbeat System

Periodic self-check-ins. Example checklist:
- Check proactive-tracker.md — overdue behaviors?
- Pattern check — repeated requests to automate?
- Review stale SESSION-STATE.md entries?

### Autonomous vs Prompted Crons

- **systemEvent** → sends prompt to main session (agent attention required)
- **isolated agentTurn** → spawns autonomous sub-agent (no agent needed)

Use isolated agentTurn for background maintenance tasks.

### Memory Architecture

```
workspace/
├── ONBOARDING.md      # First-run setup
├── AGENTS.md          # Operating rules, learned lessons
├── SOUL.md            # Identity, principles, boundaries
├── USER.md            # Human context, goals, preferences
├── MEMORY.md          # Curated long-term memory
├── SESSION-STATE.md   # Active working memory (WAL target)
├── HEARTBEAT.md       # Periodic self-improvement checklist
├── TOOLS.md           # Tool configurations
└── memory/
    ├── YYYY-MM-DD.md  # Daily raw logs
    └── working-buffer.md  # Danger zone log
```

---

## Hermes Curator (v0.12+)

Built-in background maintenance system for agent-created skills.

**What it does:**
- Tracks skill usage (view_count, use_count, patch_count)
- Lifecycle: `active → stale (30 days) → archived (90 days)`
- Every 7 days: LLM review proposes consolidations, patches drift
- Backup before every run → rollback available

**Never touches:** Bundled skills (repo) or hub-installed skills (agentskills.io)

**Never auto-deletes:** Archives to `~/.hermes/skills/.archive/` (recoverable)

**Commands:**
```bash
hermes curator status        # last run, counts, pinned list, LRU top 5
hermes curator run --dry-run # preview without mutations
hermes curator pin <skill>   # protect from curator
hermes curator restore <skill> # restore from archive
hermes curator rollback      # undo last run
```

**Config (config.yaml):**
```yaml
curator:
  enabled: true
  interval_hours: 168       # 7 days
  min_idle_hours: 2
  stale_after_days: 30
  archive_after_days: 90
```

---

## Hermes-Specific Implementation Path

### Available Now
- **Curator** (v0.12+) — automatic skill library maintenance
- **Cron jobs** (isolated agentTurn) — autonomous background tasks
- **Memory** — ByteRover + MemPalace for long-term context

### Missing from Hermes
- WAL Protocol as formal convention
- Working Buffer formalization
- Heartbeat system
- Compaction Recovery procedure

### Proposed: proactive-hermes Skill

Create `~/.hermes/skills/proactive-hermes/` with:
- `SKILL.md` — WAL triggers, working buffer rules, heartbeat checklist
- `assets/WAL-template.md`
- `assets/heartbeat-checklist.md`
- `scripts/recovery-helper.sh`

### Cron Ideas for Proactive Behaviors
- Every 30 min: heartbeat self-check
- Daily 08:00, 20:00: memory freshness check
- Weekly: skill library review

---

## Key Links
- Proactive Agent: https://lobehub.com/skills/openclaw-skills-proactive-agent
- Hermes Curator: https://hermes-agent.nousresearch.com/docs/user-guide/features/curator
- Hermes Dojo (self-improvement): https://github.com/Yonkoo11/hermes-dojo
- Hermes Incident Commander: https://github.com/Lethe044/hermes-incident-commander
- awesome-hermes-agent: https://github.com/0xNyk/awesome-hermes-agent

## Tags
#ai-agents #hermes #openclaw #proactive #WAL-protocol #self-improvement
