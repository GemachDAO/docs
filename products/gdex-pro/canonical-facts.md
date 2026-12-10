# GDEX Pro — Canonical Facts

> Single source of truth for public product claims across docs, agents, and affiliate/SEO pages.
>
> Product: https://gdex.pro  
> Parent: https://gemach.io (Gemach DAO)  
> Docs: https://docs.gemach.io/gemach-dao  
> Agent skill: https://github.com/GemachDAO/gdex-skill  

## What it is

- **Type:** Multi-chain trading terminal and swap aggregator. Not a single-chain DEX.
- **Custody:** GDEX uses **custodial trading wallets** associated with the user's account. Deposits and trades use those wallets; connecting an external wallet to sign in does not keep trading funds in that wallet (gdex.pro landing FAQ, `src/components/Landing/FAQ.tsx`). Never describe GDEX Pro as self-custodial or non-custodial.
- **Builder:** GemachDAO / Gemach ecosystem ("GDEX by Gemach").
- **Access:** Browser on desktop and mobile. No mandatory app download. Basic GDEX Pro trading does **not** require holding GMAC.
- **Auth:** Sign in with Google, or connect an existing wallet (EVM / Solana / Sui). Web3Auth is no longer used (`src/components/ModalBlockchainWallet.tsx`).
- **Agents:** Open-source `GemachDAO/gdex-skill` plus an MCP server. Agent execution uses server-side managed wallets after control-wallet sign-in. API base: `https://trade-api.gemach.io/v1`.

## Chains

**Active in the gdex.pro UI (as of 2026-12-10, UI `e1575811`):** 7 spot networks + HyperLiquid for perps and outcomes.

| Chain | Notes |
| --- | --- |
| Solana | Spot, Trenches, copy trading, Unified USDC |
| Ethereum | Spot, Unified USDC |
| Base | Spot, Content and Creator Coins, Unified USDC |
| BNB Smart Chain | Spot, Unified USDC |
| Arbitrum One | Spot, Unified USDC; HyperLiquid deposit path |
| Optimism | Spot, Unified USDC |
| Robinhood Chain | Spot. Not in Unified USDC (its stablecoin is USDG) |

**Perps / Outcomes:** HyperLiquid (USDC collateral; deposit path on Arbitrum).

**Retired in the UI:** Sonic, Fraxtal, Sui, Nibiru, Berachain (`retired: true` in `src/config/config.ts`).
New purchases and deposits are disabled; users can still sell existing tokens and withdraw. Do not
advertise these as supported networks. The back-end `supportedChainIds` and the SDK may still list
them; the UI is what users can reach.

**Regional availability:** HyperLiquid trading (perps, its spot swap, HL copy trading, perp agents) is
view-only in Utah. Outcome trading is view-only in Utah and Vietnam (`src/hooks/useGeoCountry.ts`).

> The SDK's `chains.ts` additionally defines Avalanche, Blast, Linea, Polygon, Scroll and zkSync
> Era. These are **not** in the back-end's supported list, so do not advertise them.

## Core features

- Spot trading with DEX routing
- Unified USDC: one USDC balance across Ethereum, Optimism, BNB Smart Chain, Base, Arbitrum and Solana; trades can be funded with USDC from another network, with automatic gas top-up, after an on-screen review
- Add funds sheet (crypto transfer, bridge from another chain, move GDEX funds, card / bank via Meld) and an Activity Center for deposits, bridges, funding steps and pending orders
- HyperLiquid perpetual futures (TP/SL, editable on open positions). Max leverage is per market: **40x** on core HyperLiquid (BTC);
  50x exists only on builder-DEX FX pairs. Do not write "up to 50x" next to BTC or crypto perps.
- Copy trading (Solana wallets, plus HyperLiquid copy trading), including mirroring up to **6 AI agent wallets**
- Cross-chain bridge
- Discovery, Portfolio, Trenches (memecoin board), Bubble Maps
- XStocks (tokenized stock markets)
- Content and Creator Coins (Zora markets on Base)
- Trading Agents — the Agent Risk Terminal: perp and outcome agents, live; pumpfun agents
  marked coming soon in the UI. Up to 5 agents, Conservative / Balanced / Aggressive presets
- Outcomes (Hyperliquid prediction / event markets)
- Fiat on-ramp: card and bank purchases continue to **Meld** (named in the live UI), which shows fees, limits and delivery time
- Agent Skills + MCP: 33 skills (29 trading/platform/UI + 4 risk & market data: `gdex-hl-market-risk`,
  `gdex-hl-anomaly`, `gdex-token-risk`, `gvault`); **117 MCP tools** = **109 execution + 8 documentation**
  (counted from `mcp-server/src/tools/*.ts` plus the 8 documentation tools in `mcp-server/src/index.ts`)

## Fees and KYC

- **Token trades:** fees depend on the route and market. The quote and fee details are shown in the trade panel before submitting. The previously published figure was approximately **1%** per on-chain swap (founder-confirmed); gdex.pro itself no longer states a single rate, so quote the in-app figure when precision matters.
- **USDC bridge / Move USDC:** the estimate shows the provider fee and any gas top-up before confirming. Receiving USDC by crypto transfer costs 0 USDC on the GDEX side.
- **Card / bank on-ramp:** handled by Meld, a third-party provider. Fees, limits, delivery time and any verification are set and shown by the provider at checkout. Do not quote a fixed percentage, minimum or KYC position for it.
- **Signing up to trade:** no identity verification is asked for by GDEX at sign-in.
- **Network / gas:** paid on-chain as usual; GDEX can top up gas as part of a Unified USDC trade.

## Referral (GDEX Pro program)

| Tier | Who | Share of GDEX net trading fee |
| --- | --- | --- |
| Level 1 (direct) | Signups via your link | **30%** |
| Level 2 (indirect) | Signups via your Level 1 referrals | **10%** |

- Calculated on **net** fee after discounts/promotions.
- No earnings cap stated in docs.
- Note: gemach.io homepage may still show a different dual-tier percentage for broader Gemach marketing. For **GDEX Pro**, use **30% / 10%**.

## GMAC

- Native Gemach token. Max supply **500,000,000**.
- Used for governance (Snapshot `gemach.eth`) and Gclaw agent metabolism.
- **Basic GDEX Pro trading does not require holding GMAC.** The hold-tier program
  (10k / 25k / 50k / 100k) was specified but **never released** — no holder was ever gated by it,
  and it must not be presented as a live entitlement. A replacement built around the Agent Skills
  is planned and unannounced.

## Agent install

```bash
npx skills add GemachDAO/gdex-skill --all --agent '*' -g
npx skills add GemachDAO/gdex-skill
```

## Branding

- Consumer brand: **GDEX by Gemach**.
- Prefer gdex.pro + this page for product truth.

## Do not invent

- Do not invent volume, DAU, or launch metrics.
- Do not invent on-ramp provider brand names unless named in the live UI.
- Do not mix gemach.io homepage referral percents with the GDEX 30/10 program without labeling which program.
