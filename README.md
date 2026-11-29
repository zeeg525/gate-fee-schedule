# Gate.io fees: what does VIP 0 really pay, does GT save you anything, and which withdrawal network is cheapest? (Full rate table)

Gate.io fees at VIP 0 are **0.10% maker and 0.10% taker on spot**, **0.09% on both sides if you switch on GT deduction**, and **0.02% maker / 0.05% taker on USDT perpetuals**. Those four numbers answer most of what people search for. They don't answer the parts that decide your actual monthly bill: how Gate counts the volume you're grinding toward a discount, why the Points card costs twice as much as paying normally, and why the same USDT withdrawal can cost 0.04 or 1.5 depending on the network you pick.

The exchange now brands itself as Gate.com (it was Gate.io until the rename) and reports over 62 million users. Below is the fee structure as it stands on the official pages, plus the four things that third-party fee tables usually get wrong or leave out.

> **Quick pick for most readers:** stay at VIP 0 and turn on GT deduction. Spot drops to 0.09% a side, so a $1,000 buy-and-sell round trip costs **$1.80** instead of $2.00. Futures volume tiers are not worth chasing unless you're doing eight figures a month.
>
> 👉 [Open a VIP 0 account with GT deduction on, spot at 0.09%](https://bit.ly/GateVIP)

## The full rate card: tiers, markets, and what each one costs

Gate doesn't sell subscription plans, so "which package" really means which account tier and which market you're trading. The public ladder runs from VIP 0 to VIP 14, with VIP 15 and VIP 16 treated as institutional rather than something a retail trader climbs into. Any single qualification path (assets, GT holdings, or 30-day volume) is enough to trigger an upgrade.

| Tier or market | How you qualify | Maker | Taker | Notes and link |
| --- | --- | --- | --- | --- |
| VIP 0 spot | Standard account | 0.10% | 0.10% | [Official fee page](https://www.gate.com/fee?ref=BVgVBl9c) |
| VIP 0 spot, GT deduction | Toggle in personal center | 0.09% | 0.09% | 10% off, spot only |
| USDT perpetual | Any VIP 0 account | 0.02% | 0.05% | Charged on position value |
| BTC coin-margined perpetual | Any VIP 0 account | 0.015% | 0.05% | Different product from USDT perps |
| USDT delivery futures | Any VIP 0 account | −0.015% | 0.016% | Rebate on resting orders; 0.015% delivery fee, no funding |
| USD1 perpetuals (promo) | Since 2026-08-13 | 0% | 25% off (BTCUSD1: 0.0375%) | Limited time, until further notice |
| Alpha (on-chain tokens) | VIP 0 to VIP 16 | 0.8% | 0.8% | Flat, no tier discount |
| Trenches (new listings) | Any account | 0.5% | 0.5% | Flat |
| VIP 1 | $2,000 assets, or 50 GT 14-day average, or $60,000 30-day volume | 0.099% | 0.099% | [VIP tiers and requirements](https://www.gate.com/vip?ref=BVgVBl9c) |
| VIP 5 | $40,000 assets, or 2,000 GT, or $1,000,000 30-day volume | 0.09% | 0.095% | Maker/taker gap opens up here |
| VIP 8 | Assets, GT, or volume path | 0.075% | 0.08% |  |
| VIP 10 to VIP 14 | Up to $30M assets, 1.5M GT, or $800M 30-day volume at VIP 14 | As low as 0.00% | As low as 0.02% | Top of the public ladder |

Two things worth flagging in that table. Spot maker and taker are identical from VIP 0 through VIP 3, so posting limit orders saves you nothing on spot until VIP 4. And the highest tiers reach a 0.00% maker only at the top of the range; the published pages don't spell out a clean step-by-step schedule between VIP 10 and VIP 14, so check the rate shown in your own order ticket before you assume a number applies.

## What a trade actually costs, in dollars

Fees are charged on position value, not on the margin you post. Put up 1,000 USDT of margin at 10x and you control 10,000 USDT. Open and close both as a taker on a USDT perpetual and you pay 0.05% twice, or **10 USDT total**, which is 1% of the money you actually put at risk. Do both sides as a maker and it's 4 USDT. At 20x, taker in and out costs 20 USDT.

For spot, a $10,000 BTC fill at VIP 0 costs $10 either way, because maker and taker are both 0.10%. On the same $10,000 fill in a BTC/USDT perpetual at a BTC price of 100,000 USDT, a resting order pays $2 and a market order pays $5. That 2.5x difference is the whole reason market makers care about the futures schedule and mostly ignore the spot one.

## GT deduction vs Points: two buttons that do opposite things

GT deduction is worth exactly 10% off spot fees at VIP 0, taking 0.10% to 0.09%. It does not apply to futures at all, and if your GT balance runs out, billing falls back to your normal VIP rate automatically. Turning it on is close to a no-brainer for anyone trading spot regularly, though on a $1,000 trade the saving is ten cents, so it only matters if you trade often.

The Points card is the trap. Paying spot fees with Points is a **fixed 0.2%**, which is twice what VIP 0 pays by simply being billed in USDT. Nothing in the interface stops you from doing it. Points cards do have a use on the derivatives side, where they can pull taker fees down to roughly 0.0225%, but on spot the card makes every trade more expensive. GT deduction and Points can't be active at the same time, so pick GT.

Some older guides claim GT gives "1–28%" off. The 10% figure is what the official fee page currently applies at VIP 0, and it's fixed rather than tier-scaled for ordinary accounts.

👉 [Turn on GT deduction and check your VIP 0 spot rate of 0.09%](https://www.gate.com/fee?ref=BVgVBl9c)

## Why grinding futures volume moves you up slower than you expect

This is the part almost nobody explains before you start trading extra to reach a tier. Gate converts your 30-day activity into a single volume figure, and futures count at **40% of face value**.

USDT perpetuals, BTC perpetuals and USDT delivery contracts all count at 40%. USD1-margined contracts count at 20%, options at 20%, and CFDs at 10%. Spot, including Convert, counts in full, and copy-trading volume is included too. So 300,000 USDT of monthly contract volume adds 120,000 USDT to the number that decides your tier. Someone who reads "VIP 1 at 60,000 USDT volume" and trades only perps needs 150,000 USDT of actual contract turnover to get there.

Assets are weighted as well, by market-cap rank: GT counts at a coefficient of 1, while a coin ranked 51 to 120 counts at 0.8. CFD account balances and locked airdrop allocations don't count at all.

Retention is the other half. A tier you reached through 30-day volume is protected for 60 days; after that you drop one level every 15 days unless you keep the volume up. Tiers reached through assets or GT holdings get no protection window at all, so a price drop in your holdings can quietly cost you a tier. Upgrades are assessed continuously and usually show within a few hours.

Ordinary users top out at VIP 14. VIP 15 and VIP 16, or any account where API traffic is 60% or more of volume, get moved to institutional status.

## Where the fee never goes down

Alpha, Gate's on-chain token venue, charges a flat **0.8%** from VIP 0 through VIP 16. No tier touches it. Trenches, the new-listing area, charges 0.5% regardless of your level. If your strategy lives in either of those venues, VIP status buys you nothing there and the earlier sections of this article don't apply to those trades.

Convert advertises zero fees, and the quote on the preview screen is the price you get. The cost is inside the quote: buying through Convert prices slightly above the spot order book, selling slightly below. On P2P, Gate's own guide describes zero commission, with prices set by merchants and any payment-provider fees on top.

## Withdrawals: the line item that costs more than your trading fees

Crypto deposits are free on Gate's side; you pay whatever the sending wallet or chain charges. Withdrawals are priced per coin and per network, not as a percentage, and the number appears on the confirmation screen before you send.

USDT, checked in October 2026:

| Network | Withdrawal fee | Minimum |
| --- | --- | --- |
| Aptos | 0.04 USDT | 1 USDT |
| Arbitrum One | 0.05 USDT | 1 USDT |
| TON | 0.3 USDT | 1 USDT |
| BEP20 | 0.5 USDT | 1 USDT |
| Solana | 0.5 USDT | 1 USDT |
| ERC20 | 1 USDT | 1 USDT |
| TRC20 | 1.5 USDT | 10 USDT |

That's a spread of nearly 40x between the cheapest and most expensive route for the same asset. BTC on the Bitcoin mainnet costs 0.00003 BTC. For a small account, one careless withdrawal on TRC20 can cost more than dozens of 0.1% spot trades, and it's the single most common way people overpay on this exchange.

Ignore any guide that lists a flat "1% withdrawal fee." That number doesn't describe how Gate prices withdrawals. Also note that the BEP20 stablecoin waiver you'll find in older posts (USDT, USDC and FDUSD over 20 units, free withdrawals) ran from January 1 to March 31, 2025 and has ended.

👉 [Check the live withdrawal fee for your network before you send](https://www.gate.com/fee?ref=BVgVBl9c)

## The 0.2% confusion, and the newest market on the fee page

Gate's own blog page, updated in April 2026, still shows VIP 0 spot at 0.20%, double what the fee page shows. If you've seen 0.2% quoted in a review or a video, that's where it comes from. The fee page and your account's order ticket are the numbers that get charged. A fee-structure update took effect on April 9, 2026, which makes any screenshot older than that unreliable.

The genuinely new item is USD1-margined perpetuals, launched on August 13, 2026 with contracts on BTC, ETH and SOL. During the current promotion, VIP 0 through VIP 16 pay **0% maker**, and taker is discounted 25%, putting BTCUSD1 at 0.0375% for VIP 0. It's a limited-time offer running until the platform says otherwise, and these are separate markets from the USDT perpetuals, so don't assume the 0.02%/0.05% schedule applies to them.

On the safety side, Gate publishes proof of reserves using a Merkle tree with zk-SNARKs. The audit dated October 18, 2026 showed $8.68 billion in reserves against $7.33 billion of user net balances, a **118% total reserve rate**, with BTC at 121.6% and ETH at 123.8%. Licences sit with individual entities: Malta's Gate Technology Ltd holds a MiCA authorisation passported across the EEA, Gate Japan K.K. is registered with the FSA, and Gate Technology FZE holds a VARA licence in Dubai, alongside registrations in Gibraltar, the Bahamas, Australia, Hong Kong and Cyprus.

## How Gate's rates compare with OKX, Coinbase and MEXC

At the base tier, Gate's spot 0.10%/0.10% sits below the industry averages of 0.15% maker and 0.194% taker across a 200+ exchange sample. It isn't the cheapest headline number, though.

| Exchange | Spot maker / taker (base) | Spot at $5M 30-day volume (maker / taker) |
| --- | --- | --- |
| Gate | 0.10% / 0.10% | 0.076% / 0.081% |
| OKX | 0.08% / 0.10% | 0.05% / 0.045% |
| Coinbase | 0.50% / 0.50% | 0.08% / 0.18% |
| MEXC | 0% / 0.050% | No tier required; 0.040% taker with MX deduction |

The MEXC comparison is the one that matters for a specific type of trader. Take 500,000 USD of monthly spot volume executed entirely as a taker: at Gate VIP 0 that's 500 USD in fees, or 450 USD with GT deduction. At MEXC's standard 0.050% taker rate it's 250 USD, or 200 USD with the MX discount. Annualised, that's 6,000 USD against 3,000 USD. If you never post limit orders and you're above roughly half a million a month, Gate's VIP ladder won't close that gap quickly. OKX is also cheaper on spot at the $5M volume band, though Gate's 0.02%/0.05% futures base rate is competitive with both.

## Who doesn't need to bother with VIP at all

If you trade spot occasionally, the entire VIP system is irrelevant to you. Reaching VIP 1 takes $2,000 in assets, 50 GT held on a 14-day average, or $60,000 of 30-day volume, and it buys a 0.099% rate, one basis point better than using GT at VIP 0. You'd need serious turnover for that basis point to beat the effort.

Volume tiers start making sense around **$15 million of 30-day contract volume**, which lands you near maker 0.016% and taker 0.0375%. Below that, the 40% futures weighting means you're doing several times the trading you think you are for a discount measured in single basis points, and the tier can lapse 60 days after you stop.

Before you deposit anything, confirm two things. First, whether you're allowed on this site at all: the global user agreement lists the United States, United Kingdom, Canada, Japan, South Korea, Singapore, mainland China, Hong Kong and many others as restricted, and some of those countries are served by a separate local entity instead, so check which one applies to you. Second, which network you'll use to withdraw, because that choice costs more than the fee tier for most accounts under a few thousand dollars.

Then decide by what you actually trade:

- **Spot only, low frequency:** VIP 0 with GT deduction on. 0.09% a side, $1.80 per $1,000 round trip.
- **Futures under $15M a month:** VIP 0, and use limit orders where you can, since the 0.02% maker rate is where the real saving is.
- **Futures above $15M a month:** run the volume maths with the 40% weighting before you trade extra, and check the retention clock.
- **Pure taker, $500k+ a month on spot:** compare standard rates elsewhere before committing; on published numbers, Gate is not the cheap option for that profile.
- **Trading Alpha or Trenches:** expect 0.8% or 0.5% no matter what tier you reach.

👉 [Start at VIP 0 with GT deduction, spot 0.09% and free crypto deposits](https://bit.ly/GateVIP)
