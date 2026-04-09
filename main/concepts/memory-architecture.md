---
id: concept.memory-architecture
pageType: concept
updatedAt: 2026-04-09T07:45:00.000Z
sourceIds: []
title: Memory Architecture
type: concept
claims:
  - id: memory-two-layer
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Amasu's memory operates in two layers: QMD (active recall) and memory-wiki (compiled belief layer)"
    status: asserted
    confidence: high
    evidence:
      - sourceId: memory-wiki-rollout
        path: knowledge/initiatives/memory-wiki-rollout/INIT.md
  - id: qmd-owns-recall
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "QMD owns: semantic search, recall, promotion, dreaming, session bootstrap"
    status: asserted
    confidence: high
    evidence:
      - sourceId: memory-wiki-docs
        path: docs.openclaw.ai/plugins/memory-wiki
  - id: wiki-owns-beliefs
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "memory-wiki owns: structured claims, provenance, contradiction detection, staleness dashboards, machine-readable digests"
    status: asserted
    confidence: high
    evidence:
      - sourceId: memory-wiki-docs
  - id: wiki-mode-isolated
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Wiki is currently in isolated mode — no dependency on QMD artifacts; pages seeded manually"
    status: asserted
    confidence: high
    evidence:
      - sourceId: openclaw-status
        note: "vaultMode: isolated confirmed 2026-04-09"
  - id: memory-wiki-rollout-oc-019
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "memory-wiki rollout is initiative OC-019 in knowledge/initiatives/memory-wiki-rollout/"
    status: asserted
    confidence: high
    evidence:
      - sourceId: initiative-folder
---

# Memory Architecture

## Two-Layer Design

| Layer | Tool | Owns |
|-------|------|------|
| Active memory | QMD (memory-core) | Recall, semantic search, promotion, dreaming |
| Belief layer | memory-wiki | Structured claims, provenance, contradictions, staleness |

## Vault Location
`~/.openclaw/wiki/main/`

## Wiki Structure
```
entities/     — durable things (EnableOS, Usama, Amasu)
concepts/     — ideas, patterns, policies
syntheses/    — compiled summaries
sources/      — imported raw material
reports/      — auto-generated dashboards
```

## Compile
Daily via cron at 04:00 UTC. Emits `claims.jsonl` and `agent-digest.json` under `.openclaw-wiki/cache/`.

## Dashboard Reports
- `contradictions.md` — competing claims
- `low-confidence.md` — claims with weak evidence
- `stale-pages.md` — not updated in 30+ days
- `open-questions.md` — unresolved claims
- `claim-health.md` — overall claim status

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
