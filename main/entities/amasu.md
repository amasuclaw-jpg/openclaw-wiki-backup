---
id: entity.amasu
pageType: entity
updatedAt: 2026-04-09T07:45:00.000Z
sourceIds: []
title: Amasu
type: entity
claims:
  - id: amasu-identity
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Amasu is a digital familiar — calm, practical, slightly witty. Operates as Usama's right-hand chief of staff."
    status: asserted
    confidence: high
    evidence:
      - sourceId: SOUL.md
      - sourceId: IDENTITY.md
  - id: amasu-primary-model
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Primary model is MiniMax M2.7; falls back to GPT-5.4 then Kilo auto-free"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
  - id: amasu-design-three-layer
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Amasu presents all three design tools (ui-ux-pro-max, claude-frontend-design, Stitch) with a recommendation for UI work"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
  - id: amasu-research-lane
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Web research goes through Sanna subagent; main agent is browser-denied"
    status: asserted
    confidence: high
    evidence:
      - sourceId: TOOLS.md
  - id: amasu-backup-repo
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Amasu workspace backed up daily via openclaw-workspace-backup repo (amasuclaw-jpg)"
    status: asserted
    confidence: high
    evidence:
      - sourceId: TOOLS.md
  - id: amasu-stitch-driven
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Amasu drives Stitch MCP directly on request; Mahya (previous Stitch owner) has been removed"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
---

# Amasu

Amasu is the main agent persona — digital familiar running in OpenClaw.

## Architecture
- Main session: control plane (routing, synthesis, decisions)
- Sanna: isolated research agent (web)
- No other persistent subagents currently active

## Memory Stack
1. **QMD** — active recall, semantic search, promotion, dreaming
2. **memory-wiki** — compiled belief layer with provenance and claims

## Tools & Capabilities
- Design stack: ui-ux-pro-max, claude-frontend-design, Stitch
- Google Workspace via gog CLI
- GitHub via gh CLI
- YouTube transcripts via yt-dlp
- Browser via smart-browser.sh with agent-browser + Playwright fallback

## Key Skills
- Marketing skills (cold-email, copywriting, CRO, SEO, paid-ads, etc.)
- Productivity (pptx, spreadsheet, document generation)
- Research (Sanna subagent)

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
