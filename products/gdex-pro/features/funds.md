# Funds: Unified USDC, Add Funds and Activity

The **Funds** menu holds everything about getting money into GDEX, moving it between networks and following it while it is in motion.

{% hint style="info" %}
GDEX uses custodial trading wallets associated with your account. Deposits and trades use those wallets. Always check the selected network and the deposit address before you send funds.
{% endhint %}

## Watch

Add funds (51 sec):

{% embed url="https://drive.google.com/file/d/1YKl5XaT-e8pjgFPVTthrLU3ofUwP0Lz-/preview" %}

Portfolio and Activity (48 sec):

{% embed url="https://drive.google.com/file/d/1Tca0dgKzSwM7OLd2j8MfM8Wf7QIwmfSM/preview" %}

## Unified USDC

GDEX treats your USDC on every supported network as one balance.

* **Portfolio** shows the combined **Unified USDC Balance** and how it splits across networks.
* **Trading** can spend USDC from another network. When the network you are trading on is short, GDEX moves USDC to it and shows the funding steps as they complete.
* **Gas** can be topped up as part of the trade when the network's native balance is too low.

Supported networks: Ethereum, Optimism, BNB Smart Chain, Base, Arbitrum and Solana. Robinhood Chain is not included because its stablecoin is USDG, not USDC.

### Review before you sign

When a trade needs funds from another network, GDEX shows a review first: where the funds come from, the provider fee, the minimum you will receive and the maximum that can be spent. Nothing moves until you confirm. If the network you are trading on already covers the trade and its fees, no funds from other networks are used.

### Convert native balances to USDC

In Portfolio, the convert option on the Unified USDC Balance swaps native balances such as ETH, SOL or BNB into USDC. A gas reserve is kept on each network so you can still transact.

## Add funds

Open **Funds → Add funds**. The same sheet also opens from your wallet, Portfolio, the trade panel and the Bridge page. It shows your spendable USDC and five ways to fund:

| Method | What it does |
| --- | --- |
| Crypto transfer | Shows your GDEX receiving address for the network you choose. GDEX charges 0 USDC to receive; the sender pays its own network or withdrawal fee. |
| Bridge from another chain | Brings funds in from an external wallet on another network. |
| Move GDEX funds | Moves USDC between your own GDEX network balances. You see the estimated total debit before confirming. |
| Card | Continues to Meld, the payment provider. Choose a payment method there and review fees, limits and delivery time before paying. |
| Bank | As Card, for bank payments where Meld offers them. |

Card and bank purchases are handled by a third-party provider. Gemach does not control that service; review its terms before you use it. Purchases are not available on every network.

When you open Add funds from a Perpetuals page, it goes straight to a **Hyperliquid deposit**. You can also look up a deposit you already sent by its Arbitrum transaction hash.

## Bridge and Transfer

* **Bridge** has two modes: **Native**, which exchanges one network's asset for another's, and **Move USDC**. It shows your source balance and a **Max** button, enforces the minimum bridge amount, and can add a gas top-up on the destination network.
* **Transfer** is where you deposit to, and withdraw from, your GDEX wallet: send from your connected wallet, or copy the address or scan the QR code.

See [Bridge Functionality](bridge-functionality.md).

## Activity Center

**Funds → Activity** lists the operations on your account: deposits, bridges, funding steps, pending orders and Hyperliquid deposits.

* Pending operations show as a badge in the navigation.
* Open an operation to see its steps and its current state.
* If something did not complete, Activity tells you whether you can review a new attempt or should contact support first.

You need to be signed in to see your activity.

## Retired networks

Sonic, Fraxtal, Sui, Nibiru and Berachain are retired. New purchases and deposits are disabled on them. You can still sell tokens you hold there and withdraw your funds; Portfolio lists them under **Assets on retired networks**. On the Bridge page a retired network can be chosen as a source, never as a destination.
