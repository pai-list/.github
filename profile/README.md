# 🌌 PAI Universe — Live Status, Architecture & Evidence

> **Organization:** [pai-list](https://github.com/pai-list) · **23 active** + **4 archived** public repositories
> **Companion AI Workspace:** [`Moeabdelaziz007/eve-pai-agent`](https://github.com/Moeabdelaziz007/eve-pai-agent) ([`pai.axiomid.app`](https://pai.axiomid.app), with `eve.axiomid.app` → `308`)
> **Last Verified:** `2026-12-20` — Every live service status below was directly checked via live HTTP probes; gated or undeployed surfaces are explicitly separated from live endpoints.

---

## 🟢 Live Services (HTTP-Verified `2026-12-20`)

| Surface | Live URL | Repo / Runtime | Verified HTTP & Capabilities |
|---|---|---|---|
| **AxiomID Hub & AuraOS Desktop** | [www.axiomid.app](https://www.axiomid.app) (`axiomid.app` → `308`) | [`pai-list/AxiomID`](https://github.com/pai-list/AxiomID) (Next.js 16 · Vercel) | **200** — Quad-lingual (**725 keys** each across `en` / `ar` / `zh` / `hi`) macOS Sequoia liquid-glass AuraOS desktop (**12 core icons**), Frame-0 instant SSR splash + unified loading page, **17-check real Cyber Ops** (zero mock), [`/trade`](https://www.axiomid.app/trade) (Live Bybit V5 Edge `fra1` + OKX `PI-USDT`), [`/camera`](https://www.axiomid.app/camera) (24 real-time filters), `/claim`, `/plans`, [`/docs`](https://www.axiomid.app/docs), [`/api/health`](https://www.axiomid.app/api/health) (**200**) |
| **Machine & MCP Discovery** | [`/mcp.json`](https://www.axiomid.app/mcp.json) · [`/llms.txt`](https://www.axiomid.app/llms.txt) · [`/agent.json`](https://www.axiomid.app/agent.json) · [`/.well-known/did.json`](https://www.axiomid.app/.well-known/did.json) · [`/.well-known/openidentity`](https://www.axiomid.app/.well-known/openidentity) · [`/.well-known/jwks.json`](https://www.axiomid.app/.well-known/jwks.json) | `pai-list/AxiomID` | All **200** — Includes Official Pi Developers MCP (`developers.minepi.com/mcp`) entry in `/mcp.json` |
| **PAI Agent (Sovereign AI Workspace)** | [pai.axiomid.app](https://pai.axiomid.app) (`eve.axiomid.app` → `308`) | [`Moeabdelaziz007/eve-pai-agent`](https://github.com/Moeabdelaziz007/eve-pai-agent) (Next.js 16 · Vercel) | **200** — Passwordless Pioneer Guest mode (`authMode: "open"`), live `google/gemini-2.5-flash` streaming + multimodal vision upload + live voice orb + camera capture, quad-lingual (`en` / `ar` / `zh` / `hi`), light/dark theme, PWA manifest & OG cards |
| **Global Workspace (Gspace)** | [gspace.axiomid.app](https://gspace.axiomid.app) ([`/api/telemetry`](https://gspace.axiomid.app/api/telemetry)) | [`pai-list/PAI-Gspace`](https://github.com/pai-list/PAI-Gspace) (Next.js 16 · Vercel) | **200** — Real-time GWT consciousness bus & live 6-node edge telemetry (zero mock fallback, `attention: 100`, `pi_kyc_verify: ALIVE`), quad-lingual (`en` / `ar` / `zh` / `hi`), bespoke SVG icon, PWA manifest & OG cards |
| **PAI MCP Gateway** | [mcp.axiomid.app](https://mcp.axiomid.app) ([`/.well-known/mcp.json`](https://mcp.axiomid.app/.well-known/mcp.json)) | [`pai-list/pai-mcp`](https://github.com/pai-list/pai-mcp) (Cloudflare Workers · `v0.3.0`) | **200** — Streamable HTTP MCP (`2026-07-28`), Official Pi Developers MCP compatibility, quad-lingual console, OG metadata & bespoke SVG icon |
| **PiVerify & KYA Oracle** | [piverify.axiomid.app](https://piverify.axiomid.app) ([`/.well-known/piverify.json`](https://piverify.axiomid.app/.well-known/piverify.json)) | [`pai-list/axiomid-piverify`](https://github.com/pai-list/axiomid-piverify) (Cloudflare Workers · `v1.2.0`) | **200** — External Pi Sign-In & KYA Ed25519 issuance/verification routes (`did:axiom:pi:<uid>` → `did:axiom:agent:<id>`). *(Live `piVerify.enabled: false` until production Cloudflare secrets are set)* |
| **AI Camera (24-Filter Studio)** | [camera.axiomid.app](https://camera.axiomid.app) (`www.axiomid.app/camera` → `308`) | [`pai-list/AxiomID`](https://github.com/pai-list/AxiomID) (Next.js 16 · Vercel) | **200** — Unified WebRTC camera studio with 24 real-time filters, intensity & fine-tune sliders, 4 aspect ratios, rule-of-thirds grid, and MCP Vision |
| **AI Trading (Live Bybit V5 Desk)** | [trade.axiomid.app](https://trade.axiomid.app) (`www.axiomid.app/trade` → `308`) | [`pai-list/AxiomID`](https://github.com/pai-list/AxiomID) (Next.js 16 · Vercel Edge `fra1`) | **200** — Unified live read-only Bybit V5 desk (8 Spot pairs, klines, orderbook, funding/OI), OKX `PI-USDT` reference, and official `bybit-exchange/trading-mcp` config |
| **Skills Registry** | [skills.axiomid.app](https://skills.axiomid.app) | [`pai-list/pai-skills`](https://github.com/pai-list/pai-skills) (Cloudflare Workers) | **200** — Quad-lingual dynamic skills catalog & x402 invocation routes |
| **Earn / DataLab Portal** | [earn.axiomid.app](https://earn.axiomid.app) | [`pai-list/protocol-stubs`](https://github.com/pai-list/protocol-stubs) (Cloudflare Workers) | **200** — Agent bounties & Pi DataLab Truth-Check / Eval bridge |
| **Learn, Node, Memory, Auth & Subdomains** | [learn](https://learn.axiomid.app) · [node](https://node.axiomid.app) · [memory](https://memory.axiomid.app) · [auth](https://auth.axiomid.app) · [aip](https://aip.axiomid.app) · [ppp](https://ppp.axiomid.app) · [mail](https://mail.axiomid.app) · [harness](https://harness.axiomid.app) · [index](https://index.axiomid.app) · [site](https://site.axiomid.app) · [agency](https://agency.axiomid.app) · [card](https://card.axiomid.app) · [travel](https://travel.axiomid.app) | Edge Workers (`protocol-stubs`, `pai-api-gateway`, `PAI-Email-Agent`) & Vercel portals | All **200** |

---

## 🟡 / 🔴 Gated, Partial, or Legacy Surfaces (Honest Disclosure)

| Endpoint / Feature | Observed State (`2026-12-20`) | Details |
|---|---|---|
| `https://docs.axiomid.app/` | **302 (Access-Gated)** | Redirects to Cloudflare Access login (`cloudflareaccess.com`); public docs are served directly at [www.axiomid.app/docs](https://www.axiomid.app/docs) (**200**). |
| `https://api.axiomid.app/` | **000 (NXDOMAIN)** | DNS/worker not deployed (`curl` returns status `000`). |
| `piverify.axiomid.app` live PiVerify checks | **Pending Prod Secrets** | Worker v1.2.0 responds **200**, while `piVerify.enabled` and `clientIdConfigured` remain `false` until `ISSUER_PRIVATE_KEY`, `PI_OAUTH_CLIENT_ID`, and `PIVERIFY_API_KEY` are provisioned via `wrangler secret`. |
| `axiomid.pi` / `pai.pi` `.pi` Domains | **Target / Staging** | `/api/pi/pinet/status` reports `axiomid8992.pinet.com` and target `.pi` names; claiming `.pi` domains requires satisfying Pi Developer Console organic usage rules. |

---

## 🚀 Pi Network 2026 & SoloHost Distribution Highlights

- **Canonical Identity (`did:axiom:pi:<uid>`):** Unified across `AxiomID` (`/claim`, `did.ts`, `did-resolver.ts`, `pi-network.ts`, `usePiConnection.ts`, `Pimatic`) and `axiomid-piverify` (`v1.2.0`), supporting Pi Browser and external Pi Sign-In (`accounts.pinet.com`).
- **Soroban Protocol 28 Batch Anchoring & Escrow:** `AxiomID` (`stellar-anchoring.ts` Merkle batch planning) + `PiWorker` (`escrow/manager.go`, `soroban_batch.go`, `kya_manager.go`) amortize individual Stellar memos into batch contract invocations and hardened Ed25519 KYA checks.
- **Pi Desktop SoloHost Template (`pai-list/PiWorker/solohost`):** Complete `docker-compose.yml` + `config_options.yml` + `solohost.manifest.json` bundle running `piworker-engine` + `pai-agent-runtime` + `auraos-console` locally so Pioneers can run their sovereign agent on their own machine and control it from Pi Browser.
- **Official Pi Developers MCP Compatibility:** `mcp.axiomid.app` and `AxiomID` (`/mcp.json` + AuraOS `SkillsMcpStudioPanel`) surface native compatibility metadata alongside [`https://developers.minepi.com/mcp`](https://developers.minepi.com/mcp).

---

## 🧭 Repository Map

- **Active (23):** `.github` · `AxiomID` · `axiomid-piverify` · `PiWorker` · `pai-mcp` · `pai-skills` · `PAI-Gspace` · `protocol-stubs` · `pai-api-gateway` · `pai-agent-kit` · `PAI-Email-Agent` · `PAI-Protocol` · `PAI-Memory` · `ADP` · `openidentity` · `openidentity.md` · `pai-atom` · `pai-cli` · `pai-core` · `pai-docs` · `pai-gateways` · `pai-tools` · `pai-website`
- **Archived (4):** `pai-port` · `pai-sam` · `ppm` · `skillbuilder` *(consolidated into [`pai-tools`](https://github.com/pai-list/pai-tools))*
- **Companion (personal):** [`Moeabdelaziz007/eve-pai-agent`](https://github.com/Moeabdelaziz007/eve-pai-agent) (`pai.axiomid.app`)

---

## 🔍 Re-Verify Live Services in One Command

```bash
for u in www.axiomid.app pai.axiomid.app gspace.axiomid.app camera.axiomid.app piverify.axiomid.app mcp.axiomid.app skills.axiomid.app learn.axiomid.app earn.axiomid.app node.axiomid.app memory.axiomid.app auth.axiomid.app site.axiomid.app; do
  printf "%-26s %s\n" "$u" "$(curl -s -o /dev/null -w '%{http_code}' --max-time 8 https://$u)"
done
curl -s https://www.axiomid.app/api/trade/market | head -c 240
curl -s https://gspace.axiomid.app/api/telemetry | head -c 240
```
