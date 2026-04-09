---
id: entity.usama
pageType: entity
updatedAt: 2026-04-09T07:45:00.000Z
sourceIds: []
title: Usama
type: entity
claims:
  - id: usama-preference-brief-default
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Usama prefers brief responses by default; detailed when technical or explicitly requested"
    status: asserted
    confidence: high
    evidence:
      - sourceId: USER.md
  - id: usama-approval-gate-external
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Usama wants explicit approval before any side-effect, high-impact, or external action"
    status: asserted
    confidence: high
    evidence:
      - sourceId: USER.md
  - id: usama-timezone
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Usama is in Australia/Melbourne timezone"
    status: asserted
    confidence: high
    evidence:
      - sourceId: USER.md
  - id: usama-research-mode-adaptive
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Usama prefers adaptive research intake with context-aware clarifying questions (not generic forms) for research-deep mode"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
  - id: usama-design-three-layer
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Usama wants all three design tools presented with a recommendation for any UI work (ui-ux-pro-max, claude-frontend-design, Stitch)"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
  - id: usama-cost-discipline
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Usama prefers efficient pacing, batching of requests, and using cheaper models for simple tasks"
    status: asserted
    confidence: high
    evidence:
      - sourceId: USER.md
---

# Usama

Usama is the primary human. Preferences stored here survive MEMORY.md compaction.

## Communication Style
- Brief by default; detailed for technical topics
- Values clear logic and explanations

## Operating Preferences
- Explicit approval required for external/side-effect actions
- Proactive capture of decisions and rationale
- Markdown-first for important durable context
- New-idea workflow: minimal clarifying questions → backlog → auto-prioritization

## Research Preferences
- `research-lite`: immediate execution
- `research-deep`: adaptive intake with context-specific questions

## Design Preferences
- Three-layer design stack presented for all UI work with a recommendation
- Default: ui-ux-pro-max for systematic work; Stitch for speed; claude-frontend-design for distinctive creative direction

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
