<h1 align="center">midnight-agent-skills</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.23502955"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23502955.svg" alt="DOI"></a>
</p>

<p align="center"><b>Five core skills, plus four reviewed workflow skills, for closed-loop AI agents (Claude Code, Codex, Grok, Hermes). The rule they enforce: the model does not own accept, post, pay, or remember.</b></p>

| Skill | What it does |
|---|---|
| `agentic-graph-orchestration` | Work topology: nodes, closers, linter. Irreversible edges (accept, post, pay) stay open until a human or policy closes them. |
| `gbrain-graph-companion` | Memory closer: only verified / decided notes persist. |
| `graphiti-brain` | Graph operations through the 19 Graphiti MCP tools. |
| `self-improving-loop` | Loop design template that feeds the work graph. |
| `daily-compounding` | Daily brief: deterministic ledger first, model stage additive. |

Four reviewed workflow skills ship in the same repo: **Ablation** (`skills/ablation`) — controlled evaluation of optional agent scaffolding; **Compendium research** (`skills/compendium-research`) — cited research briefings; **Lead-gen pipeline** (`skills/lead-gen-pipeline`) — funnel design and evidence-based reporting; **Voice character engine** (`skills/voice-character-engine`) — character specification and evaluation. See [DRAFTS.md](DRAFTS.md) for the catalog.

## Install

```sh
cp -R skills/agentic-graph-orchestration ~/.claude/skills/
cp -R skills/gbrain-graph-companion ~/.claude/skills/
cp -R skills/graphiti-brain ~/.claude/skills/
cp -R skills/self-improving-loop ~/.claude/skills/
cp -R skills/daily-compounding ~/.claude/skills/
```

To try an additional workflow skill, copy its directory into the same skill location, for example:

```sh
cp -R skills/ablation ~/.claude/skills/
```

For Hermes the target is `<category>/<name>/SKILL.md` and the skill **must** carry
YAML frontmatter — a flat `*.md` in `~/.hermes/skills/` never loads:

```sh
cp -R skills/daily-compounding ~/.hermes/skills/software-development/
```

Same paths work under `.grok/skills/` or `.codex/skills/`.

## Check the gates

```sh
node skills/agentic-graph-orchestration/scripts/lint-graph.js   skills/agentic-graph-orchestration/examples/marketplace-graph.json
python3 skills/gbrain-graph-companion/scripts/lint-note.py   skills/gbrain-graph-companion/examples/good-verified.md
```

## How they compose

```
goal + verifier
        ↓
agentic-graph-orchestration     nodes, closers, linter
        ↓
gbrain-graph-companion          only verified / decided notes persist
        ↓
Graphiti  (entities)     GBrain  (pages)     MEMORY.md  (cache)
```

Load the graph skill when the job is a loop. Load the companion when a node should outlive the process. A passed `pay` node may produce a `decided` memory. An open `pay` node may not.

## Stack

```
agentic-graph-orchestration     ← canonical work topology + linter
        ↑ consumed by
midnight-agent-skills           ← THIS REPO: five core skills + four workflow skills
        ↑ consumed by
midnight-reasoning              ← reflection / critic library
        ↑ consumed by
Kiel (runkiel.com)              ← operator UI + run state
```

## What is in this suite vs what is not

| In here | Why |
|---|---|
| `agentic-graph-orchestration` | Work graph. Irreversible edges stay open. |
| `gbrain-graph-companion` | Memory graph. `remember` is irreversible. |
| `graphiti-brain` | Operates the entity store through the 19 MCP tools. Now canonical here. |
| `self-improving-loop` | Loop design template. Feeds the work graph. |
| `daily-compounding` | Morning brief. Deterministic ledger first, model stage additive. |
| `ablation` | Controlled comparison of optional agent scaffolding; preserves mandatory controls. |
| `compendium-research` | Dated source-led research briefings; persistence only when authorized. |
| `lead-gen-pipeline` | Funnel definitions and reporting; no CRM operation or lead contact. |
| `voice-character-engine` | Character specification and evaluation; not a memory runtime. |

| Not copied in | Why |
|---|---|
| [graphiti-neo4j-ops](https://github.com/abouchard11/graphiti-neo4j-ops) | Operates the entity store. Different job. |
| [llm-safety-gate](https://github.com/abouchard11/llm-safety-gate) | Fail-closed classifier machine. Import it; do not wrap it as a skill. |
| [midnight-seo-skills](https://github.com/abouchard11/midnight-seo-skills) | Portfolio SEO. Does not share this hard rule. |
| [claude-desktop-skills](https://github.com/abouchard11/claude-desktop-skills) | Narrow knowledge-work prompts. Sibling craft, different layer. |
| [midnight-reasoning](https://github.com/abouchard11/midnight-reasoning) | Reflection library — load as its own skill; not duplicated here yet |

## Notes

The existing core skills retain their upstream ownership where documented. The four
workflow skills are lighter guidance than the core five; their procedures are still
being validated in use.

`graphiti-brain` and `self-improving-loop` were added 2026-09-27 from
`midnightdev/agents/skills/`, which is **not** version-controlled — this repo is
now their canonical home. `graphiti-brain` was reconciled against the live
stack the same day (19 MCP tools, receipt-based `add_memory`, the measured
38-group namespace map, `gemini-3.1-flash-lite` replacing the 2.5 Flash models
Google retires 2026-10-16).

`daily-compounding` was added 2026-09-29. It had never run: no YAML frontmatter,
an install instruction pointing at a flat path Hermes cannot load, and no
scheduler entry — the 07:00 job that looked like it was paused, and the 08:00
one that was failing on a missing credential. The rewrite pins the ordering rule
(deterministic `cad brief --write` first and authoritative; model classification
additive and non-authoritative) and a checkable verification list. Verified by an
independent council (FINISHER + SPARRING) that confirmed the diagnosis and
rejected the original "fold it into the brief" fix in favour of ledger-first.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Alex Bouchard.

## Related

- [agentic-graph-orchestration](https://github.com/abouchard11/agentic-graph-orchestration) — work topology (canonical)
- [midnight-reasoning](https://github.com/abouchard11/midnight-reasoning) — cross-run reflection / critic
- Kiel — operator UI, live at runkiel.com (source private)

---

Built by [Alex Bouchard](https://github.com/abouchard11) at [MidnightDev](https://midnightdev.dev) · [Work with me](https://midnightdev.dev/services)
