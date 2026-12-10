# What's New

A running summary of what has changed on [gdex.pro](https://gdex.pro). Newest first.

## October – December 2026

The biggest stretch of releases since launch. If you have not opened GDEX in a few months, this is what is different.

<figure><img src="../../.gitbook/assets/gdex-discover.png" alt="GDEX with the new Trade, Portfolio, Copy, Funds and More navigation"><figcaption><p>The new navigation: Trade, Portfolio, Copy, Funds, More</p></figcaption></figure>

### Watch: getting around (49 sec)

{% embed url="https://drive.google.com/file/d/1jQJ6L0UTrj_VSJDN6BLzlHQ3287ARstr/preview" %}

### Unified USDC

Your USDC on every supported network now shows as **one balance**, with a per-network breakdown in Portfolio.

* **Trade with USDC from anywhere.** Buy or sell a token on one network using USDC that sits on another. GDEX moves the USDC for you and shows each funding step while it happens.
* **Automatic gas top-up.** If a trade needs network gas you do not have, GDEX can fund it as part of the same trade. You review the amounts and the maximum spend before you sign.
* **Convert to USDC.** Turn native balances (ETH, SOL, BNB and others) into USDC from Portfolio. A gas reserve is kept on each network.
* **Move USDC.** A **Move USDC** mode on the Bridge page moves USDC between networks, including Solana, with an optional gas top-up on arrival.

Unified USDC covers Ethereum, Optimism, BNB Smart Chain, Base, Arbitrum and Solana. Robinhood Chain is not included because its stablecoin is USDG.

See [Funds](features/funds.md).

### Add Funds

One **Add funds** sheet, reachable from the Funds menu, your wallet, Portfolio, the trade panel and the Bridge page:

* **Crypto transfer** — receive USDC at your GDEX wallet address. GDEX charges nothing to receive.
* **Bridge from another chain** — bring funds in from an external wallet.
* **Move GDEX funds** — shift USDC between your own GDEX network balances.
* **Card / Bank** — continue to Meld, the payment provider, which shows fees, limits and delivery time before you pay.

The sheet shows your spendable USDC at the top. Opened from a Perpetuals page, it goes straight to a Hyperliquid deposit.

### Activity Center

A single place to follow money in motion: deposits, bridges, funding steps, pending orders and Hyperliquid deposits. Pending items show as a badge in the navigation, and anything that needs a retry can be reopened from there. Find it under **Funds → Activity**.

### Outcomes rebuilt

<figure><img src="../../.gitbook/assets/gdex-outcomes.png" alt="The rebuilt Outcomes page showing Hyperliquid prediction markets as cards"><figcaption><p>Outcomes — Hyperliquid prediction markets as a card grid</p></figcaption></figure>

Outcomes was rebuilt around Hyperliquid's own layout, on desktop and mobile:

* A card grid with Crypto, Economics, Tradfi, Sports and Others tabs, search, a Deployer filter and sorting by volume.
* The market list now matches Hyperliquid's, including recurring price markets.
* A full market page: outcome picker, chart with 1h / 1D / 1W / All ranges, order book and recent trades, and positions in Hyperliquid's columns.
* A mobile layout with a sticky trade bar and a bottom-sheet order form.
* A warning banner on markets deployed by third parties.

See [Outcomes](features/outcomes.md).

### Perpetuals

* **Edit TP/SL on open positions**, and cancel TP/SL orders from their labels on the chart.
* **Favorites** in the market picker.
* **Live mark and oracle prices**, funding and open interest in the header.
* **Deposit lookup** — find a Hyperliquid deposit you already sent by its Arbitrum transaction hash.
* Perp statistics (average size and PnL per trade) are now calculated from closed positions.

See [Perpetual Trading](perpetual-trading-perp.md).

### New navigation, and a mobile bottom bar

Desktop links are grouped into five menus: **Trade**, **Portfolio**, **Copy**, **Funds** and **More**. On phones there is a bottom bar (Discover, Trade, Portfolio, Activity, More) with a shared **More** sheet. Nothing was removed; some pages moved:

| Menu | What is in it |
| --- | --- |
| Trade | Discover, Trenches, Perpetuals, Outcomes, xStock, Bubble Map, Creator Coin |
| Portfolio | Portfolio, Trade History |
| Copy | Copy Trade, Copy Trade List, HL Copy Trade |
| Funds | Add funds, Bridge, Transfer, Activity |
| More | Referrals, Settings, Help, Agents |

### Sign-in

* **Sign in with Google**, or connect an EVM, Solana or Sui wallet. Web3Auth is no longer used.
* Private requests are now signed by a browser session, and switching wallets no longer leaves a stale session behind.
* Support chat is available on every page.

See [Signing In](integrations/web3auth-integration.md).

### Portfolio and charts

* Portfolio shows USD values with a wallet balance breakdown. Positions are valued in USD, and values that cannot be priced are marked as unknown rather than shown as zero.
* Charts follow you when you switch tokens. FDV is labelled correctly, and Solana charts gained a volume pane and better zoom ranges.
* Sharing a token link now shows a preview with the token's price, FDV, volume and liquidity.
* The Bridge page shows your source balance and a **Max** button, and flags an amount that is too large before you submit.

### Networks

Active networks are **Solana, Ethereum, Base, BNB Smart Chain, Arbitrum, Optimism and Robinhood Chain**, with Hyperliquid for perpetuals and outcomes.

Sonic, Fraxtal, Sui, Nibiru and Berachain are **retired**. New purchases and deposits on them are disabled. You can still sell existing tokens and withdraw your funds, and Portfolio lists anything you hold there under *Assets on retired networks*.

### Availability by region

Browsing is open everywhere. Opening or adding to a position is disabled where a market is not available:

* **Hyperliquid trading** (perpetuals, its spot swap, HL copy trading and perp agents): not available in Utah.
* **Outcome markets**: not available in Utah or Vietnam.

Closing positions, and pausing or deleting copy trades, still work in those regions.

### Where your funds are held

GDEX uses custodial trading wallets associated with your account. Deposits and trades use those wallets. Connecting an external wallet to sign in does not mean your trading funds stay in that external wallet. Earlier versions of these docs described the terminal as non-custodial; that was wrong and has been corrected throughout.
