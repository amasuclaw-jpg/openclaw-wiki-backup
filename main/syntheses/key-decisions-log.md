---
id: synthesis.key-decisions-log
pageType: synthesis
updatedAt: 2026-04-09T07:45:00.000Z
sourceIds: []
title: Key Decisions Log
type: synthesis
claims:
  - id: decision-landing-variant-2
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "EnableOS landing page variant 2 (framework-led) is the active direction"
    status: resolved
    confidence: high
    evidence:
      - sourceId: sam-feedback
        path: memory/2026-04-04.md
      - sourceId: cro-review
        path: projects/enableos/copy/variant-2-framework-led/index-v2.html
    decided: 2026-04-05
  - id: decision-single-chat-safety
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Adopted single-chat safety policy with logical split: RESEARCH mode for untrusted intake, ACTION mode for state changes with explicit approval"
    status: resolved
    confidence: high
    evidence:
      - sourceId: MEMORY.md
    decided: 2026-03-19
  - id: decision-backup-repo-split
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "GitHub split into two lanes: coding-project repos (standard dev) and Amasu continuity (openclaw-workspace-backup) with automation"
    status: resolved
    confidence: high
    evidence:
      - sourceId: MEMORY.md
    decided: 2026-03-25
  - id: decision-sanna-research-lane
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Web research goes through Sanna subagent; main agent is browser-denied by default"
    status: resolved
    confidence: high
    evidence:
      - sourceId: TOOLS.md
    decided: 2026-03-15
  - id: decision-graphiti-second-brain
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Second brain to build on Graphiti (getzep/graphiti) — temporal context graph with MCP server"
    status: open
    confidence: high
    evidence:
      - sourceId: discovery-session
        path: projects/second-brain/DISCOVERY_2026-04-01.md
    decided: 2026-04-01
  - id: decision-wiki-isolated-mode
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "memory-wiki running in isolated mode (not bridge) — manual page seeding, no QMD dependency"
    status: resolved
    confidence: high
    evidence:
      - sourceId: this-session
        note: "Decided 2026-04-09 — bridge mode had 0 artifacts, switched to isolated"
    decided: 2026-04-09
  - id: decision-primary-model-minimax
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Primary model switched from GPT-5.3 to MiniMax M2.7 for cost efficiency"
    status: resolved
    confidence: high
    evidence:
      - sourceId: MEMORY.md
    decided: 2026-03-21
  - id: decision-mahya-removed
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Mahya removed; Amasu drives Stitch directly via MCP bridge"
    status: resolved
    confidence: high
    evidence:
      - sourceId: MEMORY.md
    decided: 2026-04-01
---

# Key Decisions Log

Major decisions with rationale and evidence. Status: resolved, open, or retracted.

## Recent Decisions

| Decision | Status | Date |
|----------|--------|------|
| Wiki isolated mode (vs bridge) | ✅ resolved | 2026-04-09 |
| EnableOS variant 2 framework-led | ✅ resolved | 2026-04-05 |
| Graphiti for second brain | 🔵 open | 2026-04-01 |
| Mahya removed, Stitch Amasu-driven | ✅ resolved | 2026-04-01 |
| MiniMax M2.7 primary model | ✅ resolved | 2026-03-21 |
| GitHub backup repo split | ✅ resolved | 2026-03-25 |
| Single-chat safety policy | ✅ resolved | 2026-03-19 |
| Sanna as research lane | ✅ resolved | 2026-03-15 |

## Decision Criteria

For future decisions, record:
- What was decided
- Why (rationale)
- Alternative considered
- Date decided
- Evidence source

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
