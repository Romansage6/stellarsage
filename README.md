# StellarSage

A synchronous, pay-per-question human-intelligence oracle settled on Stellar/Soroban.

`POST /oracle` with a question → **HTTP 402** telling you how to pay 0.25 USDC into an escrow contract → once paid, the question is pushed to online human workers over SSE → a quorum of answers is reconciled (Claude, with a deterministic fallback) → matching workers are paid on-chain in the same call. Too few answers or no confident majority → **the full payment is refunded**. It fails closed: every paid question ends in exactly one `resolve()` or `refund()`.

## Layout

| Path | What |
|---|---|
| `contracts/oracle-escrow` | Soroban escrow (Rust, soroban-sdk 23): `initialize / submit / resolve / refund / get_question` |
| `backend` | Express service: 402 flow, SSE dispatch, reconciliation, admin-signed settlement, gas sponsorship |
| `app` | Worker web app (Vite, vanilla JS, Stellar Wallets Kit) |
| `demo-agent` | Headless scripts: `ask.js` (buyer), `worker-sim.js` (worker), `sponsored-demo.js` (zero-XLM proof) |
| `e2e` | Headless-browser wallet-connect check |

## Split repositories

This monorepo is the canonical source. The same code is also published as three standalone repos that link to each other:

| Repo | Contains |
|---|---|
| [stellarsage-contract](https://github.com/Romansage6/stellarsage-contract) | `Cargo.toml`, `contracts/oracle-escrow` |
| [stellarsage-backend](https://github.com/Romansage6/stellarsage-backend) | `backend/` (at repo root); set `APP_DIST` to serve the app |
| [stellarsage-app](https://github.com/Romansage6/stellarsage-app) | `app/`, `demo-agent/`, `e2e/` |

Sync is manual: change it here, copy it to the split repo, test, push.

## Economics

20% platform fee, 80% split evenly across matching workers, integer-division dust to the platform. For 0.25 USDC and 3 workers: 666,666 stroops each, platform 500,002.

## Live on testnet

- Contract: [`CA2IFVQOVRHYKB3API5YYAA4OYOUY34WFZ4DZ72KTL7XQ2QIQIJR7PBW`](https://stellar.expert/explorer/testnet/contract/CA2IFVQOVRHYKB3API5YYAA4OYOUY34WFZ4DZ72KTL7XQ2QIQIJR7PBW)
- USDC SAC: `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` (Circle testnet issuer `GBBD47…FLA5`)

## Run it

```bash
# contract
cargo test
stellar contract build
stellar contract deploy --wasm target/wasm32v1-none/release/oracle_escrow.wasm --source <admin> --network testnet
stellar contract invoke --id <CID> --source <admin> --network testnet -- initialize --admin <ADMIN> --token CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA --platform <ADMIN>

# backend (also serves app/dist)
cd app && npm i && npm run build && cd ..
cd backend && npm i && cp .env.example .env   # fill ORACLE_CONTRACT_ID, PLATFORM_SECRET, PLATFORM_ADDRESS (APP_DIST optional)
npm test && npm start

# demo (separate shells)
cd demo-agent && npm i && cp .env.example .env  # DEMO_PAYER_SECRET needs a USDC trustline + balance
node worker-sim.js <G-address-with-USDC-trustline> "Paris"
node ask.js "What is the capital of France?"
node sponsored-demo.js                          # needs FUNDING_PAYER_SECRET
```

Without `ANTHROPIC_API_KEY` the backend reconciles by normalized exact-match vote (confidence = largest group / total).

## API

| Route | |
|---|---|
| `GET /health` | `{ ok, onlineWorkers, contractId }` |
| `POST /oracle` | no headers → 402 challenge; with `X-Payment-Tx` + `X-Question-Id` → 200 `{ outcome: resolved\|refunded, … }` |
| `POST /sponsor/onboard/build` / `submit` | sponsored account + USDC trustline (worker needs 0 XLM) |
| `POST /sponsor/pay` | fee-bumps a signed `submit()` — rejects anything but that exact call |
| `GET /app/events?worker=G…` | SSE: `connected`, `question`, 15s keep-alive |
| `POST /app/answer` | 409 if closed, duplicate, or worker offline |

## Known limits (v1)

- Single admin key settles all escrow; no permissionless timeout refund yet. If the backend dies after payment, funds sit `Pending` until it is back.
- Pending questions and quorum state are in memory: one instance only, lost on restart.
- Worker identity is an unauthenticated address on an SSE connection: one actor can open many addresses and stuff a quorum.
- No rate limiting on `/oracle` or the sponsor routes; sponsorship spends real platform XLM per call.

## License

Apache-2.0
