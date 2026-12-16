---
name: adflitz-ads
description: Paid ads with the Adflitz connector. Use for ad account audits, Google Ads, Meta Ads, TikTok and Pinterest campaigns, performance reports, ads library search and competitor ad research.
license: MIT
metadata:
  author: PEBU GmbH (Adflitz)
  version: "1.0.0"
---

# Adflitz ads workflows

Adflitz (https://adflitz.com) connects AI assistants to a customer's paid-ads accounts: Meta, Google Ads, TikTok, Pinterest, Microsoft Advertising, LinkedIn, ChatGPT Ads and more. This skill tells you how to run the common ads jobs well with the Adflitz connector.

## Setup: connect Adflitz first

Check whether Adflitz tools (names start with `adflitz_`) are available.

- **Not connected:** tell the user how to connect it, then stop and wait.
  - claude.ai, Claude Desktop, mobile: Settings → Connectors. If **Adflitz** is listed in the Connectors Directory, click Connect; otherwise choose **Add custom connector** and enter `https://adflitz.com/api/mcp`. Sign in to Adflitz and approve.
  - Claude Code: `claude mcp add --transport http adflitz https://adflitz.com/api/mcp`, then run `/mcp` to sign in.
  - No Adflitz account yet: sign up at https://adflitz.com, then connect the ad accounts (see https://adflitz.com/docs/connect-ad-accounts).
- **Connected but a platform is missing:** `adflitz_connection_status` shows each platform and the link a person uses to connect it. Share that link; do not try to connect platforms yourself.

## Ground rules

1. **Start by reading.** Call `adflitz_overview` once per task. It returns the brands (projects) with their ids, agent permissions, ad accounts and their `write_access`, connected platforms and open drafts. Use the brand's `project_id` in later calls. `adflitz_list_projects` also gives the brand's content language: write ad copy in that language.
2. **Changes are drafts.** Every change is filed as a draft (`adflitz_create_draft`, `adflitz_create_campaign`). New campaigns, ad groups and ads are created **paused** unless the user asked for active.
3. **Publish only on the user's word.** Show the draft (what changes, budget, targeting, copy) and ask. Publish with `adflitz_publish_draft` only after a clear yes ("go live", "publish", "approved"), and pass the user's words as `confirmation`. If the connection cannot publish, give the user the draft's review link instead.
4. **Respect guardrails.** Budget guardrails and platform rules can block a draft. Never try to work around a block; explain it and propose a change within the limits.
5. **Check platform rules before writing.** `adflitz_help` (topics `workflow`, `platform`, `limits`, `drafts`, `keywords`, `targeting`, `assets`) and `adflitz_platform_options` return the accepted values, character limits and writable fields for a platform. Call them before building a campaign or an edit.
6. **Money is in the ad account currency.** Use the `currency` the report returns.
7. **Credits.** Some Adflitz actions use credits from the user's Adflitz workspace (for example new ads library searches and new competitor lookups, the same prices as on the website; repeating the same lookup within 24 hours is free). If a tool answers `insufficient_credits`, tell the user how many credits are needed and link https://adflitz.com/app/settings/billing#credits. Never retry in a loop.
8. **Be economical.** Read what you need once, reuse ids from earlier results, and do not sync or search repeatedly without a reason.

## Workflow 1: audit an ad account

Goal: find wasted spend, weak spots and quick wins, with evidence.

1. `adflitz_overview` → pick the brand and its ad accounts (`adflitz_list_ad_accounts`).
2. If data looks stale, `adflitz_sync_now` for the account (data appears within minutes).
3. `adflitz_get_report` with `days: 30` (and compare with the previous period it returns), grouped by `campaign`, then by `ad` for the biggest spenders. Note spend, conversions, CPA, ROAS, CTR.
4. Google Ads accounts, additionally:
   - `adflitz_list_conversion_actions`: is tracking set up, are primary goals active?
   - `adflitz_get_search_terms`: queries with spend and no conversions → negative keyword candidates.
   - `adflitz_get_keyword_metrics`: low Quality Score, low ad relevance or landing-page experience.
5. Meta and other platforms: `adflitz_list_ad_groups`, `adflitz_list_ads` to check creative variety, paused winners, and ads that spend without results.
6. Compare against best practice with `adflitz_help` (topic `platform` for the platform).
7. Report: a short scorecard (what works, what doesn't), the top findings each with numbers as evidence, estimated wasted spend, and a prioritized action list (quick wins first). Offer to file the fixes as drafts (Workflow 3).

The scored Adflitz audit with checklist scores is also available in the Adflitz app at https://adflitz.com/app/audit.

## Workflow 2: create a campaign

1. `adflitz_overview` and `adflitz_list_ad_accounts` → choose the writable account on the target platform.
2. Understand the brand: `adflitz_get_website_profile` (offer, audience, language) and existing campaigns (`adflitz_list_campaigns`) to avoid duplicates.
3. Research:
   - Google / Microsoft Search: `adflitz_research_keywords` with seed keywords or the landing page URL, target countries and language.
   - Locations and interests: `adflitz_search_targeting` (Google geo ids, Meta interests).
   - Angles and hooks: ads library (Workflow 4).
4. Rules: `adflitz_platform_options` and `adflitz_help` for the platform (limits, required fields, slots).
5. Build:
   - **Google Search, Meta, Microsoft Search, LinkedIn:** one `adflitz_create_campaign` call with the whole tree (campaign with budget, ad groups or ad sets with keywords and targeting, ads with creative). Google Search: complete responsive search ads (up to 15 headlines, 4 descriptions) plus sitelinks, callouts and a structured snippet. Meta: several primary texts and headlines, an official CTA preset, images in the platform formats.
   - **Pinterest and TikTok:** use `adflitz_create_draft` with `campaign.create` (and on Pinterest `ad_group.create`) where the platform allows it. Pins, TikTok ad groups and TikTok ads are created in the platform's own Ads Manager; say so and prepare the structure and copy for the user.
6. Ask about anything essential that is missing (budget, country, goal, landing page) instead of guessing budget.
7. Show the draft summary and review link. Publish only after the user's yes (ground rule 3).

## Workflow 3: optimize campaigns

1. Run the checks from Workflow 1 for the period the user names (default last 14–30 days).
2. Propose concrete changes with reasons and numbers:
   - pause ads or ad groups that spend without conversions; scale budgets of clear winners step by step;
   - add negative keywords from `adflitz_get_search_terms`;
   - improve keywords with low Quality Score (`adflitz_get_keyword_metrics`);
   - refresh fatigued creatives (falling CTR, rising frequency) with new variants;
   - fix bidding or conversion tracking gaps.
3. File the accepted changes as **one draft per platform** with `adflitz_create_draft` (`campaign.update`, `ad_group.update`, `ad.update`, `campaign.duplicate`). Use the Adflitz ids (UUIDs) of synced entities. Check writable fields with `adflitz_platform_options` first.
4. Show before/after from `adflitz_get_draft`, then publish only on the user's yes.
5. Autopilot: `adflitz_get_autopilot`, `adflitz_list_autopilot_rules` and `adflitz_run_autopilot` (dry run by default) show what the rules would do. Agents can only lower autonomy or tighten policy.

## Workflow 4: ads library search and creative ideas

1. `adflitz_search_library` with a competitor name, domain or topic; `platform` is `meta` or `google`. Meta results include images and videos; Google results are Search text ads, useful for headlines and descriptions.
2. `adflitz_get_library_ad` for one ad's full copy and media.
3. Summarize patterns: hooks, offers, CTAs, formats, landing pages. Do not copy competitors' ads verbatim or reuse their trademarks.
4. Turn a good reference into an on-brand draft: `adflitz_save_ad` keeps it in saved ads (`adflitz_list_saved_ads`, `adflitz_list_boards`), and `adflitz_clone_library_ad` files a paused draft in a writable account, rewritten in the brand's voice with the brand's landing page. It never publishes.
5. Rendered Studio creatives are made in the Adflitz app (Studio).

## Workflow 5: competitor research

1. `adflitz_list_competitors` to see who is already tracked.
2. `adflitz_search_library` for each competitor on Meta and Google; compare messaging, offers, formats and activity.
3. `adflitz_track_competitor` (name, platform `meta` or `google`, website) adds a competitor to the watchlist so Adflitz keeps checking it. Track only competitors the user wants to follow.
4. Deliver a short competitor brief: positioning, recurring hooks and offers, gaps the user's brand can use, and 2–3 ad ideas.

## Reporting

`adflitz_get_report` gives spend, impressions, clicks, conversions, revenue, CTR, CPC, CPM, CPA and ROAS with the previous period, grouped by day, platform, campaign, ad group or ad. Keep reports short: headline numbers, change versus the previous period, what drove it, next steps.

## Tool reference

All Adflitz tools with their main parameters: [references/tools.md](references/tools.md).
