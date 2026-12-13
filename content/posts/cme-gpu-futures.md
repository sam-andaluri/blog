---
date: '2026-12-12T06:47:29-05:00'
title: 'Futures for GPU-hours: what would they do for buyers and providers?'
---

In August 2026, CME announced plans for futures contracts tied to H100 and B200 rental prices. If you run an AI lab, you may know how much compute a job needs weeks before the data is ready. If you are a cloud provider, you may have already paid for the cluster while your next customer is still deciding whether to book. CME’s proposal would let either side hedge the rental rate on hours it expects to trade. The lab would still need a cluster, and the cloud provider would still need a customer. [CME announcement](https://investor.cmegroup.com/news-releases/news-release-details/cme-group-and-silicon-data-launch-compute-futures-october-5)

## What is a futures contract?

A futures contract is an agreement traded on an exchange. The buyer and seller agree today on a price for a set quantity at a future date.

Consider a Kansas wheat farmer and a flour mill. A lower harvest price cuts the farmer’s revenue. The farmer can sell wheat futures today. If futures prices fall, the gain helps cover the lower price received for the crop. The mill can buy futures because a higher wheat price raises its costs. Each gives up some benefit when prices move in its favor. Using a financial position to offset a price change in the business is called *hedging*. [CFTC wheat example](https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/economicpurpose.html)

For GPU rentals, the lab is in the mill’s position and the cloud provider is in the farmer’s. Under CME’s design, one contract covers 730 GPU-hours. One GPU-hour is one GPU for one hour. Each contract settles in cash against Silicon Data’s rental-price index for the relevant chip. The change from the futures price at entry to the final index price determines the total gain or loss. The rental agreement determines access to the cluster. [CME contract specifications](https://www.cmegroup.com/markets/energy/power/compute-futures.html)

## What happens if GPU rental prices rise or fall?

Suppose the lab expects to use 730,000 H100 GPU-hours next quarter. At $3 per hour, it budgets $2.19 million. Booking before its data is ready could leave it paying for unused hours. Waiting leaves the rental rate open. The lab could buy 1,000 contracts at $3 per GPU-hour to cover the expected quantity.

A provider expecting to rent out the same quantity could independently sell 1,000 contracts at $3. Assume both parties rent the full quantity in the contract month and their rental rates match the final index price.

The futures cover 1,000 contracts × 730 GPU-hours = 730,000 GPU-hours. At $3 per hour, the lab budgets 730,000 × $3 = $2,190,000.

| Calculation | If the rate rises to $4.50 | If the rate falls to $2 |
|---|---|---|
| Rental bill the lab pays the provider | 730,000 × $4.50 = $3,285,000 | 730,000 × $2 = $1,460,000 |
| Change in price per GPU-hour | $4.50 − $3 = $1.50 increase | $3 − $2 = $1 decrease |
| Futures gain or loss on 730,000 GPU-hours | 730,000 × $1.50 = $1,095,000. The lab gains this amount. The provider loses it. | 730,000 × $1 = $730,000. The lab loses this amount. The provider gains it. |
| Lab’s cost after futures | $3,285,000 − $1,095,000 = **$2,190,000** | $1,460,000 + $730,000 = **$2,190,000** |
| Provider’s receipts after futures | $3,285,000 − $1,095,000 = **$2,190,000** | $1,460,000 + $730,000 = **$2,190,000** |

These totals exclude fees and financing costs.

## What if the lab pays more than the index?

Suppose the index settles at $4.50, but the only suitable cluster costs $5 per GPU-hour. The lab pays $3.65 million for the rental and gains $1.095 million on its futures. That leaves a net cost of $2.555 million. The 50-cent gap on 730,000 hours puts the run $365,000 over budget. The possibility that the lab’s rental rate and the index move differently is called *basis risk*.

Timing and chip choice also affect the match. If the data arrives a month late, the hedge settles against the earlier month. If the job moves to B200s, the original contracts still track H100 rates.

## What if customers book fewer hours?

Suppose customers book only half the expected hours and pay $3 per GPU-hour. They book 730,000 ÷ 2 = 365,000 GPU-hours. The provider collects 365,000 × $3 = $1,095,000 in rent. It sold futures at $3, and the index settles at $3. The price change is $0 per hour, so the futures pay 730,000 × $0 = $0. The other 365,000 hours earn no rent, and the provider still carries the cost of the idle GPUs.

Now suppose a take-or-pay agreement requires the customer to pay $3 for all 730,000 GPU-hours. Even if the customer uses half, it owes 730,000 × $3 = $2,190,000. What if the provider also sells futures at $3 on all those hours and the index rises to $4.50? The provider loses $4.50 − $3 = $1.50 per hour on futures, or 730,000 × $1.50 = $1,095,000. After that loss, it keeps $2,190,000 − $1,095,000 = $1,095,000 before costs.

Oracle reports *remaining performance obligations*, the contracted revenue it has yet to recognize. To estimate how many GPU-hours still face a price change, a planner needs the terms of the rental agreements. Suppose customers commit to 365,000 of the provider’s 730,000 hours at a fixed rate for the month. That leaves 730,000 − 365,000 = 365,000 hours whose rental rate can still change that month. For the committed hours, the next question is when the fixed rate expires. [Oracle FY2026 annual report](https://www.sec.gov/Archives/edgar/data/1341439/000119312526277521/orcl-20260531.htm)
