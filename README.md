# Creative Strategist Brain

35 plain-language notes on making and judging ads for an ecommerce store, plus two ready-made skills: one that makes image ads and one that builds landing pages. They are written for you, a small store owner running your own Meta ads on about $10 to $50 a day, and for the AI assistant that reads them on your behalf.

Put these notes in your AI brain (the folder of files your AI reads before it works). When you ask for hooks (the opening lines of an ad), a script, or a review of your ad account, the AI then works from a method instead of giving you a generic answer.

## What these notes are, and what they are not

- They are our own write-up of how working creative strategists (the people who decide what a brand's ads should say) do the job.
- The rules of thumb and benchmarks in them come from practitioners. We have not tested them ourselves. Check each one against your own ad account, and trust your own results when the two disagree.
- Notes about how Meta behaves are a snapshot from December 2026. Meta changes its systems often.
- Every example ad, hook, and customer line is made up to show the idea, and is marked *illustrative*. None of them is a real result.
- The note on AI people in ads is general information, not legal advice.

## How to add the notes to your brain

This part is for the notes in `knowledge/` only. Don't let your AI rewrite or merge the files in `skills/`. Those get installed whole, with the prompt under "The skills".

1. Download this folder, or give your AI the link to it.
2. Paste this to your AI:

```
Here is a folder of creative strategy notes: [LINK OR FOLDER PATH].
Read every note in knowledge/ in full. Do not copy them over as they are.
For each note, save a version in my brain's knowledge folder that keeps the method
and swaps the examples for my own product, customer, and budget.
Where a note needs something you don't know about my business, leave a marked gap
and ask me. Do not make up numbers, reviews, or results.
Start with which-note-to-read.md, and tell me which notes you changed and how.
```

3. Before any ad task, tell your AI: "Read `which-note-to-read.md` first and open the notes it points to."

You do not need ad data to start. Each note says what to export or paste if you have it, and what to do if you have none.

## The skills

A skill is a saved recipe your AI follows the same way every time. Both are in `skills/`. The skills only hold the method. Everything about your brand comes from your own brain files.

| Skill | What it does | Say this to start it |
|---|---|---|
| `static-ads` | Rebuilds proven image ads from your swipe file (your folder of ads that work for other brands) for your own product. One ad first, then ten at a time. | "Make me an ad from my swipe file" |
| `landing-page` | Builds a landing page that matches your ad, as HTML (the page's code) to paste into your page builder (the app you build store pages with, such as GemPages) | "Build me a landing page for this ad" |

### How to add them

Open your AI in your brain folder and paste this:

```
Install the two skills from https://github.com/mirellamlajos/creative-strategist-brain
(skills/static-ads and skills/landing-page) in this brain.

1. Read every file in both folders and tell me in plain words what each skill does.
2. Wait for my OK. Then copy both folders into the place this tool loads skills from
   for this project (in Claude Code, that is .claude/skills/). Keep SKILL.md and
   my-rules.md together in each folder.
   If I already have a skill with the same name, show me both and ask which to keep.
   Never overwrite a my-rules.md that has my feedback in it.
3. Check that the brain files each skill reads exist here. List any that are missing
   or still empty, and tell me which one to fill first.
4. Fill in the settings in each my-rules.md from what my brain already knows. Ask me for
   the rest, and save my answers.
```

Then open a new chat in the same folder, so your AI picks up the new skills.

### What you need first

- Your research: avatars (the types of people who buy from you), voice of customer (your customers' exact words), and a message map (what to say to your buyer at each stage of awareness).
- Your product, price and offer written down, and clear photos of the real product.
- A swipe file you put together yourself: a few winning ads, all from the same funnel stage (how close the buyer is to buying: top is far away, middle is comparing, bottom is ready for an offer), and two or three landing pages that work.

The skills stop and tell you if something is missing. They do not fill the gap with a guess.

### How they get better

Give feedback the way you would to a new designer on their first day: what you like, what you don't, and why. The skill saves each correction in its `my-rules.md` and uses it next time. Not every ad will be usable, so you still pick what runs.

## The notes

All notes are in `knowledge/`. Start with `which-note-to-read.md`, which lists the notes to open for each kind of job.

### Start here

| Note | What it helps you do |
|---|---|
| `which-note-to-read.md` | Find the right notes for the job in front of you |
| `creative-strategy-fundamentals.md` | Learn how to think about what your ads should say, and the starting assumptions to work from |
| `creative-strategy-by-brand-size.md` | See what to focus on at your spend level |
| `ad-metrics-glossary.md` | Look up what each ad number means and how it is calculated |

### Know your customer

| Note | What it helps you do |
|---|---|
| `customer-review-mining.md` | Pull usable words, openings, and stories out of reviews |
| `persona-research-and-strategy-process.md` | Turn research into customer types and a short strategy statement |
| `what-your-customer-already-watches.md` | Match your ads to what your buyer already watches |
| `viewer-mood-and-buying-moment.md` | Fit the ad to the buyer's mood and how close they are to buying |

### Read ads and accounts

| Note | What it helps you do |
|---|---|
| `reading-your-own-ad-account.md` | Read your own ad results without fooling yourself |
| `reading-competitor-ads-in-the-ad-library.md` | Study other brands' ads when you can't see their numbers |
| `reading-organic-social-accounts.md` | Describe what an organic (unpaid) social account is doing |
| `what-makes-a-strong-performance-ad.md` | Grade an ad against a ten-question checklist |

### Come up with ideas

| Note | What it helps you do |
|---|---|
| `ideation-and-brainstorming.md` | Collect ideas all week and plan a round of new ads |
| `creative-that-is-not-problem-solution.md` | Advertise a product people want but don't need |

### Hooks and scripts

| Note | What it helps you do |
|---|---|
| `video-ad-hooks.md` | Choose and write the opening seconds of a video ad |
| `why-hooks-work.md` | Understand why an opening holds attention, and diagnose one that doesn't |
| `writing-ad-scripts.md` | Write a video ad script from a source |
| `scripts-that-sound-spoken.md` | Make a script sound like a person talking |
| `adapting-a-proven-video.md` | Rebuild a video that already worked, for your own product |
| `problem-solution-headlines.md` | Write headlines for a product that fixes a problem |

### Image ads

| Note | What it helps you do |
|---|---|
| `static-ad-design.md` | Lay out an image ad so it is read in the right order |
| `recreating-a-winning-static-ad.md` | Rebuild a proven image ad for your own brand |
| `ai-static-ad-prompts.md` | Make image ads with an AI image tool |
| `ai-writing-tells.md` | Catch and fix copy that reads as AI-written |
| `ai-people-in-ads-disclosure.md` | Know when an AI-made person in an ad needs a label |

### Build on what works

| Note | What it helps you do |
|---|---|
| `choosing-which-ads-to-build-on.md` | Pick which ads deserve new versions |
| `iterating-on-a-winning-ad.md` | Decide what to keep and what to change |
| `iteration-menu.md` | Choose a type of new version by how much work it takes |
| `openings-and-headlines-for-iterations.md` | Write a new opening or headline for an ad that already works |

### Meta

| Note | What it helps you do |
|---|---|
| `how-meta-treats-similar-ads.md` | Make ads different enough that Meta treats them as different |
| `meta-own-creative-guidance.md` | Use Meta's own published advice on formats and variety |

### Special cases

| Note | What it helps you do |
|---|---|
| `seasonal-creative.md` | Add seasonal ads beside your everyday ones |
| `gifting-and-q4-ads.md` | Advertise when the buyer is not the user |
| `advertising-premium-and-higher-priced-products.md` | Sell a product that costs more than its category |
| `advertising-to-older-buyers.md` | Shape ads for buyers aged roughly 50 to 70 |
