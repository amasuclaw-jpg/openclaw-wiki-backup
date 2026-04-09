---
id: concept.design-stack
pageType: concept
updatedAt: 2026-04-09T07:45:00.000Z
sourceIds: []
title: Design Stack
type: concept
claims:
  - id: design-stack-three-tools
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Amasu has three design tools: ui-ux-pro-max (systematic), claude-frontend-design (creative), Stitch (fast prototyping)"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
  - id: design-default-ui-ux-pro-max
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Default recommendation: ui-ux-pro-max for systematic work; Stitch for speed; claude-frontend-design for distinctive creative direction"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
  - id: stitch-mcp-access
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Stitch accessed via OpenClaw acpx MCP bridge; Amasu drives Stitch directly on request"
    status: asserted
    confidence: high
    evidence:
      - sourceId: TOOLS.md
  - id: stitch-watchdog-deployed
    updatedAt: 2026-04-09T07:45:00.000Z
    text: "Stitch watchdog deployed (systemd timer) — kills runaway bun processes every 2 hours"
    status: asserted
    confidence: high
    evidence:
      - sourceId: MEMORY.md
      - sourceId: TOOLS.md
---

# Design Stack

## Three Tools

| Tool | What it does | When to use |
|------|-------------|-------------|
| **ui-ux-pro-max** | Systematic design intelligence — rule-based, transparent reasoning, design system persistence | Systematic work, design audits, control and transparency matter |
| **claude-frontend-design** | Creative direction — bold aesthetic choices, distinctive typography | Memorable look, distinctive creative direction |
| **Stitch** | Generative design-to-code — AI generates UI directly from prompt, outputs HTML | Fast prototyping, HTML output needed quickly |

## Workflow (from protocols/stitch-design-workflow.md)
1. Prompt enhancement — optionally refine the brief
2. Design system synthesis — generate `.stitch/DESIGN.md`
3. Screen generation — produce high-fidelity UI screens

## Stitch Integration
- MCP server: `stitch` via acpx plugin
- CLI shim: `~/.openclaw/workspace/.tools/bin/stitch-mcp`
- Runtime: Bun (required)
- Watchdog: systemd user timer fires every 2hr, kills bun processes >5min old

## Design System
Stitch auto-generates a design system with each screen. Full design MD included in tool response `outputComponents[].designSystem.designSystem.theme.designMd`.

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
