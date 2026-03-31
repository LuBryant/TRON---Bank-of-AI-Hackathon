# TRON Whale Radar

TRON Whale Radar is an AI-style on-chain data agent for the `TRON × Bank of AI Hackathon`. It monitors whale-sized USDT and TRX transfers, summarizes wallet behavior, and protects premium deep dives with an x402-compatible paywall.

## Why this project fits the hackathon

- Uses the TRON ecosystem as the primary data layer through TronGrid and TRONSCAN.
- Integrates Bank of AI's `x402 Payment Protocol` concept on the premium endpoint.
- Ships as a public web app plus JSON API, which matches the judging emphasis on runnable demos.
- Keeps the scope compact enough for a solo 2-3 day build while still telling a strong "AI Agent that can sell insight" story.

## Features

- Free overview for any TRON wallet:
  - 24h and 7d flow summaries
  - whale transfer alerts
  - behavior tags and wallet profile classification
  - recent transfer timeline
- Hot wallet feed:
  - TRONSCAN market pulse
  - top sender / top receiver shortlist
- Premium deep dive:
  - richer wallet narrative
  - operational hypotheses
  - action-oriented watchpoints
  - x402-style paywall challenge before access
- Offline-safe fallback:
  - when live APIs fail, the app falls back to sample data so the demo still works

## API surface

- `GET /api/health`
- `GET /api/free/hot-wallets`
- `GET /api/free/overview?address=...`
- `GET /api/premium/deep-dive?address=...`
- `GET /agent-card.json`

## Quick start

1. Copy `.env.example` to `.env`.
2. Start the app:

```powershell
node src/server.js
```

3. Open `http://localhost:3000`.

If you want hot data instead of fallback-only behavior in restrictive environments, set `TRONGRID_API_KEY`.

## x402 integration modes

The current Bank of AI seller quick start is documented with Python/FastAPI, but this project implements the paywall at the HTTP protocol layer in Node so the demo remains lightweight.

### Demo mode

Default:

```env
X402_MODE=demo
```

Behavior:

- premium endpoint returns an HTTP `402` challenge first
- the frontend can simulate the purchase by sending `X-Demo-Payment`
- perfect for hackathon demos and screen recordings

### Facilitator mode

Configure:

```env
X402_MODE=facilitator
X402_FACILITATOR_URL=https://your-facilitator.example
X402_PAY_TO=YOUR_TRON_RECEIVER
```

Behavior:

- premium endpoint expects an `X-PAYMENT` header from an x402-capable client
- the server forwards the payment payload to the configured facilitator for `verify` and `settle`
- if verification succeeds, premium insight is returned

Important note:

- this repository includes the server-side verification hooks
- buyer-side wallet signing is intentionally not embedded in the browser app, because hackathon demos are faster and safer with demo mode unless you already have a working x402-capable client

## Optional LLM layer

If `LLM_API_KEY` is not set, the app uses deterministic template generation for the wallet narratives.

If you do set an OpenAI-compatible endpoint, the app will attempt to enhance:

- `headline`
- `summary`
- premium `narrative`
- premium `hypotheses`

## Optional 8004 registration

This project includes a helper at [register-8004.mjs](/d:/0-Document/University/PKU/Phd/Society/Blockchain/2026/TRON%20%C3%97%20Bank%20of%20AI%20Hackathon/scripts/register-8004.mjs) that follows the TypeScript SDK flow from the Bank of AI 8004 docs.

To use it:

1. Install the SDK:

```powershell
npm.cmd install @bankofai/8004-sdk
```

2. Set:

- `PUBLIC_BASE_URL`
- `BOAI_8004_PRIVATE_KEY`
- optionally `BOAI_8004_RPC_URL`

3. Run:

```powershell
node scripts/register-8004.mjs
```

The script writes a registration draft JSON and shows the final `agent.register(...)` call you can run after hosting that file publicly.

## Tests

Run the built-in Node tests:

```powershell
node tests/analysis.test.js
node tests/x402.test.js
```

## Deployment notes

- The app is dependency-free at runtime.
- Any static host + Node server combo works.
- For hackathon submission, expose:
  - the home page
  - `/api/free/overview`
  - `/api/premium/deep-dive`
  - a short demo video showing the `402 -> unlock -> premium report` flow

## References

- Hackathon brief: [TRON_BankOfAI_Hackathon.md](/d:/0-Document/University/PKU/Phd/Society/Blockchain/2026/TRON%20%C3%97%20Bank%20of%20AI%20Hackathon/TRON_BankOfAI_Hackathon.md)
- Bank of AI docs: https://docs.bankofai.io/zh-Hans/
- x402 seller quick start: https://docs.bankofai.io/zh-Hans/x402/getting-started/quickstart-for-sellers/
- 8004 configure agents: https://docs.bankofai.io/8004/Usage/ConfigureAgents/
- 8004 registration: https://docs.bankofai.io/8004/Usage/RegistrationHTTP/
- TRON developer docs: https://developers.tron.network/docs/get-trc20-transaction-history
- TRONSCAN API docs: https://docs.tronscan.org/api-endpoints/transactions-and-transfers
