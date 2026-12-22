# MYAMIA – 25 Dec relaunch: what's built + switch-on checklist

Ad account: **Myamia – 1479162889285549 (USD)** · Page 102985586161200 · IG 17841450835637307 · Pixel 1477776612986330
Sources: Lucie's brief (#peel-myamia, 21 Dec) · sheet "MYAMIA ads from 25 Dec" (tab *Ad copy*)

> **Status (22 Dec):** everything below is **published and PAUSED** (nothing delivers, no budget changed).
> - The 2 new prospecting ads: ad status **Off**.
> - Cart-abandoner campaign: **campaign Off**. Its single ad set and 3 ads are set to On, so switching on the campaign alone starts the whole thing.

---

## (a) 2 new ads – 14K prospecting campaign

Campaign `PL_MYAMIA_FB_PROS_NA_US_14KGold_Launch26_Purchase` → ad set `NA_US_14K_PROS_AdvPlus_Interests-LuxuryRetailers` (the live one; LAL1 not touched)

| New ad | Ad ID | Source ad (keeps running) |
|---|---|---|
| `NA_OnModel_IMG-CAR_EN_All_2` | 120249918971570434 | `NA_OnModel_IMG-CAR_EN_14KGold_2` |
| `NA_OnModel_VID-CAR_EN_All_2` | 120249918971560434 | `NA_OnModel_VID-CAR_EN_14KGold_2` |

- Same 10 cards (images / hero video, product links), Shop Now, same UTMs, Advantage+ creative add-ons off.
- Copy = **Option 5 – Heirloom (no material)** (both sources use the Heirloom copy):
  - Primary text: "Made to feel like something from your mother's jewelry box, and chosen by you. Handcrafted in small batches in New York City. Find the piece you'll pass down one day."
  - Hero card headline: "Tomorrow's heirlooms, made in NYC" (was "Solid 14K Gold Collection") · description "To keep or to gift". Other cards keep their product names.
- Link stays `/collections/14k-gold`.

## (b) Cart-abandoner campaign (~$2/day), generic, all products

Campaign `PL_MYAMIA_FB_RET_NA_US_All_CartAbandon_Dec26` (ID 120249918971800434) · Sales · ad-set budget

| Ad set | ID | Budget | Who | Products shown | Link |
|---|---|---|---|---|---|
| `NA_US_All_RT_CartAbandon30d` | 120249920332380434 | $2/day | Added to cart or started checkout in the last 30d, did not buy | the exact piece(s) they left, from **any** product (set "All Products", whole catalog, updates automatically) | /collections/all |

Purchase optimisation, 7d click / 1d view, US, 18–65, excludes `PL - Purchased - Shopify - 14 days`, manual FB/IG placements, Advantage+ audience off (retargeting only).
Out-of-stock items (71 variants at 22 Dec) are skipped by Meta automatically.

3 catalog (dynamic) ads, headline = product name automatically, copy from column H (no material named, so it fits every product):

| Ad | Description | Ad ID |
|---|---|---|
| `NA_SelfExpression_DPA_EN_All_CartAbandon` | 10% off your first order | 120249920336360434 |
| `NA_Heirloom_DPA_EN_All_CartAbandon` | Free returns within 14 days | 120249920336370434 |
| `NA_Craft_DPA_EN_All_CartAbandon` | Handcrafted in NYC | 120249920336600434 |

(The earlier 14K-only and Vermeil-only cart ad sets were deleted on 22 Dec. They never ran.)

---|---|---|---|---|---|
| `NA_US_14K_RT_CartAbandon30d` | 120249918973110434 | $1/day | Added to cart / started checkout in the last 30d, did not buy | the exact 14K pieces they left (set "14K Gold", 21 products) | /collections/14k-gold |
| `NA_US_Vermeil_RT_CartAbandon30d` | 120249918973240434 | $1/day | same | the exact Vermeil pieces they left (set "Gold Vermeil", 20 products) | /collections/the-vermeil-archive |

Both: purchase optimisation, 7d click / 1d view, US, 18–65, excludes `PL - Purchased - Shopify - 14 days`, manual FB/IG placements, Advantage+ audience off (retargeting only).

3 catalog (dynamic) ads per ad set, headline = product name automatically, copy from column H:

| Ad | Description | 14K ad ID | Vermeil ad ID |
|---|---|---|---|
| `NA_SelfExpression_DPA_EN_<14KGold/Vermeil>_CartAbandon` | 10% off your first order | 120249918976360434 | 120249918976530434 |
| `NA_Heirloom_DPA_EN_<…>_CartAbandon` | Free returns within 14 days | 120249918976370434 | 120249918976620434 |
| `NA_Craft_DPA_EN_<…>_CartAbandon` | Handcrafted in NYC | 120249918976520434 | 120249918976870434 |

---

## (d) 25 Dec switch-on checklist (for whoever covers – Phoebe is off)

Meta Ads Manager → account **Myamia** (act 1479162889285549). Ideally in the morning, US time.

**1. Switch on the 2 new prospecting ads**
- [ ] Campaign `PL_MYAMIA_FB_PROS_NA_US_14KGold_Launch26_Purchase` → ad set `NA_US_14K_PROS_AdvPlus_Interests-LuxuryRetailers`
- [ ] Toggle ON: `NA_OnModel_IMG-CAR_EN_All_2` and `NA_OnModel_VID-CAR_EN_All_2`
- [ ] Leave the `…14KGold_2` ads exactly as they are (they keep running).

**2. Switch on the cart-abandoner campaign**
- [ ] Toggle ON campaign `PL_MYAMIA_FB_RET_NA_US_All_CartAbandon_Dec26`. Its ad set and 3 ads are already On, so check they show Active.

**3. Set budgets to a $40/day total (hold until 29 Dec)**
- [ ] `NA_US_14K_PROS_AdvPlus_Interests-LuxuryRetailers`: $10 → **$36**
- [ ] `NA_US_14K_RT_CustomersEmailSubs`: **$1** (unchanged)
- [ ] `NA_US_14K_RT_WebVisitors180d`: **$1** (unchanged)
- [ ] `NA_US_All_RT_CartAbandon30d`: **$2** (already set)
- [ ] = **$40.00/day**. Check no other campaign is active (Vermeil BF26, Catalog, Sales Oct 2025 stay paused).

**4. Check (15–30 min later)**
- [ ] Every new item shows "Active" or "In review", not "Rejected" or "Ad set paused".
- [ ] If an ad is rejected: leave the rest running, screenshot the reason, message Piers.
- [ ] Open a preview of each new prospecting ad: no "14k Gold" or "Vermeil" in the primary text, and the link opens the store with UTMs.
- [ ] The cart ad set may show little or no delivery at first (small audience). That's expected.

**5. Tell Piers** (Slack #peel-myamia, he confirms to Maria)
> Hi Piers, the MYAMIA 25 Dec relaunch is live: the 2 new no-material ads (NA_OnModel_IMG-CAR_EN_All_2 and NA_OnModel_VID-CAR_EN_All_2) are running next to the current 14K ads, the cart-abandoner campaign is on at $2/day (all products, showing people the piece they left in their cart), and total spend is now $40/day until Lucie is back on the 29th. Could you let Maria know? Thanks!

**6. Monitor daily, 25–28 Dec (Meta and Shopify side by side)**
- [ ] Meta: spend vs $40/day, purchases, add to carts, cost per purchase, delivery issues.
- [ ] Shopify admin → Orders: count every order (with revenue), including "Direct" ones, because many ad-driven sales aren't attributed in Meta.
- [ ] Log per day: Meta spend · Meta purchases · Shopify orders and revenue · anything odd. Send to Piers (Lucie is off until 29 Dec).
- [ ] Message Piers if: spend > $50/day, an ad is rejected, there's an account or payment issue, or nothing delivers for 24h.
- [ ] Make no other budget or targeting changes. Next steps get planned with Lucie on 29 Dec.

---

### Notes / to watch
- Cart audience is small (about 40 add-to-carts in the last 3 weeks), so delivery will be light.
- Pixel and catalog match at 99.7% (AddToCart 100%), so the ad can show the exact product left in the cart.
- Cart ad set does not exclude existing customers or email subscribers (the copy mentions 10% for new subscribers). Kept on purpose so the audience stays as big as possible.
