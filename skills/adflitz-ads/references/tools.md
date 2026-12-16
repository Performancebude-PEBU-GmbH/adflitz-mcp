# Adflitz tool reference

Endpoint: `https://adflitz.com/api/mcp` (Streamable HTTP, sign-in with the user's Adflitz account). Docs: https://adflitz.com/docs/mcp.
Tools marked * are required parameters. Access: read = reads only, draft = files drafts, publish = can publish.

## Workspace and connection

- `adflitz_overview` (read): Workspace, plan, brands with ids and permissions, ad accounts and write access, connected platforms, open drafts. Call first.
- `adflitz_list_projects` (read): Brands with permission level and content language.
- `adflitz_get_website_profile` (read): Public website facts and brand kit (voice, audience, offer, colors). Parameters: `project_id`, `url`, `refresh`.
- `adflitz_update_project` (draft): Fill brand profile fields. Parameters: `project_id`, `name`, `description`, `industry`, `category`, `tags`, `audience`, `offer`, `logo_url`, `only_empty`.
- `adflitz_connection_status` (read): Which ad platforms are connected, and the link to connect them.
- `adflitz_feedback` (read): Send feedback to the Adflitz team. Parameters: `topic`* (bug, idea, question), `message`*.

## Accounts, campaigns and reports

- `adflitz_list_ad_accounts` (read): Linked ad accounts. Parameters: `project_id`, `platform`.
- `adflitz_list_campaigns` (read): Synced campaigns with status and budgets. Parameters: `project_id`, `platform`, `status`, `include_archived`, `limit`.
- `adflitz_list_ad_groups` (read): Ad groups (Meta: ad sets). Parameters: `project_id`, `campaign_id`, `platform`, `include_archived`, `limit`.
- `adflitz_list_ads` (read): Ads with creative. Parameters: `project_id`, `ad_group_id`, `platform`, `include_archived`, `limit`.
- `adflitz_get_report` (read): Performance with previous-period comparison. Parameters: `project_id`, `days`, `from`, `to`, `platforms`, `group_by` (day, platform, campaign, ad_group, ad), `currency`.
- `adflitz_sync_now` (draft): Queue a fresh sync of one account. Parameters: `ad_account_id`*, `days`.
- `adflitz_list_activity` (read): Recent drafts, approvals, publishes, autopilot runs. Parameters: `limit`.

## Google Ads diagnostics and research

- `adflitz_get_search_terms` (read): Queries that triggered ads, with spend and conversions. Parameters: `project_id`, `ad_account_id`, `campaign_id`, `ad_group_id`, `days`, `from`, `to`, `min_impressions`, `limit`.
- `adflitz_get_keyword_metrics` (read): Keywords with Quality Score and components. Parameters: `project_id`, `ad_account_id`, `campaign_id`, `ad_group_id`, `days`, `from`, `to`, `limit`.
- `adflitz_list_conversion_actions` (read): Conversion tracking configuration. Parameters: `project_id`, `ad_account_id`, `limit`.
- `adflitz_research_keywords` (read): Keyword ideas with volume, competition, bids. Parameters: `project_id`, `ad_account_id`, `platform` (google, microsoft), `keywords`, `url`, `countries`, `language`, `limit`, `min_volume`.
- `adflitz_search_targeting` (read): Geo ids, Meta interests, LinkedIn facets. Parameters: `project_id`, `platform`* (google, meta, linkedin), `ad_account_id`, `q`*, `kind`, `country`, `limit`.

## Rules and options

- `adflitz_platform_options` (read): Accepted values, writable update fields, duplicate support. Parameters: `platform`.
- `adflitz_help` (read): Order of work, draft shapes, copy limits, creative rules. Parameters: `topic` (overview, workflow, platform, limits, drafts, keywords, targeting, reports, assets, permissions), `platform`, `q`.

## Drafts and publishing

- `adflitz_create_campaign` (draft): Whole campaign as one draft (Google Search, Meta, Microsoft Search, LinkedIn). Parameters: `project_id`, `title`, `summary`, `ad_account_id`*, `campaign`*, `activate`, `publish_now`, `confirmation`.
- `adflitz_create_draft` (draft): Changes: campaign.create/update/duplicate, ad_group.create/update, ad.create/update, note. Parameters: `project_id`, `title`, `summary`, `platform`, `operations`*, `apply_now`, `confirmation`.
- `adflitz_list_drafts` (read): Drafts with status and review link. Parameters: `project_id`, `status`, `limit`.
- `adflitz_get_draft` (read): Operations, before/after diff, guardrails, publish result. Parameters: `draft_id`*.
- `adflitz_update_draft` (draft): Edit a pending draft. Parameters: `draft_id`*, `title`, `summary`, `operations`.
- `adflitz_approve_draft` (publish): Approve a pending draft. Parameters: `draft_id`*.
- `adflitz_publish_draft` (publish): Publish after the user's yes. Parameters: `draft_id`*, `confirmation`.
- `adflitz_reject_draft` (draft): Reject a draft. Parameters: `draft_id`*, `reason`.
- `adflitz_delete_draft` (draft): Delete an unpublished draft. Parameters: `draft_id`*.
- `adflitz_set_auto_publish` (publish): Only at the user's request. Parameters: `project_id`, `enabled`*, `confirmation`*.
- `adflitz_request_upload_url` (draft): Upload URL for a creative image or video; use the returned `media_url`. Parameters: `project_id`, `filename`*, `content_type`*, `size_bytes`.

## Ads library, competitors and saved ads

- `adflitz_search_library` (read): Competitor ads by advertiser, domain or text. Parameters: `query`*, `platform` (meta, google), `limit`.
- `adflitz_get_library_ad` (read): One library ad with copy, media and brand kit. Parameters: `id`*, `project_id`.
- `adflitz_clone_library_ad` (draft): Paused draft inspired by a reference, in the brand's voice. Parameters: `project_id`, `library_ad_id`, `saved_ad_id`, `account_id`, `advertiser`, `headline`, `body`, `cta`, `media_url`.
- `adflitz_list_competitors` (read): Tracked competitors. Parameters: `project_id`.
- `adflitz_track_competitor` (draft): Add a competitor to the watchlist. Parameters: `project_id`, `name`*, `platform`* (meta, google), `website`, `notes`.
- `adflitz_untrack_competitor` (draft): Remove a competitor. Parameters: `competitor_id`*.
- `adflitz_list_boards` (read): Saved-ads boards.
- `adflitz_list_saved_ads` (read): Saved ads. Parameters: `board_id`, `limit`.
- `adflitz_save_ad` (draft): Save an ad as reference. Parameters: `project_id`, `board_id`, `platform`*, `advertiser_name`*, `headline`, `body`, `landing_url`, `media_url`, `notes`, `tags`.

## Autopilot

- `adflitz_get_autopilot` (read): Mode, guardrail policy, status.
- `adflitz_list_autopilot_rules` (read): Rules and last run.
- `adflitz_list_autopilot_actions` (read): Decision log. Parameters: `route`, `rule_id`, `since`, `limit`.
- `adflitz_run_autopilot` (draft): Evaluate rules; dry run by default. Parameters: `rule_id`, `dry_run`.
- `adflitz_pause_autopilot` (draft): Stop automatic actions. Parameters: `reason`.
- `adflitz_set_autopilot_mode` (draft): Lower autonomy only. Parameters: `mode`*.
- `adflitz_update_autopilot_policy` (draft): Tighten guardrails only. Parameters: `policy`*.

Platform values: `meta`, `google`, `linkedin`, `chatgpt_ads`, `tiktok`, `pinterest`, `snapchat`, `reddit`, `x`, `microsoft`.
