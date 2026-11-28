# Agent-Digestible Implementation Blueprint: Daily Reflection for Self-Improving AI Agents

> **Purpose of This Document:** No custom agents need to be built and no unattended overnight loops are required. This specification is engineered for the existing AI coding and workflow assistants a user already runs (Gemini Web, Google Antigravity, Claude Code, Cursor, Windsurf, GitHub Copilot, Cline/Roo Code, OpenCode, or custom MCP setups) to organize instructions, memories, skills, and a brief daily or on-demand review pass that reduces per-prompt token waste. It pairs with the human-readable architectural essay *Daily Reflection for Self-Improving AI Agents*.

## 0. Mandatory Execution Contract for the Reading Agent

Before proposing or executing any action from this blueprint, enforce these four safety invariants:

1. **Read-Only Discovery First (Zero Blind Writes):** Never create, overwrite, or delete any memory, rule, skill, hook, or scheduled task during initial ingestion. Complete **Phase 0 (Surface Discovery)** and **Phase 1 (Interference Audit)** strictly read-only, then present a confirm-first plan tailored to the user's actual tools and operating system.
2. **Adapt to the User's Stack (Never Force Foreign Tooling):** Different engineers use different operating systems (Windows PowerShell 7, macOS zsh, Linux bash), cloud assistants, IDEs, and storage layers (local Git repos, cloud-synced drives, or MCP servers). Map every architectural ring onto the tools already active in the user's environment rather than assuming a predetermined folder layout.
3. **Snapshot Before Every Edit:** Before modifying any existing instruction file, skill, or persistent memory, write a timestamped verbatim copy (`YYYY-MM-DD_<artifact-name>.bak.md`) to a dedicated backup directory (`_Harness_Backups/` or `.harness/backups/`).
4. **Itemized Surgical Diffs Only (Anti-Collapse Rule):** Never regenerate an entire multi-section memory or instruction file from scratch when updating a single rule. Apply minimal localized line diffs so existing verified rules cannot be silently dropped ([Stanford ACE, arXiv:2510.04618](https://arxiv.org/html/2510.04618v1)).

## 1. Phase 0: Environment & Surface Discovery Protocol (Read-Only)

Inspect the user's available context, connected tools, and filesystem (where permitted) to inventory which customization layers exist:

| Agent / IDE Surface | Primary Discovery Locations | Native Primitives Available |
| :--- | :--- | :--- |
| **Gemini Web** | Active Memories (`memory_list`), User Skills, Scheduled Actions (`schedules:list`), Gemini Notebooks (`notebooklm:list_notebooks`), cloud storage sync folder | Persistent Memories, `SKILL.md` bundles, Conditional Scheduled Tasks, Ground-Truth Notebooks |
| **Google Antigravity** | `~/.gemini/GEMINI.md`, `~/.gemini/config/{rules,skills,agents,mcp_config.json,hooks.json}`, workspace `.agents/{rules,skills,agents}`, repo `AGENTS.md` | `always_on` / `glob` / `model_decision` Rules (24 KB per-file cap, 20,000-token aggregate cap), `SKILL.md`, Subagents, Lifecycle Hooks, `/learn` |
| **Claude Code** | `~/.claude/CLAUDE.md`, `~/.claude/settings.json`, `~/.claude/skills/`, repo `CLAUDE.md`, subdirectory `CLAUDE.md`, `.mcp.json` | Hierarchical `CLAUDE.md`, `.claude/skills/*/SKILL.md`, Slash Commands, `PreToolUse` / `PostToolUse` Hooks |
| **Cursor / Windsurf** | `.cursor/rules/*.mdc`, `.cursor/mcp.json`, `.windsurfrules`, `.agents/skills/` | Always-on, Auto-attached (`globs`), and Agent-requested `.mdc` rules |
| **GitHub Copilot / Generic** | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, root `AGENTS.md` | Repo-wide instructions + `applyTo` file-glob instructions |

Record:
- Operating system, primary shell, and version constraints.
- Whether the user operates a **single surface** (for example, IDE only) or a **dual surface** (for example, a cloud research/planning chat paired with a local IDE coding agent).
- Existing backup or shared artifact folders, if any.

## 2. Phase 1: Six-Point Diagnostic Interference Audit (Read-Only)

Evaluate every discovered memory, rule file, skill, and scheduled prompt against these six empirical failure modes:

1. **Monolithic Context Blobs (`> 2,500 tokens` or `> 4` unrelated domains in one always-loaded unit):**
   - *Why it fails:* Overwriting a multi-topic memory or root instruction file during a busy session causes **Context Collapse** (accidental omission of older sections) on write and dilutes transformer attention on read ([Zhang et al., 2025](https://arxiv.org/html/2510.04618v1); [Anthropic Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)).
2. **Cross-Surface Contradictions (Split-Brain Drift):**
   - *Why it fails:* Cloud memories and local IDE `always_on` rules often hold conflicting CLI flags, deprecated executable names, or outdated model-routing instructions. Flag every pair of files giving incompatible directives with exact line quotes.
3. **Multi-Ring Rule Duplication:**
   - *Why it fails:* Repeating the same formatting caps, build flags, or checklists across global memory, a task skill, and a scheduled prompt guarantees version skew the first time the user updates one copy.
4. **Inverted Domain Placement:**
   - *Why it fails:* Critical compiler, API, or scripting traps stored on Surface B while Surface A actually writes that language leave the authoring agent unprotected.
5. **Unscoped Persona / Style Bleed & Stock Template Collisions:**
   - *Why it fails:* Public-publishing style bans (such as pronoun, punctuation, or formatting restrictions) stored globally interfere with routine engineering Q&A, while unused starter skills may mandate conflicting formatting (`---` dividers, emojis, or unsolicited inbox scans).
6. **Instruction-Density & Token Budget Violations:**
   - *Why it fails:* Active simultaneous instructions exceeding `100-250` rules trigger progressive omission and mutation errors ([IFScale, arXiv:2507.11538](https://arxiv.org/abs/2507.11538)), and single rule files exceeding platform caps (such as Antigravity's `24,000-byte` per-file truncation limit or `20,000-token` aggregate `always_on` budget) silently truncate or demote rules. Also remember [Anthropic's April 2026 postmortem](https://www.anthropic.com/research/april-23-postmortem): overly rigid global output-length caps (`<= 25 words` / `<= 100 words`) measurably degrade coding reasoning.

### Required Phase 1 Output Format (Confirm-First)

Present the user with:
- **Inventory Summary:** Discovered surfaces, active rule/memory/skill counts, and estimated always-on token load.
- **Diagnostic Conflict & Bloat Table:** `Severity | Component(s) | Exact Quoted Interference | Proposed Surgical Fix`.
- **Tier Selection Prompt:** Ask whether the user wants to implement **Tier 1 (Lean Sleep-Time Consolidator)**, **Tier 2 (Cross-Surface Unified Harness Auditor)**, or **Tier 3 (HyperAgent Meta-Loop + Deterministic Linter)**, and wait for explicit approval before mutating any file.

## 3. Phase 2: Four-Ring Progressive Disclosure Refactoring

Once approved by the user, organize instructions under the **One Rule, One Home** principle:

### Ring 1: Always-On Core Routing & Global Invariants (`< 1,500 tokens` total)
- Store **only** universal environment facts, cross-surface routing boundaries, file-delivery defaults, and global safety rules.
- Partition persistent memories or root rules into **atomic, single-domain units** (`300-600 tokens` each), such as:
  - `delivery_and_paths` (canonical repo/sync paths and backup-before-write rules)
  - `shell_and_git` (OS shell version, error-handling flags, commit/PR hygiene)
  - `surface_routing` (which tasks belong in cloud planning vs. local IDE execution vs. fast read-only subagents)
  - `output_and_ui_hygiene` (scoped channel formatting pointers and explicit GUI/destructive-command warnings)
- Include three **Prompt-to-Harness Interaction Guards** in Ring 1:
  1. **Cross-Surface Spec Handoff:** When asked in a cloud chat (without local repo/test access) to build a multi-file feature for a local repo, verify synced state first and stage a self-contained implementation spec rather than emitting blind multi-file archive patches.
  2. **Stop-and-Inspect on Error:** Whenever a user-run command fails or the user replies with terse pushback, stop guessing multi-cause workarounds; inspect actual file/repo state or provide a 3-line read-only diagnostic check before emitting a new mutating script.
  3. **Sleep-Time Consolidation Preference:** Apply mid-task user corrections immediately in the active session, while deferring broad cross-skill refactoring and deduplication to the scheduled sleep-time audit pass.

### Ring 2: On-Demand Domain Skills (`SKILL.md` + `references/`)
- Move all multi-step workflows, domain-specific schemas, platform character/byte caps, and language-specific syntax checklists out of Ring 1 and into task-triggered skills.
- Add an explicit **`## Invariants (Do Not Break)`** section (3 to 6 bullets) at the bottom of every critical domain skill ([UIUC Capability-Preserving Evolution, arXiv:2605.09315](https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html)). Any future self-improvement proposal must prove it preserves every listed invariant before being presented.
- When bundling helper scripts inside a skill directory, instruct the agent to run `<script> --help` rather than reading the entire script source into context unless debugging the script itself.

### Ring 3: Path-Glob & Model-Decision IDE Rules
- Convert repo-specific or file-type-specific `always_on` IDE rules into `glob`-triggered rules (for example, `globs: "**/*.rs, **/Cargo.toml"` or `globs: "**/*.pas"`) or `model_decision` rules with sharp trigger descriptions so zero tokens are spent when editing unrelated files.

### Ring 4: External Ground-Truth Knowledge & Read-Only MCP Servers
- Keep upstream SDK documentation, large API references, changelogs, and domain databases out of Rings 1-3. Store them in curated reference notebooks, indexed repo docs, or read-only MCP servers, and place a 1-line **Reference-First** lookup pointer in Ring 1.

## 4. Phase 3: Sleep-Time Reflector & Evolution Ledger (Tier 1 & Tier 2)

Decouple self-improvement from active task turns ([Letta Sleep-Time Compute, arXiv:2504.13171](https://www.letta.com/blog/sleep-time-compute/); [GEPA, arXiv:2507.19457](https://arxiv.org/abs/2507.19457)) using two artifacts: an append-only **Evolution Ledger** and a **Daily Sleep-Time Auditor**.

### 4.1 Append-Only `evolution_ledger.json` Schema

Create `evolution_ledger.json` inside the user's backup/audit directory (`_Harness_Backups/evolution_ledger.json` or `.harness/evolution_ledger.json`). This ledger prevents oscillation ([HyperAgents, arXiv:2603.19461](https://arxiv.org/html/2603.19461v1)), tracks rejected proposals so the user is never nagged twice about a `wontfix` item, and stores falsifiable predictions ([Agentic Harness Engineering](https://lilianweng.github.io/posts/2026-07-04-harness/)):

```json
{
  "schema_version": "2.0",
  "created_at": "2026-11-28T09:30:00Z",
  "banned_regression_tokens": [
    {
      "pattern": "EXAMPLE_DEPRECATED_BINARY_OR_PATH",
      "scope": "global",
      "reason": "Replaced by canonical path; must never be re-injected during skill edits.",
      "added_at": "2026-11-28"
    }
  ],
  "entries": [
    {
      "id": "EVO-20261128-001",
      "timestamp": "2026-11-28T09:30:00Z",
      "window_hours": 24,
      "failure_class": "contradiction",
      "source_session": "Session title or trace identifier",
      "verbatim_evidence": "Exact user correction quote or exact failed tool/CLI error string",
      "root_cause": "Why the active harness allowed or caused the error",
      "target_ring": "Ring 1 | Ring 2 | Ring 3 | Ring 4",
      "target_artifact": "skills/example-skill/SKILL.md",
      "status": "applied",
      "backup_snapshot": "_Harness_Backups/2026-11-28_example-skill_SKILL.md",
      "falsifiable_prediction": "Zero repeat occurrences of this CLI flag error across the next 3 relevant sessions",
      "at_risk_invariants_checked": [
        "Verified no conflict with Invariants #1-#4"
      ],
      "post_apply_evaluations": {
        "runs_observed": 0,
        "regressions_detected": 0,
        "outcome": "monitoring"
      }
    }
  ]
}
```

Allowed `status` values:
- `proposed`: Surfaced in an audit report awaiting user decision.
- `applied`: Approved by the user, backed up, and merged via surgical diff.
- `wontfix`: Explicitly declined by the user. **Hard Rule:** Future audits must check `wontfix` entries in `evolution_ledger.json` and never re-propose the same change unless the user explicitly reverses that decision.
- `rolled_back`: Reverted after `post_apply_evaluations` detected a regression or over-correction.

### 4.2 Universal `self-evolution-auditor` v2.0 Skill Template

Save or adapt the following `SKILL.md` for the user's primary agent surface:

```markdown
---
name: self-evolution-auditor
description: Runs a daily (default 24-hour) sleep-time reflection audit over recent agent sessions, execution traces, memories, skills, and synced IDE rules to detect user corrections, silent tool/retry failures, cross-surface contradictions, and instruction bloat. Enforces confirm-first surgical diffs, Invariant checks, pre-patch backups, and evolution_ledger.json tracking.
---
# self-evolution-auditor (v2.0)

Executes an offline, evidence-gated Generator-Reflector-Curator audit so the harness compounds verified lessons without context collapse, capability erosion, or repeat nagging.

## Audit Workflow

1. **Load Ledger & Prior Predictions First:**
   - Read `evolution_ledger.json`.
   - Check any `applied` entries currently in `monitoring` status against sessions from the past 24 hours: increment `runs_observed`, flag any regression immediately for rollback, and mark `verified` once 3 relevant sessions pass cleanly.
   - Load all `wontfix` items and `banned_regression_tokens` so declined ideas and purged strings are never re-proposed or re-introduced.

2. **Mine 24-Hour Sessions & Execution Trajectories (GEPA Pass):**
   - List sessions from the lookback window (default: past 24 hours). Skip smooth casual Q&A with zero friction.
   - Extract two classes of verifiable signal:
     - **Explicit User Friction:** Verbatim corrections, pushbacks, aborted sessions, or newly stated workflow invariants.
     - **Silent Trajectory Friction:** Repeated tool-call retries, CLI syntax/exit-code failures, schema/path misses, or UI output-sanitizer mangling even when the user did not complain.

3. **Cross-Check All Active Rings & Deduplicate:**
   - Inspect active Ring 1 Memories/Core files, Ring 2 Skills, and (when Tier 2 snapshot sync is active) Ring 3 local IDE rules and repo `AGENTS.md` / `CLAUDE.md` files.
   - Drop any finding already accurately captured.
   - Scan actively for **new contradictions**, **multi-ring duplication**, or **monolithic files exceeding budget** (`> 2,500 tokens` for Ring 1 units; `> 20,000 tokens` aggregate IDE rules). Pair additions with Grow-and-Refine pruning proposals where superseded text can be tightened.

4. **Verify Invariants & Formulate Falsifiable Deltas:**
   - Check every candidate edit against the target artifact's `Invariants (Do Not Break)` block and `banned_regression_tokens`.
   - Pair every candidate edit with a 1-sentence **Falsifiable Prediction** and **At-Risk Regression Check**.

5. **Deliver Confirm-First Report (Or Stay Silent on Schedule):**
   - Never mutate skills or IDE rules automatically during an audit.
   - If running on an automated schedule and zero genuine open gaps, regressions, or contradictions exist, stay completely silent (do not send noisy all-clear pings).
   - Otherwise, present a concise Priority Table (`ID | Target | Ring | Signal Type | Summary | Source Session`) plus exact surgical before/after diffs quoting both the verbatim session evidence and the exact target lines.

## Applying Approved Patches (Rollback-Safe Curator Pass)

1. Write a verbatim UTF-8 backup (`YYYY-MM-DD_<name>_ backup`) to `_Harness_Backups/` before touching any file.
2. Apply localized line edits only (preserving bundled `references/` or `scripts/` directories on multi-file skills).
3. Append or update the corresponding entry in `evolution_ledger.json` (`status: "applied"` or `"wontfix"`).
4. If the user maintains a shared/public skills repository, flag whether a sanitized version of the patch should be queued for the shared repo (stripping all private paths, usernames, and internal IDs).
```

### 4.3 Daily Conditional Schedule / Cron Configuration

- **Cadence:** Daily in an off-peak morning or pre-work window (for example, `30 9 * * *` in the user's local timezone) with a rolling `24-hour` lookback window.
- **Prerequisite Gate (if supported by the scheduler, such as Gemini Scheduled Actions):**
  - *Condition:* `"Have any agent conversations or synced config snapshots from the past 24 hours included an explicit user correction, repeated tool/script error, newly stated workflow rule, regression on a monitored ledger item, or cross-surface rule contradiction not yet captured in my active skills and memories?"`
- **Why 24 Hours Beats Weekly Loops:** Daily sleep-time consolidation processes 2 to 6 recent transcripts while full detail is fresh, keeping Reflector context small, preventing multi-day bad habits from repeating, and eliminating massive end-of-week diff fatigue.

### 4.4 Tier 2 Cross-Surface Snapshot Sync (For Multi-Surface Setups)

If the user works across both a cloud assistant and local IDE/CLI repositories:
1. Generate an idempotent, read-only local sync script (`Sync-HarnessSnapshot.ps1` on Windows PowerShell 7, or `sync_harness_snapshot.sh` on macOS/Linux) scheduled 15 minutes before the daily audit (or triggered on demand).
2. Copy local IDE customization files (`~/.gemini/GEMINI.md`, `~/.gemini/config/{rules,skills,agents,mcp_config.json}`, `~/.claude/CLAUDE.md`, `.cursor/rules/`, plus repo-level `AGENTS.md` / `CLAUDE.md` files across active code repositories) into `<CloudSyncRoot>/_Harness_Backups/latest_surface_snapshot/` along with a `MANIFEST.json` of SHA-256 hashes and byte sizes.
3. **Mandatory Secret Redaction:** Before writing any `.json`, `.toml`, `.yaml`, `.ini`, or `.env` config into a synced folder, redact values matching secret key names (`api_key`, `token`, `access_token`, `refresh_token`, `client_secret`, `password`, `authorization`, `cookie`, `private_key`) and provider credential tokens with `<REDACTED>`.

## 5. Phase 4: Deterministic Harness Linter & HyperAgent Meta-Loop (Tier 3)

Frontier self-improving systems keep a **deterministic, non-LLM verifier outside the editable prompt loop** ([Lilian Weng, 2026](https://lilianweng.github.io/posts/2026-07-04-harness/); [UIUC CPE](https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html)) so bad edits, truncated frontmatter, or crept-back deprecated tokens fail fast before deployment.

### 5.1 Cross-Platform Deterministic Linter (`verify_harness.py`)

Adapt the following zero-dependency Python 3.10+ linter to the user's discovered paths and run it before and after any batch of harness updates:

```python
#!/usr/bin/env python3
"""Deterministic harness verifier for Agent Skills, IDE Rules, Memories, and Evolution Ledger."""

from __future__ import annotations
import argparse
import json
import pathlib
import re
import sys

MAX_SINGLE_RULE_BYTES = 24_000          # Antigravity hard per-file rule truncation ceiling
MAX_AGGREGATE_ALWAYS_ON_TOKENS = 16_000 # Safe 80% buffer below 20,000-token cap (~4 chars/token)
MAX_RING1_UNIT_TOKENS = 2_500           # Anti-monolith threshold per atomic Ring 1 file

FRONTMATTER_RE = re.compile(r"\A---\r?\n(.*?)\r?\n---\r?\n", re.DOTALL)


def approx_tokens(text: str) -> int:
    return max(1, len(text) // 4)


def check_utf8_no_bom(path: pathlib.Path) -> list[str]:
    raw = path.read_bytes()
    if raw.startswith(b"\xef\xbb\xbf"):
        return [f"{path}: UTF-8 BOM detected (must be UTF-8 without BOM)"]
    try:
        raw.decode("utf-8")
    except UnicodeDecodeError as exc:
        return [f"{path}: Invalid UTF-8 encoding ({exc})"]
    return []


def verify_harness(root: pathlib.Path, ledger_path: pathlib.Path | None) -> int:
    errors: list[str] = []
    warnings: list[str] = []
    banned_patterns: list[tuple[re.Pattern[str], str]] = []

    if ledger_path and ledger_path.is_file():
        errors.extend(check_utf8_no_bom(ledger_path))
        ledger = json.loads(ledger_path.read_text(encoding="utf-8"))
        for item in ledger.get("banned_regression_tokens", []):
            pat = item.get("pattern", "")
            if pat:
                banned_patterns.append((re.compile(re.escape(pat)), item.get("reason", "banned token")))

    always_on_tokens = 0
    md_files = sorted(p for p in root.rglob("*.md") if "_Harness_Backups" not in p.parts)

    for md in md_files:
        errors.extend(check_utf8_no_bom(md))
        if any(md.as_posix() in e for e in errors):
            continue
        text = md.read_text(encoding="utf-8")
        size_b = md.stat().st_size
        tok = approx_tokens(text)

        if size_b > MAX_SINGLE_RULE_BYTES and ("rules" in md.parts or md.name in {"AGENTS.md", "CLAUDE.md", "GEMINI.md"}):
            errors.append(f"{md}: {size_b} bytes exceeds {MAX_SINGLE_RULE_BYTES}-byte per-file truncation limit")

        if md.name == "SKILL.md":
            fm = FRONTMATTER_RE.match(text)
            if not fm:
                errors.append(f"{md}: Missing YAML frontmatter block")
            elif "name:" not in fm.group(1) or "description:" not in fm.group(1):
                errors.append(f"{md}: YAML frontmatter must define both 'name' and 'description'")
            if "## Invariants" not in text:
                warnings.append(f"{md}: Missing '## Invariants (Do Not Break)' retention anchor")

        is_always_on = (
            md.name in {"GEMINI.md", "CLAUDE.md", "AGENTS.md", "copilot-instructions.md"}
            or ("rules" in md.parts and "trigger: always_on" in text)
        )
        if is_always_on:
            always_on_tokens += tok
            if tok > MAX_RING1_UNIT_TOKENS and md.name not in {"AGENTS.md"}:
                warnings.append(f"{md}: ~{tok} tokens exceeds {MAX_RING1_UNIT_TOKENS}-token atomic Ring 1 target")

        for regex, reason in banned_patterns:
            if regex.search(text):
                errors.append(f"{md}: Matched banned regression token '{regex.pattern}' ({reason})")

    if always_on_tokens > MAX_AGGREGATE_ALWAYS_ON_TOKENS:
        errors.append(
            f"Aggregate always-on tokens (~{always_on_tokens}) exceed safe ceiling ({MAX_AGGREGATE_ALWAYS_ON_TOKENS})"
        )

    print(f"Checked {len(md_files)} Markdown artifacts | Approx always-on load: ~{always_on_tokens} tokens")
    for w in warnings:
        print(f"[WARN]  {w}")
    for e in errors:
        print(f"[ERROR] {e}")
    return 1 if errors else 0


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Deterministic AI harness verifier.")
    parser.add_argument("--root", type=pathlib.Path, required=True, help="Root folder of harness rules/skills snapshot")
    parser.add_argument("--ledger", type=pathlib.Path, default=None, help="Path to evolution_ledger.json")
    args = parser.parse_args()
    sys.exit(verify_harness(args.root, args.ledger))
```

### 5.2 Weekly HyperAgent Metacognitive Self-Audit (Every 7 Days)

Inspired by [HyperAgents (DGM-H, arXiv:2603.19461)](https://arxiv.org/html/2603.19461v1) and [Meta Context Engineering (arXiv:2601.21557)](https://arxiv.org/html/2601.21557), add a lightweight weekly Sunday check to the auditor's workflow that evaluates *the auditor itself* using `evolution_ledger.json`:

1. **Compute Auditor Telemetry Over the Past 14-30 Entries:**
   - **Proposal Precision (`acceptance_rate`):** `applied / (applied + wontfix)`. If `acceptance_rate < 0.70`, diagnose *why* the user is rejecting proposals (for example, over-flagging one-off typos as permanent rules or proposing changes at the wrong ring) and propose a tighter filter in `self-evolution-auditor/SKILL.md`.
   - **Post-Patch Stability (`regression_rate`):** `rolled_back / applied`. If `regression_rate > 0`, strengthen the pre-proposal invariant or linter check that missed the side effect.
   - **Blind-Spot Escape Check:** Check whether any user-reported frustration in the past 7 days belonged to a failure category the auditor's current rubric failed to mine.
2. **Propose Bounded Meta-Diffs Under Human Oversight:**
   - Present any proposed edit to `self-evolution-auditor/SKILL.md` or `verify_harness.py` under the exact same backup-first, confirm-first human approval gate. Never allow the auditor to weaken its own safety invariants (`confirm-first`, `backup-before-write`, or `secret-redaction`).

## 6. Primary Research References

1. **ACE (Agentic Context Engineering):** Qizheng Zhang, Changran Hu, James Zou, Kunle Olukotun, et al. *Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models.* [https://arxiv.org/html/2510.04618v1](https://arxiv.org/html/2510.04618v1)
2. **HyperAgents (DGM-H):** Jenny Zhang, Jakob Foerster, Jeff Clune, Minqi Jiang, Sam Devlin, Tatiana Shavrina, et al. *HyperAgents.* [https://arxiv.org/html/2603.19461v1](https://arxiv.org/html/2603.19461v1)
3. **Darwin Gödel Machine:** Jenny Zhang, Shengran Hu, Cong Lu, Robert Lange, and Jeff Clune. *Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents.* [https://arxiv.org/abs/2505.22954](https://arxiv.org/abs/2505.22954)
4. **Harness Engineering Survey:** Lilian Weng. *Harness Engineering for Self-Improvement.* [https://lilianweng.github.io/posts/2026-07-04-harness/](https://lilianweng.github.io/posts/2026-07-04-harness/)
5. **Capability-Preserving Evolution (CPE):** Ye Yu, Xiaopeng Yuan, Haibo Jin, Heming Liu, Yaoning Yu, and Haohan Wang (UIUC DREAM Lab). *Do Self-Evolving Agents Forget? Capability Degradation and Preservation in Lifelong LLM Agent Adaptation.* [https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html](https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html)
6. **Sleep-Time Compute:** Kevin Lin, Charlie Snell, Charles Packer, Sarah Wooders, Ion Stoica, and Joseph E. Gonzalez (Letta & UC Berkeley). *Sleep-Time Compute: Beyond Inference Scaling at Test-Time.* [https://www.letta.com/blog/sleep-time-compute/](https://www.letta.com/blog/sleep-time-compute/)
7. **GEPA:** Lakshya A. Agrawal, Ion Stoica, Dan Klein, Matei Zaharia, Omar Khattab, et al. *GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning.* [https://arxiv.org/abs/2507.19457](https://arxiv.org/abs/2507.19457)
8. **Meta Context Engineering (MCE):** Haoran Ye, Xuning He, Vincent Arak, Haizhou Dong, and Guojie Song. *Meta Context Engineering via Agentic Skill Evolution.* [https://arxiv.org/abs/2601.21557](https://arxiv.org/abs/2601.21557)
9. **MemSkill:** Haozhen Zhang, Quanyu Long, et al. *MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents.* [https://arxiv.org/abs/2602.02474](https://arxiv.org/abs/2602.02474)
10. **ALMA:** Yiming Xiong, Shengran Hu, and Jeff Clune. *Learning to Continually Learn via Meta-Learning Agentic Memory Designs.* [https://arxiv.org/abs/2602.07755](https://arxiv.org/abs/2602.07755)
11. **IFScale:** Daniel Jaroslawicz, Brendan Whiting, Parth Shah, and Karime Maamari. *How Many Instructions Can LLMs Follow at Once?* [https://arxiv.org/abs/2507.11538](https://arxiv.org/abs/2507.11538)
12. **Context Engineering & Prompt Ablation Postmortem:** Anthropic Engineering. [https://www.anthropic.com/research/effective-context-engineering-for-ai-agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) and [https://www.anthropic.com/research/april-23-postmortem](https://www.anthropic.com/research/april-23-postmortem)
