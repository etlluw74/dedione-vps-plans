# Dedione promo code: is there a working one, what do the plans actually cost, and which are in stock? (9-plan table + stock counts)

There is no working Dedione promo code to paste into the coupon box right now. DediOne prints its discounts on the plan cards, so the figure on a Special VPS listing is already the reduced price. At the time of writing the cheapest plan you can actually order is **$25.99/year**, because all four $12.99 entry plans show 0 available.

What follows covers the full nine-plan Special VPS table with stock counts read from the product page on 18 December 2026, the coupon pages that keep turning up in search and why none of them hand you a usable string, how the four network routes differ, and the refund rules that actually bind you after payment.

> **Quick pick:** most readers should take the Kansas City China-optimized **2 vCPU / 2GB / 50GB NVMe at $25.99/year** (28 in stock) or the Los Angeles China-optimized **2 vCPU / 2GB / 40GB at $25.99/year** (20 in stock). If you need the CMIN2 + CUII route specifically, the only in-stock option is 1 vCPU / 2GB at $39.99/year on a 10Mbps port.
>
> 👉 [check current stock and pricing on DediOne](https://dedione.com/aff.php?aff=786)

## All nine Special VPS plans, with the stock count that decides it

DediOne sells these as annual-only specials, and each listing carries its own availability number. The category being open for business does not mean the cheap tier is orderable.

| Plan | CPU / RAM / Storage | Route and port | Price (annual) | Stock | Order |
| --- | --- | --- | --- | --- | --- |
| LA CMIN2 1C1G10G | 1 vCPU / 1GB / 10GB SSD | CMIN2 + CUII, 5Mbps, unmetered | $19.99 | 0 Available | [Order](https://dedione.com/aff.php?aff=786) |
| LA CMIN2 1C2G10G | 1 vCPU / 2GB / 10GB SSD | CMIN2 + CUII, 10Mbps, unmetered | $39.99 | 209 Available | [Order](https://dedione.com/aff.php?aff=786) |
| LA INTL 1C1G20G | 1 vCPU / 1GB / 20GB SSD | International, 1Gbps dedicated, 1TB/mo | $12.99 | 0 Available | [Order](https://dedione.com/aff.php?aff=786) |
| LA CN 1C1G20G | 1 vCPU / 1GB / 20GB SSD | China Direct, 100Mbps, unmetered | $12.99 | 0 Available | [Order](https://dedione.com/aff.php?aff=786) |
| LA CN 2C2G40G | 2 vCPU / 2GB / 40GB SSD | China Direct, 200Mbps, unmetered | $25.99 | 20 Available | [Order](https://dedione.com/aff.php?aff=786) |
| KC CN 1C1G30G | 1 vCPU / 1GB / 30GB NVMe | China Direct, 100Mbps, unmetered | $12.99 | 0 Available | [Order](https://dedione.com/aff.php?aff=786) |
| KC CN 2C2G50G | 2 vCPU / 2GB / 50GB NVMe | China Direct, 200Mbps, unmetered | $25.99 | 28 Available | [Order](https://dedione.com/aff.php?aff=786) |
| KC Special 20.99 | 1 vCPU / 2GB / 40GB NVMe | 1Gbps dedicated, 4TB/mo | $20.99 | Not listed | [Order](https://dedione.com/aff.php?aff=786) |
| KC Special 40.99 | 2 vCPU / 4GB / 80GB NVMe | 1Gbps dedicated, 8TB/mo | $40.99 | Not listed | [Order](https://dedione.com/aff.php?aff=786) |

Every one of these includes 1 IPv4 and 2 IPv6 addresses, instant delivery and automatic provisioning. Official test IPs, if you want to ping before buying: LA CMIN2 `188.255.157.8`, LA International `77.73.14.1`, LA China Direct `195.242.178.1`, KC China Direct `144.225.6.1`, and the two KC Special plans `185.34.144.8`.

The two China Direct 2-core plans at $25.99 are the value picks, and they are not identical. Kansas City gives you 50GB of NVMe; Los Angeles gives you 40GB of SSD. Same price, same 200Mbps port, same 2GB of RAM. Pick Kansas City unless latency to Los Angeles specifically matters to you.

The Silicon Valley KVM line sits on a separate catalog with monthly and quarterly billing, no IPv6, and its own price ladder:

| Plan | CPU / RAM / Storage | Transfer | Price | Order |
| --- | --- | --- | --- | --- |
| SSD-1 | 2 vCPU / 1GB / 20GB RAID-10 | 1TB/mo on 1Gbps | $10.00 per quarter (≈$3.33/mo) | [Order](https://dedione.com/aff.php?aff=786) |
| SSD-2 | 3 vCPU / 2GB / 40GB RAID-10 | 2TB/mo on 1Gbps | $20.00 per quarter (≈$6.67/mo) | [Order](https://dedione.com/aff.php?aff=786) |
| SSD-4 | 4 vCPU / 4GB / 80GB RAID-10 | 3TB/mo on 1Gbps | $14.00/mo | [Order](https://dedione.com/aff.php?aff=786) |
| SSD-8 | 6 vCPU / 8GB / 160GB RAID-10 | 5TB/mo on 1Gbps | $28.00/mo | [Order](https://dedione.com/aff.php?aff=786) |
| SSD-16 | 8 vCPU / 16GB / 320GB RAID-10 | 10TB/mo on 1Gbps | $56.00/mo | [Order](https://dedione.com/aff.php?aff=786) |

San Jose location, 1 IPv4 only. If you need IPv6 or a China-optimized route, this is the wrong table.

## Why the coupon pages you found can't be used

DediOne's own coupon listing says it plainly: "Dedione has no live coupon codes right now." A separate check published on 17 November 2026 reached the same place from the other direction, finding no signup bonus, no referral-only discount and no free VPS, and noting that the number inside a referral URL is not a code you can type into a cart.

The aggregator pages that rank for this search do not contradict that, whatever their headlines say. They show a "click to copy" or "get code" button that sends you to an outbound link. No code string appears in the page text, which means there is nothing to copy and nothing to test. Several of them also describe products that don't exist in DediOne's catalog: "Cloud Starter $3.00/mo" and "Cloud Enterprise $10/mo" match no product line on the site, which lists Special VPS, Silicon Valley KVM, Kansas City KVM, LA Global, Dedicated, Domain and License. A 15%-off banner attached to a plan name the seller doesn't sell is not a discount.

The "$2/month" claim has the same problem. DediOne's cheapest annual special is $12.99/year, about $1.08/month, and that plan is out of stock. The cheapest monthly Global plan is listed by third parties at $3.99/month. Neither number is $2, and no page shows a route from one to the other.

Here is the part that trips people up. The checkout does have a field labelled "Coupon Code" or "Promo Code", and the order summary does show a line called "One Time Discount" next to "Total Due Today". The cart supports promotions. That is not evidence that a public code is circulating, and typing in a guess costs you a failed validation, not a discount.

The discount you can actually get is the one already applied to the plan card: $12.99 instead of a monthly equivalent, or $25.99 for the 2-core China Direct boxes.

## Four routes, four different products

DediOne groups its VPS catalog under Global, CN, CMIN2+CUII and CN2GIA labels, and the label alone won't tell you what you're buying. Read the port speed and the transfer allowance on the line item.

**CMIN2 + CUII (AS58807, AS10099 / AS9929), Los Angeles.** Two in-stock states: 5Mbps unmetered for $19.99 (out of stock) and 10Mbps unmetered for $39.99 (209 available). The route is the premium part here; the port is small. 10Mbps sustained is roughly 3.2GB per hour, which handles a proxy, a small site or a tunnel for a handful of people and struggles with anything video-heavy.

**China Direct Optimized (AS4134 / AS4837 / AS58453), Los Angeles and Kansas City.** 100Mbps or 200Mbps, unmetered, $12.99 to $25.99. This is the line most buyers actually want, and the 200Mbps 2-core versions are the ones still in stock.

**International, Los Angeles.** 1Gbps dedicated port with a 1TB monthly cap at $12.99/year. The fast port is for bursts. 1TB spread across a month averages about 3Mbps, so a 1Gbps label here says nothing about how much you can push.

**Kansas City Special (the 20.99 and 40.99 plans).** 1Gbps dedicated with a real 4TB or 8TB monthly allowance and NVMe storage. No stock count is displayed on these two, which means you should confirm availability before planning a migration around one.

Two rules worth internalizing. Unmetered traffic still runs at the stated port speed, so a 5Mbps unmetered plan is not faster than a 200Mbps metered one. And a 1Gbps port is not a traffic quota.

👉 [compare the four route types on DediOne](https://dedione.com/aff.php?aff=786)

## Which plan for which job

- **Single-user proxy or a small tunnel, price first:** KC CN 2C2G50G at $25.99/year. 28 in stock, 200Mbps, NVMe, 2GB of RAM to spare.
- **Same job but you want Los Angeles:** LA CN 2C2G40G at $25.99/year, 20 in stock. SSD instead of NVMe, 10GB less disk.
- **You specifically need CMIN2 + CUII:** the $39.99 1C2G plan. 209 units in stock, 10Mbps port, 10GB disk. Budget the disk space, it is the tightest spec in the lineup.
- **You need a big monthly allowance and a fast port:** KC Special 20.99 (4TB, 1Gbps) or 40.99 (8TB, 1Gbps). Check availability first, since no count is published.
- **You want monthly billing and don't care about China routing:** the Silicon Valley KVM line starts around $3.33/month equivalent on a quarterly term. No IPv6.

If you only need a single low-traffic box and none of the $12.99 plans are in stock, waiting for a restock is a legitimate choice. Buying the $39.99 CMIN2 plan for a job a $25.99 China Direct plan would handle is $14 a year for a route you may not notice.

## What the money rules say once you've picked

Payment is Crypto, Alipay or PayPal. DediOne's hosting guarantee is a **24-hour money-back window**, shorter at **12 hours for Silicon Valley VPS**. Discounted plans are frequently excluded from that guarantee, and the terms shown at checkout are the ones that bind, so read them on the plan you're buying rather than on the homepage banner.

The 24-hour window covers a change of mind in the first day. It does not make the rest of the term refundable: unused portions of a subscription are non-refundable, and subscriptions renew automatically unless you cancel before the renewal date. Miss a payment and the service can be suspended or terminated. Hong Kong dedicated servers are non-refundable once provisioned, and software licenses carry an explicit "No Money Back" label.

The renewal price of these special plans isn't published anywhere I could verify. At Review & Checkout you get "Total Due Today" separated from recurring totals for monthly, quarterly, semi-annual, annual, biennial and triennial terms. That breakdown is where you find out what the second year costs before you commit.

👉 [start a DediOne order and read the recurring totals](https://dedione.com/aff.php?aff=786)

## FAQ

### Is there a Dedione promo code that works at checkout?

No verifiable public code exists. The brand's coupon page states there are none live, and an independent check in November 2026 found no referral-only discount, no signup credit and no free plan. The coupon field at checkout supports promotions; it doesn't create one.

### Can I stack a coupon on top of a special plan price?

There is no public code to stack, and DediOne's special pricing is applied on the product listing rather than through a promo field. If a code ever appears, confirm its terms on the offer itself before assuming it combines with a special.

### Is the $12.99 annual plan the same server as the $3.99 monthly plan?

No. The $12.99 annual special has 1 vCPU core. The Los Angeles Global monthly plan that third parties list at $3.99 has 2 cores with the same 1GB RAM, 20GB storage and 1TB transfer. Treat them as two different packages, not one server on two billing cycles.

### How fast is setup?

All nine Special VPS plans list instant delivery and automatic provisioning. Independent listings put dedicated-server provisioning anywhere from 15 minutes to a few hours depending on location, so confirm that separately if you're buying hardware.

### Will the price go up when it renews?

The renewal price for the special plans isn't published, so nobody can tell you it stays at $25.99 or that it rises. The checkout summary lists recurring totals by billing term. Read that line before you pay.

### Do these VPS plans include IPv6?

The Special VPS plans include 1 IPv4 and 2 IPv6 addresses. The Silicon Valley KVM plans list IPv4 only, with IPv6 support marked as no.

## Before you click order

Three things decide whether this purchase goes well. Check the stock number on the exact plan, not the category, since the four cheapest plans were all at zero on 18 December 2026. Read "Total Due Today" against the recurring total so year two doesn't surprise you. And confirm whether the 24-hour refund window applies to the discounted plan you chose, because the checkout terms override the general guarantee.

The domain behind DediOne has been registered since 2017, which is a reasonable signal of continuity for a host at these prices, and it is the only longevity claim worth making here.

For most readers the decision comes down to one line: **KC CN 2C2G50G at $25.99/year if you want the disk, LA CN 2C2G40G at $25.99/year if you want the location.** Everything below that price point is currently out of stock, and no promo code changes that.

👉 [see which DediOne plans are in stock right now](https://dedione.com/aff.php?aff=786)
