# Tripet AI Plugin Marketplace

Official plugin marketplace for **Tripet AI (`https://www.tripet.top`)** — connect your AI coding/creative agent (**Codex**, **Claude Code**, **Antigravity**, **Cursor**, **Gemini CLI**, **OpenClaw**) directly to Tripet Infinite Canvas, dual-rail multi-model image/video/audio generation, and browser-native 3D-BOX + SlashFX 3D previsualization.

## Install in Codex CLI

```bash
codex plugin marketplace add https://github.com/why242136-byte/tripet-marketplace.git --ref main
codex plugin add tripet@tripet
codex mcp login tripet
```

## Connect from Other Clients (Streamable HTTP Remote MCP)

Endpoint: `https://mcp.tripet.top/mcp` (OAuth 2.1 + PKCE, or Scoped PAT from `https://www.tripet.top/project-center/plugin`)

- **Claude Code**:
  ```bash
  claude mcp add --transport http tripet https://mcp.tripet.top/mcp
  ```
- **Cursor / Antigravity / Gemini CLI / OpenClaw**:
  See exact one-click copy configs at `https://www.tripet.top/project-center/plugin`.

## Included Workflow Skills

| Skill | Purpose |
| :--- | :--- |
| `tripet-use` | General canvas creation, quote-before-spend media generation, job tracking & local asset upload |
| `tripet-storyboard-ad` | End-to-end ad / short-drama multi-shot storyboard & canvas assembly |
| `tripet-3dbox-previs` | Zero-install browser WebGL 3D-BOX camera previsualization & SlashFX 3D sword VFX |
| `tripet-to-treatment` | Organize canvas scripts, frames, videos, and audio into a structured director's treatment |

## Security & Privacy

- All user accounts, credits, encrypted canvases, and proprietary director models remain strictly on Tripet servers.
- Every external Agent grant supports per-call, daily, and total credit budget caps, scope restrictions, and instant one-click revocation.
- This public repository contains **only** plugin manifests and thin workflow instructions — zero secrets and zero proprietary prompts.
