# Adflitz tool reference

Endpoint: `https://adflitz.com/api/mcp` (Streamable HTTP, OAuth or API key). Docs: https://adflitz.com/docs/mcp.
Tools marked * are required parameters. Access: read = reads only, draft = files drafts, publish = can publish.

## Workspace and setup

| Tool | Access | Main parameters | Use |
| --- | --- | --- | --- |
| `adflitz_overview` | read | – | Workspace, plan, brands with ids and permissions, ad accounts and write access, connected platforms, open drafts. Call first. |
| `adflitz_list_projects` | read | – | Brands with agent permission and content language. |
| `adflitz_get_website_profile` | read | `project_id`, `url`, `refresh` | Public website facts and brand kit (voice, audience, offer, colors). |
| `adflitz_update_project` | draft | `project_id`, `name`, `description`, `industry`, `category`, `tags`, `audience`, `offer`, `logo_url`, `only_empty` | Fill brand profile fields. |
| `adflitz_connection_status` | read | – | Which ad platforms are connected, and the link to connect them. |
| `adflitz_feedback` | read | `topic`* (bug, idea, question), `message`* | Send feedback to the Adflitz team. |

## Accounts, campaigns and reports

| Tool | Access | Main parameters | Use |
| --- | --- | --- | --- |
| `adflitz_list_ad_accounts` | read | `project_id`, `platform` | Linked ad accounts. |
| `adflitz_list_campaigns` | read | `project_id`, `platform`, `status`, `include_archived`, `limit` | Synced campaigns with status and budgets. |
| `adflitz_list_ad_groups` | read | `project_id`, `campaign_id`, `platform`, `include_archived`, `limit` | Ad groups (Meta: ad sets). |
| `adflitz_list_ads` | read | `project_id`, `ad_group_id`, `platform`, `include_archived`, `limit` | Ads with creative. |
| `adflitz_get_report` | read | `project_id`, `days`, `from`, `to`, `platforms`, `group_by` (day, platform, campaign, ad_group, ad), `currency` | Performance with previous-period comparison. |
| `adflitz_sync_now` | draft | `ad_account_id`*, `days` | Queue a fresh sync of one account. |
| `adflitz_list_activity` | read | `limit` | Recent drafts, approvals, publishes, autopilot runs. |

## Google Ads diagnostics and research

| Tool | Access | Main parameters | Use |
| --- | --- | --- | --- |
| `adflitz_get_search_terms` | read | `project_id`, `ad_account_id`, `campaign_id`, `ad_group_id`, `days`, `from`, `to`, `min_impressions`, `limit` | Queries that triggered ads, with spend and conversions. |
| `adflitz_get_keyword_metrics` | read | `project_id`, `ad_account_id`, `campaign_id`, `ad_group_id`, `days`, `from`, `to`, `limit` | Keywords with Quality Score and components. |
| `adflitz_list_conversion_actions` | read | `project_id`, `ad_account_id`, `limit` | Conversion tracking setup. |
| `adflitz_research_keywords` | read | `project_id`, `ad_account_id`, `platform` (google, microsoft), `keywords`, `url`, `countries`, `language`, `limit`, `min_volume` | Keyword ideas with volume, competition, bids. |
| `adflitz_search_targeting` | read | `project_id`, `platform`* (google, meta, linkedin), `ad_account_id`, `q`*, `kind`, `country`, `limit` | Geo ids, Meta interests, LinkedIn facets. |

## Rules and options

| Tool | Access | Main parameters | Use |
| --- | --- | --- | --- |
| `adflitz_platform_options` | read | `platform` | Accepted values, writable update fields, duplicate support. |
| `adflitz_help` | read | `topic` (overview, workflow, platform, limits, drafts, keywords, targeting, reports, assets, permissions), `platform`, `q` | Order of work, draft shapes, copy limits, creative rules. |

## Drafts and publishing

| Tool | Access | Main parameters | Use |
| --- | --- | --- | --- |
| `adflitz_create_campaign` | draft | `project_id`, `title`, `summary`, `ad_account_id`*, `campaign`*, `activate`, `publish_now`, `confirmation` | Whole campaign as one draft (Google Search, Meta, Microsoft Search, LinkedIn). |
| `adflitz_create_draft` | draft | `project_id`, `title`, `summary`, `platform`, `operations`*, `apply_now`, `confirmation` | Changes: campaign.create/update/duplicate, ad_group.create/update, ad.create/update, note. |
| `adflitz_list_drafts` | read | `project_id`, `status`, `limit` | Drafts with status and review link. |
| `adflitz_get_draft` | read | `draft_id`* | Operations, before/after diff, guardrails, publish result. |
| `adflitz_update_draft` | draft | `draft_id`*, `title`, `summary`, `operations` | Edit a pending draft. |
| `adflitz_approve_draft` | publish | `draft_id`* | Approve a pending draft. |
| `adflitz_publish_draft` | publish | `draft_id`*, `confirmation` | Publish after the user's yes. |
| `adflitz_reject_draft` | draft | `draft_id`*, `reason` | Reject a draft. |
| `adflitz_delete_draft` | draft | `draft_id`* | Delete an unpublished draft. |
| `adflitz_set_auto_publish` | publish | `project_id`, `enabled`*, `confirmation`* | Only at the user's request. |
| `adflitz_request_upload_url` | draft | `project_id`, `filename`*, `content_type`*, `size_bytes` | Upload URL for a creative image or video; use the returned `media_url`. |

## Ads library, competitors and saved ads

| Tool | Access | Main parameters | Use |
| --- | --- | --- | --- |
| `adflitz_search_library` | read | `query`*, `platform` (meta, google), `limit` | Competitor ads by advertiser, domain or text. |
| `adflitz_get_library_ad` | read | `id`*, `project_id` | One library ad with copy, media and brand kit. |
| `adflitz_clone_library_ad` | draft | `project_id`, `library_ad_id`, `saved_ad_id`, `account_id`, `advertiser`, `headline`, `body`, `cta`, `media_url` | Paused draft inspired by a reference, in the brand's voice. |
| `adflitz_list_competitors` | read | `project_id` | Tracked competitors. |
| `adflitz_track_competitor` | draft | `project_id`, `name`*, `platform`* (meta, google), `website`, `notes` | Add a competitor to the watchlist. |
| `adflitz_untrack_competitor` | draft | `competitor_id`* | Remove a competitor. |
| `adflitz_list_boards` | read | – | Saved-ads boards. |
| `adflitz_list_saved_ads` | read | `board_id`, `limit` | Saved ads. |
| `adflitz_save_ad` | draft | `project_id`, `board_id`, `platform`*, `advertiser_name`*, `headline`, `body`, `landing_url`, `media_url`, `notes`, `tags` | Save an ad as reference. |

## Autopilot

| Tool | Access | Main parameters | Use |
| --- | --- | --- | --- |
| `adflitz_get_autopilot` | read | – | Mode, guardrail policy, status. |
| `adflitz_list_autopilot_rules` | read | – | Rules and last run. |
| `adflitz_list_autopilot_actions` | read | `route`, `rule_id`, `since`, `limit` | Decision log. |
| `adflitz_run_autopilot` | draft | `rule_id`, `dry_run` | Evaluate rules; dry run by default. |
| `adflitz_pause_autopilot` | draft | `reason` | Stop automatic actions. |
| `adflitz_set_autopilot_mode` | draft | `mode`* | Lower autonomy only. |
| `adflitz_update_autopilot_policy` | draft | `policy`* | Tighten guardrails only. |

Platform values: `meta`, `google`, `linkedin`, `chatgpt_ads`, `tiktok`, `pinterest`, `snapchat`, `reddit`, `x`, `microsoft`.
