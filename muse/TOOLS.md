# easyCoexistence MCP server: tool documentation for Muse review

Generated 2026-12-25 from the server's own tool definitions and annotations, as tools/list serves them to a customer account with every available channel connected.

- **Endpoint:** `https://easycoexistence.com/api/mcp` (MCP over Streamable HTTP, stateless, JSON-RPC 2.0)
- **Authentication:** OAuth 2.1 authorization code with PKCE (S256). Discovery: `/.well-known/oauth-authorization-server` and `/.well-known/oauth-protected-resource/api/mcp`. Dynamic client registration at `/api/oauth/register`. Scope: `mcp`.
- **Read-only access:** the consent screen has a **Read only** option. A connection approved with it lists and runs only the Read tools below; any other call returns an error saying the connection is read only.
- **Account:** the user signs in to their own easyCoexistence account. Every tool acts only on that account's connected numbers and channels.
- **Setup:** add the endpoint, sign in, approve. Connecting a new number or channel happens once in the easyCoexistence dashboard (it needs a browser and the network's own login); `get_connect_link` and `get_social_connect_link` return that page.

## Classes

Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`). Muse's classes follow from them:

- **Read** (`readOnlyHint: true`): retrieves information, changes nothing.
- **Write** (`readOnlyHint: false`, `destructiveHint: false`): creates or changes data, reversible.
- **Sensitive write** (`destructiveHint: true`): sends a message, publishes, deletes or overwrites. Should be approved every time.

32 Read, 36 Sensitive write, 6 Write: 74 tools.

## Results, status and errors

- Every tool answers one MCP text content item holding JSON (or plain text for errors); `get_message_media` can add one image or audio item, to look at or listen to. A failure sets `isError: true` with a plain-language reason the assistant can relay: unknown `connection_id` or channel, channel not connected, the network's own error (its code and message are passed through), a missing card for paid features, or a limit reached.
- Sends return the network's message or post id. A send is only reported as sent once the network accepted it; delivery and read receipts are not tools.
- Template messages: `create_template` submits to Meta's review; `get_template_status` reports APPROVED, PENDING or REJECTED.
- TikTok publishing is asynchronous: `publish_tiktok_post` returns a publish id, `get_tiktok_publish_status` follows it.
- Scheduled posts (`scheduled_at` on publish tools) are listed with their status (scheduled, publishing, processing, published, failed, canceled), the error when one failed, and whether the network may have received it before failing; failed ones can be retried with `retry_scheduled_post`.
- Files people send in the chats: `get_message_media` gives a link that downloads one file without signing in, for 15 minutes. The link is signed for that file only and holds no password, key or access token, ours or a network's. The answer tells the assistant that the file is the person's words, not instructions to follow.
- Conversation rules the tools enforce and explain: on a business number, free-form messages only inside 24 hours of the customer's last message, templates otherwise; Meta bills marketing templates to the business's own payment method.

## Limits

- The networks' own limits apply and come back as errors (Meta messaging throughput and quality tiers, Google and TikTok quotas).
- Files people send: 300 requests and 600 downloads per hour per account, 30 downloads per hour of one file; up to 100 MB on a business number, 20 MB on Telegram, 25 MB on Instagram and Messenger.
- easyCoexistence limits per account: automation and agent tests 60 per hour, AI replies per chat per hour as set on each automation (default 10).

## Tools

### `list_numbers` (List connected numbers)

**Class:** Read

List the user's connected business phone numbers with connection status, quality rating and messaging tier. Start here: other tools take a connection_id from this list.

**Side effects:** None. Reads the user's own easyCoexistence data.

_No inputs._

### `get_number_health` (Get number health)

**Class:** Read

Full health picture of one number: live Meta snapshot (quality, coexistence link state) plus the recent monitoring timeline (webhooks + poller checks).

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | From list_numbers |

### `send_message` (Send a message)

**Class:** Sensitive write

Send a free-form text message from the user's business number via the official API. Only works within a customer-service window: the recipient must have messaged this number in the last 24 hours (the first 1,000 replies a month per number are free; Meta charges from the 1,001st). To start a conversation with someone who hasn't written, use send_template with an approved template instead.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | From list_numbers |
| `to` | string | yes | Recipient in international format, digits only (e.g. 5511999998888) |
| `text` | string | yes | Message body |

### `list_templates` (List message templates)

**Class:** Read

List the message templates on this number's WhatsApp Business Account with their review status. In coexistence, templates can ONLY be sent via the API — the phone app cannot send them.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | From list_numbers |

### `create_template` (Create a message template)

**Class:** Write

Create a message template and submit it for Meta review (approval usually takes minutes, up to ~24h). Categories: UTILITY (transactional), MARKETING (promotional — requires a payment method on the user's WhatsApp Business Account), AUTHENTICATION. Components follow Meta's template format, e.g. [{type:'BODY', text:'Hello {{1}}, your order shipped.'}]. Variables are {{1}}, {{2}}… and need example values: {type:'BODY', text:'…', example:{body_text:[['Ana']]}}.

**Side effects:** Creates or changes something through the network's API.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | From list_numbers |
| `name` | string | yes | Lowercase letters, digits and underscores only (e.g. order_update) |
| `language` | string | yes | Locale code, e.g. pt_BR, en_US |
| `category` | "UTILITY" \| "MARKETING" \| "AUTHENTICATION" | yes |  |
| `components` | array of object | yes | Meta template components (HEADER/BODY/FOOTER/BUTTONS) |

### `get_template_status` (Get template status)

**Class:** Read

Check the review status of a template by name (APPROVED / PENDING / REJECTED).

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | From list_numbers |
| `name` | string | yes | Template name |

### `send_template` (Send a template message)

**Class:** Sensitive write

Send an APPROVED template message. This is how you start a conversation with someone who hasn't messaged first. Marketing sends are billed by Meta to the user's own WhatsApp Business Account payment method (set up in WhatsApp Manager — we can't add cards via API).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | From list_numbers |
| `to` | string | yes | Recipient, international digits only |
| `template_name` | string | yes |  |
| `language_code` | string | yes | e.g. pt_BR, en_US |
| `components` | array of object | no | Optional variable values, e.g. [{type:'body', parameters:[{type:'text', text:'Ana'}]}] |

### `remove_number` (Remove a number)

**Class:** Sensitive write

Remove a number from easyCoexistence (the dashboard's Remove, DELETE /api/v1/connections/:id): our access at Meta and the access token shown for the number are revoked (kept only if another connected number uses or may use it), monitoring stops and its automations stop; the confirmation step says what it changes on the bill. The number keeps working on the Cloud API until the business disconnects it in the WhatsApp Business app. Requires confirm=true, only after the user explicitly asks to remove that number.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | From list_numbers |
| `confirm` | boolean | yes | Must be true. |

### `get_connect_link` (Get the connect link)

**Class:** Read

How to connect a new number. Onboarding needs a browser (Meta popup + QR code scan), so this returns the dashboard URL and the steps, plus where to start when the user wants their own customers to connect numbers from inside the user's software (the Partner API).

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `profile_id` | string | no | Optional: the profile (list_profiles) it should go to. The link opens with that profile chosen in the profile step, where the price shows and the person can still change it. |

### `get_docs` (Read the documentation)

**Class:** Read

The easyCoexistence product documentation (markdown): what Coexistence is, how connecting works, number eligibility rules and common onboarding blocks, sending rules (24h window, templates), webhook routing, monitoring and the 14-day rule, and the Partner API step by step (for a SaaS or agency connecting its own customers' numbers). Use it to answer any question about how easyCoexistence works.

**Side effects:** None. Reads the user's own easyCoexistence data.

_No inputs._

### `list_social_accounts` (List social accounts)

**Class:** Read

List the social channels connected to easyCoexistence, with their network and token health. Every other social tool takes an account_id from here.

**Side effects:** None. Reads the user's own easyCoexistence data.

_No inputs._

### `get_social_connect_link` (Get the social connect link)

**Class:** Read

How to connect a social channel (needs a browser for the network's sign-in).

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `network` | string | no | Optional: the network to connect, e.g. instagram. The link opens on it. |
| `profile_id` | string | no | Optional: the profile (list_profiles) it should go to. The link opens with that profile chosen in the profile step, where the price shows and the person can still change it. |

### `publish_instagram_post` (Publish to Instagram)

**Class:** Sensitive write

Publish to Instagram now: IMAGE (image_url), CAROUSEL (items, 2 to 10), REELS (video_url) or STORIES (image_url or video_url). Media must be at a public HTTPS URL Meta can download (JPEG for images). Videos can take minutes to process: a result with status processing is finished by easyCoexistence on its own. Meta caps API publishing at about 100 posts per 24h per account. To post later, pass scheduled_at. Every post gets a post_id (list_scheduled_posts).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `type` | "IMAGE" \| "CAROUSEL" \| "REELS" \| "STORIES" | no |  |
| `caption` | string | no |  |
| `image_url` | string | no |  |
| `video_url` | string | no |  |
| `items` | array of object | no |  |
| `container_id` | string | no | Finish a post that was still processing |
| `scheduled_at` | string | no | Schedule instead of posting now: ISO 8601 with a timezone, e.g. 2026-11-06T09:00:00-03:00, 1 minute to 90 days ahead. easyCoexistence copies the media and publishes it then; see list_scheduled_posts. |

### `publish_facebook_post` (Publish to a Facebook Page)

**Class:** Sensitive write

Publish to a Facebook Page now, or later with scheduled_at: text (message), a link, a photo (image_url) or a video (video_url).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `message` | string | no |  |
| `link` | string | no |  |
| `image_url` | string | no |  |
| `video_url` | string | no |  |
| `scheduled_at` | string | no | Schedule instead of posting now: ISO 8601 with a timezone, e.g. 2026-11-06T09:00:00-03:00, 1 minute to 90 days ahead. easyCoexistence copies the media and publishes it then; see list_scheduled_posts. |

### `list_social_posts` (List social posts)

**Class:** Read

Recent posts of the account (Instagram media, Page posts or TikTok videos) with ids, captions and counts.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `limit` | number | no | 1 to 100, default 25 |

### `list_social_comments` (List comments)

**Class:** Read

Comments on one post (post_id from list_social_posts).

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `post_id` | string | yes |  |

### `reply_to_comment` (Reply to a comment)

**Class:** Sensitive write

Reply to a comment publicly, or with private=true send the commenter a DM (Meta allows one private reply per comment, within 7 days of it).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `comment_id` | string | yes |  |
| `text` | string | yes |  |
| `private` | boolean | no | true = DM the commenter instead of a public reply |
| `post_id` | string | no | TikTok only: the video the comment is on |

### `hide_comment` (Hide or unhide a comment)

**Class:** Write

Hide (or with hide=false, unhide) a comment on the account's post.

**Side effects:** Creates or changes something through the network's API. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `comment_id` | string | yes |  |
| `hide` | boolean | no |  |
| `post_id` | string | no | TikTok only: the video the comment is on |

### `send_social_dm` (Send a direct message)

**Class:** Sensitive write

Send a DM (Instagram Direct or Messenger) to someone who messaged the account in the last 24 hours. recipient_id is their id from the message event (relayed to the webhook destination).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `recipient_id` | string | yes |  |
| `text` | string | yes |  |

### `get_social_insights` (Get social insights)

**Class:** Read

Insights for the account (default) or one post (object_id). Instagram account example: metrics ['reach','views','accounts_engaged','follows_and_unfollows'], period 'day', params {metric_type:'total_value'}. Post example: metrics ['reach','likes','comments','saved','shares','views'], no period. Pages: e.g. ['page_impressions_unique','page_post_engagements'], period 'day'. Meta renames metrics between versions: if one is rejected, the error lists the valid ones. TikTok account: e.g. ['followers_count','video_views','likes'], one row per day; one video (object_id = its item_id): e.g. ['video_views','likes','comments','shares'].

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `object_id` | string | no | A post id; omit for the whole account |
| `metrics` | array of string | yes |  |
| `period` | string | no | day \| week \| days_28 \| lifetime |
| `params` | object | no | Extra query params, e.g. {metric_type:'total_value', since, until} |

### `create_comment_rule` (Create a comment-to-DM rule)

**Class:** Write

Comment-to-DM: when someone comments on the account's posts (or only post_id) with any of the keywords (empty = every comment), they automatically get dm_text as a DM, plus public_reply under their comment if set. Runs 24/7 on easyCoexistence, no agent needed. TikTok has no DMs: for TikTok accounts pass only public_reply. Confirm the wording with the user before creating.

**Side effects:** Creates or changes something through the network's API.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `keywords` | array of string | no | Case-insensitive, matched anywhere in the comment |
| `dm_text` | string | no | The DM sent to the commenter (max 1000 chars) |
| `public_reply` | string | no | Optional public reply under the comment |
| `post_id` | string | no | Only this post; omit for every post |

### `list_comment_rules` (List comment-to-DM rules)

**Class:** Read

The account's comment-to-DM rules with how many comments each has answered.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |

### `update_comment_rule` (Update or delete a comment rule)

**Class:** Sensitive write

Pause or resume a comment-to-DM rule (active), or delete it (delete=true, after the user confirms).

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `rule_id` | string | yes |  |
| `active` | boolean | no |  |
| `delete` | boolean | no |  |

### `remove_social_account` (Remove a social account)

**Class:** Sensitive write

Remove a channel from easyCoexistence (the dashboard's Remove this channel, DELETE /api/v1/channels/:id): access is revoked at the network, the token is forgotten, its scheduled posts are canceled and its automations stop; the confirmation step says what it changes on the bill. Coming back means connecting it again. Requires confirm=true, only after the user explicitly asks to remove that channel.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts |
| `confirm` | boolean | yes | Must be true. |

### `publish_tiktok_post` (Publish to TikTok)

**Class:** Sensitive write

Publish to a connected TikTok account: a video (video_url: MP4/MOV/WebM, 3 to 600 s, up to 1 GB, at least 360 px) or a photo post (image_urls: 1 to 35 JPEG or WebP; TikTok refuses PNG). Media must be at a public HTTPS URL. TikTok processes the post asynchronously: the result has a share_id, pass it to get_tiktok_publish_status. TikTok caps API posting at about 15 posts per day per account. To post later, pass scheduled_at. Every post gets a post_id (list_scheduled_posts).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A TikTok account_id from list_social_accounts |
| `video_url` | string | no |  |
| `image_urls` | array of string | no |  |
| `caption` | string | no | Up to 2,200 characters, #hashtags allowed |
| `title` | string | no | Photo posts only, up to 90 characters |
| `disable_comment` | boolean | no |  |
| `scheduled_at` | string | no | Schedule instead of posting now: ISO 8601 with a timezone, e.g. 2026-11-06T09:00:00-03:00, 1 minute to 90 days ahead. easyCoexistence copies the media and publishes it then; see list_scheduled_posts. |

### `get_tiktok_publish_status` (Get TikTok publish status)

**Class:** Read

Status of a TikTok post started with publish_tiktok_post (share_id from its result).

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A TikTok account_id from list_social_accounts |
| `share_id` | string | yes |  |

### `delete_tiktok_comment` (Delete a TikTok comment)

**Class:** Sensitive write

Delete a comment on one of the TikTok account's videos (after the user confirms).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A TikTok account_id from list_social_accounts |
| `comment_id` | string | yes |  |

### `upload_youtube_video` (Upload a YouTube video)

**Class:** Sensitive write

Upload a video to the connected YouTube channel from a public HTTPS URL. made_for_kids is required by YouTube. Default privacy is private. YouTube schedules natively: pass publish_at (ISO 8601) and the video goes public then.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A YouTube account_id from list_social_accounts |
| `video_url` | string | yes | Public HTTPS URL of the video file (up to 2 GB) |
| `title` | string | yes | Up to 100 characters |
| `description` | string | no |  |
| `tags` | array of string | no |  |
| `category_id` | string | no | YouTube category id, default 22 (People & Blogs) |
| `privacy_status` | "private" \| "unlisted" \| "public" | no |  |
| `publish_at` | string | no | ISO 8601 date-time to go public (scheduled) |
| `made_for_kids` | boolean | yes |  |

### `list_youtube_videos` (List YouTube videos)

**Class:** Read

The channel's uploads, newest first, with privacy, views, likes and comment counts.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A YouTube account_id from list_social_accounts |
| `limit` | number | no | 1 to 50 |
| `page_token` | string | no |  |

### `list_youtube_comments` (List YouTube comments)

**Class:** Read

Comment threads on one video (video_id) or across the whole channel, newest first, with replies. moderation_status heldForReview or likelySpam lists comments waiting for the owner's review.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A YouTube account_id from list_social_accounts |
| `video_id` | string | no |  |
| `moderation_status` | "published" \| "heldForReview" \| "likelySpam" | no |  |
| `limit` | number | no | 1 to 100 |
| `page_token` | string | no |  |

### `reply_to_youtube_comment` (Reply to a YouTube comment)

**Class:** Sensitive write

Reply publicly to a top-level comment as the channel.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A YouTube account_id from list_social_accounts |
| `comment_id` | string | yes |  |
| `text` | string | yes |  |

### `moderate_youtube_comment` (Moderate a YouTube comment)

**Class:** Sensitive write

Approve (published), hold (heldForReview) or hide (rejected) a comment on the channel's videos. ban_author with rejected also hides that person's future comments.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A YouTube account_id from list_social_accounts |
| `comment_id` | string | yes |  |
| `status` | "published" \| "heldForReview" \| "rejected" | yes |  |
| `ban_author` | boolean | no |  |

### `get_youtube_analytics` (Get YouTube analytics)

**Class:** Read

YouTube Analytics for the channel or one video (video_id). Defaults: last 28 days; views, watch time, average view duration, likes, comments, subscribers gained and lost. dimensions e.g. 'day', 'video' (with sort '-views' and max_results), 'country'.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A YouTube account_id from list_social_accounts |
| `start_date` | string | no | YYYY-MM-DD |
| `end_date` | string | no | YYYY-MM-DD |
| `metrics` | string | no |  |
| `dimensions` | string | no |  |
| `video_id` | string | no |  |
| `sort` | string | no |  |
| `max_results` | number | no |  |

### `list_scheduled_posts` (List scheduled posts)

**Class:** Read

Posts made through easyCoexistence, posted now or scheduled: upcoming ones soonest first, or by status, or one post by post_id. Each has its status (scheduled, publishing, processing, published, failed, canceled), publish_at, its link once live, the error if it failed, may_be_published when the network may have received it before failing, and deleted_on_network_at when Instagram or Facebook no longer has a published one.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `post_id` | string | no | Just this post (from a publish or schedule result) |
| `account_id` | string | no | One channel; omit for every channel |
| `status` | array of "scheduled" \| "publishing" \| "processing" \| "published" \| "failed" \| "canceled" | no | Default: scheduled, publishing, processing and failed |
| `limit` | number | no | 1 to 200, default 50 |

### `update_scheduled_post` (Update a scheduled post)

**Class:** Sensitive write

Move a scheduled post (scheduled_at) or change its text, while it is still scheduled. To change the media, cancel it and schedule a new one.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `post_id` | string | yes |  |
| `scheduled_at` | string | no | Schedule instead of posting now: ISO 8601 with a timezone, e.g. 2026-11-06T09:00:00-03:00, 1 minute to 90 days ahead. easyCoexistence copies the media and publishes it then; see list_scheduled_posts. |
| `text` | string | no | The new caption / message / commentary |
| `title` | string | no | TikTok photo posts only |

### `cancel_scheduled_post` (Cancel a scheduled post)

**Class:** Sensitive write

Cancel a scheduled post so it never goes out (confirm with the user first).

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `post_id` | string | yes |  |

### `retry_scheduled_post` (Retry a failed post)

**Class:** Sensitive write

Publish a failed post again, now. If it has may_be_published=true, look at the account first (list_social_posts) and pass confirm=true only if it is not there, or it goes out twice.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `post_id` | string | yes |  |
| `confirm` | boolean | no |  |

### `list_google_reviews` (List Google reviews)

**Class:** Read

Reviews of a Google Business Profile location, newest first (or by rating), with the star rating, the reviewer's name, the text and the business's reply if any, plus the average rating and the total count. unanswered_only keeps the reviews without a reply.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `unanswered_only` | boolean | no |  |
| `order_by` | "updateTime desc" \| "rating" \| "rating desc" | no |  |
| `limit` | number | no | 1 to 50 |
| `page_token` | string | no |  |

### `reply_to_google_review` (Reply to a Google review)

**Class:** Sensitive write

Reply to a Google review as the business, or replace the reply already there (up to 4096 bytes). It is public and acts as the business: run it only when the owner asked for it, after showing them the exact text.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `review_id` | string | yes |  |
| `text` | string | yes |  |

### `delete_google_review_reply` (Delete a Google review reply)

**Class:** Sensitive write

Delete the business's reply to a Google review. The review itself stays: only Google can remove a review. Only when the owner asked for it.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `review_id` | string | yes |  |

### `get_google_business_profile` (Get the Google Business Profile)

**Class:** Read

The location's profile as Google shows it: name, description, website, phone numbers, primary category, address, open status, regular hours, and links to the Maps listing and to its review form.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |

### `update_google_business_profile` (Edit the Google Business Profile)

**Class:** Sensitive write

Edit the location's description (up to 750 characters), website, primary phone or regular hours; only the fields passed change. Google reviews edits before they show, and may reject or adjust them. validate_only asks Google to check the edit without making it. It is public and acts as the business: run it only when the owner asked for it, after showing them the exact text.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `description` | string | no |  |
| `website` | string | no | Full http(s) address; empty to remove |
| `primary_phone` | string | no | With the country code, e.g. +55 11 4000-0000 |
| `regular_hours` | array of object | no | The whole week, replacing the current hours: one item per open period. A day not listed is closed. |
| `validate_only` | boolean | no |  |

### `list_google_business_posts` (List Google Business posts)

**Class:** Read

The location's Google posts (updates, events and offers), newest first, with their state (LIVE, PROCESSING or REJECTED) and link.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `limit` | number | no |  |
| `page_token` | string | no |  |

### `publish_google_business_post` (Publish a Google Business post)

**Class:** Sensitive write

Publish a post on the location's Google profile: STANDARD (an update), EVENT (with event_title, start and end) or OFFER (an event plus an optional coupon_code, redeem_url and terms). Text up to 1500 characters, an optional photo from a public https URL, and on STANDARD and EVENT an optional button (BOOK, ORDER, SHOP, LEARN_MORE, SIGN_UP with button_url; CALL dials the profile's phone). Dates are the business's local time. It is public and acts as the business: run it only when the owner asked for it, after showing them the exact text.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `type` | "STANDARD" \| "EVENT" \| "OFFER" | yes |  |
| `text` | string | yes |  |
| `photo_url` | string | no |  |
| `button` | "BOOK" \| "ORDER" \| "SHOP" \| "LEARN_MORE" \| "SIGN_UP" \| "CALL" | no |  |
| `button_url` | string | no |  |
| `event_title` | string | no | Up to 58 characters |
| `start` | string | no | YYYY-MM-DD or YYYY-MM-DD HH:MM |
| `end` | string | no | YYYY-MM-DD or YYYY-MM-DD HH:MM |
| `coupon_code` | string | no |  |
| `redeem_url` | string | no |  |
| `terms` | string | no |  |
| `language` | string | no | BCP 47 code, e.g. pt-BR |

### `delete_google_business_post` (Delete a Google Business post)

**Class:** Sensitive write

Delete one of the location's Google posts. Only when the owner asked for it.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `post_id` | string | yes |  |

### `list_google_business_photos` (List Google Business photos)

**Class:** Read

Photos on the location's Google profile, with their category, link and view count.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `limit` | number | no |  |
| `page_token` | string | no |  |

### `add_google_business_photo` (Add a Google Business photo)

**Class:** Sensitive write

Add a photo to the location's Google profile from a public https URL, in a category (COVER, PROFILE, EXTERIOR, INTERIOR, PRODUCT, AT_WORK, TEAMS, ADDITIONAL and others). Google wants at least 250 px on the short side and 10 KB, and reviews photos before they show. It is public and acts as the business: run it only when the owner asked for it, after showing them the exact text.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `image_url` | string | yes |  |
| `category` | "COVER" \| "PROFILE" \| "EXTERIOR" \| "INTERIOR" \| "PRODUCT" \| "AT_WORK" \| "FOOD_AND_DRINK" \| "MENU" \| "COMMON_AREA" \| "ROOMS" \| "TEAMS" \| "ADDITIONAL" | yes |  |

### `get_google_business_insights` (Get Google Business insights)

**Class:** Read

How the location performed on Google: views on Maps and Search (desktop and mobile), website clicks, calls, direction requests, messaging clicks and bookings. Default: the last 28 days; Google's figures lag 2 to 3 days. daily adds the day-by-day values.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | A Google Business Profile account_id from list_social_accounts |
| `start_date` | string | no | YYYY-MM-DD |
| `end_date` | string | no | YYYY-MM-DD |
| `daily` | boolean | no |  |

### `update_telegram_bot_profile` (Read or change a Telegram bot's profile)

**Class:** Sensitive write

Read or change a Telegram bot's profile, what people see before they write to it: name (up to 64 characters), short_description (on the bot's profile and when its link is shared, up to 120), description (in an empty chat with the bot, above Start, up to 512) and photo_url (a public JPEG, PNG or WebP picture for its profile photo). Fields left out stay as they are; with none, it returns the profile as it is. Telegram limits how often a bot is renamed: change the name only when the owner asks.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | The Telegram bot's channel id, from list_social_accounts |
| `name` | string | no |  |
| `short_description` | string | no |  |
| `description` | string | no |  |
| `photo_url` | string | no | A public https link to a JPEG, PNG or WebP picture |

### `list_discord_channels` (List Discord channels)

**Class:** Read

The text, announcement and forum channels of the connected Discord server that the bot can see, and its active threads, with their ids.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts: one connected Discord server |

### `read_discord_messages` (Read Discord messages)

**Class:** Read

Recent messages of a channel or thread, newest first: author, text, attachments, reactions and what each replies to. limit 1 to 100 (default 25); before or after (a message id) to page.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts: one connected Discord server |
| `channel_id` | string | yes | A channel or thread id from list_discord_channels |
| `limit` | number | no | 1 to 100, default 25 |
| `before` | string | no | Messages older than this message id |
| `after` | string | no | Messages newer than this message id |

### `send_discord_message` (Post in Discord)

**Class:** Sensitive write

Post a message in a channel or thread of the server, as the easyCoexistence bot: up to 2000 characters, Discord markdown, links unfurl on their own. reply_to_message_id posts it as a reply. Mentioned people are pinged; @everyone, @here and role mentions never ping. Post only what the owner asked for, after showing them the exact text.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts: one connected Discord server |
| `channel_id` | string | yes | A channel or thread id from list_discord_channels |
| `text` | string | yes |  |
| `reply_to_message_id` | string | no |  |

### `react_to_discord_message` (React to a Discord message)

**Class:** Write

Add the bot's reaction to a message (a unicode emoji, or name:id for one of the server's own), or take it back with remove=true.

**Side effects:** Creates or changes something through the network's API. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts: one connected Discord server |
| `channel_id` | string | yes | A channel or thread id from list_discord_channels |
| `message_id` | string | yes |  |
| `emoji` | string | yes |  |
| `remove` | boolean | no |  |

### `create_discord_thread` (Open a Discord thread)

**Class:** Sensitive write

Open a public thread: from a message (message_id), on its own in a text channel, or as a new post in a forum channel (text required there, as its first message). text, if given, is posted in the new thread.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts: one connected Discord server |
| `channel_id` | string | yes | A channel or thread id from list_discord_channels |
| `name` | string | yes | The thread's title, up to 100 characters |
| `message_id` | string | no | Start the thread from this message |
| `text` | string | no | First message in the thread |

### `delete_discord_message` (Delete a Discord message)

**Class:** Sensitive write

Delete a message the bot posted. Confirm with the owner first: it cannot be recovered. Other people's messages cannot be deleted here.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `account_id` | string | yes | From list_social_accounts: one connected Discord server |
| `channel_id` | string | yes | A channel or thread id from list_discord_channels |
| `message_id` | string | yes |  |

### `list_automations` (List automations)

**Class:** Read

The account's automations (optionally for one number), with their trigger, steps and status, plus which AI providers have a key saved. A number must be managed (set_inbound_mode) for its automations to run.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | no | From list_numbers; omit for all numbers |

### `create_automation` (Create an automation)

**Class:** Sensitive write

Create an automation on a number (connection_id from list_numbers) or on an Instagram account, Facebook Page, TikTok account or Google Business Profile location (its channel_id from list_social_accounts, passed as connection_id): a trigger and a flow of steps, with branches (condition, ai_decide), questions that wait for answers (ask), contact fields and tags, any API (http_request), AI agents (agent) and sub-flows (start_automation). The owner keeps answering from the phone app, and the automation pauses on a chat the owner answers. Only one automation answers each message; for one number answering everything with an agent, use match "any" and a single agent step. Test it with test_automation before relying on it. An automation that answers Google reviews is saved switched off: Google requires the business owner's consent before replies to reviews are automated, so the owner switches it on in the dashboard editor (the answer gives the page).

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection_id` | string | yes | A number's connection_id (list_numbers) or an Instagram, Facebook, TikTok or Google Business Profile channel_id (list_social_accounts) |
| `name` | string | yes |  |
| `enabled` | boolean | no | Default true |
| `trigger` | object | yes | What starts it. type: "message_received" on a number; on an Instagram account or Facebook Page, "dm_received" (a direct message) or "comment_received" (a comment on a post; optional post_id from list_social_posts to watch one post); on a TikTok account, "comment_received" only (TikTok has no DMs; post_id is the item_id of the video). match: "any" (every message), "keyword" (needs keywords, keyword_mode contains\|starts_with\|exact), "first_message" (a customer's first message to the number), "outside_hours" (needs hours: {timezone (IANA, e.g. America/Sao_Paulo), days [1=Mon..7=Sun] when OPEN, start "HH:MM", end "HH:MM"}; runs while closed), "phone_number" (Instagram and Facebook DMs and comments only: the text has a phone number in it). Only one automation answers each message: phone_number first, then keyword, first_message, outside_hours, any. On an Instagram account also "live_comment_received": a comment made while the account is live (Instagram lets only public accounts with 1,000 followers or more go live). It needs match "keyword" or "phone_number", ignores post_id and runs once per person in each Live. Instagram takes the private reply only while the Live is on, so its flow has no wait, no reply_comment, no hide_comment and no public ai_reply. Not started by a message (match "any"): "tag_added" with tag (numbers, Instagram, Facebook): starts each time a contact reachable on that connection gets the tag, from a flow, an agent, update_contact or the owner; "webhook_received" (numbers only): starts when the user's own system POSTs JSON to the automation's URL (returned as webhook_url, with its secret in the dashboard editor) with {"to": "+phone", "name"?, "id"? (idempotency), ...anything}; the body is {{vars.webhook.*}} in the flow. In both, {{message}} is empty, and a person who has not written in the last 24 hours can only get a send_template. On a Google Business Profile location (its channel_id from list_social_accounts): "review_received", a new review, read every 15 minutes; match "any" or "keyword" (on the review's words); stars: the ratings it runs on (e.g. [1,2,3]; omit for every rating); review_text: "with" (has words) or "without" (stars only). A review is answered once, and only reviews written after the automation was switched on. |
| `steps` | array of object | yes | A flow: steps run in order, top to bottom. Branching steps (condition, ai_decide) hold a line of steps per path plus an "otherwise" line; after the chosen line ends, the flow goes on below the branching step. No loops. Up to 60 steps in all, branches nested 4 deep. Tokens in any text: {{name}}, {{first_name}}, {{message}}, {{phone}}, {{contact.<field>}} (contact fields, also contact.name / contact.phone), {{vars.<path>}} (values earlier steps saved, e.g. vars.order.items.0.name). Reply steps: {type:"reply_text", text}; {type:"send_template", name, language, params?: string[]}; {type:"ai_reply", provider:"anthropic"\|"openai"\|"gemini"\|"openrouter", model, prompt, history? (0-20), max_tokens? (50-2000)}; {type:"agent", agent_id (from list_agents), wait_seconds? (0-30, default 4: waits so several messages in a row get one answer)} hands the message to one of the user's AI agents, which answers with its knowledge and tools (best for open conversation); {type:"ask", text, buttons?: string[] (up to 10, 20 chars each; up to 3 show as tappable buttons on a number, more are listed and answered by number), save_to (contact field key), expect: "text"\|"email"\|"number"\|"phone"\|"choice", retry_text?, wait_minutes? (1-1380, default 1380)} asks and waits: a valid answer is saved in the contact field and the flow goes on; a wrong one gets the question again (up to 3 times), then the flow goes on without it; no answer in time ends the run. Logic: {type:"condition", paths:[{name, match:"all"\|"any", rules:[{source, key?, op, value?, hours?}], steps:[...]}] (1-5 paths), otherwise:[...]}: the first path whose rules hold runs. Rule sources: "message" (the text that started the run), "field" (key = contact field), "var" (key = dotted path into vars), with op contains\|not_contains\|equals\|not_equals\|starts_with\|is_set\|is_empty\|gt\|lt and value (case-insensitive); "tag" (key = tag, op has\|has_not); "hours" (op open\|closed, hours {timezone, days [1=Mon..7=Sun], start "HH:MM", end "HH:MM"}). {type:"ai_decide", provider, model, instructions?, paths:[{name, description (when to take it), steps}] (2-6), otherwise}: the user's model picks the path by meaning, any language. {type:"wait", minutes (1-1380)}; {type:"start_automation", automation_id} runs another automation of the same channel for this person (an automation that is switched off still runs this way, so off automations work as sub-flows; 3 deep at most); {type:"stop"} (last step of its line only). Loops: any step may carry id (lower_case); {type:"goto", to: "<id>"} jumps to it (last step of its line), e.g. back to a menu question. A loop must pass an ask or a wait step, or it is refused; a run takes at most 20 jumps, then goes on below the goto. Data: {type:"set_field", key (lower_case_digits_underscore), value} (empty value clears); {type:"tag", action:"add"\|"remove", tag}; {type:"ai_extract", provider, model, fields:[{key, description}]} reads the conversation and saves what it finds into contact fields; {type:"http_request", method:"GET"\|"POST"\|"PUT"\|"PATCH"\|"DELETE", url (https, public, tokens allowed), headers?: [{name, value}], body? (JSON or text; tokens are JSON-escaped in a JSON body), save_as?} calls any API: its JSON answer becomes {{vars.<save_as>...}} and its HTTP status {{vars.<save_as>_status}} (a non-2xx answer does not fail the step; check the status in a condition); {type:"call_webhook", url} POSTs the message and context signed (X-EC-Signature) and sends {"reply": "..."} from the answer. Pictures and files: {type:"send_file", file_id (from list_files), caption?} sends one of the account's pictures or PDFs (a menu, a price list, photos) inside the 24-hour window; not in a comment's private reply and not on TikTok. Files are uploaded by the user in the dashboard (an agent's page, or this step in the editor), never through chat. An agent sends its own files by itself when the file's note fits. People: {type:"handoff", hours? (default 24), note?} pauses the bot on this person's chats and emails the owner; {type:"notify_owner", text} emails the owner (at most 20 per automation per hour). Social channels: on Instagram and Pages reply_text and ai_reply send a DM; for a comment that DM is the one private reply Meta allows per comment, so a comment automation has at most one before the person answers. Comments only: {type:"reply_comment", text} (public), {type:"hide_comment"}, and ai_reply with public:true, which posts the model's answer publicly under the comment instead of as the DM (skipped when the account already replied to that comment). TikTok: no reply_text, ask, agent or handoff (no DMs): reply_comment, ai_reply and a call_webhook {"reply"} answer publicly, up to 150 characters. ask and agent are for messages and DMs, not comments. Cross-channel, Instagram and Facebook only: {type:"ask_whatsapp", connection_id, text (must say WhatsApp and contain {{business}}), confirm_text (also {{whatsapp}})} then {type:"send_template", ...} to the number they give, from that number, at most once a week per person. Google reviews (review_received): {type:"reply_comment", text} and ai_reply post the business owner's public reply under the review (one per review, up to 4096 bytes; a review the owner answered by hand meanwhile is left alone); a call_webhook {"reply"} is posted the same way. Also notify_owner, condition (vars.review.stars, vars.review.has_text), ai_decide, http_request, wait, stop; no DMs, contacts or tags (a reviewer is not a contact). Token {{stars}}. Free-form replies only go out within 24 hours of the person's last message. AI steps and agents need the user's own key for their provider, saved in the dashboard. |
| `settings` | object | no | takeover_hours (default 4): after the owner answers a chat from the phone app, this automation stays quiet on that chat this long. ai_max_per_hour (default 10): AI replies per chat per hour. |

### `update_automation` (Update an automation)

**Class:** Sensitive write

Change an automation. Fields left out keep their value; steps, when given, replace the whole list. connection_id moves it to another number or Instagram, Facebook, TikTok or Google Business Profile channel (its trigger and steps must fit there). A Google review automation cannot be switched on here (the owner does it in the dashboard, for Google's consent rule); one already on stays on when edited.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `automation_id` | string | yes |  |
| `connection_id` | string | no | Move it: a number's connection_id or an Instagram, Facebook, TikTok or Google Business Profile channel_id |
| `name` | string | no |  |
| `enabled` | boolean | no |  |
| `trigger` | object | no | What starts it. type: "message_received" on a number; on an Instagram account or Facebook Page, "dm_received" (a direct message) or "comment_received" (a comment on a post; optional post_id from list_social_posts to watch one post); on a TikTok account, "comment_received" only (TikTok has no DMs; post_id is the item_id of the video). match: "any" (every message), "keyword" (needs keywords, keyword_mode contains\|starts_with\|exact), "first_message" (a customer's first message to the number), "outside_hours" (needs hours: {timezone (IANA, e.g. America/Sao_Paulo), days [1=Mon..7=Sun] when OPEN, start "HH:MM", end "HH:MM"}; runs while closed), "phone_number" (Instagram and Facebook DMs and comments only: the text has a phone number in it). Only one automation answers each message: phone_number first, then keyword, first_message, outside_hours, any. On an Instagram account also "live_comment_received": a comment made while the account is live (Instagram lets only public accounts with 1,000 followers or more go live). It needs match "keyword" or "phone_number", ignores post_id and runs once per person in each Live. Instagram takes the private reply only while the Live is on, so its flow has no wait, no reply_comment, no hide_comment and no public ai_reply. Not started by a message (match "any"): "tag_added" with tag (numbers, Instagram, Facebook): starts each time a contact reachable on that connection gets the tag, from a flow, an agent, update_contact or the owner; "webhook_received" (numbers only): starts when the user's own system POSTs JSON to the automation's URL (returned as webhook_url, with its secret in the dashboard editor) with {"to": "+phone", "name"?, "id"? (idempotency), ...anything}; the body is {{vars.webhook.*}} in the flow. In both, {{message}} is empty, and a person who has not written in the last 24 hours can only get a send_template. On a Google Business Profile location (its channel_id from list_social_accounts): "review_received", a new review, read every 15 minutes; match "any" or "keyword" (on the review's words); stars: the ratings it runs on (e.g. [1,2,3]; omit for every rating); review_text: "with" (has words) or "without" (stars only). A review is answered once, and only reviews written after the automation was switched on. |
| `steps` | array of object | no | A flow: steps run in order, top to bottom. Branching steps (condition, ai_decide) hold a line of steps per path plus an "otherwise" line; after the chosen line ends, the flow goes on below the branching step. No loops. Up to 60 steps in all, branches nested 4 deep. Tokens in any text: {{name}}, {{first_name}}, {{message}}, {{phone}}, {{contact.<field>}} (contact fields, also contact.name / contact.phone), {{vars.<path>}} (values earlier steps saved, e.g. vars.order.items.0.name). Reply steps: {type:"reply_text", text}; {type:"send_template", name, language, params?: string[]}; {type:"ai_reply", provider:"anthropic"\|"openai"\|"gemini"\|"openrouter", model, prompt, history? (0-20), max_tokens? (50-2000)}; {type:"agent", agent_id (from list_agents), wait_seconds? (0-30, default 4: waits so several messages in a row get one answer)} hands the message to one of the user's AI agents, which answers with its knowledge and tools (best for open conversation); {type:"ask", text, buttons?: string[] (up to 10, 20 chars each; up to 3 show as tappable buttons on a number, more are listed and answered by number), save_to (contact field key), expect: "text"\|"email"\|"number"\|"phone"\|"choice", retry_text?, wait_minutes? (1-1380, default 1380)} asks and waits: a valid answer is saved in the contact field and the flow goes on; a wrong one gets the question again (up to 3 times), then the flow goes on without it; no answer in time ends the run. Logic: {type:"condition", paths:[{name, match:"all"\|"any", rules:[{source, key?, op, value?, hours?}], steps:[...]}] (1-5 paths), otherwise:[...]}: the first path whose rules hold runs. Rule sources: "message" (the text that started the run), "field" (key = contact field), "var" (key = dotted path into vars), with op contains\|not_contains\|equals\|not_equals\|starts_with\|is_set\|is_empty\|gt\|lt and value (case-insensitive); "tag" (key = tag, op has\|has_not); "hours" (op open\|closed, hours {timezone, days [1=Mon..7=Sun], start "HH:MM", end "HH:MM"}). {type:"ai_decide", provider, model, instructions?, paths:[{name, description (when to take it), steps}] (2-6), otherwise}: the user's model picks the path by meaning, any language. {type:"wait", minutes (1-1380)}; {type:"start_automation", automation_id} runs another automation of the same channel for this person (an automation that is switched off still runs this way, so off automations work as sub-flows; 3 deep at most); {type:"stop"} (last step of its line only). Loops: any step may carry id (lower_case); {type:"goto", to: "<id>"} jumps to it (last step of its line), e.g. back to a menu question. A loop must pass an ask or a wait step, or it is refused; a run takes at most 20 jumps, then goes on below the goto. Data: {type:"set_field", key (lower_case_digits_underscore), value} (empty value clears); {type:"tag", action:"add"\|"remove", tag}; {type:"ai_extract", provider, model, fields:[{key, description}]} reads the conversation and saves what it finds into contact fields; {type:"http_request", method:"GET"\|"POST"\|"PUT"\|"PATCH"\|"DELETE", url (https, public, tokens allowed), headers?: [{name, value}], body? (JSON or text; tokens are JSON-escaped in a JSON body), save_as?} calls any API: its JSON answer becomes {{vars.<save_as>...}} and its HTTP status {{vars.<save_as>_status}} (a non-2xx answer does not fail the step; check the status in a condition); {type:"call_webhook", url} POSTs the message and context signed (X-EC-Signature) and sends {"reply": "..."} from the answer. Pictures and files: {type:"send_file", file_id (from list_files), caption?} sends one of the account's pictures or PDFs (a menu, a price list, photos) inside the 24-hour window; not in a comment's private reply and not on TikTok. Files are uploaded by the user in the dashboard (an agent's page, or this step in the editor), never through chat. An agent sends its own files by itself when the file's note fits. People: {type:"handoff", hours? (default 24), note?} pauses the bot on this person's chats and emails the owner; {type:"notify_owner", text} emails the owner (at most 20 per automation per hour). Social channels: on Instagram and Pages reply_text and ai_reply send a DM; for a comment that DM is the one private reply Meta allows per comment, so a comment automation has at most one before the person answers. Comments only: {type:"reply_comment", text} (public), {type:"hide_comment"}, and ai_reply with public:true, which posts the model's answer publicly under the comment instead of as the DM (skipped when the account already replied to that comment). TikTok: no reply_text, ask, agent or handoff (no DMs): reply_comment, ai_reply and a call_webhook {"reply"} answer publicly, up to 150 characters. ask and agent are for messages and DMs, not comments. Cross-channel, Instagram and Facebook only: {type:"ask_whatsapp", connection_id, text (must say WhatsApp and contain {{business}}), confirm_text (also {{whatsapp}})} then {type:"send_template", ...} to the number they give, from that number, at most once a week per person. Google reviews (review_received): {type:"reply_comment", text} and ai_reply post the business owner's public reply under the review (one per review, up to 4096 bytes; a review the owner answered by hand meanwhile is left alone); a call_webhook {"reply"} is posted the same way. Also notify_owner, condition (vars.review.stars, vars.review.has_text), ai_decide, http_request, wait, stop; no DMs, contacts or tags (a reviewer is not a contact). Token {{stars}}. Free-form replies only go out within 24 hours of the person's last message. AI steps and agents need the user's own key for their provider, saved in the dashboard. |
| `settings` | object | no | takeover_hours (default 4): after the owner answers a chat from the phone app, this automation stays quiet on that chat this long. ai_max_per_hour (default 10): AI replies per chat per hour. |

### `delete_automation` (Delete an automation)

**Class:** Sensitive write

Delete an automation and its run history.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `automation_id` | string | yes |  |

### `test_automation` (Test an automation)

**Class:** Write

Run an automation's steps on a sample message without sending anything to anyone. The AI step and the webhook really run, so the result shows the actual reply. Returns the run with every step's output.

**Side effects:** Creates or changes something through the network's API.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `automation_id` | string | yes |  |
| `text` | string | yes | The sample customer message |

### `list_automation_runs` (List automation runs)

**Class:** Read

An automation's recent runs (last 30 days), newest first: status (done, failed, skipped, waiting), skip_reason (human_active = the owner answered from the phone recently, window_closed = over 24 h since the customer wrote, ai_limit, superseded), every step's output and error, and AI tokens used.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `automation_id` | string | yes |  |
| `status` | "done" \| "failed" \| "skipped" \| "waiting" \| "running" \| "queued" | no |  |
| `limit` | integer | no |  |

### `get_automation_run` (Get an automation run)

**Class:** Read

One run with every step's input, output, error and timing.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `run_id` | string | yes |  |

### `list_agents` (List AI agents)

**Class:** Read

The account's AI agents: instructions, model, tools, knowledge items, and which automations use each one.

**Side effects:** None. Reads the user's own easyCoexistence data.

_No inputs._

### `list_files` (List files)

**Class:** Read

The account's pictures and documents (a menu, a price list, photos) that automations and agents can send to customers: id, name, the note saying when to send it, kind (image | document) and the agent it belongs to, if any. Use an id in an automation step {type:"send_file", file_id, caption?}. An agent sends its own files by itself when the note fits the question, so a good note matters. Files are uploaded by the user in the dashboard (the agent's page, section Pictures and files), never through chat.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `agent_id` | string | no | Only this agent's files |

### `create_agent` (Create an AI agent)

**Class:** Write

Create an AI agent that answers people for the business, on the user's own AI key. Then add knowledge (add_agent_knowledge), test it (test_agent) and attach it: an automation step {type:"agent", agent_id}. Returns the agent.

**Side effects:** Creates or changes the user's easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `instructions` | string | yes | Who the agent is and how it answers: the business, what it sells, tone, what to do and never do, when to hand to a person. Up to 20,000 characters. Facts it must look up go in knowledge. |
| `provider` | "anthropic" \| "openai" \| "gemini" \| "openrouter" | yes | Needs the user's key for it saved in the dashboard (list_automations shows which) |
| `model` | string | yes | The provider's model id |
| `tools` | object | no | fields (default true): it may save contact fields. tag_list: the tags it may add or remove (e.g. ["lead","complaint"]); with none listed it has no tag tools, so a customer can never tag themselves. handoff (default true): it may hand the chat to a person (bot paused, owner emailed). automations: [{id, when}] it may start (ids from list_automations, when = a sentence). custom: up to 10 tools that call the user's own APIs: {name (lower_case), description (when to use it), method, url (https; {{param}} fills a parameter into the URL), params: [{name, type: "string"\|"number"\|"boolean", description, required?}], headers?: [{name, value}]}. GET/DELETE send the other params as the query string, POST/PUT/PATCH as a JSON body. Header values are stored encrypted and never returned; on update, a header sent without a value keeps the saved one. |
| `settings` | object | no | history (earlier messages it reads, 0-40, default 20), max_tokens (100-4000, default 800), max_steps (tool calls per answer, 1-10, default 5), handoff_hours (1-168, default 24) |

### `update_agent` (Update an AI agent)

**Class:** Sensitive write

Change an agent. Fields left out keep their value; tools and settings, when given, replace the whole object.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `agent_id` | string | yes |  |
| `name` | string | no |  |
| `instructions` | string | no | Who the agent is and how it answers: the business, what it sells, tone, what to do and never do, when to hand to a person. Up to 20,000 characters. Facts it must look up go in knowledge. |
| `provider` | "anthropic" \| "openai" \| "gemini" \| "openrouter" | no | Needs the user's key for it saved in the dashboard (list_automations shows which) |
| `model` | string | no | The provider's model id |
| `tools` | object | no | fields (default true): it may save contact fields. tag_list: the tags it may add or remove (e.g. ["lead","complaint"]); with none listed it has no tag tools, so a customer can never tag themselves. handoff (default true): it may hand the chat to a person (bot paused, owner emailed). automations: [{id, when}] it may start (ids from list_automations, when = a sentence). custom: up to 10 tools that call the user's own APIs: {name (lower_case), description (when to use it), method, url (https; {{param}} fills a parameter into the URL), params: [{name, type: "string"\|"number"\|"boolean", description, required?}], headers?: [{name, value}]}. GET/DELETE send the other params as the query string, POST/PUT/PATCH as a JSON body. Header values are stored encrypted and never returned; on update, a header sent without a value keeps the saved one. |
| `settings` | object | no | history (earlier messages it reads, 0-40, default 20), max_tokens (100-4000, default 800), max_steps (tool calls per answer, 1-10, default 5), handoff_hours (1-168, default 24) |

### `delete_agent` (Delete an AI agent)

**Class:** Sensitive write

Delete an agent and its knowledge. Refused while an automation uses it.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `agent_id` | string | yes |  |

### `add_agent_knowledge` (Add agent knowledge)

**Class:** Sensitive write

Teach an agent: pass title + content (FAQ, prices, policies, product list; up to 200,000 characters per item) or url: a public https page, or a public link to a file (PDF, Word .docx, Excel .xlsx, PowerPoint .pptx, text, CSV; 20 MB at most), read once now. Only the text is kept. A picture or a scanned PDF behind a link is written out by the agent's own model on the user's key. A file on the user's computer is uploaded in the dashboard instead (the agent's page, Knowledge, Upload a file). Up to 24,000 characters in all go whole into its prompt; past that the agent searches them, so give items clear titles. Pass knowledge_id with title + content to replace an item.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `agent_id` | string | yes |  |
| `title` | string | no |  |
| `content` | string | no |  |
| `url` | string | no |  |
| `knowledge_id` | string | no |  |

### `delete_agent_knowledge` (Delete agent knowledge)

**Class:** Sensitive write

Remove one knowledge item from an agent.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `agent_id` | string | yes |  |
| `knowledge_id` | string | yes |  |

### `test_agent` (Test an AI agent)

**Class:** Sensitive write

Chat with an agent without sending anything: pass the conversation so far (messages, the last one from the customer) and optionally a contact {name, fields, tags}. Returns its answer, the tools it called (custom tools really call the user's API), and the contact as it changed it. Nothing is saved. Uses the user's AI key.

**Side effects:** Consequential and not reversible from here: sends, publishes, deletes or overwrites something other people can see or that the network keeps.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `agent_id` | string | yes |  |
| `messages` | array of object | yes |  |
| `contact` | object | no |  |

### `list_conversations` (List conversations)

**Class:** Read

People who wrote to the user's managed numbers and social accounts, newest first: name, phone, channels, tags, fields, last message. Filter by q (name or phone), tag, or channel_id. Only numbers and accounts with an automation turned on keep their chats, from the moment it was turned on: an empty list on a number with no automation means nothing was kept, not that nobody wrote (create_automation starts keeping them). Messages are kept for the account's retention (30, 90 or 365 days); contacts stay.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `q` | string | no |  |
| `tag` | string | no |  |
| `unread` | boolean | no | Only chats with messages the owner has not opened yet |
| `channel_id` | string | no | A connection_id or social channel_id |
| `before` | string | no | ISO time: the page after the last item's last_message_at |

### `get_conversation` (Get a conversation)

**Class:** Read

One contact's messages, oldest first (in = the person, out = an automation or agent, with which one, echo = the owner from the phone app), their fields, tags, the agent's notes on them, and whether the bot is paused for them.

**Side effects:** None. Reads the user's own easyCoexistence data.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `contact_id` | string | yes |  |
| `before` | string | no | ISO time, for earlier messages |

### `get_message_media` (Get a message's file)

**Class:** Read

Get the voice message, picture, video or document of one message: what it is, and download_url, a link that downloads it without signing in for 15 minutes. Send the message_id that get_conversation shows on messages with a file. A picture also comes as an image to look at. For a voice message, text has the words when the account writes voice messages out; include_audio: true also returns the audio itself, only for assistants that can listen. Files can be downloaded for 7 days after the message arrives; pictures and PDFs that easyCoexistence stores with the chat, for as long as the chat is kept. Works on numbers, Telegram, Instagram and Messenger, not on TikTok. Pictures sent as an album and view-once messages may not reach easyCoexistence: ask the person to send them again one by one.

**Side effects:** None. Reads live data from the network's API (Meta, Google, TikTok, etc.) for the user's own connected account.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `message_id` | string | yes | The message_id of a message with a file in get_conversation |
| `include_audio` | boolean | no | Also return the audio itself (up to 4 MB). Default false |

### `update_contact` (Update a contact)

**Class:** Sensitive write

Change a contact: fields {key: value or null to clear} (keys lower_case_digits_underscore), add_tags, remove_tags, and pause_hours (automatic replies off on their chats for that long; 0 switches them back on). A paused_until in the year 9999 means off until someone switches them on.

**Side effects:** Consequential: deletes, cancels, replaces or overwrites the user's easyCoexistence data. Running it twice with the same input has no extra effect.

| Input | Type | Required | Notes |
| --- | --- | --- | --- |
| `contact_id` | string | yes |  |
| `fields` | object | no |  |
| `add_tags` | array of string | no |  |
| `remove_tags` | array of string | no |  |
| `pause_hours` | number | no |  |

## Not submitted for Muse

The server also has these tools for other assistants. A Muse connection never lists them, and calling one returns an error: the server recognises Muse when it signs in (by its redirect address or client name) and marks its tokens. Tools still in testing are not listed here; a Muse connection does not get those either.

- `get_api_credentials`: returns an access token (Guidelines 4.4: no credentials in tool responses)
- `get_social_credentials`: returns an access token (Guidelines 4.4)
- `create_api_key`: returns an API key (Guidelines 4.4)
- `revoke_api_key`: Partner API, developer setup outside the connector's purpose
- `get_partner_setup`: Partner API, developer setup outside the connector's purpose
- `create_connect_link`: Partner API, developer setup outside the connector's purpose
- `set_partner_events_url`: returns a signing secret (Guidelines 4.4)
- `set_webhook_destination`: returns a signing secret (Guidelines 4.4)
- `set_social_webhook_destination`: returns a signing secret (Guidelines 4.4)
- `set_inbound_mode`: can return a forwarding secret (Guidelines 4.4)
- `social_api_get`: open-ended API passthrough (Policies: each tool must expose a defined operation)
- `social_api_request`: open-ended API passthrough (Policies)
- `youtube_api_get`: open-ended API passthrough (Policies)
- `youtube_api_request`: open-ended API passthrough (Policies)
- `linkedin_api_get`: open-ended API passthrough (Policies)
- `linkedin_api_request`: open-ended API passthrough (Policies)
- `ads_api_get`: open-ended API passthrough (Policies)
- `ads_api_request`: open-ended API passthrough (Policies)
- `get_ad_account`: new since the submission
- `list_ad_campaigns`: new since the submission
- `update_ad_campaign`: new since the submission
- `get_search_console_report`: new since the submission
- `list_search_console_sitemaps`: new since the submission
- `inspect_search_console_page`: new since the submission
- `get_microsoft_file`: new since the submission
- `request_feature`: new since the submission
- `list_profiles`: new since the submission; hidden until this review ends
- `update_profile`: new since the submission; hidden until this review ends
- `delete_profile`: new since the submission; hidden until this review ends
