---
title: 'I Built a Baidu Netdisk Referral System with AI: Automated Zhidao Q&A and Tieba Posts'
description: 'How does Baidu Netdisk referral work in practice? I built a local automated system with WorkBuddy: bulk-upload Zhidao Q&A with my own drive links in the answers, and automated Tieba posts with drive links too. Full pipeline, real pitfalls, SEO keyword method, and compliance boundaries.'
pubDate: 2026-11-30 10:00
tags: [AI Workflow, Baidu Netdisk, Automation, Side Project]
draft: false
pinned: false
cover: /covers/baidu-referral-system.webp
---

> This is part three of my "building products with AI" series. Part one was the H5 game I shipped to TapTap; part two was the Weibo netdisk auto-transfer system. This one is closest to "making money with netdisk referrals" — I used WorkBuddy to build a system that automates **bulk-uploading Baidu Zhidao Q&A with my own drive links in the answers**, and **posting to Baidu Tieba with drive links in the posts**.

## 1. The starting point: tired of doing it by hand

Some background first. There's a common side hustle called "Baidu Netdisk referrals": you transfer resources into your own drive, generate your own share links, and when people save files or sign up for a membership through your link, you earn a cut. In practice there are two main traffic plays:

- **Play one: Baidu Zhidao self-Q&A** — post a "looking for resource X" question, and put your own drive link in the answer;
- **Play two: Baidu Tieba posts** — post resource threads in niche forums, with your drive link in the post (or in a follow-up reply).

Both need the same three things: resources, links, and a ton of repetitive actions. Doing it manually looks like this:

1. Find keywords people are actually searching (trends, drama names, software names);
2. Search netdisk index sites for Baidu links, manually filtering out Quark links and wrong passwords;
3. Transfer each file into your own drive, then generate your own share link;
4. Write it up as Q&A for Zhidao, or as a post for Tieba;
5. Repeat tomorrow — and remember what you already posted so you don't double up.

Almost none of this is creative work. It's mechanical from end to end, but you can't skip a step. So the question was obvious: **could I have AI write a system that takes over all the mechanical work for both plays?**

## 2. First, what this system actually does to make money

Before the technical details, let's be clear about the two plays — they're the entire purpose of the system, and the key to understanding every design decision that follows.

### Play one: bulk-upload Zhidao Q&A with your own drive link in the answer

This is the main play. The logic is simple:

1. On Baidu Zhidao, tons of people ask things like "where can I get the full version of X via netdisk";
2. You bulk-publish this kind of self-Q&A (question title + answer), **embedding your own netdisk share link in the answer**;
3. When someone clicks your link to save the file or open a membership, you earn a transfer/referral cut.

The hard part is doing it in bulk *without looking like a machine*. So the system does this:

- **Q&A sheets follow the official three-column template**: `qid left blank / question title / answer content` — one xlsx uploads a whole batch;
- **Question titles rotate through 10 human-sounding patterns** — not the same "looking for X full netdisk link" mold every time; adjacent cards never collide on the same template;
- **Answers contain real substance**: categorized description + your drive link + SEO keyword sentence, instead of a bare "link in comments";
- **Only answer once per version**: a fingerprint of "title + season/version" skips anything already posted, so you don't answer the same resource repeatedly and get merged into a pile of duplicate answers by Baidu;
- **Bulk upload goes through the answer-author workbench API**: with a Zhidao cookie that has bulk-upload permission, POST to `qa/api/bulkqa/upload`, task name auto-stamped with a timestamp.

The system now uploads hundreds of these Q&A pairs a day. The output sits in the "daily output" folder — every row is "question + answer with my drive link."

![The earn panel: bulk-uploaded Zhidao Q&A records](/images/baidu-referral/pipeline-console.jpg)

### Play two: automated Tieba posts with your drive link

The second play runs on Tieba. Similar logic, trickier path, because Tieba polices links much harder than Zhidao:

1. The system scrapes **homepage hot-thread titles** from several drama/comic vertical forums and extracts the titles people actually care about right now — Tieba's official "hot discussion board" is almost all esports and news, with no drama content, so it doesn't use that;
2. Auto-picks target forums: scores by relevance, activity, and rule safety; dead forums with few members get down-ranked, and forums whose rules explicitly ban external links are excluded;
3. Generates soft-sell posts — **no explicit links, passwords, QR codes, or contact info in the body**, everything routes to "comment 1 / DM me for the list";
4. After the main post is live, **your own drive link goes in a follow-up reply** (Tieba renders it as a blue netdisk card).

Here's a very real technical detail: Tieba's web posting endpoint gets blocked with error `210009`, but the **Tieba App's private protocol can actually post**, and the link renders properly as a netdisk card. However, the App protocol only has a reply endpoint — no thread-creation endpoint (confirmed across several open-source implementations). So the system ended up as a combination:

- **Main post**: browser semi-automatic — the system launches a browser, injects the cookie, fills in the title and body; you only clear the slider and click "post";
- **Follow-up reply**: App protocol places the link automatically — feed it the main post URL and it replies with your drive link in your own thread.

One post is now complete: **the main post has no visible link so it passes review; the follow-up reply carries the link that drives traffic**.

Together, the two plays are what the system calls "one-stop": Zhidao for volume, Tieba for hot-topic traffic, both pointing at the same thing — your Baidu drive link.

## 3. Starting the project with WorkBuddy: one sentence and one architecture decision

I didn't design from scratch. What I told WorkBuddy was: "Using the Weibo netdisk monitor architecture as a reference, build a Baidu netdisk referral system — local web UI plus backend, paste a cookie once and it auto-transfers, generates Q&A, bulk-uploads to Zhidao, and also auto-posts to Tieba."

That "build it like that one" saved a huge amount of back-and-forth: the proven combination from the Weibo system — local Node service + frontend + bundled Node runtime (`tools/node.exe`) + `data/db.json` for cookies — transferred directly. The final system has these traits:

- **Zero dependencies**: bundled node.exe; double-click `start.bat` and it runs, no Node install, no `npm install`;
- **Fully local**: the service runs on `127.0.0.1:8790`; cookies and card data live only in local `db.json`, nothing is uploaded to any server;
- **Five modules**: How to use, Account management, Manual collect & publish, Baidu Zhidao, Baidu Tieba.

## 4. What the system looks like: five modules, five jobs

Open the system and the left-hand menu is its entire capability set:

![The guide page: three setup steps, two collection routes, dedup and quota rules](/images/baidu-referral/guide.jpg)

**📖 How to use** — the operating logic lives in the system, not in a separate manual: three setup steps, how to choose between the two collection routes, version dedup rules, and the daily quota, all on one page. That's for future me: come back a week later and I can still figure it out without digging through chat history.

**👤 Account management** — the key ring for the whole system:

![Account management: drive cookie, Zhidao cookie, and Tieba cookie each have a job](/images/baidu-referral/accounts.jpg)

Three cookies, three jobs: the drive cookie handles transfers and generating share links, the Zhidao cookie handles bulk Q&A uploads, the Tieba cookie handles posting. It also has field diagnostics and auto-merge for cookies pasted in two pieces — a feature born from a very real headache, more below.

**⚡ Manual collect & publish** — enter keywords and run the whole flow immediately; useful for quickly validating a specific drama or software name.

**🤖 Baidu Zhidao** — the daily scheduled pipeline, timing and quota config, output management, and re-upload of anything not yet posted.

**💬 Baidu Tieba** — auto-discovers hot drama titles, picks forums, posts on a schedule; auto-posting is off by default with dry-run mode.

## 5. The full pipeline: five steps from keyword to upload

The system's core is a five-step pipeline, which I drew as a diagram:

![The Baidu netdisk referral system pipeline](/images/baidu-referral/pipeline.svg)

Here's what each step actually does:

**① Keyword mining** — real-time hot lists (Douyin, Tieba, Baidu; ~136 terms, changing hourly) plus 79 vertical seed groups (58 drama, 21 Android software), shuffled each round, then run through suggestions and index search to clean out real drama and software names. Nice detail: because the hot lists change and the system samples a random subset and shuffles seeds, each round's keyword mix is different (two consecutive rounds shared only one keyword in testing) — it doesn't hammer the same terms every day.

**② Collection** — each keyword gets a bare search plus variant-expanded searches for Baidu drive links; identical links and titles are strictly deduped, with at most 5 versions per drama. In testing, 62 keywords yielded 148 cards.

**③ Transfer** — cards are moved in batches into the `/Baidu Zhidao` drive folder, **generating your own share link** (this is the link that later appears in the Q&A and the posts). Two key designs: "answer once per version" — it scans the history of uploaded Q&A before running and fingerprints by "title + season/version," skipping anything already posted; and "transfer set = upload set" — it only transfers what will actually be uploaded, so nothing sits in the drive unused. Six cards per batch by default, 800ms apart to avoid rate limits, and each success is persisted immediately.

**④ Content generation** — for Zhidao, a three-column xlsx Q&A sheet; for Tieba, "post from screenshot" soft-sell copy. Both embed the share link generated in step three.

**⑤ Upload / post** — Zhidao goes through bulk upload; Tieba runs the semi-automatic main post plus the App-protocol follow-up reply with the link. A single failure is logged and skipped without interrupting the chain.

![Manual collect panel: fill in keywords to run the full flow](/images/baidu-referral/manual-collect.jpg)

For manual runs, fill in keywords in that panel. For unattended runs, set time points in the Zhidao panel — by default every 30 minutes, 48 points a day, with a daily quota cap (1,000 by default) that skips the rest of the day once reached. As long as the `start.bat` window stays open, the backend checks every 20 seconds and triggers on a match.

## 6. The real work wasn't coding: four pitfalls

AI wrote the features fast, but the time went into details you only discover by actually running it. Four typical ones:

**Pitfall one: cookies from two domains — BDUSS and STOKEN don't live together**

The first time I configured cookies, the system alternately complained "no BDUSS found" and "missing STOKEN." It wasn't a parser bug: `BDUSS` sits on the `.baidu.com` parent domain while `STOKEN` sits on the `pan.baidu.com` subdomain. I had copied from F12 → Application → Cookies and even filtered by domain, so I could only ever get one group at a time.

The fix was two-pronged: a cookie diagnostic endpoint that tells you exactly which field is missing and which domain to find it on, and auto-merge on save (new cookie wins, missing core fields are filled from the old one). There's now a field diagnostic area in the UI, green checks and red crosses. The lesson: **the parsing code AI writes is usually fine — the problem is the input you feed it.**

**Pitfall two: dead links — errno=-21 isn't a transfer failure, it's a dead link**

One card failed with "failed to read share directory (errno=-21)". That short link was only 22 characters (the standard is 1+22) — the index site had truncated it when indexing, so verify returned 105 "share does not exist." Cross-checked: a standard link worked through the exact same flow. So I added errno-based messaging to `resolveShare`: 105/13002/13004 are flagged as dead links to skip, 13003/-9 means password issues, and -6 means an expired cookie. Index-site links have a normal rate of dead links — skip them, don't try to fix them.

**Pitfall three: titles sounded like a bot — one complaint and a full rewrite**

Early question titles were "looking for + filename + full netdisk link download" — a dozen identical molds, obviously fake. I rewrote them into 10 human-sounding patterns rotating randomly, with no adjacent duplicates; long resource names break at commas; and promotional filler gets stripped ("file shared via netdisk:", parenthetical sales pitches, marketing prefixes/suffixes). Later the platform required the keywords "looking for" and "netdisk link download" to stay in, so all 10 patterns were rewritten again to keep both words while rotating the wording in between. **SEO keywords and sounding human can coexist — it just takes care.**

**Pitfall four: every bulk upload failed review — template copy is the number-one killer**

One batch of Q&A all came back "review failed." Re-reading the platform's rules explained it: the old intro was "one fixed template per category with the name swapped," and the platform explicitly bans "generic filler with no real information" and "cookie-cutter templated statements" — identical answer structures in a batch trigger duplicate detection. I changed it to extract elements from the resource name (grade level, subject, format, quantity, type) and rotate category-specific patterns with in-batch dedup, plus a high-risk keyword scan (15 words: earn money, get rich, side hustle, daily income, scheme, traffic-driving, etc.) because the platform's automated review is sensitive to those.

This one is the most valuable takeaway: **tools can generate content in bulk, but platforms want content with actual information that doesn't read like a machine. Bulk and templated are two different things.**

## 7. Compliance boundaries: the switches I left in place

Both plays sit in a gray area of platform rules: bulk self-Q&A and bulk link-posting are effectively the scaled traffic-driving that platforms crack down on — the platform's own docs say "mechanical copy gets accounts banned." So the system's defaults are:

- Tieba auto-posting defaults to **dry-run mode** (preview only, nothing posted) — you must manually untick it before anything goes live;
- Tieba soft-sell copy **carries no explicit link or password** — everything routes to "comment 1 / DM for the list," with the link in the follow-up reply;
- High-risk keyword scanning, a daily quota cap, transfer intervals, and version dedup all exist to keep frequency in a reasonable range;
- Only resources you have the right to share — paid courses, pirated media, and marketing courses were flagged as unsuitable at the resource-list stage, however fast the script could post them.

**AI has driven the barrier to "doing it in bulk" to zero, but it can't decide "should this be done."** That's why every one of these build logs ends with the same line.

## 8. How SEO keywords get into the content

Since search came up, here's the keyword method baked into the system — you can apply the same thinking to your own writing:

1. **Mine real search terms, don't invent them**: the system uses the platform's suggestion endpoint (sugrec) — phrases people actually search, like "weight loss recipe collection," "elementary school courseware ppt," "lesson plan template," "printable handwriting templates."
2. **Put the main keyword in the title, under 20 characters**: question titles lead with the search term while keeping the platform's required phrases ("looking for," "netdisk link download").
3. **Embed long-tail terms in the body with rotating patterns**: four rotating sentence patterns at the end of answers, so no two items in a batch have identical tails.
4. **Dedup within a batch and map by category**: multiple cards on the same search term rotate patterns and append resource-name fragments; resources are categorized as fiction / study / video / software / skills to avoid nonsense pairings.

The same logic holds anywhere else: **find real search terms first, work them naturally into titles and body text, then check for templated repetition.**

## 9. What the system actually saved

Let's do the math. The system took five days of iteration (11-25 to 11-30), starting as a single HTML file and going through Python backend → Node backend, manual transfer → cookie automation, Q&A templates → de-templating, and finally the Tieba module. Doing the same work by hand: half an hour mining keywords, an hour collecting and transferring, an hour writing Q&A and posts — two hours a day, 14 hours a week, all of it non-reusable effort.

Now it compresses down to "open start.bat, set the schedule, check the cookies once a week." AI compressed the time to *build* it, and this time also compressed the time to *keep doing it* — that's one step beyond the previous Weibo system.

The boundary hasn't changed, though: **the system can do it for you; it can't judge for you.**

## FAQ

**What is a Baidu Netdisk referral system?**
A locally running automation tool: it tracks public resource shares you specify, collects Baidu drive links, transfers them into your own drive, and generates Q&A and posts carrying your own links — reducing the repetitive work in a netdisk referral side hustle.

**What does bulk-uploading Zhidao Q&A mean?**
Publishing "looking for resource" Q&A in bulk, with your own netdisk share link embedded in the answer. When people save files or open a membership via your link, you earn a cut. The bulk-upload endpoint and three-column Q&A sheet exist for this play.

**How do automated Tieba posts with drive links work?**
The system mines trending drama titles, picks vertical forums, and writes soft-sell main posts with no explicit link (routing to "comment 1" or DM). Then an App-protocol reply drops your own drive link in the follow-up. Dry-run is on by default; nothing goes live until you confirm.

**Is netdisk referral money reliable?**
It can earn referral income, but it isn't passive: cookies expire, links die, platforms review content, and compliance matters. Treat it as an efficiency tool, not an ATM.

**Do I need to know how to code?**
No. Double-click `start.bat` and configure everything in the web UI; if you want to change a feature, tell WorkBuddy and the AI edits the local source.

**Will my account get banned?**
There's a real risk. Bulk behavior sits close to platform anti-abuse lines. Keep dry-run on while validating, control frequency, avoid high-risk words, and only share content you have the right to share. Use at your own risk.

> This post covers one complete case: automating the two netdisk referral plays — Zhidao Q&A and Tieba posts. If you're more interested in building tools with AI itself, start with the first two parts: *I Made an H5 Game with AI, from One Sentence to a Live TapTap Store Page* and *I Built a Weibo Auto-Transfer System with AI*.
