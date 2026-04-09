---
id: synthesis.open-questions
pageType: synthesis
updatedAt: 2026-04-09T07:45:00.000Z
sourceIds: []
title: Open Questions
type: synthesis
openQuestions:
  - id: oq-enableos-icp-narrow
    updatedAt: 2026-04-09T07:45:00.000Z
    question: "Should EnableOS ICP be narrowed to a single primary buyer persona?"
    status: open
    confidence: low
    evidence:
      - sourceId: playbook-v12-review
        note: "v12 still lists multiple audience types without prioritization"
    noted: 2026-04-01
  - id: oq-enableos-real-metrics
    updatedAt: 2026-04-09T07:45:00.000Z
    question: "When will real EnableOS customer metrics be available to replace placeholder stats?"
    status: open
    confidence: low
    evidence:
      - sourceId: playbook-v12-review
        note: "Stats like '30+' are placeholder"
    noted: 2026-04-01
  - id: oq-graphiti-embedding
    updatedAt: 2026-04-09T07:45:00.000Z
    question: "OpenAI ($0.20/mo) vs Sentence Transformers (free local) — which embedding provider for Graphiti second brain?"
    status: open
    confidence: medium
    evidence:
      - sourceId: second-brain-discovery
        path: projects/second-brain/DISCOVERY_2026-04-01.md
    noted: 2026-04-01
  - id: oq-wiki-bridge-mode
    updatedAt: 2026-04-09T07:45:00.000Z
    question: "Can memory-wiki bridge mode be made to work with current QMD setup? If so, should we switch from isolated?"
    status: open
    confidence: medium
    evidence:
      - sourceId: wiki-status
        note: "Bridge showed 0 exported artifacts on first install — QMD not exporting in expected format"
    noted: 2026-04-09
  - id: oq-operating-model-v2
    updatedAt: 2026-04-09T07:45:00.000Z
    question: "Operating Model v2 is still DRAFT — should it be activated or archived?"
    status: open
    confidence: high
    evidence:
      - sourceId: architecture-review
        path: ops/openclaw-improvement/reviews/2026-04/monthly-2026-04-01.md
    noted: 2026-04-01
  - id: oq-enableos-cluster-taxonomy
    updatedAt: 2026-04-09T07:45:00.000Z
    question: "Has EnableOS cluster taxonomy been finalised?"
    status: open
    confidence: low
    evidence:
      - sourceId: HEARTBEAT.md
        note: "Review trigger listed in HEARTBEAT.md — ICP defined, cluster taxonomy still outstanding"
    noted: 2026-04-09
---

# Open Questions

Unresolved questions tracked across sessions. When resolved, update status and link evidence.

## EnableOS
- ICP narrowing — who's the primary buyer?
- Real customer metrics — placeholder stats need replacement before scaling copy
- Cluster taxonomy — finalised yet?

## Second Brain
- Embedding provider — OpenAI ($0.20/mo) vs Sentence Transformers (free local)?

## OpenClaw Ops
- Wiki bridge mode — worth debugging vs. staying in isolated?
- Operating Model v2 — DRAFT, needs activation or archive call

## Review Cadence
Monthly — check open questions, close what's resolved, add what's new.

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
