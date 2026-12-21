# MYAMIA – 25 Dec relaunch: build plan (draft, NOTHING created in Meta yet)

Ad account: **Myamia – 1479162889285549 (USD)** · Page 102985586161200 · IG 17841450835637307 · Pixel 1477776612986330
Sources: Lucie's brief (#peel-myamia, 21 Dec) · sheet "MYAMIA ads from 25 Dec" (tab *Ad copy*)

---

## (a) 2 new ads in the 14K prospecting campaign

Campaign: `PL_MYAMIA_FB_PROS_NA_US_14KGold_Launch26_Purchase` (ACTIVE)
Live ad set: `NA_US_14K_PROS_AdvPlus_Interests-LuxuryRetailers` (ACTIVE, $10/day)
(The LAL1 ad set holds copies of the same 2 ads but is PAUSED → not duplicated unless Phoebe says so.)

| # | Source ad (keeps running) | New ad name | Creative | Copy |
|---|---|---|---|---|
| 1 | `NA_OnModel_IMG-CAR_EN_14KGold_2` (ad 120249633839680434) | `NA_OnModel_IMG-CAR_EN_All_2` | same carousel cards / images / links | Option 5 |
| 2 | `NA_OnModel_VID-CAR_EN_14KGold_2` (ad 120249684868290434) | `NA_OnModel_VID-CAR_EN_All_2` | same video hero + cards | Option 5 |

Both source ads use the **Heirloom** copy ("The kind of piece that gets passed down…"), so the no-material version is **Option 5 – Heirloom (no material)**:

- **Primary text:** Made to feel like something from your mother's jewelry box, and chosen by you. Handcrafted in small batches in New York City. Find the piece you'll pass down one day.
- **Headline (hero card):** Tomorrow's heirlooms, made in NYC
- **Description (hero card):** To keep or to gift

Kept as is: CTA Shop Now, link `https://myamia-store.com/collections/14k-gold`, URL parameters
`utm_source=Facebook&utm_medium=cpc&utm_campaign={{campaign.name}}&utm_content={{adset.name}}&utm_term={{ad.name}}`,
all Advantage+ creative features OFF (same as the originals). Status: **PAUSED**.

---

## (b) New generic cart-abandoner campaign (~$2/day)

- **Campaign:** `PL_MYAMIA_FB_RET_NA_US_All_CartAbandon_Dec26` · Sales · Highest volume · PAUSED
- **Ad set:** `NA_US_All_RT_ATC-IC30d` · $2/day · Purchase on pixel 1477776612986330 · 7d click / 1d view · US · 18–65 · same manual placements as the 14K RET ad sets · Advantage+ audience OFF
  - Include: Add to cart + Initiate checkout, last 30 days (new website custom audience; the existing "PL - Add to cart - 180 days" is too wide for cart abandoners)
  - Exclude: `PL - Purchased - Shopify - 14 days`
- **Ads:** Advantage+ catalog (dynamic) ads, so the headline shows the product name automatically (as in the sheet). Catalog "Shopify Product Catalog" 6158990787551362, product set covering **all** materials (to confirm, see open questions). Shop Now, same UTMs.

| Ad name | Primary text (column H, updated) | Headline | Description |
|---|---|---|---|
| `NA_SelfExpression_DPA_EN_All_CartAbandon` | The one piece people will ask about, and the one that will make you feel most like yourself. Color-rich stones, made by hand in New York City. Discover yours and make it part of your every day.⏎⏎New subscribers get 10% off their first order, plus 14 days of free returns. | {{product.name}} | 10% off your first order |
| `NA_Heirloom_DPA_EN_All_CartAbandon` | That familiar feeling of wearing something special, like a piece from your mother's jewelry box, only this one is chosen by you. Made by hand in New York. Order yours, to keep or to gift.⏎⏎New subscribers get 10% off their first order, plus 14 days of free returns. | {{product.name}} | Free returns within 14 days |
| `NA_Craft_DPA_EN_All_CartAbandon` | There's a quiet confidence in wearing something made with this much care. Set and polished by hand in New York City. Order yours and wear it every day, for years.⏎⏎New subscribers get 10% off their first order, plus 14 days of free returns. | {{product.name}} | Handcrafted in NYC |

---

## (c) Status after build

Everything new stays **OFF**: 2 new ads (in an active ad set) + the whole cart-abandoner campaign. No budget changes before 25 Dec.

---

## (d) 25 Dec switch-on checklist (for whoever covers – Phoebe is off)

Account: Meta Ads Manager → **Myamia** (act 1479162889285549). Do it in the morning US time if possible.

**1. Switch on the 2 new prospecting ads**
- [ ] Campaign `PL_MYAMIA_FB_PROS_NA_US_14KGold_Launch26_Purchase` → ad set `NA_US_14K_PROS_AdvPlus_Interests-LuxuryRetailers`
- [ ] Toggle ON: `NA_OnModel_IMG-CAR_EN_All_2` and `NA_OnModel_VID-CAR_EN_All_2`
- [ ] Do NOT touch the `…14KGold_2` ads – they keep running alongside.

**2. Switch on the cart-abandoner campaign**
- [ ] Toggle ON campaign `PL_MYAMIA_FB_RET_NA_US_All_CartAbandon_Dec26`, its ad set `NA_US_All_RT_ATC-IC30d` and all 3 ads.

**3. Raise total budget to $40/day (hold until 29 Dec)**
Set the daily budgets to exactly (total = $40.00):
- [ ] `NA_US_14K_PROS_AdvPlus_Interests-LuxuryRetailers`: $10 → **$__** *(to confirm with Phoebe)*
- [ ] `NA_US_14K_RT_CustomersEmailSubs`: **$1** (unchanged unless confirmed)
- [ ] `NA_US_14K_RT_WebVisitors180d`: **$1** (unchanged unless confirmed)
- [ ] `NA_US_All_RT_ATC-IC30d`: **$2**
- [ ] Check no other campaign in the account is active (Vermeil BF26 and old Sales/Catalog campaigns stay paused).

**4. Check (15–30 min after)**
- [ ] All new items show "Active" / "In review" → "Active" (not "Rejected", not "Ad set paused").
- [ ] If an ad is rejected: leave the rest running, screenshot the reason, message Piers.
- [ ] Open each new ad's preview: no "14k Gold"/"Vermeil" in the primary text, link opens the store with UTMs.

**5. Tell Piers** (Slack #peel-myamia, he confirms to Maria)
> Hi Piers, the MYAMIA 25 Dec relaunch is live: 2 new no-material ads (NA_OnModel_IMG-CAR_EN_All_2 and NA_OnModel_VID-CAR_EN_All_2) are running next to the current 14K ads, the generic cart-abandoner campaign is on at $2/day, and total spend is now $40/day until Lucie is back on the 29th. Could you let Maria know? Thanks!

**6. Monitor daily, 25–28 Dec (Meta + Shopify side by side)**
- [ ] Meta: spend vs $40/day, purchases, add to carts, CPA, delivery issues.
- [ ] Shopify admin → Orders (and Analytics → Sessions/Orders by source): count every order, including "Direct" ones – many ad-driven sales aren't attributed in Meta.
- [ ] Note per day: Meta spend · Meta purchases · Shopify orders (total + revenue) · anything odd. Send to Piers (Lucie is off until 29 Dec).
- [ ] Red flags → message Piers: spend > $50/day, an ad rejected, account/payment issue, zero delivery for 24h.
- [ ] Do not change budgets/targeting beyond this checklist; next steps are planned with Lucie on 29 Dec.
