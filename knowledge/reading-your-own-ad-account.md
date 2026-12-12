---
title: Reading your own ad account
purpose: Helps you work out which of your Meta ads are doing the real work, and what the numbers say about how people respond to each one.
use_when: Read this before analysing an export from your own Ads Manager, or before deciding to pause, keep or build on an ad.
last_updated: 2026-12-12
basis: Our own write-up of creative-strategy practice taught by working practitioners. Rules of thumb here are stated by practitioners, not tested by us. Check them against your own account.
---
# Reading your own ad account

Your account answers two separate questions. Is this ad earning its keep at a meaningful level of spend? And how are people reacting to it when it shows up in their feed? This note gives an order for reading the numbers so that small, flattering figures do not mislead you.

## What you need first

Export ad-level data from Ads Manager for the last 30 to 60 days (our suggested range). Include these columns (each one is defined in `ad-metrics-glossary.md`): amount spent, purchases, cost per purchase, purchase ROAS (revenue divided by spend), outbound CTR, cost per link click, CPM, reach, frequency, 3-second video plays, ThruPlays, average play time, and the launch date of each ad. Paste the export or attach the file, and tell your AI which attribution setting the ad set uses (explained below).

If you have no ad data yet, skip this note. Use `reading-competitor-ads-in-the-ad-library.md` until you have a few weeks of spend.

At $10 to $50 a day you will have few purchases per ad. Treat every per-ad figure as a rough reading, and prefer longer date ranges over single days.

## Two things that distort the numbers

### How Meta moves budget (the breakdown effect)

Meta's own documentation describes this. Its delivery system tries to get the most results for the whole budget over the whole schedule. It spreads spend over time, and it moves money from one ad, ad set or placement to another according to where it predicts costs are heading.

When you slice the report by ad or by placement, the slice with the cheapest cost per purchase often received less money. That can look like a mistake. Meta's explanation is that the cheap slice was predicted to get expensive quickly if it were given more budget, so the system moved on before that happened.

*Illustrative:* a candle shop runs two ads in one ad set on $20 a day. In the first three days Ad A gets sales at $8 each and Ad B at $14. By day ten most of the money has gone to Ad B. Reading the report, Ad A looks like the better ad that got starved. Meta's account of it would be that Ad A's cheap buyers were running out.

What follows from this, per Meta's guidance:

- If the budget is set at campaign level, judge results at campaign level.
- If the budget is set on the ad set, with automatic placements or several ads inside it, judge results at ad set level.
- Use per-ad and per-placement slices to learn about your creative and your buyers. Be slow to use them as a reason to switch something off.

### Attribution settings

Attribution is the rule for when a sale gets credited to an ad. The setting lives on the ad set. The options you will meet:

- **Click-through:** the sale happened within 1 or 7 days of a click on the ad.
- **View-through:** the sale happened within 1 day of the ad being shown, with no click.
- **Engaged view:** the sale happened within 1 day of someone playing a video ad for 10 seconds or more.
- **Incremental:** Meta uses a model to credit only the sales it predicts the ad caused.

Two accounts with the same ads can report different results purely because of this setting, so always state which one applies before comparing periods or accounts.

One experienced media buyer stated in April 2026 that in late March 2026 Meta narrowed click-through attribution so that only link clicks count, where likes and other taps on the ad used to count too. We have not verified this. Check Meta's current help pages. If it holds for your account, ads that collected many cheap non-link taps (for example an image people tap to enlarge) may look weaker after the change than before it, without the creative having changed.

On incremental attribution, one experienced media buyer's stated view from 2026 is that it mostly suits larger brands that already have awareness from other channels. That is one dated opinion. A small store should treat it as something to test later.

## Decide what "working" means before you look

Pick the main number the account is judged on, in this order:

1. The metric you (the store owner) ask about in the conversation.
2. A goal already written down in your AI brain, such as a target cost per purchase.
3. A custom metric set up in the account as the goal, for example cost per first-time order. If several could be the goal, the AI should ask which one and save the answer.
4. If none of those exist, cost per purchase (often called CPA, cost per acquisition).

If the account tracks new-customer purchases separately, cost per new customer is usually the more honest growth figure, because repeat buyers would often have bought anyway.

The AI should say in one line which number it measured against. If your chosen goal and plain purchases point in different directions, it should lead with your goal and name the difference.

## The reading order

### 1. Sort by spend

Find the ad, or the top five ads, with the most spend in the period. Practitioners treat spend as the delivery system's own vote: Meta keeps funding the ad it expects to produce the most results.

That vote is only as good as the instructions the system was given. If the campaign is optimised for purchases, the attribution setting is sensible and past buyers are excluded, spend is a fair signal. If the campaign is optimised for something else, such as clicks, or the exclusion lists are out of date, the top spender can be wrong. Check the setup before relying on spend.

### 2. Check the top spenders against your goal

Look at amount spent, purchases, cost per purchase, new-customer purchases if you track them, and ROAS. A healthy top ad keeps taking spend week after week, keeps producing purchases, and does so at a cost you can afford.

Some tolerance is normal. If your target cost per purchase is $18 and the top spender sits at $20 while the store is still profitable, practitioners count it as a winner and keep it running. They also report a common, costly error: pausing the top spender because its own cost per purchase missed the target, then watching total sales fall, because the sales it produced did not move to the other ads.

### 3. Be wary of big ROAS on tiny spend

*Illustrative:* Ad X spent $12 and shows a ROAS of 6, which is $72 in sales. Ad Y spent $140 at a ROAS of 1.8, which is $252 in sales. Ad Y is carrying the account.

Practitioners report that low-spend ads with sudden high ROAS tend to fade fast. The usual explanation is that they reached people who were already close to buying and took the credit. High frequency on such an ad supports that reading.

### 4. Read how people behave after seeing the ad

There are no fixed pass marks. Compare each ad to your account average and watch the direction over time.

- **Outbound CTR** is the share of impressions that led to a click through to your site. A common rule of thumb is 1% or higher; check it against your own account. A low figure suggests the ad as a whole did not make people want the product enough to leave the app.
- **Conversion rate** is the share of visitors who bought. A low figure can come from the ad or from the site. Before blaming the ad, ask whether anything on the site changed and whether checkout works.
- **Cost per link click** is what one click costs.
- **CPM** is what 1,000 impressions cost you. A sister metric, **cost per 1,000 accounts reached**, is based on unique people instead. When CPM is low and the cost of reaching unique accounts is high, the ad is being shown repeatedly to the same people. Flag it if reaching new accounts keeps getting more expensive.
- **Frequency** is how many times, on average, one person has been shown the ad. A common rule of thumb for ads aimed at new customers is about 1.2 or below, with 3 or 4 read as a sign of recycling the same audience. Check this against your own account. Frequency also depends on setup: excluding past buyers with an up-to-date customer list, over a long window such as 180 days, helps keep it down.

### 5. Read how people react to the ad itself

- **Hook rate** is the share of impressions where the video was watched for 3 seconds. A common rule of thumb is 30% as a floor, and some practitioners now see 45% to 50% on strong ads. It shows whether the opening earns attention. It does not show whether the ad sells.
- **Hold rate** is the share who keep watching to the end (definitions vary by tool, so check yours). A common rule of thumb is 12% to 15% or more.
- **Average play time** is how long people watch on average.
- **Cost per save, cost per share.** When these are low, many people saved or shared the ad, and sharing brings extra reach you did not pay for. A very high cost per share means almost nobody shared it.

Practitioners believe attention feeds delivery: an ad people watch gets shown more widely. We cannot verify how Meta weighs this. The practical use is modest. Watch the ads with the best hold rates and note what they have in common, such as how long they stay on the problem, the editing pace, or how much the product is on screen.

## Group ads by the job they do before comparing them

An ad built for strangers and an ad built for people who already know you are doing different jobs.

- **Cold-audience ads** (marketers call this top of funnel) introduce the problem or the product to strangers. This is the harder job and the one that grows a store.
- **Warm-audience ads** (middle and bottom of funnel) win the sale from people who are nearly ready: discount offers, bundles, review screenshots.

*Illustrative:* a "buy two, get one free" image is the top spender for a sock brand. Much of its spend may be going to existing fans. Ranking it above a video that explains the product to strangers would be unfair to the video.

Practitioners report that static image ads lean toward the warm end, though plenty are exceptions. The opening 15% to 30% of an ad usually shows which job it was built for. Classify the ad by its opening, then compare it only with ads doing the same job. Warm-audience ads are still worth running. They simply are not evidence that you can reach new people.

## When results change suddenly

A sharp move up or down is often caused by something outside the ads. Before editing anything, ask what changed, in this order:

1. **Account history.** Did anyone alter budgets, structure or settings?
2. **The website.** Product page, home page, checkout, prices, shipping terms. Site changes often go live without the person running ads being told. Keeping dated screenshots of key pages, or checking a web archive, lets you compare the page as it was when results moved.
3. **Search results for your brand name.** A new review or forum thread ranking near the top affects every channel at once.
4. **The outside world.** Season, news, a competitor's launch, stock problems.

Apply the same doubt to good weeks as to bad ones. And if the cause sits outside the account, leave the account alone; changes there tend to make things worse.

## Breakdowns: who sees the ad and where

A breakdown slices one ad's results by age, gender or placement (where in the apps the ad appeared). Sort each breakdown by spend to see where Meta is putting the money. Read these as a description of your audience, keeping the breakdown effect in mind.

What practitioners report about placements, as generalisations to test:

| Where spend concentrates | Common reading |
|---|---|
| Facebook feed | Older audience, slower and more deliberate, comfortable with longer text; often researching |
| Instagram feed | Younger, visual, open to discovering brands |
| Facebook Reels | Casual, incidental viewing; cheap reach with shallow attention |
| Instagram Reels | Habitual short-video viewers looking for entertainment; suits creator-style openings |
| Facebook Stories | Passive tapping through, shortest attention, older skew |
| Instagram Stories | Daily habit, more interactive, more used to tapping through to offers |

Heavy Facebook delivery overall tends to go with older age groups. Instagram delivery tends to cover younger adults up into the forties and fifties.

## How to use this with your AI brain

- Paste an ad-level export and ask for the reading order above: top spenders, the check against your goal, then behaviour and reaction metrics compared with your account average.
- Ask the AI to sort your ads into cold-audience and warm-audience groups from their openings before it ranks anything.
- When a week goes badly, ask it to walk you through the "what changed" list before suggesting any edits.

Example request: "Here is my last 60 days by ad. My target cost per purchase is $18 and the ad set uses 7-day click. Tell me which ads are carrying the account, which number you measured against, and what you cannot tell from this data."
