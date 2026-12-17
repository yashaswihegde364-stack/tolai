# TROT pitch deck: prompts

Prompts for building a high-impact pitch deck that presents the ₹20,000-a-month performance marketing plan to TROT (trot.co.in). Every number here comes from the plan. Every image is a real file in this kit. README.md explains how to use them step by step.

**Contents**

1. Master prompt: for Claude, ChatGPT or Microsoft Copilot (one paste)
2. Gamma: style instructions plus the slide outline
3. Canva: short prompt
4. Follow-up prompts: numbers check, polish, speaker notes, objections, short version
5. Image-generation prompts: background textures only
6. Claims to confirm before the deck goes out

Placeholders in square brackets, such as `[Your name / agency]`, are for you to fill in. Search for `[` before sending the deck.

---

## 1. Master prompt

Copy everything inside the box. Attach the images from `screenshots/`, `charts/` and `product-photos/` in the same message. If your tool limits attachments, attach only the files named in the slide outline.

````text
ROLE
You are a senior presentation designer and performance-marketing strategist. You build investor-grade pitch decks for small Indian D2C brands: clear, visual, honest, and persuasive without hype.

GOAL
Build a 21-slide, 16:9 pitch deck that persuades the founder of TROT, a Jaipur leather-belt brand, to:
(1) approve a ₹20,000-a-month performance marketing plan for January–March 2027, and
(2) pay a ₹5,000 first-month fee before the ads go live on 4 January 2027.

AUDIENCE
TROT's founder, who owns the product and the website. Not a marketer. Reads the deck on a laptop in a meeting, then again as a PDF on WhatsApp. They care about: will this bring orders, what will it cost, what must they do, and can they trust us.

TONE
Confident, specific, respectful. Plain English (Indian English spelling: "colour", "optimise"). Short sentences. Name problems on the website plainly but kindly: the product is strong, the shop isn't ready for paid traffic yet. No jargon without a one-line explanation. No hype words ("revolutionary", "skyrocket", "guaranteed").

HARD RULES (do not break)
1. Use only the facts in the FACT SHEET below. Never invent a number, a statistic, a client, a result or a quote. If something is missing, write a [bracketed placeholder].
2. Never create testimonials, reviews, star ratings, customer names or "results we achieved". TROT has zero reviews today; say so.
3. Never generate or draw images of the belts, buckles, the founder, the workshop, customers or models. Use only the attached product photos and screenshots. AI images are allowed only as abstract background textures.
4. Show the annotated screenshots whole. Do not crop out, cover or recolour the red callout labels.
5. Projections are estimates. Label them "estimate" or "scenario". Never call them targets we promise.
6. The six lighter belts appear on the risk slide only, never on a product, creative or ad slide.
7. Do not print any phone numbers or email addresses from the website.
8. Money: ₹ symbol, Indian digit grouping (₹20,000; ₹1,00,000 if lakhs ever appear). Dates: "4 January 2027".
9. Claims marked [verify] stay marked until the presenter removes the marker.

FACT SHEET (single source of truth)

Brand
- TROT, "Tradition in Every Stitch". Leather belts, address in Jaipur. Online store trot.co.in (WordPress + WooCommerce), live since about August 2026.
- 22 belts in four lines, sizes 30–40, every product currently marked "Sale!" (35–62% off listed prices):
  - Polo (4), ₹1,499 each: La Fiesta (multicolour), Pampa Rosado (black, rose pink, cream), Gaucho Earth (rust, cream, olive), Pampas Pride (navy, sky blue). Buffalo full-grain leather, solid brass buckle, hand-stitched Pampa-style embroidery.
  - Heritage (8), ₹1,099–1,700: Alpine Crest, Forest Clash, Royal Crest, Desert Bloom, Dune Trail, Sand Whisper, Canning Maroon, Canning Brown. Goat or buffalo leather; stag, lion-crest, camel and mandala buckles.
  - Western (4), ₹1,499–2,499: Heritage Reins ₹2,499 (horse-bit embossed buffalo leather, solid brass buckle), Monarch ₹1,800, Sky Sovereign ₹1,799 (eagle buckle), Highland Stag ₹1,499.
  - Lighter belts (6), ₹1,399–1,499: buckle holds a lighter. Ad-policy risk (see Risks).
- The product text says "handcrafted" and "hand-stitched". "Made in Jaipur" is not stated on the site: [verify].
- Comparable Argentine polo belts sell for about £79 in the UK: [verify against a current listing].

What the website audit found (checked 17 December 2026)
- No Meta Pixel, no Google Analytics 4, no Google tag. Sales from ads can't be measured, and Meta's system can't learn.
- About page is theme demo content: lorem ipsum and a fake team ("Troy Gray, CEO / Founder").
- Blog holds seven demo lorem-ipsum posts.
- Template text left in policies (shipping policy shows "[1–3 business days]") and product pages.
- Social icons link to template URLs (http://url, mailto:your@email). Homepage Instagram block shows "No images found."
- Zero reviews on all 22 products. No size guide. Returns only for damaged, defective or wrong items.
- Payment is prepaid only (PayU). No cash on delivery.
- WhatsApp appears only as a share button, not as a chat button.
- On a phone (Pixel 7), Add to Cart starts about 1.2 screens down the product page.
- Strengths: real product photography, detailed product descriptions, distinctive buckles, a heritage story, prices well below imported equivalents.

The big idea: four principles
1. Sell the craft, not the discount.
2. One Meta campaign, many different creatives.
3. Make buying feel safe (size guide, free size exchange, WhatsApp help, real reviews).
4. Measure before spending (tracking goes in before the first rupee).

What the experts say (book, idea, what it means for TROT)
- Claude Hopkins, Scientific Advertising: test everything, track every sale → install tracking first; small, cheap tests.
- David Ogilvy, Ogilvy on Advertising: specific facts sell → "full-grain buffalo leather, solid brass buckle", not "premium quality".
- Eugene Schwartz, Breakthrough Advertising: match the buyer's awareness → most people don't know TROT, so lead with the belt and the craft, not the brand name.
- Byron Sharp, How Brands Grow: be distinctive and easy to recognise → the same palette, logo in the first 2 seconds, "Tradition in Every Stitch" on every ad.
- Les Binet & Peter Field, The Long and the Short of It: brand building and sales activation work together → even sales ads keep the brand look.
- Rory Sutherland, Alchemy: perceived value matters → gift box, leather-care card, the story of the hands that made it.
- Robert Cialdini, Influence: social proof → collect real photo reviews; use creators.
- Alex Hormozi, $100M Offers: raise the likelihood of success, lower the effort → size guide, free size exchange, WhatsApp help, two-belt bundle.
- Alistair Croll & Benjamin Yoskovitz, Lean Analytics: one metric that matters → cost per order.
- Platform rules: Meta sales campaigns need about 50 optimisation events a week per ad set to leave the learning phase; Meta's 2025 ad system (Andromeda) rewards creative variety. Google's Smart Bidding needs about 15–30 conversions in 30 days, so Search starts on manual bids.

Budget: ₹20,000 a month (month 1)
- Meta sales campaign (website): ₹10,000 (about ₹330 a day, 50%)
- Meta Click-to-WhatsApp ads: ₹3,500 (about ₹115 a day, 17.5%)
- Google Search ads (plus free Shopping listings): ₹3,500 (about ₹115 a day, 17.5%)
- Creator collaborations: ₹3,000 (3–4 creators, 15%)
- Meta and Google add 18% GST on ad spend. TROT pays the ad budget directly from its own ad accounts; creators are paid directly.
- February: gifting ads run 18 January–3 February; buyers order by 1 February for Valentine's Day delivery. March: 70–80% of the budget moves to the winning channel.

Channel playbook
- Meta sales: Sales objective, optimised for Purchase. One campaign, one ad set. India, ages 21–50, men and women (women buy belts as gifts), broad targeting. 6–8 clearly different creatives at launch; 3–5 new ones every two weeks. Catalogue carousel without lighter belts. If fewer than 4 purchases after ₹4,000, switch the optimisation to Add to Cart until the site records 10 purchases a week.
- Click-to-WhatsApp: reassurance angle, "Not sure of your size? WhatsApp us and we'll help you pick." Close with a PayU payment link or a ₹100 UPI advance. Reply within 15 minutes, 10 am–10 pm. Log every chat in a sheet.
- Google: free Shopping listings via Merchant Center. Search ad groups: Polo, Western, Craft (buffalo leather, handmade, brass buckle), Brand. Negative keywords (free, wholesale, seat belt, kids, lighter…). Clicks capped at about ₹20.
- Creators: 4–5 Instagram creators with 3,000–30,000 followers (Jaipur menswear, motorcycling, polo and riding, wedding styling). A free belt plus ₹500–1,000 for one Reel, raw footage and 90 days of partnership-ad rights. Paid posts labelled, as ASCI requires.
- Free: the founder messages about 100 warm contacts at launch. WhatsApp follow-ups after each order: day 1 thank-you, day 7 review request, day 30 second-belt offer.

Eight launch creatives (opening line or shot, first 2 seconds)
1. Craft proof: hands stitching or embossing leather: "Every stitch on this belt is done by hand in Jaipur" [verify]
2. Founder to camera: "I make leather belts in Jaipur. Here's why." [verify]
3. Price contrast: "Argentine polo belts sell for about £79 in the UK. This one is hand-stitched in Jaipur." [verify both claims]
4. Buckle close-up: macro shot of a stag, eagle or horse-bit buckle turning in the light, no speech.
5. One belt, three looks: office, weekend, wedding (including a kurta look).
6. "Where did you get that belt?": a friend asks, the wearer answers.
7. Real-leather check: bend the strap, show the cut edge and stitching up close.
8. Catalogue carousel: top 8 belts, name and price on each card, no lighter belts.
Rules: TROT logo in the first 2 seconds; captions on; Hinglish versions of the two best ads ("Asli leather, haath ki silai. Jaipur se seedha aap tak."); no flames, cigarettes or smoking; no fake countdowns.

Week 0: fixes before any money is spent (21 December 2026–3 January 2027)
- Tracking: Meta Pixel + Conversions API + catalogue (free Facebook for WooCommerce plugin); GA4, Google Ads tracking and Merchant Center (free Google for WooCommerce plugin); Microsoft Clarity; "How did you hear about us?" at checkout. A test order must show as a Purchase.
- Trust: real About page (founder, workshop, photos); delete demo blog posts and template text; real social links; switch on photo reviews and collect 15–20 genuine ones from first buyers.
- Buying: size guide on every product page; free size exchange; floating WhatsApp button; price, size and Add to Cart on the first phone screen; sticky Add to Cart; readable homepage headline; test cash on delivery for 4 weeks with a ₹99 fee and WhatsApp confirmation.
- Offer: one honest price plus dated launch offers instead of permanent "Sale!"; two-belt bundle at ₹2,599; gift box and care card.

Unit economics (per order, assumptions marked *)
- One belt at ₹1,499: GST* −₹229, making cost* −₹450, shipping −₹80, packaging −₹40, payment fee −₹30 → ₹670 left to pay for the ad. Break-even return on ad spend ≈ 2.2×.
- Two-belt bundle at ₹2,599: ₹1,111 left. If belts are taxed at 5% GST, one belt leaves about ₹830.
- *GST rate (18% assumed) and making cost (₹450 assumed) must be confirmed by TROT.

Month-1 scenarios (estimates; ₹17,000 of ads after creator fees, ₹1,600 average order)
- Cautious: ₹1,000 per order → 17 orders → ₹27,200 sales → 1.6× return
- Base: ₹650 per order → 26 orders → ₹41,600 sales → 2.4× return
- Good: ₹425 per order → 40 orders → ₹64,000 sales → 3.8× return
- Month 1 will likely land between cautious and base while Meta learns. Goal for March: ₹670 or less per order.

Weekly targets
- Meta cost per 1,000 impressions ₹80–200 · link click-through rate 1%+ · Meta cost per click ₹8–25 · Reel 3-second view rate 25%+ · visits that add to cart 5%+ · visits that buy 1–2% · WhatsApp chats that buy 8%+ · cost per order ₹900 or less in January, ₹670 or less by March.

90-day roadmap
- Week 0, Fix and track (21 Dec–3 Jan) → gate: go live on 4 January only once a test order is tracked.
- Month 1, Test (4–31 Jan): 8 creatives, Meta sales + WhatsApp, Google niche search, creator Reels, gift ads from 18 Jan → gate: website or WhatsApp? 70% of Meta money to the cheaper one.
- Month 2, Gift and learn (1–28 Feb): gift ads end 3 Feb, Jaipur polo-season shoots, 3–5 new creatives, real-review ads, bundle → gate: keep Google only if within 1.5× Meta's cost per order.
- Month 3, Back the winner (1–31 Mar): 70–80% to the winner, Shopping once 30 orders a month, Delhi polo content, day-30 repeat offers.

Weekly reporting and decision rules (every Monday, 30 minutes)
- Pause any ad that spends ₹1,400 without a sale.
- Re-cut any Reel under a 20% 3-second view rate after 2,000 impressions.
- Scale by 20% when cost per order stays under ₹600 for 7 days with at least 5 orders.
- Wait 7 days after any change; never move a budget more than 20% at once.
- Stop and fix: if every line is above ₹1,200 per order after week 4, pause ads, fix the offer and site, restart.
- Judge on rolling two-week numbers.

Risks
- Lighter belts: Meta bans ads for tobacco "related paraphernalia"; Google bans products that "directly facilitate" tobacco use. Keep all six out of ads and feeds; sell them via Instagram posts and WhatsApp.
- Prepaid-only checkout: fewer first orders. But 22–38% of cash-on-delivery orders in India come back undelivered, against 2–5% of prepaid ones. Test COD with a fee and confirmation.
- Assumed costs (making, shipping, GST): replace before launch.
- Small numbers: 20–40 orders a month swing a lot; decide on two-week numbers.
- Rising ad costs: 40–80% higher around Diwali and IPL; do the testing in January–February.
- Permanent "Sale!" badges look inflated; move to honest prices with dated offers.

INVESTMENT (the fee slide must say exactly this)
- Month-1 fee: ₹5,000 [+ GST if applicable], payable before the ads go live.
- It covers [edit to match your scope]: Week 0 setup (tracking, Merchant Center, WhatsApp catalogue), building the three campaigns, briefs for 8 launch creatives and the creators, daily monitoring in January, and four Monday reviews with a written report.
- Ad and creator budget: ₹20,000 a month, paid by TROT directly (₹17,000 to Meta and Google from TROT's own ad accounts, which add 18% GST; ₹3,000 to creators). This money never passes through us.
- Month-1 total: ₹25,000 (₹5,000 fee + ₹20,000 budget) [+ GST if applicable].
- From month 2: management fee [to be agreed].

Next steps
1. Approve the plan by [date, e.g. 20 December 2026].
2. Pay the ₹5,000 month-1 fee before the ads go live.
3. Share access: WordPress admin, Meta Business Manager (partner access), Google Ads and Merchant Center, the WhatsApp Business number.
4. Answer five questions: making cost per belt, shipping cost, GST registration and rate, who answers WhatsApp chats, which Instagram account to link.
5. Week 0 fixes: 21 December–3 January.
6. Ads go live: 4 January 2027, once a test order shows up in tracking.

DESIGN SYSTEM
- Feel: Jaipur heritage meets modern D2C. Warm, crafted, premium, calm. Lots of white space. One idea per slide.
- Colours (hex):
  - Cream background #FBF7F0
  - Sandstone panels #EFE3D0
  - Ink (text) #2B1A12; muted text #6E6259
  - Leather brown #8E4420 (primary accent: titles' key words, key numbers, buttons)
  - Brass #C98A1E (secondary accent: thin rules, icons, gate markers; never body text)
  - Jaipur pink #D9768A (sparingly: the one surprising fact per section)
  - Alert red #D7263D (only for website-problem callouts, matching the screenshot labels)
- Type: headings in an elegant high-contrast serif (Playfair Display, or Cormorant Garamond); body and numbers in a clean sans (Inter, or Montserrat). Titles 36–44 pt, body 16–20 pt, hero numbers 72–110 pt in leather brown.
- Signature motif: a thin dashed "saddle-stitch" line in brass used as dividers and under titles, a nod to "Tradition in Every Stitch". Use it with restraint.
- Titles are action titles: a full sentence stating the takeaway, 12 words at most.
- Body: at most 3 bullets or 40 words per slide. Push detail into speaker notes.
- Screenshots: desktop shots inside a minimal laptop or browser frame, phone shots inside a minimal phone frame, soft shadow, rounded corners. Never stretch or crop off a red label.
- Product photos: on cream, soft shadow, consistent sizes in a grid.
- Charts: use the attached chart PNGs as they are (already in brand colours). If you rebuild a chart natively, copy every number exactly and use leather brown bars, brass for deductions, and a dashed grey break-even line.
- Icons: simple line icons, 2 px stroke, leather brown.
- Footer on every slide except the cover: "TROT × [Your name / agency] · Confidential · December 2026" and the slide number, small, muted.
- Sections: slides 3, 6, 12 and 18 open new sections. Put a small brass label above their titles: THE WEBSITE, THE PLAN, THE NUMBERS, THE INVESTMENT. A subtle sandstone or leather texture may be used on the cover and the final slide only.

OUTPUT
- Build the deck as a downloadable .pptx file (16:9), with speaker notes in each slide's notes field.
- Then list: (a) any fact you could not place, (b) every [placeholder] and [verify] left in the deck, (c) any image you could not find.
- If you cannot create a file, output the deck slide by slide in the same structure as the outline below, ready to paste into slides.

SLIDE OUTLINE
Each slide below has a title, on-slide content, "Image:" lines naming the attached file to place, and "Notes:" lines for speaker notes (never put Notes text on the slide). Slides are separated by ---.

---
# TROT: from beautiful belts to steady online orders
A ₹20,000-a-month performance marketing plan · January–March 2027
Prepared for TROT, Jaipur · by [Your name / agency] · December 2026
Image: product-photos/western_heritage-reins_2499.jpg (large, right half, on cream)
Notes: Thank them for the time. "In the next 15 minutes: what we found on trot.co.in, the plan for ₹20,000 a month, what it should deliver, and what we need from you to go live on 4 January."

---
# The product is ready to sell
22 handcrafted belts in four lines, ₹1,099–2,499
- Polo · 4 belts · ₹1,499 · hand-stitched Pampa-style embroidery
- Heritage · 8 belts · ₹1,099–1,700 · stag, lion-crest, camel and mandala buckles
- Western · 4 belts · ₹1,499–2,499 · solid brass, horse-bit and eagle buckles
Similar Argentine polo belts sell for about £79 in the UK. [verify]
Image: 2×3 grid of product-photos/polo_pampa-rosado_1499.jpg, polo_la-fiesta_1499.jpg, polo_gaucho-earth_1499.jpg, western_heritage-reins_2499.jpg, western_sky-sovereign_1799.jpg, heritage_royal-crest_1299.jpg
Notes: Start with what's strong. Full-grain buffalo and goat leather, solid brass, distinctive buckles, real product photos. These are the raw materials of good ads. (The six lighter belts are left out on purpose; we come back to them under risks.)

---
# The shop isn't ready for paid visitors yet
Today, a first-time visitor sees placeholder content where trust should be.
- About page is a theme demo ("Troy Gray, CEO")
- 0 reviews across all 22 belts
- Template text in the shipping policy
Image: screenshots/07_annotated_about_page_demo.png
Image: screenshots/10_annotated_reviews_zero.png
Image: screenshots/09_annotated_shipping_placeholder.png
Image (small, optional): screenshots/08_annotated_blog_demo_posts.png, screenshots/13_annotated_placeholder_social_links.png
Notes: Say it kindly: this is normal for a store that launched in August. But every rupee of ads sends a stranger to these pages, and strangers decide in seconds whether to trust a new brand. All of it is fixable in a week.

---
# Buying is harder than it needs to be
- On a phone, Add to Cart starts about 1.2 screens down
- Every belt says "Sale!" (35–62% off), all the time
- Prepaid only, no size guide, no WhatsApp chat button
- No Meta Pixel or Google Analytics: sales can't be measured
Image: screenshots/06_annotated_mobile_add_to_cart_below_fold.png (in a phone frame, left)
Image: screenshots/03_annotated_shop_all_on_sale.png
Image: screenshots/12_annotated_instagram_empty.png
Notes: Instagram and Facebook ads are seen on phones, so the phone page is the shop. Each extra scroll and each doubt (my size? real leather? can I return it?) loses buyers. The tracking gap matters most: without it, Meta and Google can't learn who buys, and we can't tell which ad worked.

---
# Ads multiply whatever the website already is
Three numbers decide whether ad money works:
- 0 tracking tags → Meta's sales campaigns learn from about 50 purchases a week per ad set. Today they would learn from nothing.
- 0 reviews → no social proof for a brand nobody knows yet.
- 22–38% → share of cash-on-delivery orders in India that come back undelivered (2–5% for prepaid). COD needs a careful test, not a switch.
Image: none. Three large numbers in leather brown (72–110 pt), one short line under each.
Notes: This is why the plan starts with a week of fixes, not with ads. Fixing first is the cheapest growth we can buy.

---
# The big idea: sell the craft, not the discount
1. Sell the craft, not the discount: hands, stitching, brass, leather, true specific facts
2. One Meta campaign, many different creatives: let the system find buyers
3. Make buying feel safe: size guide, free size exchange, WhatsApp help, real reviews
4. Measure before spending: tracking goes in before the first rupee
Image: product-photos/polo_pampas-pride_1499.jpg (cropped close on the embroidery, as a side panel)
Notes: Discounts attract bargain hunters and make ₹1,499 look like it was never worth ₹2,499. The craft is what nobody else at this price can show. Everything in the plan serves one of these four ideas.

---
# What the best marketing books agree on
Six ideas, and what each means for TROT:
- Hopkins, Scientific Advertising: test and track every sale → tracking first, small tests
- Ogilvy: specific facts sell → "solid brass buckle", not "premium quality"
- Sharp, How Brands Grow: be instantly recognisable → same colours, logo in 2 seconds
- Cialdini, Influence: people follow people → real reviews, creator Reels
- Hormozi, $100M Offers: lower the buyer's risk → size guide, free exchange, bundle
- Lean Analytics: one metric that matters → cost per order
Platform rules: Meta needs about 50 purchases a week per ad set to learn; Google's automated bidding needs about 15–30 conversions a month, so Search starts on manual bids.
Image: none. Six cards (book title in serif, idea in one line, "For TROT:" line in leather brown).
Notes: The plan isn't opinion; it's what a century of advertising books and the platforms' own rules say. Mention Schwartz, Binet & Field and Sutherland if asked (see fact sheet).

---
# ₹20,000 a month, four lines, one measure: cost per order
Image: charts/chart_01_budget_split.png (full width)
Notes: Meta gets two-thirds because Instagram and Facebook are where belts get discovered. WhatsApp ads catch the hesitant buyer. Google catches people already searching "polo belt" or "western belt". Creators give us the videos of people wearing the belts that TROT doesn't have yet. Meta and Google add 18% GST on top of ad spend.

---
# Each channel has one job
- Meta sales · ₹10,000: find new buyers on Instagram and Facebook; one campaign, broad India 21–50, 6–8 different creatives
- Click-to-WhatsApp · ₹3,500: turn "Which size?" into a sale; reply within 15 minutes
- Google Search · ₹3,500 + free Shopping listings: catch people already searching; Polo, Western, Craft and Brand ad groups
- Creators · ₹3,000: 4–5 local creators, free belt + ₹500–1,000, 90-day ad rights
Free: 100 personal messages at launch; WhatsApp follow-ups on day 1, 7 and 30.
Image: none. Four columns with a line icon each (camera, chat bubble, search, person).
Notes: Every channel is judged on one number, cost per order, so they can be compared fairly.

---
# Eight launch ads, eight different reasons to buy
1 Craft proof · 2 Founder to camera · 3 Price contrast · 4 Buckle close-up · 5 One belt, three looks · 6 "Where did you get that belt?" · 7 Real-leather check · 8 Catalogue carousel
Opening line example: "Every stitch on this belt is done by hand in Jaipur." [verify]
Hinglish: "Asli leather, haath ki silai. Jaipur se seedha aap tak."
Image: 4×2 tile grid, one tile per idea. Use product-photos/western_heritage-reins_2499.jpg (1), heritage_forest-clash_1199.jpg (2), polo_la-fiesta_1499.jpg (3), western_sky-sovereign_1799.jpg (4), polo_gaucho-earth_1499.jpg (5), western_monarch_1800.jpg (6), heritage_dune-trail_1499.jpg (7), polo_pampa-rosado_1499.jpg (8). Concept name as a label on each tile.
Notes: Meta's system now rewards real variety, so these are eight different ideas, not eight versions of one. All can be shot on a phone in a half-day in Jaipur. Rules: logo in the first 2 seconds, captions on, no smoking imagery, no fake urgency. New ads every two weeks.

---
# Week 0: fix the basics before a rupee is spent
21 December – 3 January
- Tracking: Meta Pixel + Conversions API, GA4, Google Merchant Center, a test order tracked
- Trust: real About page, demo posts and template text removed, first 15–20 genuine reviews
- Buying: size guide, free size exchange, WhatsApp chat button, Add to Cart on the first phone screen
- Offer: honest prices with dated offers, two-belt bundle at ₹2,599, gift box
Image: none. Four-column checklist with tick boxes; "21 Dec – 3 Jan" as a brass tag.
Notes: Most fixes use free plugins and cost only time. We'll do the setup; we need the founder for the About page story, photos and the first reviews.

---
# Each ₹1,499 belt leaves about ₹670 to pay for its ad
Break-even: one order can cost up to ₹670 in ads (about 2.2× return on ad spend).
Image: charts/chart_02_break_even_waterfall.png (full width)
Notes: The making cost and GST rate are assumptions; we'll replace them with your real numbers. A two-belt bundle at ₹2,599 leaves about ₹1,111, which is why the bundle matters more than any discount. If your belts are taxed at 5% GST, one belt leaves about ₹830.

---
# Month 1: about 17–40 orders, 26 in the base case
Image: charts/chart_03_month1_scenarios.png (full width)
Small print on slide: estimates, not guarantees.
Notes: Month 1 is a learning month; expect something between cautious and base while Meta learns who buys. The goal by March is ₹670 or less per order: every order paying for its own ad, with repeat orders and word of mouth on top.

---
# The numbers we watch every week
Image: none. Clean two-column table:
- Meta cost per 1,000 impressions · ₹80–200
- Link click-through rate · 1% or more
- Meta cost per click · ₹8–25
- Reel 3-second view rate · 25% or more
- Visits that add to cart · 5% or more
- Visits that buy · 1–2%
- WhatsApp chats that buy · 8% or more
- Cost per order · ₹900 in January → ₹670 by March (highlight this row in leather brown)
Notes: If add-to-cart is healthy but purchases are low, the problem is checkout or trust, not the ads. The table tells us where to look.

---
# 90 days: fix, test, gift, back the winner
Image: charts/chart_04_90_day_roadmap.png (full width)
Notes: Three decision gates. We go live only when a test order is tracked. End of January: website or WhatsApp, whichever is cheaper per order, gets 70% of the Meta money. End of February: Google stays only if it's within 1.5× of Meta's cost per order. Jaipur's polo season (listed as 18 January–28 February 2027) gives free backdrops for polo-belt shoots.

---
# Every Monday: 30 minutes, clear rules, no guesswork
- Pause any ad that spends ₹1,400 without a sale
- Scale by 20% when cost per order stays under ₹600 for 7 days
- Never change a budget more than 20% at once; wait 7 days to judge
- If every channel is above ₹1,200 per order after week 4: pause, fix, restart
You get a one-page report every Monday: spend, orders, cost per order, what changed and why.
Image: none. Rules as four rows with small icons (pause, up-arrow, scale, stop).
Notes: Rules protect the budget from gut feel. We judge on two-week numbers because 20–40 orders a month swing a lot week to week.

---
# Risks we've planned for
- Lighter belts may break Meta and Google tobacco-accessory rules → kept out of all ads; sold via Instagram and WhatsApp
- Prepaid-only checkout loses first orders; COD brings returns → 4-week COD test with a ₹99 fee and WhatsApp confirmation
- Costs are estimates → replaced with your real numbers before launch
- Ad prices rise 40–80% around Diwali and IPL → testing happens in January–February
Image: screenshots/11_annotated_lighter_belt_policy_risk.png (small, right side)
Notes: The lighter-belt risk matters most: repeated ad rejections can restrict the whole ad account, and that would hurt the other 16 belts too.

---
# The investment
Image: none. Three big-number blocks in a row:
- ₹5,000 · Month-1 fee [+ GST if applicable] · payable before the ads go live
- ₹20,000 · Monthly ad and creator budget · paid by TROT directly to Meta, Google and creators
- ₹25,000 · Total for month 1
Under the blocks:
"The ₹5,000 covers [edit to match your scope]: Week 0 setup, building all three campaigns, briefs for 8 launch ads and the creators, daily monitoring in January, and four Monday reports."
"From month 2: management fee [to be agreed]."
"The ad budget is spent from TROT's own ad accounts, which add 18% GST. It never passes through us."
Notes: Be direct and calm. The fee is paid before the ads go live so the setup and the launch happen on time. The ad money stays in TROT's own accounts, so the founder can see every rupee spent.

---
# Next steps: live on 4 January
1. Approve the plan by [date]
2. Pay the ₹5,000 month-1 fee (before the ads go live)
3. Share access: WordPress, Meta Business Manager, Google Ads and Merchant Center, WhatsApp Business
4. Send five answers: making cost, shipping cost, GST rate, who answers WhatsApp, Instagram account
5. Week 0 fixes: 21 Dec – 3 Jan
6. Ads live: 4 January 2027, once a test order is tracked
Image: none. Horizontal timeline with six numbered brass markers; "4 January 2027" emphasised.
Notes: Close with one question: "Shall we start Week 0 on 21 December?" Then stop talking.

---
# Appendix: sources and assumptions
- Website audit: trot.co.in, checked on desktop and a phone-sized browser, 17 December 2026
- Books: Hopkins, Scientific Advertising; Ogilvy, Ogilvy on Advertising; Schwartz, Breakthrough Advertising; Sharp, How Brands Grow; Binet & Field, The Long and the Short of It; Sutherland, Alchemy; Cialdini, Influence; Hormozi, $100M Offers; Croll & Yoskovitz, Lean Analytics
- Platform rules: Meta and Google help pages and advertising policies (2026)
- India benchmarks (ad costs, COD return rates): 2026 vendor and industry estimates; ranges, not guarantees
- Assumptions to confirm: making cost ₹450 per belt, GST rate 18%, shipping ₹80, "made in Jaipur", the £79 UK comparison
Notes: Offer the full written plan as a follow-up document.

---
# Appendix: the full catalogue
Image: screenshots/02_desktop_home_products.png and screenshots/05_desktop_product_pampa_rosado_polo.png
- Polo (4): La Fiesta, Pampa Rosado, Gaucho Earth, Pampas Pride · ₹1,499
- Heritage (8): Alpine Crest ₹1,099, Forest Clash ₹1,199, Royal Crest ₹1,299, Desert Bloom ₹1,399, Dune Trail ₹1,499, Sand Whisper ₹1,499, Canning Maroon ₹1,700, Canning Brown ₹1,700
- Western (4): Highland Stag ₹1,499, Sky Sovereign ₹1,799, Monarch ₹1,800, Heritage Reins ₹2,499
- Lighter (6): ₹1,399–1,499, not advertised
Notes: Reference only.
````

---

## 2. Gamma

Gamma works best when it gets the slide text and the style rules separately.

**Step 1.** Start a new presentation from pasted text. Paste everything in the master prompt **from the first `---` under SLIDE OUTLINE to the end**. The `---` lines tell Gamma where each card starts.

**Step 2.** Choose the option that keeps your text as written, not one that rewrites or condenses it. Set 21 cards, 16:9.

**Step 3.** Paste this into the additional instructions box:

```text
Pitch deck for TROT, a Jaipur leather-belt brand. Warm Jaipur heritage look: cream #FBF7F0 background, leather brown #8E4420 and brass #C98A1E accents, serif headings (Playfair Display) and Inter body. Lines starting "Image:" name an uploaded file to place; lines starting "Notes:" are speaker notes, never slide text. Keep every number exactly as written. No AI images of belts, people or customers; no invented testimonials or stats. Big numbers in leather brown. Thin dashed brass "stitch" dividers.
```

**Step 4.** Turn off AI image generation, or replace every generated image with the named file from this kit (upload them from `screenshots/`, `charts/` and `product-photos/`).

**Step 5.** Paste each "Notes:" line into that card's speaker notes, then delete it from the card if Gamma placed it there.

---

## 3. Canva (Magic Design or Docs to Decks)

Canva's prompt box is short, so give it the shape and the look, then paste the slide text yourself.

```text
21-slide 16:9 pitch deck: "TROT: from beautiful belts to steady online orders", a ₹20,000-a-month performance marketing plan for a handcrafted leather-belt brand from Jaipur. Warm heritage style: cream background, leather brown and brass accents, elegant serif headings, clean sans body, lots of white space, thin dashed stitch-line dividers. Slide types: cover, product grid, website audit with screenshots, three big numbers, four principles, six expert cards, full-width chart slides, four-column checklist, roadmap, rules list, risks, a three-number investment slide, timeline next steps.
```

Then, for each slide, paste the title and body from the master prompt's outline, upload the named image, and paste the "Notes:" text into the presenter notes. If your Canva account has Docs to Decks, paste the whole outline into a Canva Doc and convert it instead.

---

## 4. Follow-up prompts

Use these after the first draft, one at a time, in the same chat or tool.

**4.1 Numbers check (always run this one)**

```text
Audit every number, price, date and percentage on every slide and in every speaker note against the FACT SHEET. Return a table: slide, what the deck says, what the fact sheet says, OK or WRONG. Then fix every WRONG item. Also list every [placeholder] and [verify] marker still in the deck.
```

**4.2 Visual polish**

```text
Act as an art director. Review each slide for: one clear focal point, alignment to a consistent grid, at least 8% margins, consistent heading sizes, at most 40 words of body text, consistent image frames and shadows, and the colours and fonts in the DESIGN SYSTEM. Fix what fails. Make sure slides 3, 6, 12 and 18 carry their brass section labels (THE WEBSITE, THE PLAN, THE NUMBERS, THE INVESTMENT). Do not change any number or claim.
```

**4.3 Investment slide**

```text
Redesign the investment slide so a reader gets it in five seconds: three big numbers (₹5,000 · ₹20,000 · ₹25,000) with one-line labels, the ₹5,000 block slightly emphasised, and "payable before the ads go live" clearly visible. Keep "[+ GST if applicable]" and "[to be agreed]" exactly as written. Calm and premium, not salesy: no "limited offer", no countdowns.
```

**4.4 Speaker notes**

```text
Rewrite the speaker notes for every slide: 60–90 seconds each when spoken, conversational Indian English for a small-business founder, no jargon. Each note should give the one point to land, one sentence of evidence from the fact sheet, and a link line into the next slide. Add a 20-second opening and a closing that ends with "Shall we start Week 0 on 21 December?"
```

**4.5 Objection handling appendix**

```text
Add an appendix slide, "Questions you might have", with these eight questions and honest answers based only on the fact sheet:
1. Why not just boost Instagram posts? (Boosting optimises for likes, not purchases; sales campaigns with tracking learn who buys.)
2. Can we start with ₹10,000? (Possible, but Meta learns from purchases; less budget means slower learning. Suggest at least the Meta sales line plus Week 0.)
3. Why pay ₹5,000 before seeing results? (It pays for the setup and launch work that has to happen before any ad runs; the ad money stays in TROT's own accounts.)
4. Can you guarantee orders? (No one honestly can; we show scenarios and decision rules that cap losses, e.g. pausing any ad at ₹1,400 without a sale.)
5. Why fix the website first? (Ads multiply what the site is; no tracking means no learning.)
6. Why spend on creators? (Meta rewards creative variety; TROT has no videos of people wearing the belts yet.)
7. Why leave out the lighter belts? (Tobacco-accessory ad rules; account-restriction risk.)
8. Should we offer cash on delivery? (Test it for four weeks with a ₹99 fee and WhatsApp confirmation; 22–38% of COD orders come back undelivered.)
Keep each answer to two lines. Put the full versions in the speaker notes.
```

**4.6 Short version for WhatsApp**

```text
Make an 8-slide version for sharing as a PDF on WhatsApp: (1) cover, (2) the product is ready, (3) the website fixes, with the two strongest annotated screenshots, (4) the big idea, (5) budget chart, (6) month-1 scenarios chart, (7) investment, (8) next steps. Same design system, same numbers, no speaker notes, readable on a phone (body text at least 20 pt).
```

**4.7 Final export check**

```text
Before export, check: no [placeholder] or [verify] marker left unless I've kept it on purpose; every image loads and none is stretched; slide numbers and footers are present; fonts are embedded or replaced consistently; the file exports cleanly to PDF under 20 MB.
```

---

## 5. Image-generation prompts (backgrounds only)

Use these only for the cover and closing-slide backgrounds, or as subtle textures. Never generate belts, buckles, people, the founder, the workshop or "customers": the deck uses TROT's real photos for all of that.

```text
Soft-focus close-up of a Jaipur pink sandstone wall with a carved jaali lattice pattern, warm morning light, shallow depth of field, cream, terracotta and soft pink tones, calm and premium, large empty area on the left for a title, no people, no text, no logos, 16:9.
```

```text
Macro texture of full-grain cognac leather with a neat row of saddle stitching along the lower edge, warm studio light, rich brown tones, very subtle grain, minimal, large empty area for text, no product, no buckle, no text, no logos, 16:9.
```

```text
Abstract background of warm cream paper with a faint brass-coloured dashed stitch line curving across the lower third, soft grain, minimal, elegant, lots of negative space, no text, no logos, 16:9.
```

After generating, lower the background's contrast (or add a 70–80% cream overlay) so titles stay readable.

---

## 6. Claims to confirm before the deck goes out

| Claim | Where it appears | What to do |
| --- | --- | --- |
| "Made / hand-stitched in Jaipur" | Slides 10, ad examples | The site says "handcrafted" and gives a Jaipur address, but never says where the belts are made. Ask TROT. |
| Argentine polo belts at about £79 in the UK | Slides 2, 10 | Check a current UK listing; remove if it no longer holds. |
| GST rate on leather belts (18% assumed) | Slides 12, appendix | Ask TROT's accountant. At 5%, one belt leaves about ₹830. |
| Making cost ₹450, shipping ₹80 | Slide 12 | Replace with TROT's real numbers; re-check the ₹670 break-even. |
| What the ₹5,000 fee covers | Slide 18 | Edit to match exactly what you will deliver. |
| Month 2 fee, GST on the fee | Slide 18 | Fill in "[to be agreed]" and "[+ GST if applicable]" or keep them as open items. |
| Website findings | Slides 3–5 | Checked 17 December 2026. If TROT fixes things before the meeting, re-check the live site and update the slides (it's a good sign). |
