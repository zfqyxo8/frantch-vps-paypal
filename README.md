# Buy VPS With PayPal: Which FranTech Plan Fits, What $3 Buys, and How Refunds, Renewals, and Fees Work

FranTech takes PayPal, and its VPS lineup starts at $3.00/mo for 512 MB, $5.00 for 1 GB, $10.00 for 2 GB, with a 32 GB plan at the top of the ladder for $145.00/mo. Billing is monthly only, there is no hourly option, and the cart prices are quoted in USD. Most readers should start on the 1 GB plan: the 512 MB saves $2 a month but works out to $6.00 per GB of RAM, the worst ratio in the entire lineup.

Below is the full plan table as it appears in FranTech's cart today, the parts of PayPal checkout that decide whether your server shows up in five minutes or five hours, what backups and DDoS filtering actually add to the bill, and a like-for-like price comparison against three other hosts that accept PayPal.

> **Quick pick:** the 1 GB plan at $5.00/mo (1 core, 20 GB NVMe, 1 Gbps unmetered, 1 IPv4 + /48 IPv6) handles a static site, a small WordPress install, a VPN endpoint, or a few containers. Move to 2 GB at $10.00 if you run a control panel or a database with real traffic.
> 👉 [Check the current FranTech VPS cart and stock](https://my.frantech.ca/aff.php?aff=7343)

## FranTech VPS plans and prices

FranTech sells under the BuyVM name and runs its storefront on my.frantech.ca. The stocked line in the cart is Las Vegas AMD Ryzen KVM. All prices below are USD per month, billed monthly.

| Plan | RAM / vCPU | NVMe | USD/mo | Order |
| --- | --- | --- | --- | --- |
| LV Ryzen KVM 512MB | 512 MB / 1 core @ 3.9 GHz+ | 10 GB | $3.00 | [Order the 512 MB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 1GB | 1 GB / 1 core | 20 GB | $5.00 | [Order the 1 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 2GB | 2 GB / 1 core | 40 GB | $10.00 | [Order the 2 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 4GB | 4 GB / 1 core | 80 GB | $20.00 | [Order the 4 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 8GB | 8 GB / 2 cores | 160 GB | $38.00 | [Order the 8 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 12GB | 12 GB / 3 cores | 240 GB | $56.00 | [Order the 12 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 16GB | 16 GB / 4 cores | 320 GB | $75.00 | [Order the 16 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 20GB | 20 GB / 5 cores | 400 GB | $95.00 | [Order the 20 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 24GB | 24 GB / 6 cores | 480 GB | $115.00 | [Order the 24 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 28GB | 28 GB / 7 cores | 560 GB | $130.00 | [Order the 28 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| LV Ryzen KVM 32GB | 32 GB / 8 cores | 640 GB | $145.00 | [Order the 32 GB plan](https://my.frantech.ca/aff.php?aff=7343) |

What every plan includes, at any price:

- 1 dedicated IPv4 plus a /48 IPv6 block
- 1000 Mbit unmetered bandwidth
- KVM virtualization, root access, custom ISO support
- BGP sessions available
- Snapshots, with five free per location
- In-house Stallion control panel, which is SolusVM-API compatible
- DDoS protection listed as available from the 1 GB plan upward
- Windows Server templates at no licence charge on slices of 1 GB RAM or more

Two scaling rules are worth memorising before you pick. Storage is exactly 20 GB of NVMe per GB of RAM across the whole ladder, so the 2 GB plan's 40 GB and the 16 GB plan's 320 GB are the same ratio. CPU cores stay at one from 512 MB all the way to 4 GB, then step to two at 8 GB and one more every 4 GB after that. If your workload is CPU-bound rather than memory-hungry, the $20 four-gig plan gives you the same single core as the $3 one.

## What paying with PayPal actually changes

Three things, and none of them is the server itself.

Your card or bank details stay inside PayPal and never touch FranTech's checkout page. That matters more with small hosts than with large ones, because you are not handing account numbers to a billing system you have never seen before.

Payment confirmation and server provisioning are separate steps. In most storefronts the invoice flips to paid the moment PayPal confirms, in seconds, and provisioning starts automatically. Occasionally PayPal holds a transaction for review, and the order simply sits there until the review clears. If your server has not appeared after ten minutes, check the invoice status before assuming the host has failed.

Renewals run on invoices issued before the due date, and you pay them from the client area. You can switch that invoice to a card or crypto without touching the running server. Every payment also leaves a record in both your PayPal history and the billing panel, which is useful if you keep infrastructure spending separate from a business account.

What PayPal does not change is the plan price. Across the PayPal VPS checkouts reviewed for this comparison, the total is the same whichever method you use, and any currency conversion is charged by PayPal on your account. FranTech quotes in USD, so a non-USD PayPal balance will hit that conversion. Confirm the figure on the invoice before you approve it.

The refund path runs back through PayPal. Once a merchant issues a refund it typically lands in your PayPal balance within three to five business days, depending on the funding source behind it. FranTech's own window is short: a third-party BuyVM profile checked in October 2026 lists a three-day money-back policy and notes that refunds are limited to three days on card and PayPal payments. Three days is enough to discover a broken network or a missing IP. It is not enough to run a month-long trial, so test the things that matter in the first 48 hours.

## The real cost of a $5 plan

Monthly-only billing makes this easy to calculate, and also removes the discount trap that catches people elsewhere. There is no annual prepay to compare against, so the yearly figure is simply the monthly price times twelve.

| Plan | Per month | Per year | Per GB of RAM |
| --- | --- | --- | --- |
| 512 MB | $3.00 | $36.00 | $6.00 |
| 1 GB | $5.00 | $60.00 | $5.00 |
| 2 GB | $10.00 | $120.00 | $5.00 |
| 4 GB | $20.00 | $240.00 | $5.00 |
| 8 GB | $38.00 | $456.00 | $4.75 |
| 32 GB | $145.00 | $1,740.00 | $4.53 |

The 512 MB plan is the only bad value on the list, and it is also the plan most likely to be out of stock. Between 512 MB and 4 GB the price per gigabyte of RAM is flat at $5.00, so the only question at that end of the range is how much memory you need, not which tier is discounted.

Add-ons move the effective price more than the plan choice does. Nightly backups are priced at 10% of the plan cost, and a third-party profile puts DDoS-filtered IPv4 addresses at $3/mo each. On the $5 plan, backups plus one filtered IP turn a $60/year server into roughly $102/year. Buy them if you need them, and skip them if you are running a throwaway test box.

This is the point where a cheaper-looking host can lose. Annual prepay offers elsewhere cut 20% off the monthly rate, but they also lock the money in for twelve months. If you are still deciding what to run, a $5 monthly plan you can leave in 30 days beats a $4 effective rate you are stuck with.

## Which plan for which job

**Static site, blog, small WordPress, VPN node, one or two containers:** the 1 GB plan at $5.00. A stock WordPress install with a caching plugin fits comfortably in 1 GB for a low-traffic site. Skip the 512 MB unless you are running something minimal like a WireGuard endpoint or a DNS resolver.

**Control panel, small WooCommerce store, a handful of client sites:** the 2 GB plan at $10.00. Panel overhead plus a database plus PHP workers is where 1 GB starts swapping.

**Anything that compiles, indexes, or serves many concurrent PHP requests:** the 8 GB plan at $38.00, because it is the first tier with a second core. The 4 GB plan at $20 looks like the natural upgrade from 2 GB, and for memory it is, but it will not give you more CPU.

**16 GB and above:** consolidating many containers on one box, running a game server with a big mod pack, or hosting a database that needs the whole slice. A single website does not need 32 GB, and the $145/mo plan exists for people who already know why they want it.

Regional choice gets less attention than it should. The cart currently stocks Las Vegas, and a third-party directory counts four BuyVM locations across North America and Europe. Put the server where your users are, not where the cheapest stock happens to be.

## How FranTech compares on the 2 GB tier

Same memory tier, monthly billing, USD, no annual prepay assumed. Page dates matter here because one of these was last updated in 2024.

| Provider (page date) | Plan | RAM / vCPU | NVMe | Monthly |
| --- | --- | --- | --- | --- |
| FranTech (cart, checked Nov 2026) | LV Ryzen KVM 2GB | 2 GB / 1 | 40 GB | $10.00 |
| LightNode (2026-10-28) | Start | 2 GB / 1 | 50 GB | $7.71 |
| WebFundament (undated) | Starter | 2 GB / 1 | 40 GB | $7.99 |
| OperaVPS (2024-07-04) | VPS 2048 | 2 GB / 3 | 30 GB | $17.99 ($14.39 if billed annually) |

Bandwidth is not identical and the table hides it. FranTech and WebFundament list unmetered traffic at 1 Gbps; LightNode's Start plan includes 1 TB; OperaVPS lists unmetered at 1 Gbps on VMware rather than KVM. OperaVPS's $14.39 headline is the annual-billing equivalent, so the honest monthly figure to compare is $17.99.

Two other hosts sit outside this tier. Infrawire's entry plan is €8.30/mo for 2 cores and 4 GB of RAM on a discounted rate against a €16.60 list price, which is a different configuration and a different currency. LightNode bills hourly, which none of the others do, and that alone can justify a higher monthly rate if you plan to tear the box down after a week.

Where FranTech wins on this table is the /48 IPv6 block on every plan, unmetered gigabit, and BGP sessions on a $10 slice, which is unusual at that price. Where it loses is flexibility: no hourly billing, no annual discount, and a three-day refund window against the seven days some competitors advertise.

## Limits worth knowing before you pay

Small plans go out of stock often, and the 512 MB and 1 GB tiers are the usual casualties. If the plan you want is unavailable, waiting a few days is more sensible than overbuying a larger slice you will not use.

Support is ticket-based, with weekday coverage and weekend replies that a third-party profile puts at roughly two hours. No uptime SLA is published, so the guarantee you are buying is the refund window, not a credits clause.

Independent reputation is decent rather than glowing. Trustpilot shows 3.8 out of 5 from 948 reviews, which is a real sample rather than a badge on a sales page. Hosts that publish 4.8 out of 5 with no named review platform are telling you less.

## Before you order

Confirm three things at checkout, in this order. First, that PayPal appears as a payment option on the invoice for the plan and location you picked, since stock and payment methods can differ by product line. Second, that the price shown is the recurring monthly price rather than a first-term rate, because the cart labels figures as "starting from" and that wording can imply a minimum billing period. Third, the refund window that applies to your payment method, given the three-day limit reported for card and PayPal refunds.

If the answer to all three matches what you need, the 1 GB plan at $5.00 is the sensible default and the 2 GB at $10.00 is the sensible upgrade.

👉 [Start with the 1 GB FranTech plan for $5.00/mo](https://my.frantech.ca/aff.php?aff=7343)
