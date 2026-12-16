# Signee Meta Ads plan (draft, 3 Dec 2026)

Status: draft for Josette's review. Updated 16 Dec 2026 with the accounts that now exist. Nothing built as an ad, nothing published.

## Where we are (16 Dec 2026)

| Item | State |
|---|---|
| Business portfolio | Signee, ID 1647908153779972. Josette and Kim both Full access. Nic is not in it. |
| Facebook Page | Signee, ID 1566035456589574 (public ID 61597641320829). Bare: default blue S picture, 0 followers, no posts, website link and "E-commerce website" label only. Josette Full access. |
| Instagram | @signeesigns, ID 17841474799054488, linked to the portfolio. 14 posts, 74 followers. |
| Ad account | Signee, ID 2433527237458917, AUD, Melbourne time. Created by Josette 14 Dec. Kim set herself Full access and added the card (Visa ending 7421, Default) on 15 Dec. Business information saved 16 Dec: Alpha Lewis Signs Pty. Ltd., 242 Dryburgh Street, North Melbourne VIC 3051, ABN 85 082 813 796 (Meta's own text says a valid ABN means no GST is charged; not yet seen on a real invoice). |
| Datasets and pixels | None in the portfolio (read 16 Dec). Catalogues not checked. |
| Shopify | Only the Online Store channel is installed; custom pixels are GA4 Purchase Tracking and GA4 Funnel Events. No Meta Pixel. Josette's login cannot open Settings > Apps or Sales channels. Permission asked from Nic on WhatsApp 15 Dec. |
| Cookie banner | None seen in the home page content on 16 Dec (footer not read). |
| Budget | A$225 a month approved by Josette and by Kim's yes to the 3 Dec email route (Josette confirmed 11 Dec). Campaigns not started. |

Pixel route: use ONE route only. The Shopify Facebook and Instagram channel is preferred (Pixel, server events and catalogue together). Running the channel AND a Google Tag Manager Pixel would send each event twice with different event IDs, so Meta cannot remove the duplicates and the add to cart counts get inflated. Google Tag Manager is the fallback only if the channel cannot be installed.

Live prices read 16 Dec from the home page: Walter from $449, Flossy $229, Winnie $319, Mabel $259, Stanley $289, Henry $119, Theodore $229, Lottie $329, Mini Theodore $159, Mini Flossy $159. Henry was $138 in October ad headlines, so the Google Ads Henry headline needs a check.

Ad drafts for review: `meta-ad-drafts-dec-16-2026.md`.

## Why Meta, and what it is for

Kim's September brief asked for two things: online sales, and customer data capture for a future Meta retargeting audience. Google Ads covers people who are already searching. Meta covers two other jobs:

1. Bring back people who visited the site and did not buy. Paid Google visitors who viewed a product page: 305 view_item events from 244 people since launch, but only 12 people added to cart and 1 bought. Most of that audience leaves without a second chance today.
2. Reach people who would buy a sign but are not searching for one (new cafe, salon or shop fit-outs).

Honest limit: the site is small. Paid Google traffic is about 125 sessions a week, so retargeting pools will be small for a while. The plan builds the audiences first and spends modestly until they fill.

## Structure to build (modelled on a single Sales campaign split by offer)

One Sales campaign, lowest cost bidding with no cap, with ad sets split by product line, not by audience. Same split as the Google ad groups so results can be compared:

| Ad set | Products | Landing page |
|---|---|---|
| Blade signs | Flossy, Theodore, Mini Flossy, Mini Theodore | /collections/blade-signs |
| A-frames | Winnie, Mabel, Walter | /collections/a-frame-signs |
| Illuminated and other | Lottie, Henry, Stanley | product pages |

At the A$225 a month budget, launch only the first ad set below, in retargeting mode; the other two wait for more budget.

Settings for every ad set:
- Location: Australia.
- Ages: 25 to 65.
- Audience expansion (Advantage+ audience) on, with the warm audiences below added as suggestions.
- Placements: automatic across Facebook and Instagram.
- Naming: `AU_25+_Blade_Signs`, `AU_25+_A_Frames`, and ads named `v1_short_description`, `v2_...` so versions can be tracked.

## Optimisation event (differs from a mature account)

A mature account optimises on Purchase. Signee cannot yet: Meta learns best with about 50 optimisation events per ad set per week, and Signee has had 1 ad sale in two months. Staged plan:

1. Weeks 1 to 4: optimise on Add to Cart for retargeting, and on Landing Page Views for cold traffic. Both give Meta enough events to learn from.
2. Once Add to Cart events reach about 50 a week across the account, move retargeting to Initiate Checkout.
3. Move to Purchase only when purchases reach roughly 50 a week or Meta stops learning on Initiate Checkout. This may not happen at Signee's volume; that is acceptable.

## Audiences, built in stages

| Stage | Audience | Source | Ready |
|---|---|---|---|
| 1 | Website visitors, last 30 and 180 days | Meta Pixel (to be installed) | Starts filling the day the Pixel fires |
| 1 | Product viewers who did not add to cart | Pixel ViewContent event | Same |
| 1 | Add to cart, no purchase, last 30 days | Pixel AddToCart event | Same |
| 2 | Email subscribers | Klaviyo list uploaded as a Customer List | Needs Kim and Nic's yes to use the list |
| 2 | Past purchasers (exclusion for acquisition ads) | Shopify customers | Same |
| 3 | Lookalike of purchasers | Needs about 100 or more purchasers | Not for months |
| 3 | Facebook and Instagram page engagers | Page and Instagram account | After they have posts or ads |

Cold targeting to start: Australia-wide, Advantage+ audience with detailed interest suggestions for small business owners, hospitality, retail and salon owners, shop fit-out. Exclude purchasers.

## Tracking (the part that must be right before spending)

1. Meta Pixel plus Conversions Application Programming Interface. The Pixel alone loses events on iPhones and with browser privacy settings. The Shopify Facebook and Instagram sales channel installs both, plus the product catalogue. Check Online store apps in Shopify first to see what is already installed and whether it clashes with the existing custom pixels ("GA4 Purchase Tracking" and "GA4 Funnel Events"). Josette's collaborator access may not allow installing the app; if not, Nic installs it on our instruction. Fallback: Google Tag Manager container GTM-NFD4DZ2H for the Pixel base code plus a custom pixel for ViewContent, AddToCart, InitiateCheckout and Purchase.
2. Events to confirm firing, with value and currency (Australian dollars): ViewContent, AddToCart, InitiateCheckout, Purchase.
3. UTM tags on every ad, so Shopify and Google Analytics 4 orders show which campaign, ad set, ad and placement they came from. Tag string for the "URL parameters" field:
   `utm_source=facebook&utm_medium={{adset.name}}&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{placement}}`
   Use `facebook` as the source so Google Analytics 4 groups it properly. This also closes the attribution gap noted for the one Google ad sale.
4. Domain verification for signeesigns.com.au in Meta Business settings (needs a DNS record from Kim or Nic, or the Shopify channel can do it).
5. Meta consent: confirm the site shows a cookie or consent banner suited to Australian visitors before the Pixel goes live. Australian privacy law does not require a banner as Europe's does, but the Klaviyo pop-up is the only data capture today.

## Creative

- Lead with the product on a real wall or shopfront, not a studio shot. Video first (a 10 to 20 second clip of a sign being lit, flipped or hung), static images second.
- Copy is specific: size, material, price from, free shipping Australia-wide (except Walter, click and collect only), logo customisation. Use only claims in `campaign-build/verified-claims-oct-2-2026.md`, and recheck prices against the live site on the day.
- Retargeting ads: the exact product they viewed (use the catalogue), plus the logo-customisation offer.
- No phone call button (Nic said no call tracking on 8 Oct 2026).
- Do not run the 10 percent Klaviyo discount as an ad offer without Nic's yes.

## Budget proposal (needs Kim and Nic's yes)

Josette's decision (3 Dec 2026): A$225 a month for Meta, about A$7.40 a day. Google stays at A$32 a day (about A$975 a month), so the total is about A$1,200 a month, the figure Kim was told on 8 Sep 2026. Nothing is taken from Google. To confirm with Kim: that the A$1,200 covers total ad spend, since it was first described as Search only.

What A$7.40 a day means in practice:
- One ad set only, not three. Start with retargeting (people who viewed a product or added to cart), because it needs the smallest budget and the audience is already warm. Cold traffic waits until retargeting shows results or the budget grows.
- Meta will not get close to 50 optimisation events a week at this size, so it will stay in learning. Optimise retargeting on Add to Cart, accept slow learning, and judge on cost per add to cart and on the orders carried by the UTM tags, not on Meta's own sales figure.
- Retargeting pool: about 900 paid visitors in two months plus organic. A$7.40 a day reaches that pool several times a month, so frequency needs watching. Cap at about 3 impressions per person per week; pause and refresh creative if frequency passes that.
- If cold traffic is added later, it takes budget from this A$225 or needs a separate yes.

Review after 30 days. If add to cart cost is worse than Google Shopping's, or sales stay at zero, move the A$225 back to Google Shopping.

## Order of work

| Step | Who | Blocked on |
|---|---|---|
| 1. Ask Kim and Nic to create a Meta business portfolio and ad account (they own it), add Josette as admin, and confirm any existing Facebook Page or Instagram account | Kim and Nic | WhatsApp message from Josette |
| 2. Check Shopify apps and the existing pixels, then install the Pixel and Conversions Application Programming Interface | Josette, or Nic | Step 1 |
| 3. Test events with a real order and the Meta Events Manager test tool | Josette | Step 2 |
| 4. Verify the domain and upload the email list | Josette | Kim and Nic's yes on the list |
| 5. Build the campaign paused, with UTM tags, then screenshot for review | Josette | Steps 3 and 4 |
| 6. Build a separate Signee-only Meta connection (own app, own token, never the Kenny Fuels or Ninja Digital ones) to read results | Josette | Step 1 |
| 7. Launch after Josette's check; first read at 7 days | Josette | Step 5 |

## Open decisions for Josette

1. Send the WhatsApp message to Kim and Nic for step 1? (Draft on request.)
2. Budget: decided A$225 a month (3 Dec); confirm with Kim that the A$1,200 a month covers total ad spend.
3. Shopify Facebook and Instagram channel versus Google Tag Manager route: decide after the app check in step 2.
