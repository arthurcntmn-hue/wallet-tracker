# VenaLabs - Multi-chain Wallet Activity Tracker

A factual, multi-chain wallet activity tracker. You paste one or more wallet
addresses and the app fetches real on-chain activity across many chains. It
**never invents data**: any metric that cannot be fetched is shown as `N/A`,
and every (wallet, chain) result carries an explicit status.

## Core principle

No fabricated volumes, transactions, scores or estimates. When a value is not
available, the UI shows `N/A`. When an integration is missing it says
`Integration not implemented yet`. Mock data exists only for UI testing, is
off by default, and triggers a loud red banner when enabled.

## Supported chains and data sources

| Chain | Family | Data source | Key required |
| --- | --- | --- | --- |
| Ethereum, Arbitrum, Base, Optimism, Polygon, Ink, HyperEVM | EVM | Etherscan V2 multichain API (one key, `chainid` param) | `ETHERSCAN_API_KEY` |
| Hyperliquid HyperCore | EVM address | Hyperliquid Info API (public) | none |
| Solana | Solana | Helius RPC | `HELIUS_API_KEY` |
| XRPL | XRPL | XRPL public cluster JSON-RPC | none |
| Stellar | Stellar | Horizon API (public) | none |

USD pricing for EVM native volume/gas uses CoinGecko (public). If a price is
unavailable, USD fields stay `N/A` and native figures are shown instead.

Why this stack: Etherscan V2 unifies 60+ EVM chains behind a single key and a
`chainid` parameter, which is the most reliable, lowest-friction way to cover
all the priority EVM chains at once. The non-EVM public APIs need no signup.

## Statuses

- `available` data fetched successfully
- `partial` some fields fetched, others unavailable (e.g. USD pricing, or a result cap was hit)
- `api_key_missing` adapter exists but its key is not set
- `not_implemented` adapter not wired for this chain yet
- `not_applicable` the address family does not exist on this chain
- `error` the upstream call failed

## Architecture

```
app/
  api/activity/route.ts     server-side endpoint: runs adapters, aggregates
  page.tsx                  Overview
  chains/ dapps/ timeline/ transactions/ settings/
lib/
  chains/
    types.ts                ChainAdapter interface + emptyActivity()
    registry.ts             chain configs + adapter map
    evm/client.ts           shared Etherscan V2 client
    evm/*.ts                thin per-chain EVM adapters
    hypercore/ solana/ xrpl/ stellar/
  address.ts                address family detection
  aggregate.ts              multi-wallet aggregation
  labels.ts                 known-contract registry (exact match only)
  format.ts time.ts env.ts mock.ts
hooks/use-activity.tsx      client state + calls /api/activity
components/                 UI (layout, charts, tables)
types/index.ts              domain types
```

Fetching runs **only on the server** inside the route handler. API keys are
read from environment variables and never reach the browser.

## Local development

```bash
npm install --legacy-peer-deps   # React 19 + recharts peer deps
cp .env.example .env.local       # then fill in your keys
npm run dev
```

Open http://localhost:3000, paste wallet addresses, hit Analyze.

## Deploy on Vercel

Important: the app must sit at the **repository root** (so `package.json` and
`app/` are at the top level). If you upload a folder that nests the project one
level down, either move the files up or set the Vercel **Root Directory** to
that subfolder. Otherwise the build produces a 404.

1. Push this project to a GitHub repo (files at the root).
2. Import the repo in Vercel, framework preset Next.js, Root Directory `./`.
3. Add the environment variables from `.env.example`.
4. Deploy.

## Adding a new chain

1. Create `lib/chains/<family>/<chain>.ts` exporting a `ChainAdapter`.
2. For an EVM chain, add it to `EVM_CONFIG` in `lib/chains/evm/client.ts` and
   add a one-line adapter that calls `fetchEvmActivity`.
3. Register it in `CHAIN_CONFIGS` and `ADAPTERS` in `lib/chains/registry.ts`.
4. Return real data with a correct status, and `null` for anything you cannot
   fetch. Do not fill gaps with estimates.

## Notes and limits

- Etherscan free tier is rate-limited (about 5 req/s). Many wallets across many
  EVM chains in parallel can hit the limit; failed calls surface as `error`.
- EVM transaction listing is capped per request; when the cap is hit the chain
  is reported as `partial`.
- Per-token USD volume is not computed (kept `N/A`); only native-token volume is
  priced where a feed exists.
- Solana, XRPL and Stellar adapters return counts, timing and (where available)
  native figures; richer volume/USD breakdowns are intentionally left `N/A`
  rather than estimated.
