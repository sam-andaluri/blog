---
date: '2026-12-12T06:47:29-05:00'
draft: true
title: 'Futures for GPU-hours: what would they do for buyers and providers?'
---

In August 2026, CME Group announced plans for futures contracts tied to the hourly rental prices of NVIDIA H100 and B200 GPUs. If you rent GPUs, you already know what a reservation buys you: access to a particular cluster for a particular period. What would buying a *future* get you? [CME announcement](https://investor.cmegroup.com/news-releases/news-release-details/cme-group-and-silicon-data-launch-compute-futures-october-5)

For a team planning a training run, the appeal is a chance to protect its budget while the booking date is still open. For a provider, it is a chance to protect the rental rate on hours it expects to sell.

A futures contract lets a buyer and a seller agree on a price today for a specified quantity at a future date. Consider a flour mill that needs wheat at harvest. A higher harvest price means a higher bill for the mill and more revenue for the farmer. A lower price helps the mill and costs the farmer revenue.

The mill can buy futures. If the price increases, the mill gains on the contract, which helps pay the higher wheat bill. The farmer can sell futures. If the price decreases, the gain on the contract offsets some of the lost crop revenue. Each also accepts a loss on the contract when the price moves in its favor. Using a contract to offset a price change in this way is called *hedging*.

Under CME’s proposal, each contract covers 730 GPU-hours. One GPU-hour means one GPU for one hour. Silicon Data’s rental-price index gives a benchmark hourly rate for each chip. The contract settles in cash. The difference between the agreed price and the final index rate determines the cash gain or loss. The team still books its cluster with a provider. [CME contract specifications](https://www.cmegroup.com/markets/energy/power/compute-futures.html)

## The buyer has a budget. The provider has hours to sell.

Suppose a team expects to rent 730,000 H100 GPU-hours at $3 per hour. Its budget is $2.19 million, but the start date depends on when its data is ready. If the team books early, it risks paying for hours it cannot use. If it waits, the rental rate can increase.

A provider has already paid for GPUs, networking, and power. It can estimate the hours it will have available next quarter. It still faces the risk that rental rates will decrease before it sells those hours.

At $3 per hour, the team could buy 1,000 contracts to cover its expected use. A provider that expects to rent out the same number of hours could sell 1,000 contracts at that price. Each could trade separately. Suppose customers rent all 730,000 hours in the contract month and both parties’ rental rates match the final index rate.

| Final hourly rate | Team that buys futures | Provider that sells futures |
|---|---|---|
| $4.50 | The team pays $3.285 million for the rental and gains $1.095 million on futures. | The provider earns $3.285 million from rentals and loses $1.095 million on futures. |
| $2 | The team pays $1.46 million for the rental and loses $730,000 on futures. | The provider earns $1.46 million from rentals and gains $730,000 on futures. |

At either rate, the team spends $2.19 million after it includes the futures gain or loss. The provider receives the same amount from rentals and futures together. Both figures exclude fees and financing costs.

## The rate the team can get

Suppose the index settles at $4.50 per hour, but the only suitable cluster costs $5 per hour. The team still gains $1.095 million on futures. Its rental bill is $3.65 million, so its effective cost is $2.555 million. The 50-cent difference per GPU-hour leaves the team $365,000 over budget. Traders call this *basis risk* because the team’s rental rate and the index can change by different amounts.

The team also has to estimate which chip it will use and when. If the start date slips a month, the contract still settles against the original month’s index. If the team switches to B200s, its H100 contract still tracks H100 prices. Futures can protect part of the budget while the team waits to book. Access to a suitable cluster depends on the rental agreement.

## The hours the provider can sell

Suppose the index and the provider’s rental rate stay at $3 per hour, but customers rent only half the expected hours. The provider earns $1.095 million from rentals. The futures produce no gain because the index settles at the agreed price. The provider still bears the cost of idle GPUs.

For other hours, the provider may already have a customer at a fixed price. Under a take-or-pay agreement, the customer generally pays for the committed capacity even if it uses fewer hours, subject to the agreement’s terms. If the provider sells futures on those hours and the index increases, the provider loses money on futures. The customer still pays the fixed rate.

Oracle’s financial statements illustrate why the terms matter. Oracle defines *remaining performance obligations* as contracted revenue it has yet to recognize. A planner needs the pricing and renewal terms of the underlying agreements to identify hours still exposed to rental-price changes. [Oracle FY2026 annual report](https://www.sec.gov/Archives/edgar/data/1341439/000119312526277521/orcl-20260531.htm)

For both sides, the practical decision is how many hours to hedge. For the team, that depends on how confidently it can forecast the chip, the month, and the length of the job. For the provider, it depends on how many hours customers will rent and which of those hours still have an open price.
