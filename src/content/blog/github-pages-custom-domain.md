---
title: "GitHub Pages Custom Domain Setup - From Purchase to HTTPS, Every Pitfall Explained"
description: A step-by-step guide to connecting a custom domain to GitHub Pages. Covers registrar choice, domain verification pitfalls, DNS A and CNAME records, GitHub repo settings, HTTPS certificates, static site config, and troubleshooting.
pubDate: 2026-12-01 14:00
tags: [GitHub Pages, Custom Domain, DNS, SEO, Web Hosting]
draft: false
pinned: false
cover: /covers/custom-domain.webp
---

> This is a write-up from when I moved my own site to a custom domain. If you have been searching for "how to connect a custom domain to GitHub Pages", "how to fill in DNS records", or "where does the CNAME file go", this should cover it in one place.

## 1. First, decide whether you actually need a custom domain

The free `2020-er-qw.github.io` address works, but it has three hard limits:

1. **You cannot apply for Google AdSense.** Google requires applicants to own and control their domain, and free subdomains almost never pass review. If your goal is to monetize a content site, this is a hurdle you must clear.
2. **Search engines trust it less.** Google will index github.io, but Baidu largely will not. Owning your domain is the starting point if you want search traffic from China.
3. **It does not look like yours.** The address bar shows someone else's platform domain, which quietly costs credibility on a content site.

On the other hand, if the site is just for practice and you do not care about monetization or search traffic, stay on the free address. Do not spend the money.

**Cost**: a `.com` domain runs $12–20/year, GitHub Pages is free, and HTTPS certificates are free. That one annual fee is the entire cost.

## 2. Buying the domain: three pitfalls I hit

### Pitfall 1: "Verification" means different things at different registrars

Chinese registrars (Aliyun, Tencent Cloud) require government ID verification — that is a regulator requirement and unavoidable. I found that registrars abroad now split into two groups:

- **Porkbun**: since 2026, some new accounts are asked to upload a passport or driver's license through Veriff. Their official KB says this targets "specific geographic regions and other signals." Chinese IPs are very likely in that group.
- **Namesilo**: currently does not require ID documents at signup, accepts Alipay, and includes free WHOIS privacy — which is why I chose it.

**Conclusion**: pick a registrar like Namesilo if you want to skip document upload. If you later go the China ICP filing route, you can transfer the domain to a Chinese registrar — transfers have a 60-day lock, so plan ahead.

### Pitfall 2: Make sure you search on the right page

I got this wrong first. NameSilo has a "Domain Marketplace" at the top of its homepage. I searched `aifieldnotes` there and got "Sorry, no results found matching your criteria":

![Searching on the marketplace returns nothing](/images/custom-domain/wrong-marketplace.jpg)

**That page is for buying other people's listed domains, not registering new ones.** New domains must be searched in the main search box on the homepage — the one with the Single / Bulk tabs.

### Pitfall 3: Available vs Try To Buy

Once I used the correct registration search, the results needed a careful read:

![The correct registration page showing Try To Buy](/images/custom-domain/try-to-buy.jpg)

- **Available** (green): nobody owns it, you can register for a normal annual fee.
- **Try To Buy** (yellow): someone already owns it and is reselling on the marketplace, usually far more expensive.
- The row of `$1.88`, `$1.99` prices below are cheap new extensions like `.top`, `.sbs`, `.one`. Skip them — search engines give these low trust, and you pay for it later in SEO.

When I checked, `aifieldnotes.com` had been registered since 2024, and `aifieldnote.com` too, so I picked an available alternative. **Advice**: brainstorm 2–3 candidate names so you can move to the next if one is taken. Do not overpay for a second-hand domain.

## 3. DNS records: the easiest step to get wrong

After purchase, open the DNS management page at your registrar (Namesilo: "Manage Domain" → DNS Records) and add two kinds of records. **Example using `aifieldnotesblog.com`**:

| Type | Host | Value | Purpose |
|---|---|---|---|
| A | `@` | `185.199.108.153` | Root domain to GitHub |
| A | `@` | `185.199.109.153` | Same (backup IP) |
| A | `@` | `185.199.110.153` | Same (backup IP) |
| A | `@` | `185.199.111.153` | Same (backup IP) |
| CNAME | `www` | `2020-er-qw.github.io` | www subdomain to GitHub |

![The three-step chain from domain to GitHub Pages](/images/custom-domain/dns-flow.svg)

Things you need to know:

- **Add all four A records.** These are GitHub's official four IPs. Fill in all of them for redundancy — miss one and your site can go down when that node has issues.
- **`@` means the root domain** (`aifieldnotesblog.com`), `www` is the subdomain. Configure both, or one way of typing your address will fail.
- **The CNAME value is your github.io address**, not your new domain. Flip it and you create a resolution loop.
- **Set TTL to the minimum** (say 600 seconds) so fixes propagate quickly. DNS propagation usually takes a few hours to a day.

## 4. GitHub repo settings: Custom domain and HTTPS

Open your repository (for a user site, it is named `username.github.io`):

1. **Settings** → **Pages** in the left sidebar
2. Under **Custom domain**, enter your domain (e.g. `aifieldnotesblog.com`) and click Save
3. Wait for the DNS check to pass (minutes to hours), then tick **Enforce HTTPS**
4. GitHub issues the HTTPS certificate automatically, usually within minutes

**Note**: after Save, GitHub automatically writes a `CNAME` file containing your domain to the repo root. If you use a static site generator like Astro, that file must survive into the build output or each deploy may overwrite it — see the next step.

## 5. Static site config: two changes you cannot skip

DNS and GitHub settings alone are not enough — if your generated canonical URLs, sitemap, and hreflang tags still point to github.io, search engines treat these as two separate sites and authority does not consolidate.

**For an Astro site** (same idea in other frameworks):

1. Create `public/CNAME` with one line — your domain:

```
aifieldnotesblog.com
```

2. Change the `site` field in `astro.config.mjs`:

```js
export default defineConfig({
  site: 'https://aifieldnotesblog.com',
  // ...
});
```

Push and redeploy. Canonical URLs, sitemap, and robots.txt will all follow the new domain automatically — **provided those configs read from `site` rather than hard-coding the URL**. If there are other hard-coded github.io references, search the project and replace them.

## 6. Verify and troubleshoot

**Check resolution** — in a terminal (PowerShell or Git Bash on Windows):

```bash
nslookup aifieldnotesblog.com
```

The returned Address should be one of `185.199.108~111.153`. Or:

```bash
curl -I https://aifieldnotesblog.com
```

A `HTTP/2 200` response with `server: GitHub.com` means you are good.

**Common problems**:

| Symptom | Cause | Fix |
|---|---|---|
| "DNS check failed" after binding | DNS not propagated, or a conflicting A record | Wait a few hours; remove the registrar's default A records |
| Root domain works, www does not | Missing CNAME for `www` | Add the CNAME record |
| HTTPS checkbox is greyed out | Certificate not issued yet | Wait a few minutes and refresh; confirm DNS has propagated |
| Access shows 404 | CNAME file content wrong or missing from build output | Check `public/CNAME` contains a single plain domain line |
| Both old and new addresses work | 301 redirect not finished yet | Normal — GitHub redirects github.io to the new domain automatically; wait a day |

## 7. Will changing domains hurt authority?

There is a re-evaluation period, but after you bind a custom domain, GitHub Pages **automatically 301-redirects** the old `github.io` address to your new domain. That is the key to authority transfer, and Google honors 301s.

If your site is already in Google Search Console:

1. Use the "Change of Address" tool to tell Google the site moved
2. Verify the new domain
3. Resubmit the sitemap (`https://newdomain.com/sitemap-index.xml`)

**The best time to change domains is early** — when authority is zero, the switch costs almost nothing. Wait until you have dozens of posts and backlinks and the loss becomes real. That is why I decided to stockpile content first and attach the domain later.

## 8. Cost and time checklist

| Item | Cost | Time |
|---|---|---|
| `.com` domain | $12–20/year | 10 min to order, instant activation |
| DNS records | $0 | 5 min to fill, a few hours to propagate globally |
| GitHub Pages | $0 | Minutes after DNS propagates |
| HTTPS certificate | $0 | Minutes, issued automatically |
| Site config | $0 | Two edits, then wait for deploy |

---

## FAQ

**Does GitHub Pages support custom domains?**
Yes, it is an official feature. Both user sites and project sites can bind a domain, with a free HTTPS certificate included.

**Do I need ICP filing to bind a domain to GitHub Pages?**
No — the servers are outside China. The trade-off is mediocre, occasionally unstable access from China and low likelihood of Baidu indexing. Fast domestic access plus Baidu indexing requires a separate path: ICP filing plus domestic hosting.

**Where does the CNAME file go?**
At the repository root. With a static generator like Astro or Hugo, put it in `public/` (or the equivalent assets folder) so it lands in the build output root.

**Do I need both the root domain and www?**
Yes. Use four A records for the root and one CNAME for `www`. Configuring only one means the other way of typing your address will not load.

**Can I skip domain identity verification?**
Not with Chinese registrars — it is a regulatory requirement. Some registrars abroad currently skip it, but Porkbun began requiring passport or license upload for some new accounts in 2026 — check their current policy before registering.

**Will old links break after changing domains?**
No. GitHub Pages 301-redirects the old github.io address to the new domain, so search engines and backlinks transfer along with it.
