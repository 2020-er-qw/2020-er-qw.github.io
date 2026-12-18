---
title: "I Built an AI Content Pipeline: From Trending Topics to the Draft Box, Three Runs a Day"
description: "Trending topics, fact-checking, writing, saving to the Weitoutiao draft box, and email notification — I've run this pipeline for three months. Here's how each step works, what AI handles, and the detour I took after the long-article API was blocked by error 7050."
pubDate: 2026-12-18 10:00
tags: ["AI", "Automation", "Content Creation"]
cover: /covers/ai-content-pipeline.webp
---

Let me start with the conclusion: I no longer write my daily posts by hand. Topic selection, fact-checking, drafting, saving to the draft box, and email notification — the whole chain runs on its own. Every morning I open the draft box, pick one, tweak a sentence or two, and hit publish.

But this isn't one of those "fully automated" success stories. In fact, let me get one thing straight first: **I tried having the bot click publish directly, and it didn't work.** The long-article API is blocked by platform risk control with error 7050 — headless or headful, same result. So I took a step back, switched to "auto-save drafts, human clicks publish," and that has been running steadily for three months.

Here's how it actually works — what got automated, what stays with me, and what broke along the way.

## What the pipeline actually does

One sentence: **AI watches trending topics, writes, and drops drafts into my account every day; I do the final pass.**

Five stages:

1. **Topic selection**: scan multiple trending lists, pick topics worth commenting on
2. **Fact-checking**: verify the facts and figures, add background
3. **Writing**: generate a ~500-word opinion piece in a fixed style
4. **Inbox**: browser automation saves it to the Weitoutiao draft box
5. **Notify**: an email tells me what's ready

I set it to run three times a day: 8am, 11am, and 7pm. Three pieces a day, twenty-one a week — a volume I could never sustain by hand.

![Auto-generated drafts in the Toutiao draft box](/images/content-pipeline/wt-draft-box.jpg)

## Step 1: Topic selection isn't "grab a hot search" — it's "find something people will argue about"

This is the easiest step to get wrong. Many people assume automated topic selection means grabbing the number-one trend and copying it. What comes out is a news report, and nobody reads it.

I set three rules for topics:

- **Cross-platform resonance**: topics appearing on Weibo, Baidu, Douyin, and Toutiao at the same time get top priority. Single-platform spikes wait
- **Life topics, not news events**: fuel prices, savings, delayed school start times, electricity bills — the kind of thing everyone has an opinion about beats a distant breaking event
- **Two sides**: if a topic has only one acceptable position, you can't write an opinion. There need to be two camps arguing — "gas car vs EV," "delayed school start = disguised extra work"

In practice: the AI scans several trending lists, lists candidate topics with heat numbers, then filters by the three rules above. It produces reasoning like "delayed school start: Weibo #1 with 1.17M heat, Baidu #2 with 7.52M" before committing to a topic.

## Step 2: Don't skip fact-checking

Once a topic is locked, letting the AI write directly is the biggest trap — it will make up numbers.

My rule is to force it to **check first, write second**: every key fact needs a source, cross-verified across multiple outlets. For "average savings of 347,000 yuan," it first has to find the original definition in the *China Statistical Yearbook 2026* (36 cities' 2025 year-end household deposits — not a national average), cross-check reports from two financial outlets, and only then write.

When writing, I require: **sources next to numbers, hedging language where uncertain**. For something not yet finalized like a fuel price adjustment, it must say "subject to the final notice from the regulator." Get this step right and no reader can poke a hole in your article with one sentence.

## Step 3: Writing — encode the style as rules, not vibes

Where AI writing most often fails: **every piece sounds different**. One day it's a news broadcast, the next a social post, the next a school essay.

My fix is to turn the style into a hard spec embedded in the task:

- **Length**: 450–650 words of body text, opinion format, no news-speak
- **Voice**: first-person, relatable; open with a concrete detail from everyday life
- **Structure**: surface the contradiction → counter intuition with surprising data → close with a judgment, not a shrug
- **Headline**: under 30 characters, 3–5 options each run, using at least 3 different patterns (number shock / open loop / question / first-person quote)

I derived this spec by reverse-engineering a few pieces I considered good — broke them down into voice, structure, and sentence patterns, then wrote those into the prompt. Every run follows the same mold, so the style stays stable.

After drafting, a compliance self-check runs: facts clear, no improper agitation, hedging on policy topics. Only then does it move on.

## Step 4: The inbox — the hard part

The first three stages are AI's job. Stage four is the real engineering challenge.

![The auto-filled Weitoutiao editor](/images/content-pipeline/wt-filled.jpg)

### Trap 1: Long articles don't work; Weitoutiao does

I first tried automating **long articles** — the kind with a separate title and body. The write endpoint `/mp/agw/article/publish` is blocked by server-side risk control with code 7050; headless and headful both failed the same way.

Then I found **Weitoutiao** has an open path: its publish page has a "Save Draft" button calling `/mp/agw/draft/save_ugc_draft`, which returns `code:0` and reliably lands in the draft box.

The key decision here: **not every target can be automated — pick the format the platform left a door open for.** Weitoutiao has no separate title field, so I fold the title in as the first line of the body — written into the spec so automation follows it.

### Trap 2: Old headless mode doesn't render the editor

This one cost me a lot of time. When the automation first ran, the publish page came up blank, the script couldn't find the editor, and it threw a pile of errors.

Root cause: **the old headless mode doesn't render the Weitoutiao editor at all**. Switching to `--headless=new` with the full Chrome binary (`chromium-1228/chrome-win64/chrome.exe`) made the editor appear.

An anti-detection config is also required:

```js
const browser = await chromium.launch({
  executablePath: 'chromium-1228/chrome-win64/chrome.exe',
  headless: true,
  args: ['--headless=new', '--disable-blink-features=AutomationControlled']
});
// inject initScript: blank navigator.webdriver, patch chrome.runtime / plugins / screen / userAgentData
```

Session reused by injecting cookies, no QR scan each time. After opening the publish page, wait for the editor (`.ProseMirror`) to render before typing — skipping this wait fills an empty box.

### Trap 3: Verify it actually saved

The scariest failure in automation is "I thought it saved, but it didn't." My approach: after clicking "Save Draft," jump to the draft management page and check the item count (`draft_count`). Only count it as success if the number matches; otherwise throw an error instead of silently passing.

## Step 5: Email — the trap where changing one word fails

Written, saved, now an email tells me what's ready. Simple, but it has a trap too.

Email path: agent mailbox → QQ mailbox (phone notifications via WeChat). The first mail call returns `CONFIRMATION_REQUIRED` plus a token; you resend with the token to actually send it.

The real trap: **once you have the token, you cannot change a single character of the body.** I once tweaked one word and got `40001 Request content modified since confirmation` — the confirmation ties to content, and the resend must be byte-for-byte identical to the first request. Another time it returned `42801` needing confirmation; same handling.

So the flow now is: finalize first, send second. Resend verbatim, no last-second edits.

## Three months later: what it actually saved me

Numbers:

- **Labor**: three pieces a day, forty minutes each from topic to draft = two hours a day manually. Now I spend about ten minutes each morning sorting and editing
- **Consistency**: three scheduled jobs run on time; topic selection and style don't wobble with my mood
- **Backup**: one copy local, one in email, one in the draft box — nothing gets lost

But honestly: **this never made the final decision for me** — whether to publish, which one, whether to edit. I deliberately kept that step human. Platforms are cracking down on automated publishing; keeping the final button in human hands is what makes this sustainable long-term.

## Your reuse checklist

If you want to build something similar:

1. **Define topic rules first** — don't just grab a trending topic. Cross-platform + life topic + two sides is enough
2. **Encode the style as a hard spec**: length, voice, structure, headline rules — fixed once, not improvised
3. **Force check-before-write**, with sources and hedging on key numbers
4. **Pick the format the platform left a door open for** — don't bang on a blocked endpoint; find the path that saves drafts
5. **Automate up to "draft box" and stop** — the publish button stays human
6. **Verify every step**: saved or not, sent or not — make the pipeline scream on failure instead of failing silently

The most reusable part of all this isn't the code. It's the trade-off: **hand off the repetitive, standardizable parts; keep the judgment and the last step for yourself.**
