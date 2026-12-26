# ig scraper api: HikerAPI pricing, endpoint coverage, billing traps, risks and a straight recommendation

If you need follower lists, likers, stories, highlights, locations or other hard-to-get Instagram data, HikerAPI is one of the strongest options to put on your shortlist. It combines unusually broad coverage with prepaid, pay-per-request pricing: **$1 per 1,000 requests on Standard**, falling to **$0.60 per 1,000 on Ultra** after you reach the relevant balance threshold.

It is a weaker default if you only need basic profile, post and reel data, want maximum corporate transparency, or cannot tolerate being billed for some 400-series responses.

I use an affiliate relationship with HikerAPI. If you buy through a marked link below, I may earn a commission at no extra charge to you. That does not change the main point of this review: the cheap per-request headline only works in your favor when you understand the top-up, billing and platform-risk terms.

[👉 Try HikerAPI with 100 free requests](https://hikerapi.com/p/rj3yk7q8) — registration does not require a credit card, according to its official pages.

## HikerAPI plans and prices

These are the tiers shown on HikerAPI’s official pricing material. It is not a conventional subscription: you add money to a prepaid balance and spend it as you make requests. Your balance does not expire.

| Plan | Minimum top-up | Price | Important terms | Purchase |
| --- | ---: | ---: | --- | --- |
| Free trial | $0 | 100 requests included | For testing; no card required. A third-party review reports a 1 request/second limit on the free tier | [ Open the HikerAPI free trial](https://hikerapi.com/p/rj3yk7q8) |
| Start | $20, reported by a third-party review; not shown in the main official plan table | $0.02 per request, listed in documentation cited by that review | Useful only for avoiding a larger initial top-up. This rate is **$20 per 1,000 requests**, twenty times the Standard rate. Review also reports 15 requests/second | [ Check the Start option on HikerAPI](https://hikerapi.com/p/rj3yk7q8) |
| Standard | $100 | $1.00 per 1,000 requests | Official “popular” tier; approximately 100,000 basic requests at $1 per 1,000 | [ Buy HikerAPI Standard credit](https://hikerapi.com/p/rj3yk7q8) |
| Business | $299 | $0.69 per 1,000 requests | Roughly 433,333 requests if every call costs one request unit; official review tables round this to about 434,000 | [ Buy HikerAPI Business credit](https://hikerapi.com/p/rj3yk7q8) |
| Ultra | $599 | $0.60 per 1,000 requests | Roughly 998,333 basic requests from a $599 top-up; lowest published pay-as-you-go rate | [ Buy HikerAPI Ultra credit](https://hikerapi.com/p/rj3yk7q8) |

The Start row deserves scrutiny. It is documented in material cited by two independent reviews, but it is absent from the main plan table on the official pricing page. Treat $20 and the $0.02 rate as something to **verify in your dashboard before depositing**, not as a guaranteed checkout offer.

The same caution applies to the speed figures. Official material states a **default limit of 15 requests per second**, with increases up to **150 requests per second per account on request**. The 1 request/second free limit and $20 Start tier come from a third-party review, not the main official pricing table.

### The rate-lock rule is better than it first appears

Once you unlock a cheaper tier by reaching its balance threshold, HikerAPI says that rate remains on your account permanently. It does not downgrade when your balance drops, and you do not have to keep re-depositing the original amount to preserve it.

Two details matter:

- Adding money does **not** automatically move you to a cheaper tier. You choose the tier yourself on the pricing page.
- Deposits are spent at your current rate. Money deposited while on Standard is not retroactively repriced as Ultra credit.

Suppose you deposit $100 on Standard and later reach Ultra’s threshold with a separate top-up. You keep Ultra’s $0.60-per-1,000 rate even after spending the balance down to a few cents. If it later runs out, you can top up a smaller amount and keep that rate.

This makes HikerAPI different from a monthly quota plan. Unused balance is not wiped at the end of the month, and there is no recurring fee forcing you to consume a fixed allocation.

### How many requests does your balance actually buy?

“Per request” does not always mean one request unit. Official pricing guidance says:

- A `200` response costs the endpoint’s price: **1 request unit for most endpoints, but 2 or 3 for a few**.
- `400`, `403` and `404` responses normally cost **1 request unit**.
- `401`, `402`, `410`, `422`, `429` and server errors are **free**.

That makes a simple profile benchmark easy, but a production budget less obvious. At Standard pricing, 100,000 calls that each cost one request unit are **$100**. If an endpoint costs three units per call, the same 100,000 calls cost **$300**, before considering paid errors.

Before estimating a project, read the cost of your exact endpoint and test pagination behavior. A page containing 50 records is still one API response; whether that is a bargain depends on the endpoint’s request-unit cost, not just the number of records.

## What you can get through the API

HikerAPI markets **100+ REST endpoints**. An independent review of its OpenAPI specification counted **167 endpoints, including 47 marked legacy**. Those numbers are not necessarily contradictory: marketing pages count current, supported coverage differently from a raw OpenAPI operation count. For buying decisions, the supported categories matter more than the largest number.

Officially listed coverage includes:

| Data category | Examples |
| --- | --- |
| Profiles | Profile information, media feed, followers, following, stories and highlights |
| Posts and media | Posts, reels, comments, likers and download URLs |
| Stories | User stories, highlights and story media |
| Hashtags | Search, metadata, top posts and recent posts |
| Locations | Location search, metadata and posts associated with a location |
| Search | Users, places and hashtags |
| Other interfaces | A GraphQL interface and raw Instagram-shaped responses |

The official category counts include 25 profile endpoints, 16 media endpoints, 20 GraphQL endpoints, eight hashtag endpoints, seven location endpoints, five story endpoints and three search endpoints. Some specialized capabilities sit outside that simple category summary, including audio/music and oEmbed-related material described in reviews.

Three API interfaces are offered:

- **v1** returns validated, structured data and is the easier starting point.
- **v2** returns raw data closer to Instagram’s own response structure.
- **GraphQL** provides another interface, with official material stating **50 records per request** for its GraphQL endpoints.

This is useful if you are comparing response depth. It also explains why HikerAPI can feel less polished than an API that returns a small, uniform schema: you may be working with Instagram’s underlying object model, not a carefully renamed abstraction designed for marketers.

### The follower, liker and story advantage is real

For basic profile or post lookup, several services are adequate. HikerAPI becomes more compelling when your requirement includes:

- follower and following lists with cursor pagination;
- accounts that liked a post or comment;
- live stories and highlights;
- comments and replies;
- locations and location posts;
- deeper access to Instagram’s raw response fields.

Official Graph API access is aimed at accounts you own or manage and generally requires Meta app setup, a professional account and review. HikerAPI’s positioning is access to public data from **any public Instagram account**, without your own Instagram login or app review.

It is not a tool for reading private profiles, and it only reads data. It does not automate actions such as following, liking or posting comments.

## A minimal working request

The official quick start uses an `x-access-key` header and returns a normal JSON response. No browser session, cookie or Instagram password is passed in the request.

python
import requests

API_KEY = "your_access_key"
BASE = "https://api.hikerapi.com"

response = requests.get(
    f"{BASE}/v1/user/by/username",
    params={"username": "instagram"},
    headers={"x-access-key": API_KEY},
    timeout=30,
)
response.raise_for_status()
user = response.json()

print(f"Followers: {user['follower_count']:,}")
print(f"Posts: {user['media_count']:,}")


In production, add retry handling that respects rate limits and distinguishes free failures from billable ones. Do not blindly retry every non-200 response: HikerAPI normally bills `400`, `403` and `404` responses, so retrying a bad username or forbidden request can create a charge without producing new data.

Default paid rate capacity is 15 requests per second. Higher limits, up to 150 requests per second, require an account-level request. A service advertising sub-second or approximately 700 ms typical responses still will not guarantee that every page of a follower list or every endpoint behaves identically; response time also depends on the operation and Instagram’s own behavior.

HikerAPI provides Python, JavaScript, Go and PHP SDKs according to review documentation, plus Swagger/ReDoc documentation and an MCP server. Support is listed through `support@hikerapi.com`, a Telegram support bot and a help center.

[👉 Get a HikerAPI key and test your own endpoints](https://hikerapi.com/p/rj3yk7q8)

## Where competing options make more sense

The biggest pricing mistake in an **ig scraper api** comparison is treating a credit, a page, a row and a request as equivalent units. They are not.

| Option | Published pricing model | Better fit | Main trade-off |
| --- | --- | --- | --- |
| **HikerAPI** | $1 per 1,000 requests at Standard; down to $0.60 at Ultra; prepaid, no subscription | Deep public-data access, especially followers, following, likers, stories and locations; irregular workloads where unused credit must not expire | Some non-200 responses cost money; raw data shapes; account-pool and corporate-transparency concerns discussed below |
| **Official Instagram Graph API** | Free within Meta’s rate limits | Accounts you own or manage, when Meta’s supported fields and endpoints fit | Requires Meta app and account setup; does not provide general access to arbitrary public accounts |
| **ScrapeCreators / Influship** | Credit-based alternatives; Influship is billed after use with failed calls free, according to the independent comparison | Basic profiles, posts and reels without HikerAPI’s operational and trust trade-offs | Review notes Influship lacks followers, stories and likers |
| **WebScraping.AI** | Flat 15 credits per supported Instagram page. Free plan: 2,000 credits, about 133 pages. $29/month plan: 250,000 credits, about 16,666 pages, or roughly $1.74 per 1,000 pages | Buyers who prefer a monthly allowance, structured profile JSON and SDKs in several languages | Subscription economics differ from HikerAPI’s non-expiring prepaid balance; `parse_failed` and `not_found` results are chargeable |
| **ScrapeBadger** | 3–23 credits per endpoint; profile lookup costs 8 credits, posts 12, followers/following 15 and stories 23. Advertises from $0.36 per 1,000 requests | Broad endpoint selection with no Instagram login required; users who value never-expiring PAYG credits | Credits vary by endpoint, so the advertised starting rate cannot be applied to every operation |
| **Scrapier** | 21 endpoints; 10 or 20 credits per successful call; failed calls free. Hobby is $49/month for 150,000 credits; Pro $129 for 500,000; Scale $399 for 2.5 million | Public profiles, posts, reels, comments, hashtags, highlights and transcripts, with a simple free-on-failure rule | 18 endpoints need no Instagram login, but three—search, hashtag posts and comment replies—take your own session cookie |
| **Apify Instagram Actors** | Actor-dependent. One socialhz Actor charges per account lookup and delivered row plus a run fee: $1.50 per 1,000 accounts, $1.49 per 1,000 posts, $1.49 per 1,000 comments and $0.005 per run | Account-level batch jobs, scheduled actor runs and users who value its dataset/run workflow | Row-based prices rise quickly with comments. Its own 10-account example with deep comments is about $4.10, versus about $0.20 without comments |
| **Bright Data** | From review comparisons: around $500/month entry-level budgeting and enterprise dataset/proxy models | Enterprises prioritizing compliance certifications and logged-off collection infrastructure | Much less suitable for a developer wanting cheap, real-time follower or liker calls |

ScrapeBadger’s own free trial illustrates the unit problem: **1,000 free credits equal 125 profile requests** because a profile request costs eight credits. It does not equal 1,000 profiles.

Likewise, HikerAPI’s $100 Standard top-up is cheap next to some monthly plans, but only when your target calls cost one request unit and succeed. For a fair procurement comparison, run the same 100-request workload through two or three candidates and compare **usable records, total billed units, error charges and schema-cleaning time**.

## The risks you should weigh before topping up

The cheapest tier is not necessarily the best place to begin. A $20 test is easier to write off than $599, but HikerAPI’s non-price risks matter more than whether you save $0.40 per 1,000 requests.

### 1. The collection method may matter for your risk model

An independent review published on October 29, 2026 reported that HikerAPI’s About page described a **“managed account pool”** that recovers from Instagram login and challenge errors. The reviewer interpreted that as pointing to logged-in accounts rather than purely logged-off scraping.

That is the reviewer’s interpretation of HikerAPI’s description, not a technical audit I can independently confirm. It nevertheless matters. The legal and platform-rule arguments surrounding logged-off public-data collection do not automatically map cleanly onto a managed logged-in account pool.

If your company has a strict policy about account-pool sourcing, platform terms or third-party session infrastructure, ask HikerAPI directly for a written explanation before scaling. Do not assume “no Instagram login required” means the provider never uses logged-in accounts; it means **you** do not supply the login.

### 2. Corporate identity and reputation checks were not reassuring

The same October 2026 review reported:

- no named company and no published legal entity or address;
- a privacy policy placing the operator in Kazakhstan;
- Trustpilot withholding its rating over fake-review concerns;
- no published SOC 2 or ISO 27001 compliance certifications.

These findings are time-specific and may change. Check the footer, legal pages, Terms and privacy policy yourself on the day you buy. If you need vendor onboarding, procurement review, invoicing from a clearly identified contracting entity or enterprise security documentation, this is a material drawback—not a footnote.

HikerAPI is generally associated by reviewers with the team behind `instagrapi`, a long-running open-source Instagram private-API library. That background helps explain its endpoint depth. It does not substitute for a clearly identified contracting entity or a formal security program.

### 3. Some client errors cost money

Many APIs make failed calls free. HikerAPI only goes part of the way:

- `401`, `402`, `410`, `422`, `429` and server errors are free.
- `400`, `403` and `404` normally cost one request unit.
- Some successful endpoints cost two or three request units.

A workflow that searches nonexistent handles, repeatedly requests unavailable content or handles permission errors badly can accumulate paid failures. Budget using **billed request units**, not just successful records.

### 4. Refund terms are not established here

The official pricing material confirms prepaid billing and non-expiring balances, but the material available for this review does **not** establish a general refund policy for unused funds. Do not assume that unused credit is refundable.

Start with the free 100 requests, then use the smallest top-up that gives you a representative test. Confirm the current Terms for refunds, taxes and account suspension before committing larger money.

### 5. Instagram-only coverage and public-data boundaries

HikerAPI focuses on Instagram and also advertises Threads support. It is not a single vendor solution for TikTok, YouTube and X. Its sibling product handles TikTok separately.

It also cannot guarantee permanent field stability. Raw v2 responses and private-API-derived structures can change when Instagram changes its internal data model. v1 reduces integration friction through validation and structure, but you should still pin your parsers to tested fields and monitor changes.

## Who should buy, and which tier

**Start with the free trial** if you have not already confirmed response shape, endpoint cost and latency on your own inputs. The trial is large enough for basic smoke tests, not for judging sustained throughput or failure patterns.

**Choose Standard rather than Ultra by default** if this is a new integration. The $100 top-up gets you the mainstream $1-per-1,000 rate and rate-lock benefits without requiring a $599 commitment. Use it to measure actual request-unit consumption per useful record.

**Move to Business or Ultra based on measured spend.** Business’s $299 top-up cuts the rate by 31% from $1.00 to $0.69. Ultra cuts it by another 13% from $0.69 to $0.60. At steady volume, Ultra saves **$400 per million one-unit requests** compared with Standard. If your traffic is sporadic, the non-expiring balance makes that discount less risky than unused monthly quota—but the upfront cash is still real.

**Only consider Start after checking the dashboard.** Its documented $0.02-per-request rate is fine for roughly a thousand test calls but expensive for production. At that rate, $100 would buy only 5,000 requests, whereas $100 on Standard buys about 100,000 one-unit requests. The 5,000-request point is where Start and Standard have consumed the same $100; beyond that, Standard is dramatically cheaper.

A sensible decision sequence is:

1. Use the free requests on the exact endpoints you plan to buy.
2. Inspect `v1` versus `v2` responses and decide how much schema normalization your application needs.
3. Record which endpoints cost more than one request unit.
4. Confirm current Start-tier terms, refund terms and legal-entity details in your account.
5. Deposit enough for a representative workload, not enough to chase the lowest advertised rate.

[👉 Open HikerAPI through my referral link](https://hikerapi.com/p/rj3yk7q8)

## Bottom line

HikerAPI earns a strong recommendation for developers who specifically need deep public Instagram data and are comfortable with its prepaid model and third-party risk profile. Follower lists, likers, stories and locations are where it separates itself from simpler profile/post APIs. Non-expiring balance, permanent rate locking and no monthly subscription are genuinely buyer-friendly terms.

It is not the automatic winner for basic profiles, posts and reels. Competitors with free-failure billing, clearer contracting entities or logged-off collection can be worth paying more for. And if your company needs SOC 2, ISO 27001 or predictable enterprise procurement terms, the reported gaps deserve a hard stop until verified.

For most first-time buyers, the rational purchase is not Ultra. Test free, then buy Standard, measure your real cost per usable record, and only unlock a cheaper rate when the savings exceed the discomfort of putting more money into the balance.
