# BandSaaS MCP — Directory Listing Kit

Canonical, copy-paste source of truth for every MCP-directory submission
(Official Registry, Smithery, PulseMCP, Glama, MCP.so, Awesome-MCP-Servers,
Cursor Directory, Cline, etc). **Do not re-invent copy per directory — pull from
here.** Tool counts/version reflect the live v1.3.0 build; re-verify against the
live server after each deploy (§8).

**Positioning (ICP), in order — match the bandsaas.com landing page:**
1. **AI licensing / copyright first** — "License your music to AI. On your terms."
   The first artist platform with built-in AI licensing.
2. **Then** — and it comes with the entire artist platform (music, merch, tickets,
   fan subs, crowdfunding) run by your AI manager.
Lead every listing with #1. The business surface is the "…and it all comes with it" hook.

---

## 1. Identity

| Field | Value |
|---|---|
| Display name | **BandSaaS** |
| Server name (protocol `serverInfo.name`) | `bandsaas` |
| Registry name (`server.json`) | `io.github.jyswee/bandsaas` |
| Version | `1.3.0` |
| Remote endpoint (base) | `https://mcp.bandsaas.com` |
| Transport | Remote — HTTP + SSE (`GET /sse` to connect, `POST /messages` for JSON-RPC) |
| Health | `https://mcp.bandsaas.com/health` |
| Server card (discovery) | `https://mcp.bandsaas.com/.well-known/mcp/server-card.json` |
| Auth | **None required** (`authentication.required: false`) — keyless onboarding built in |
| Homepage | `https://bandsaas.com` |
| Listing repo (public) | `https://github.com/jyswee/bandsaas` |
| Source repo | `https://git.core.tyga.ai/tyga/bandsaas-remote-mcp` (private) |
| Category | Music / Creator Tools / Copyright / SaaS / E-commerce |
| Tags | `ai-licensing`, `copyright`, `a2a`, `music`, `musicians`, `creator-economy`, `saas`, `e-commerce`, `merch`, `ticketing`, `fan-subscriptions`, `crowdfunding` |
| License | Proprietary |

### Logos / assets (all verified 200)
- Icon (τAI): `https://prodmedia.tyga.host/public/tyga.cloud/landing/tyga.ai/tai-icon.svg`
- Logo (PNG): `https://prodmedia.tyga.host/public/tyga.cloud/landing/bandsaas.com/bandsaas_logo_default.png`
- Wordmark (SVG): `https://prodmedia.tyga.host/public/tyga.cloud/landing/bandsaas.com/bandsaas-black-words.svg`

### Demo videos (all verified 200 — animated `.gif` + `.mp4` + `.webm` + poster `.jpg`)
Base: `https://prodmedia.tyga.host/public/tyga.cloud/landing/bandsaas.com/demo/`
- **Hero (lead with this):** `cli-licensing` — register a track by ISRC + issue an AI licence.
- `cli-music`, `cli-merch`, `cli-events`, `cli-fans`, `cli-crowdfunding`, `cli-design`.
- Pattern per clip: inline `cli-<name>.gif` (autoplays in GitHub READMEs) linked to `cli-<name>.mp4` (full res). GitHub READMEs don't inline external `.mp4` but DO autoplay `.gif`, so embed the gif as a clickable thumbnail. GIFs generated from the landing `.mp4`s (ffmpeg two-pass palettegen, 12fps/720px, 220–354KB each) and uploaded to the same demo prefix.

---

## 2. One-liner (≤ 120 chars)

> License your music to AI on your terms — the first artist platform with built-in AI licensing. And it runs your whole band.

Alt (shorter, ≤ 80): `License your music to AI, on your terms — from your agent.`

---

## 3. Short description (≤ 300 chars, for card grids)

> AI companies are training on the world's music. BandSaaS is the first artist platform with built-in **AI licensing**: register every track by ISRC, issue per-use licences to AI agents, revoke them, and pull a provable access log of who accessed your work — and who was blocked — plus regulator-ready **compliance evidence** (EU AI Act, NIST AI RMF, SOC 2, GDPR). This MCP server gives your agent that copyright moat **plus the whole artist business** (music, merch, tickets, fans, crowdfunding) via 46 keyless tools. No API key needed — agents self-sign-up.

---

## 4. Long description

**License your music to AI. On your terms.** AI companies are training on the world's music. BandSaaS is the first artist platform with built-in **AI licensing**: an artist registers every recording by its ISRC to an agent-to-agent (A2A) copyright registry, issues per-use licences (read / summarise / reproduce) to the AI agents that want the work, revokes them at will, and gets a **provable, tamper-evident audit trail of exactly who accessed each track — and who was blocked.** Every upload is screened for originality and registered with A2A Infrastructure; AI companies need a licence key to access the music. Your copyright, enforced.

This remote MCP server exposes that moat to any MCP-capable agent through five tools — `bandsaas_licensing`, `bandsaas_register_track`, `bandsaas_issue_licence`, `bandsaas_revoke_licence`, `bandsaas_licensing_access_log` — so an agent can *legally* read or reproduce a track while the artist stays in control and gets paid. Five more read-only tools turn that audit trail into **regulator-ready compliance evidence** — `bandsaas_compliance` (snapshot), `bandsaas_compliance_posture`, `bandsaas_compliance_frameworks` (EU AI Act / NIST AI RMF / SOC 2 / Colorado SB24-205 / GDPR), `bandsaas_compliance_audit_events` (OCSF stream), `bandsaas_compliance_export` — the paperwork an AI company needs to prove its training data was licensed.

**…and it comes with the entire artist platform.** BandSaaS is a multi-tenant platform where musicians build a site and sell **music, merch, tickets, fan subscriptions and crowdfunding** — keeping ~95% of revenue via Stripe Connect. The server exposes that whole surface as **46 tools** (exact parity with the `bss` CLI's per-band agent surface, plus the AI-licensing and compliance suite), led by **`bandsaas_tai`**: a built-in AI band manager with full context of the artist's catalog, merch, events, fans and settings that advises ("which track should I release next?", "draft a tour announcement") and takes safe actions on the artist's behalf.

**Structured output.** Every JSON-returning tool declares an `outputSchema` and returns `structuredContent` on `tools/call`, so directory scanners and typed clients get machine-readable results, not just text.

**Keyless onboarding for agents.** No signup friction: a fresh agent starts with two tools — `bandsaas_get_started` and `bandsaas_signup` — and after self-signup the full 46-tool set unlocks in place (via `notifications/tools/list_changed`). Signup returns a scoped `bsk_` key; the agent works immediately for reads. **Writes stay gated** until the human owner completes a 7-day-free-trial card check ($0 today), so the abuse surface is zero. The agent never handles a tenant ID — it's derived from the key.

**Try it (no key, no install):** connect to `https://mcp.bandsaas.com/sse`, call `bandsaas_get_started`, then `bandsaas_signup` with a band name + email.

---

## 5. Tool inventory (46 — full CLI parity)

Naming: all tools are `bandsaas_*`. `R` = read-only, `W` = mutating.
Reads work the moment a key exists; writes are gated until the owner adds a card.
Every `R`/JSON tool declares an `outputSchema` and returns `structuredContent`.

**AI Licensing / A2A (copyright moat — the headline)** — `bandsaas_licensing` (R), `bandsaas_register_track` (W), `bandsaas_issue_licence` (W), `bandsaas_revoke_licence` (W), `bandsaas_licensing_access_log` (R)

**Compliance evidence (regulator-ready, all read-only)** — `bandsaas_compliance` (R), `bandsaas_compliance_posture` (R), `bandsaas_compliance_frameworks` (R), `bandsaas_compliance_audit_events` (R), `bandsaas_compliance_export` (R)

**Flagship**
- `bandsaas_tai` (W) — AI band manager: advise + take safe actions in plain English. Best first tool for open-ended tasks.

**Keyless onboarding (shown to unauthenticated agents)**
- `bandsaas_get_started` (R) — how the keyless flow works.
- `bandsaas_signup` (W) — self-provision a band; returns a working `bsk_` key.

**Music** — `bandsaas_tracks` (R), `bandsaas_track` (R), `bandsaas_create_track` (W), `bandsaas_update_track` (W), `bandsaas_delete_track` (W), `bandsaas_upload_track_images` (W), `bandsaas_albums` (R), `bandsaas_album` (R), `bandsaas_create_album` (W), `bandsaas_update_album` (W), `bandsaas_delete_album` (W)

**Content** — `bandsaas_posts` (R), `bandsaas_create_post` (W), `bandsaas_update_post` (W), `bandsaas_delete_post` (W)

**Events / ticketing** — `bandsaas_events` (R), `bandsaas_create_event` (W), `bandsaas_delete_event` (W)

**Commerce / merch** — `bandsaas_orders` (R), `bandsaas_order` (R), `bandsaas_merch` (R), `bandsaas_create_merch` (W), `bandsaas_delete_merch` (W), `bandsaas_merch_orders` (R), `bandsaas_fulfill_merch_order` (W)

**Fans / crowdfunding** — `bandsaas_fan_tiers` (R), `bandsaas_subscribers` (R), `bandsaas_campaigns` (R)

**Admin / settings** — `bandsaas_team` (R), `bandsaas_settings` (R), `bandsaas_update_settings` (W), `bandsaas_analytics` (R), `bandsaas_keys` (R), `bandsaas_create_key` (W), `bandsaas_revoke_key` (W)

---

## 6. Connection config snippets

**Remote (recommended) — Claude Code / Cursor / any HTTP+SSE client**
```json
{
  "mcpServers": {
    "bandsaas": {
      "url": "https://mcp.bandsaas.com/sse"
    }
  }
}
```

**With a key (after signup / for an existing band)** — pass the `bsk_` key as a bearer token if the client supports headers:
```json
{
  "mcpServers": {
    "bandsaas": {
      "url": "https://mcp.bandsaas.com/sse",
      "headers": { "Authorization": "Bearer bsk_yourband_..." }
    }
  }
}
```

---

## 7. Directory field cheat-sheet

- **Primary use case** — AI licensing / copyright control for musicians (then: creator-economy / music-business automation).
- **Requires auth?** No — keyless. (Say "no API key required; optional bsk_ bearer token for an existing band.")
- **Hosting** — Remote, hosted by BandSaaS (not a local/stdio server).
- **Maintainer** — Joe Wee, BandSaaS (GitHub `jyswee`).
- **Contact / support** — via https://bandsaas.com.

---

## 8. Verification checklist (run before each submission)

```bash
curl -s https://mcp.bandsaas.com/health           # {"status":"ok","tools":46,"version":"1.3.0"}
curl -s https://mcp.bandsaas.com/.well-known/mcp/server-card.json | python3 -c \
  "import sys,json;d=json.load(sys.stdin);ts=d['tools'];print(d['serverInfo'],'auth=',d['authentication']['required'],'tools=',len(ts),'withOutputSchema=',sum(1 for t in ts if t.get('outputSchema')))"
```
Confirm: name `bandsaas`, `auth=False`, `tools=46`, `withOutputSchema=46`. If any listing renders auth as *required*, fix the submission — keyless is the whole hook.
