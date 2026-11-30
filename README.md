# Daily Reflection for Self-Improving AI Agents

No custom agents to build and no runaway overnight token loops. This is a lightweight organization and daily (or manual on-demand) review pattern for the off-the-shelf AI assistants you already use (Gemini, Claude, Claude Code, Cursor, Windsurf, GitHub Copilot, or Google Antigravity) - designed to cut wasted context tokens per prompt while preventing Context Collapse, instruction dilution, and split-brain rule drift.

## Live Links

| Artifact | Audience | Link |
| :--- | :--- | :--- |
| **Architectural Essay** (`index.html`) | Human engineers & collaborators (true-black `#000000`, WCAG AAA `>= 8.3:1` contrast) | [https://kalgsto.github.io/daily-reflection-ai-agents/](https://kalgsto.github.io/daily-reflection-ai-agents/) |
| **Implementation Blueprint** (`AGENT_HARNESS_BLUEPRINT.md`) | AI coding & workflow agents (raw token-dense Markdown, zero HTML boilerplate) | [https://kalgsto.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md](https://kalgsto.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md) |
| **Agent Discovery Index** (`llms.txt`) | Automated LLM crawlers & URL fetchers | [https://kalgsto.github.io/daily-reflection-ai-agents/llms.txt](https://kalgsto.github.io/daily-reflection-ai-agents/llms.txt) |

## Quick Start: Point Your AI Agent at This Repository

Pass [https://kalgsto.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md](https://kalgsto.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md) (or a local copy of `AGENT_HARNESS_BLUEPRINT.md`) to your AI agent (Gemini Web, Google Antigravity, Claude Code, Cursor, Windsurf, GitHub Copilot, or a custom MCP client) with this read-only bootstrap prompt:

```text
Read https://kalgsto.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md in full before taking any action.
1. Run Phase 0 and Phase 1 strictly READ-ONLY: discover which AI surfaces, memories, rules, skills, schedules, and MCP configs exist in my setup, and audit them against the 6 failure anti-patterns and token budgets.
2. Do NOT modify any files or memories yet. Present a concise, confirm-first Diagnostic Matrix of contradictions, duplicates, and monoliths found in my actual environment, then recommend how Tier 1, Tier 2, or Tier 3 maps cleanly onto my stack.
```

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`index.html`](index.html) | Standalone static HTML/CSS/SVG architectural synthesis designed for zero-scrollbar reading on true-black (`#000000`) displays. |
| [`AGENT_HARNESS_BLUEPRINT.md`](AGENT_HARNESS_BLUEPRINT.md) | Stack-agnostic agent specification covering Phase 0 Surface Discovery, Phase 1 Six-Point Interference Audit, Four-Ring Progressive Disclosure, `evolution_ledger.json` schema, and Tier 1-3 Rollout Contracts. |
| [`llms.txt`](llms.txt) | Machine-readable entrypoint linking directly to the raw Markdown blueprint and live essay. |
| [`assets/og-preview.png`](assets/og-preview.png) | `1200x630` true-black Open Graph preview card for link sharing. |
| [`.nojekyll`](.nojekyll) | Disables Jekyll preprocessing on GitHub Pages so `.md` and `.txt` specifications are served raw. |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/). |
| [`LICENSE`](LICENSE) | [MIT License](LICENSE). |

## Primary Research Grounding

- **Agentic Context Engineering (ACE):** Zhang et al., Stanford University & SambaNova Systems ([arXiv:2510.04618](https://arxiv.org/html/2510.04618v1)) - itemized context deltas vs. monolithic overwrite Context Collapse.
- **Sleep-Time Compute:** Lin et al., Letta & UC Berkeley ([arXiv:2504.13171](https://www.letta.com/blog/sleep-time-compute/)) - offline reflection vs. hot-path memory editing.
- **Reflective Prompt Evolution (GEPA):** Agrawal et al., ICLR 2026 Oral ([arXiv:2507.19457](https://arxiv.org/abs/2507.19457)) - execution-trace reflection outperforming RL rollouts with up to `35x` fewer rollouts.
- **Capability-Preserving Evolution (CPE):** Yu et al., UIUC DREAM Lab ([arXiv:2605.09315](https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html)) - anchor invariants and pruning gates preventing regression on prior tasks.
- **HyperAgents & Darwin Godel Machine:** Zhang et al., UBC & Meta ([arXiv:2603.19461](https://arxiv.org/html/2603.19461v1); [Sakana AI DGM](https://sakana.ai/dgm/)) - evolving the reflection procedure itself alongside domain skills.
- **Harness Engineering & Instruction Budgets:** Lilian Weng ([Lil'Log, Jul 2026](https://lilianweng.github.io/posts/2026-07-04-harness/)), Jaroslawicz et al. ([IFScale, arXiv:2507.11538](https://arxiv.org/abs/2507.11538)), and Anthropic ([Effective Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)).

## License

Released under the [MIT License](LICENSE).
