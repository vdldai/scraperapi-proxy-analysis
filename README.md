# ScraperAPI Rotating Proxy Complete Guide: How Does It Work, Is It Worth It, Which Plan Should You Pick — Plus Pricing Breakdown, Credit Multiplier Warnings, and Competitor Comparison

If you've ever built a web scraper that worked perfectly for two days and then just... died — blocked, rate-limited, returning nothing but CAPTCHAs — you already know the problem. The scraping part is easy. The proxy infrastructure that keeps it alive is the nightmare.

That's the exact gap **ScraperAPI's rotating proxy** system is designed to fill. One API call, your IP rotates automatically, CAPTCHAs get handled behind the scenes, and you get back clean HTML or parsed JSON. Sounds straightforward. And mostly it is — but there are some details about how the system actually works that most reviews quietly skip over, and those details will determine whether your monthly bill matches your expectations.

This is the guide I wish existed before diving in. We'll cover exactly how the rotating proxy works, what each plan actually gives you (not just the headline number), where it performs brilliantly and where it quietly falls apart, and how it stacks up against buying raw proxies the traditional way.

---

## What ScraperAPI's Rotating Proxy Actually Does

At its core, ScraperAPI operates as a **managed rotating proxy layer** wrapped in a dead-simple API. Instead of maintaining a list of proxies, rotating them yourself, handling ban detection, solving CAPTCHAs, and retrying failed requests — you just send a URL to ScraperAPI's endpoint, and all of that happens on their infrastructure.

The pool behind it is genuinely large. ScraperAPI maintains over **20 million rotating proxies** drawn from both datacenter and residential IP sources, spanning more than 30 countries. That number fluctuates with demand, but they maintain a minimum of 5 million residential IPs and scale up as needed.

The rotation logic works like this: by default, every request you make goes through a different IP. The system automatically pulls IPs from different subnets, throttles suspicious request patterns, and avoids reusing the same address in ways that would trigger detection. You don't configure any of this — it just happens.

bash
# The whole integration, in one line
curl "http://api.scraperapi.com/?api_key=YOUR_KEY&url=https://target-site.com"


That's genuinely it for basic usage. Your IP rotates on every hit, CAPTCHA handling is automatic, and you only get charged for successful responses — not for failed scrapes that returned errors.

---

## The Part Most Reviews Don't Tell You: How Credits Actually Work

Here's where things get interesting. ScraperAPI prices on a credit system, and the headline number on each plan — "100,000 credits," "1,000,000 credits" — sounds like it's the number of pages you can scrape. It's not. It's a budget, and different types of requests burn it at wildly different rates.

**Every request has a base credit cost determined by the domain:**

| Domain Type | Base Credits per Request | Examples |
|---|---|---|
| Standard pages | 1 | Blogs, news sites, plain HTML |
| E-commerce | 5 | Amazon, eBay, Walmart |
| Search engines | 25 | Google, Bing (all subdomains) |
| Social media | 30 | LinkedIn |

On top of that, the parameters you add stack additional credits:

| Parameter | Extra Cost |
|---|---|
| `render=true` (JavaScript rendering) | +10 credits |
| `premium=true` (residential proxy) | +10 credits |
| `screenshot=true` | +10 credits |
| `ultra_premium=true` | +30 credits |
| `premium=true` + `render=true` combined | +25 credits (not +20 — the combo costs more) |
| `ultra_premium=true` + `render=true` combined | +75 credits (not +40) |
| Cloudflare/Datadome/PerimeterX bypass | +10 credits each (auto-applied) |

That last column is the one that catches people. Combining features costs **more than the sum of individual multipliers**. It's documented, but it's not front-and-center. And anti-bot bypass credits are applied automatically when ScraperAPI detects a protected domain — you don't opt in, it just happens.

The practical implication: if you're scraping Amazon product pages with JavaScript rendering turned on, you're burning 15 credits per page (5 for Amazon + 10 for render). Your 100,000-credit Hobby plan covers around 6,600 of those pages, not 100,000. Run that math for your specific targets *before* you commit to a plan size.

> **Pro tip:** ScraperAPI has a Domain Cost Estimator in the dashboard (`api.scraperapi.com/account/urlcost`) that tells you the exact credit cost for any URL before you run a real job. Use it.

Parameters that *don't* cost extra: `country_code`, `session_number`, `device_type`, `wait_for_selector`, `output_format`, `keep_headers`, `autoparse`. Geotargeting itself is free — the plan tier restriction is about which countries are available, not about additional credit charges.

---

## Rotating Proxy Features: What You're Actually Getting

Beyond the basic IP rotation, ScraperAPI's proxy layer has a few features worth understanding.

**Geotargeting** lets you pin requests to a specific country by adding `country_code=us` (or any other supported country code) to your request. The system routes that request through a proxy in that country — useful for scraping localized prices, region-locked content, or search results that vary by geography.

The 12 countries available on all plans include the US (5.1M+ IPs), India (3.5M+ IPs), Germany, France, UK, Japan, China, Canada, Spain, Brazil, Mexico, and Australia. More than 30 additional countries are accessible on higher-tier plans.

**Sticky sessions** let you reuse the same IP across multiple requests — useful when you need to maintain a session state rather than appearing as a new visitor every hit. Just pass `session_number=123` (or any integer) in your request, and ScraperAPI will route all requests with that session number through the same proxy. Sessions expire 15 minutes after last use.

**Residential vs. datacenter proxies** are handled intelligently. Standard requests go through datacenter IPs first, and residential proxies are used as a fallback when datacenter IPs get blocked. If you explicitly need residential IPs from the first request, add `premium=true`. This is what their "75% cheaper than residential proxies" claim refers to — you get residential IP coverage without paying residential IP prices for every single request.

**CAPTCHA handling and anti-bot bypass** run automatically. ScraperAPI supports Cloudflare Bypass, Cloudflare Turnstile, Datadome, and PerimeterX/Human — each adding 10 credits to the request cost when triggered. You don't need to configure this; it activates when detected.

---

## All Plans, Fully Laid Out

Here's every plan currently on offer, including billing cycles and what you actually get:

| Plan | Monthly Price | Annual Price (10% off) | API Credits/Month | Concurrent Threads | Geotargeting | Get Started |
|---|---|---|---|---|---|---|
| **Free** | $0 | — | 1,000 | 5 | US & EU only | [ Start for free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | [ Get Hobby plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | [ Get Startup plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global (50+ countries) | [ Get Business plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | [ Get Scaling plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | [ Get Professional plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | [ Get Advanced plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global | [ Contact sales](https://www.scraperapi.com/?fp_ref=coupons) |

A few things that aren't obvious from the table:

- **Geotargeting unlocks globally at Business.** Hobby and Startup are hard-capped at US and EU proxies — if your scraping target needs, say, Japan-based IPs, you need Business or higher.
- **Pay-as-you-go is only available from Scaling upward.** On Hobby, Startup, and Business, if you exhaust your credits mid-month, you're cut off until renewal. Your only option is upgrading to the next tier.
- **Credits don't roll over.** Unused credits reset at the end of each billing cycle. Overbuying "just in case" means losing those credits at the end of the month.
- **Analytics history** is capped at 30 days on Hobby and Startup; unlimited from Business onward.

The annual billing discount is automatic — no code needed, just select yearly billing at checkout and 10% comes off every month's price.

[👉 Start your 7-day free trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

## Which Plan Is Actually Right for Your Use Case?

This is the question the pricing page doesn't really answer, because the right plan depends entirely on *what* you're scraping, not just how much.

**Start with Free** if you're evaluating the service or running a very small personal project. The free tier gives you 1,000 credits per month and access to the full trial with 5,000 credits for the first 7 days. That's enough to test your real targets and see what credit consumption actually looks like before spending anything.

**Hobby ($49/mo)** makes sense if you're scraping standard pages — news sites, blogs, basic HTML — at moderate volume. 100,000 credits against 1-credit requests is genuinely 100,000 pages. Against Amazon (5 credits) with rendering (10 more), it's about 6,600. Know your multiplier before sizing up.

**Startup ($149/mo)** is where small SaaS products and agencies running scraping jobs for clients typically land. A million credits with 50 concurrent threads handles a meaningful workload, though you're still limited to US and EU geotargeting.

**Business ($299/mo)** is the first tier that unlocks global geotargeting and bumps concurrent threads to 100. If your scraping targets include non-US/EU regions, or if you're running production infrastructure that other parts of your stack depend on, this is the sensible entry point.

**Scaling ($475/mo) and above** is where pay-as-you-go overflow kicks in, meaning you're never hard-cut-off mid-month — extra usage just bills at a fixed per-credit rate. Priority support starts at Professional. At these volumes, the conversation shifts from "which plan" to "how do I keep costs predictable at scale."

---

## Where the Rotating Proxy Performs Well — And Where It Doesn't

ScraperAPI's proxy infrastructure isn't uniform across all targets. Independent benchmarks (Scrapeway, April 2026) show a pretty clear pattern:

**Where it's excellent:**
- **Amazon:** ~98% success rate. The structured data endpoint returns 18+ parsed fields per product, and it handles Amazon's frequently-rotating anti-scraping measures better than most alternatives.
- **Zillow:** 100% success rate in testing. Real estate is a strong use case.
- **Etsy:** ~99% success rate.
- **Google SERPs:** Works well with the dedicated SERP endpoint, though at 25 credits per request the cost adds up fast.
- **Walmart, Indeed, LinkedIn:** 90–95% range.

**Where it struggles or completely fails:**
- **Instagram, Twitter/X, Booking.com:** 0% success rate in independent testing. Social platforms with login walls or aggressive fingerprinting are effectively out of scope.
- **Sites requiring login:** ScraperAPI explicitly forbids scraping data behind login walls in its terms of service. Session persistence (`session_number`) works for maintaining IP continuity, but not for authenticated sessions.
- **Rapidly-changing anti-bot systems:** ScraperAPI applies a 10-minute forced result cache on difficult targets, which means time-sensitive data (real-time pricing, live stock levels) may be stale by the time you receive it.

The overall average success rate across a broad sample of target sites sits around 63%, slightly above the industry average of 59%. But that average is dragged down by the social and login-required categories where it simply doesn't operate. For the e-commerce and real estate targets it's built for, the success rates are genuinely high.

---

## ScraperAPI's Rotating Proxy vs. Buying Raw Proxies Directly

A reasonable question: why use ScraperAPI at all when you could just buy a residential proxy subscription from IPRoyal, Bright Data, or another provider and handle rotation yourself?

The honest answer is that it depends on your engineering capacity and scraping complexity.

**With raw rotating proxies, you're responsible for:**
- Building and maintaining rotation logic
- Detecting when IPs get blocked and cycling them out
- Solving or handling CAPTCHAs (which requires a separate service, like 2captcha or Anti-Captcha)
- Managing retry logic for failed requests
- Handling JavaScript rendering separately (typically via Puppeteer, Playwright, or Selenium)
- Monitoring proxy health and performance over time

**ScraperAPI handles all of that in one API call.** The tradeoff is that you're paying a margin for that abstraction — raw residential IPs from providers like IPRoyal can run $2–3/GB, while ScraperAPI's pricing works out to significantly more per actual scraped page once you factor in multipliers.

For solo developers and small teams who don't want to build and babysit a proxy rotation stack, ScraperAPI's "just send the URL" model genuinely saves significant time. For larger engineering teams that already have scraping infrastructure and just need a reliable IP pool, buying raw proxies directly and handling the logic themselves often makes more economic sense at scale.

| Factor | ScraperAPI Rotating Proxy | Raw Rotating Proxy (DIY) |
|---|---|---|
| Setup time | Minutes (API call) | Days to weeks (build rotation logic) |
| CAPTCHA handling | Automatic, built-in | Separate service needed |
| JS rendering | Built-in (`render=true`) | Requires Puppeteer/Playwright setup |
| Pricing model | Per-credit (variable multipliers) | Per-GB bandwidth |
| Maintenance | ScraperAPI maintains it | You maintain it |
| Flexibility | Fixed API abstraction | Full control over behavior |
| Break-even point | Smaller-scale projects | Large-scale, high-engineering-capacity teams |

---

## Real User Sentiment

Ratings across review platforms are consistently solid:

- **G2:** 4.4/5 (16 reviews)
- **Capterra:** 4.6/5 (62 reviews) — Ease of Use specifically rated 4.9/5
- **Trustpilot:** 4.5/5 (43 reviews)

The praise is consistent: easy to integrate, documentation is clear, support responds quickly. The criticism is equally consistent: the credit multiplier system surprises people who didn't read the fine print, and performance on harder targets varies more than the marketing suggests.

One reviewer on Capterra (a founder) specifically called out that "the breakdown of credit costs can be confusing" — which tracks with what we've covered above. Another noted that upgrading or downgrading plans was painless, which is a genuinely underrated quality in subscription software.

A YCombinator partner who reviewed the service called it "a dead simple API plus a generous free tier" — which is probably the most accurate two-sentence summary available.

---

## Discount Codes and How to Save

The most reliable discount is the **10% annual billing discount**, which is baked into checkout automatically — no code needed.

For new users exploring active promotional codes, codes like **DATALOVER** and **ANWAR10** have been reported to offer 10% off subscription plans. Availability and validity should be verified at time of signup.

[👉 Check current offers and start your free trial here](https://www.scraperapi.com/?fp_ref=coupons)

---

## Frequently Asked Questions

**Does every request cost 1 credit?**
No. The base rate is 1 credit for a standard page, but domain type (Amazon = 5, Google = 25, LinkedIn = 30) and feature flags (rendering, premium proxies) all add credits. Use the dashboard cost estimator before scraping at scale.

**What happens if I run out of credits mid-month?**
On Hobby, Startup, and Business: you're cut off until renewal, or you can upgrade to the next tier. On Scaling and above, pay-as-you-go overflow kicks in automatically at a fixed per-credit rate.

**Do unused credits carry over?**
No. Credits reset at each billing cycle. Don't buy more than your actual monthly usage.

**Can I test before paying?**
Yes. New accounts get 1,000 free credits immediately (no card required), plus a 7-day trial with 5,000 credits to test against your real targets.

**Is there a refund policy?**
ScraperAPI offers a 7-day no-questions-asked refund policy. Contact support within 7 days of payment if the service doesn't work for your use case.

**Can I scrape sites that require login?**
No. ScraperAPI's terms explicitly prohibit scraping behind login walls. Session persistence is supported (`session_number` parameter) for maintaining IP continuity, but not for authenticated user sessions.

**What countries are available for geotargeting?**
12 countries on all plans (US, Canada, UK, Germany, France, Spain, Brazil, Mexico, India, Japan, China, Australia) plus 30+ additional countries on higher tiers. Global geotargeting unlocks at the Business plan.

---

## Bottom Line

ScraperAPI's rotating proxy is genuinely one of the cleaner solutions for teams that need reliable IP rotation without building the infrastructure themselves. The proxy pool is large, the integration is as simple as it gets, and for well-supported targets like Amazon, Google, and Zillow, the success rates are high.

The part that trips people up is the credit math. "100,000 credits" sounds like 100,000 page scrapes. Against a mixed workload of e-commerce pages with JavaScript rendering, it's closer to 6,600. Run the domain cost estimator on your actual targets before picking a plan — that one step will save you from a billing surprise at the end of month one.

If you're a developer or technical team that wants to skip building and babysitting your own proxy infrastructure, [👉 start the free trial here](https://www.scraperapi.com/?fp_ref=coupons) and test against your real targets. Five thousand credits with no credit card is enough to know whether it fits before you spend anything.
