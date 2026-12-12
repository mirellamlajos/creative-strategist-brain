---
title: Ad metrics glossary
purpose: Gives plain definitions of the Meta ads terms you will see in Ads Manager, with the formula where there is one.
use_when: Look a term up here whenever a metric or setting appears in a report, an export or another note and its meaning is unclear.
last_updated: 2026-12-12
basis: Our own write-up of creative-strategy practice taught by working practitioners. Rules of thumb here are stated by practitioners, not tested by us. Check them against your own account.
---
# Ad metrics glossary

This is a lookup list. It says what each term measures and how it is worked out. For how to read the numbers together, see `reading-your-own-ad-account.md`.

Two cautions apply to everything below. Targets depend on your own margins, order value and stage, so a cost per purchase that is healthy for one store can sink another. And the rule-of-thumb figures collected near the end are starting points. They shift with product category, price and the job the ad is doing.

## The numbers you will use most

### Money in and out

| Term | Meaning |
|---|---|
| Amount spent | Ad spend in the date range you selected. |
| Purchases | Purchase events credited to the ad. |
| Purchase value | Revenue credited to the ad. |
| CPA, or cost per purchase | Spend divided by purchases. CPA stands for cost per acquisition. |
| New-customer CPA | Spend divided by first-time purchases. Needs a custom conversion in the account. Often a truer growth figure than overall CPA. |
| ROAS | Short for return on ad spend. Revenue credited to the ad, divided by what the ad cost. A ROAS of 2 means $2 in sales per $1 of ads. |
| AOV | Short for average order value. Credited revenue divided by the number of orders. |
| MER | Short for media efficiency ratio. All store revenue divided by all ad spend, every channel included. Calculated outside Meta. |
| Contribution margin | What remains after product cost, shipping and ad spend. This decides whether a given ROAS is good enough for your store. |

### Clicks and visits

| Term | Meaning |
|---|---|
| Impressions | Times the ad appeared on a screen, repeats included. |
| Clicks (all) | Any tap on the ad, including likes, comments and profile taps. Noisy. |
| Link clicks | Taps on a link in the ad. |
| Outbound clicks | Taps that leave Meta's apps for your site. |
| Landing page views | Visits where the page loaded and tracking fired. Filters out people who left while the page was loading. |
| CTR | Click-through rate: clicks divided by impressions. |
| Outbound CTR | Outbound clicks divided by impressions. Low values usually mean the ad or offer did not give people enough reason to leave the app. |
| Unique clicks | People who clicked, counting each person once. |
| CPC | Cost per click: spend divided by clicks. Cost per link click and cost per landing page view use the same sum with a stricter count, and the last is the closest to what a real visit costs. |

### On-site steps

| Term | Meaning |
|---|---|
| Add to cart, initiated checkout | Counts of those events credited to the ad. Each has a "cost per" version (spend divided by the count). |
| Conversion rate | Share of visitors who bought. A low rate can be an ad problem or a site problem, so check both. |
| Funnel ratios | The share moving from one step to the next, for example click to cart or cart to purchase. They show where people drop out, which points to the ad, the offer or the site. |
| Leads, cost per lead | Sign-ups or form fills, and spend divided by them. |

### Video

| Term | Meaning |
|---|---|
| Video plays | Times the video started. |
| 3-second views | Plays lasting 3 seconds or more. |
| ThruPlays | Plays that finished, or reached 15 seconds on longer videos. |
| Hook rate | 3-second views divided by impressions. Shows whether the opening stops people. |
| Hold rate | Share of impressions where the video was watched to the end. Some tools use a different base, so check yours before using the rule of thumb below. |
| Average play time | Mean watch time per play. |
| Quartile plays (25%, 50%, 75%, 95%, 100%) | How many viewers got that far. Plotted together they form the retention curve, which shows the moment people leave. |
| Cost per ThruPlay, cost per 3-second view | What you paid for each ThruPlay or each 3-second view. |

### Reach and repetition

| Term | Meaning |
|---|---|
| Reach | Unique accounts that saw the ad. |
| Frequency | Impressions divided by reach: average views per person. |
| CPM | What you pay for every thousand impressions. |
| Cost per 1,000 accounts reached | The price of getting in front of 1,000 different accounts. A low CPM next to a high figure here means the ad keeps landing on people who have seen it before. |
| Ad fatigue | Results falling as frequency climbs, once people have been shown the ad too many times. |

### Engagement

Reactions, comments, shares and saves are counted per ad. Post engagement adds them together with clicks. Engagement rate divides that total by impressions or by reach.

- **Cost per save:** what each save cost you. A low cost suggests people wanted to return to the ad.
- **Cost per share:** what each share cost you. A low cost means people passed it on, which is unpaid reach.

## Settings that change how numbers read

### Account structure

- **Ad account:** the container for billing, tracking and everything you run.
- **Campaign:** top level. Holds the objective.
- **Ad set:** middle level. Holds audience, budget, schedule, placements and the optimisation event.
- **Ad:** the creative people see, meaning the image or video, the text and the button.

### Objective and optimisation

- **Objective:** what the campaign asks Meta to pursue. Most stores use Sales. The other current choices are Awareness, Traffic, Engagement, Leads and App Promotion.
- **Optimisation event:** the specific action the ad set is tuned to produce, such as Purchase or Add to Cart.
- **Conversion location:** where that action happens, for example your website.

The objective and event shape who sees the ad, so two campaigns with different settings cannot be compared like for like.

### Budget and bidding

- **Daily budget / lifetime budget:** an average per day, or a total across the schedule. Meta has also been introducing weekly budgets.
- **Campaign budget (Advantage campaign budget, formerly CBO):** one budget that Meta divides among the ad sets.
- **Lowest cost (highest volume):** the default. Meta seeks the most results for the money.
- **Cost cap:** you set the average cost per result you will accept.
- **Bid cap:** you set the most Meta may bid for a result.
- **ROAS goal:** you set a minimum return.
- **Pacing:** how spend is spread through the day and the schedule.

### Attribution

- **Attribution setting:** the rule for crediting a sale to an ad, and the time window allowed.
- **Click-through:** sale within 1 or 7 days of a click.
- **View-through:** sale within 1 day of seeing the ad without clicking.
- **Engaged view:** sale within 1 day of playing a video ad for 10 seconds or more.
- **7-day click plus 1-day view:** the pairing most stores run by default.
- **Incremental attribution:** a newer option where a model credits only sales it predicts would not have happened without the ad.
- **On-ad and off-ad actions:** things done on the ad itself (plays, reactions) versus afterwards (a purchase on your site).
- **Aggregated Event Measurement:** Meta's method for reporting on Apple devices from iOS 14 onward. It relies partly on modelled data.

### Delivery

- **Auction:** each impression goes to the ad with the highest total value, which combines the bid, the predicted chance of action and ad quality.
- **Learning phase:** the early period while Meta works out who to show an ad set to. Results swing, so avoid verdicts during it. A commonly quoted figure for leaving this phase is about 50 optimisation events in a week per ad set. We have not checked this against Meta's current help pages.
- **Learning limited:** the ad set is not reaching that volume. Our inference: on $10 to $50 a day optimised for purchases this is likely, because 50 purchases a week is out of reach at most product prices. Read results over longer periods.
- **Breakdown effect:** Meta moving budget toward an ad, ad set or placement that looks more expensive in the report, because it predicted the cheaper one would rise in cost. Explained in `reading-your-own-ad-account.md`.
- **Inflection point:** the moment costs for one ad, ad set or placement start rising faster than for another, and budget shifts.
- **Delivery status:** the ad's current state, which can be running, paused, under review, rejected or failing to deliver.

### Placements and breakdowns

A **placement** is where an ad appears: Facebook or Instagram feed, Reels, Stories, Marketplace, Explore, Messenger, Threads, or Audience Network (other companies' apps and sites). **Advantage+ placements** lets Meta choose. **Manual placements** lets you choose.

A **breakdown** slices results by one dimension: age, gender, placement, platform, device, region, time of day or type of action. A slice that looks weak can still be a sound allocation for the campaign as a whole.

### Formats and copy

- **Static:** single image. **Carousel:** several swipeable images or videos. **Collection:** a main visual with product tiles. **Instant Experience:** a full-screen page that opens inside the app.
- **Catalog ads (dynamic product ads):** show items from your product catalog, chosen per viewer.
- **Primary text:** the main copy above the visual. **Headline:** the short bold line. **Description:** optional smaller line. **CTA:** the call-to-action button.
- **Hook:** the opening seconds of a video, or the first thing noticed in an image.
- **UTM parameters:** tags added to the link so your analytics tool can identify the ad.

### Audiences

- **Broad targeting:** few or no targeting inputs.
- **Core audience:** chosen by demographics, interests and behaviours.
- **Custom audience:** a group you supply yourself, such as a customer list or site visitors.
- **Lookalike audience:** people who resemble a source audience, sized from 1% to 10% of a country. A value-based lookalike weights the source by customer value.
- **Retargeting:** people who have already interacted with your store.
- **Exclusions:** audiences you leave out, such as past buyers. They help ads reach new people.
- **Audience overlap:** two audiences sharing people, so your own ad sets bid against each other.

### Tracking

- **Meta Pixel:** code on your site that reports visitor actions to Meta.
- **Conversions API:** sends the same events from your server as a backup to the pixel.
- **Deduplication:** stops one event being counted by both.
- **Standard events:** predefined actions such as ViewContent, AddToCart and Purchase. **Custom events** are ones you define.
- **Custom conversion:** a filtered event, for example purchases landing on a first-order thank-you page.
- **Event match quality:** Meta's 0 to 10 score for how well your events link to people.
- **Domain verification:** confirming to Meta that the site is yours.

### Automation

- **Advantage+ Shopping campaigns:** Meta's automated campaign type for stores. It includes a cap on the share of budget that may go to existing customers.
- **Advantage+ audience:** Meta may go beyond your targeting inputs.
- **Advantage+ creative:** Meta may alter the creative, such as cropping or adding music.
- **Dynamic creative:** Meta mixes your headlines, visuals and buttons to find combinations.

## Rules of thumb practitioners quote

Check each against your own account before acting on it.

| Metric | Commonly quoted starting point |
|---|---|
| Outbound CTR | Around 1% or more |
| Frequency, ads aimed at new customers | About 1.2 or lower; 3 to 4 suggests the same people keep seeing it |
| Hook rate | 30% as a floor; 45% to 50% on strong ads |
| Hold rate | 12% to 15% or more |
| Learning phase | About 50 optimisation events a week per ad set |

## How to use this with your AI brain

- Ask your AI to define any column in an export using this list before it interprets the numbers.
- Ask it to calculate missing ratios, such as hook rate or frequency, from the raw columns you do have.
- Ask it to tell you when a term depends on a setting, such as attribution, that you have not told it yet.

Example request: "My export has impressions, reach, 3-second plays and spend. Work out frequency, hook rate and CPM for each ad, and say which glossary definitions you used."
