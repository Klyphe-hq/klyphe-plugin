# Klyphe connector tools

Every tool the Klyphe connector (`https://mcp.klyphe.com/mcp`) offers, generated from Klyphe's server. Which ones an assistant sees depends on the channels a workspace owner switched on for it in Klyphe, under Settings › Connected assistants:

- **Read** on a channel lets it see that channel's accounts, posts and numbers.
- **Draft** lets it make and change drafts for that channel.

Numbers for Instagram, Facebook, YouTube and WhatsApp are switched on by Klyphe separately. X numbers aren't available.

Contents: [Accounts and the Planner](#accounts-and-the-planner), [Drafts](#drafts), [Things to tag](#things-to-tag), [Scheduling and publishing](#scheduling-and-publishing), [Numbers](#numbers), [WhatsApp](#whatsapp), [Klyphe's card only](#klyphes-card-only).

## Accounts and the Planner

Read what's connected and what's planned.

| Tool | What it does | Effect | Main inputs |
|---|---|---|---|
| `list_accounts` | **List connected accounts.** Lists the brand's connected Instagram accounts, Facebook Pages, YouTube channels and X accounts that this assistant may use, with whether Klyphe can publish to each. | Reads | none |
| `list_posts` | **List posts.** Lists the brand's Klyphe posts: drafts and scheduled ones by default, or the statuses asked for (draft, scheduled, publishing, published, partially_published, failed), newest last. | Reads | `statuses`, `start`, `end`, `cursor` (+1 optional) |
| `get_post` | **Get a post.** One post with every account it goes to: each one's status, why it failed, its link once published, and whether it can still be edited or deleted on its network. | Reads | `post_id` |
| `list_external_posts` | **Posts made outside Klyphe.** Posts the brand published outside Klyphe that the Planner's calendar shows, from and to with an offset, at most 62 days. | Reads | `start`, `end` |
| `best_times` | **Best times to post.** When the brand's Instagram audience is online, by weekday and hour in the workspace's timezone, over the last 30 days; one account or all. | Reads | `account_id` |
| `storage_usage` | **Planner storage.** How much of the workspace's storage its Planner files and knowledge documents use. | Reads | none |

## Drafts

Make and change drafts, with their photos and videos.

| Tool | What it does | Effect | Main inputs |
|---|---|---|---|
| `create_post_draft` | **Create a post draft.** Creates a draft in the brand's Klyphe Planner for the accounts given (ids from list_accounts), with every field the Planner has: caption; photos and videos (media_ids from upload_media_from_url or get_upload_link, in order; a file in this chat can't be … | Changes | `accounts` (+19 optional) |
| `update_post_draft` | **Change a post draft.** Changes a draft in the Planner. | Changes | `post_id`, `version` (+22 optional) |
| `upload_media_from_url` | **Upload a photo or video from a link.** Uploads a photo (JPEG, PNG or WebP) or a video (MP4 or MOV) from a public https link into the brand's Klyphe Planner, checked as the Planner checks uploads. | Changes | `url` (+2 optional) |
| `get_upload_link` | **Get a file upload link.** A single-use link, good for 15 minutes, that takes one photo or video into the brand's Klyphe Planner, with the Planner's checks. | Changes | `post_id` |
| `duplicate_post` | **Duplicate a post.** Makes a new draft from any post: its text and options, its accounts still connected, and a copy of each file Klyphe still keeps. | Changes | `post_id` |
| `delete_post_draft` | **Delete a post draft.** Deletes a draft from the Planner with its files, or a post that failed on every account. | Changes | `post_id` |
| `check_post` | **Check a post.** Says whether a post could go out as it is: the first problem Klyphe finds (for example a YouTube video without a title, a Reel that isn't one video, X text over its limit), and what the person confirms when they schedule or publish it in Klyphe. | Reads | `post_id` |
| `preview_post` | **Preview a post.** Shows how a Klyphe post will look on each of its networks, and gives the link where someone on the team reviews it and taps Schedule or Publish. | Reads | `post_id` |
| `preview_posts` | **Preview several posts.** Shows several Klyphe posts (up to 50) on one card, one at a time as they will look on each network, with what still stops any of them. | Reads | `post_ids` |

## Things to tag

Find what a post can tag or add.

| Tool | What it does | Effect | Main inputs |
|---|---|---|---|
| `search_handles` | **Find Instagram accounts to tag.** Instagram usernames the brand has worked with on one of its Instagram accounts (account_id from list_accounts), for collaborators and tags: those starting with query first. | Reads | `account_id` (+1 optional) |
| `search_products` | **Find Shop products to tag.** Products in the Instagram account's Shop that can be tagged on a post, by name or SKU, with why there are none when there aren't (no approved Shop, no catalog, a missing permission). | Reads | `account_id` (+1 optional) |
| `search_places` | **Find a location.** Places to tag a post at, by name: the Instagram account's own Facebook Page when it has an address, then places the brand's posts were tagged at before. | Reads | `query`, `account_id` |
| `search_instagram_audio` | **Find music for a Reel.** Music or original sounds Instagram lets the account add to a Reel, trending ones without a query. | Reads | `account_id` (+2 optional) |

## Scheduling and publishing

Every one of these only prepares the step, except `confirm_scheduled_posts` and `unschedule_post`. The person confirms on Klyphe's card, or with a yes in the chat for scheduling.

| Tool | What it does | Effect | Main inputs |
|---|---|---|---|
| `prepare_schedule_post` | **Prepare to schedule a post.** Prepares scheduling a draft or moving a scheduled post to a time (ISO with offset), 5 minutes to 75 days ahead. | Prepares a card | `post_id`, `when` |
| `prepare_schedule_posts` | **Prepare to schedule several posts.** Prepares scheduling several drafts at once (up to 50), each at its own time (ISO with offset), 5 minutes to 75 days ahead. | Prepares a card | `posts` |
| `confirm_scheduled_posts` | **Schedule posts the person said yes to.** Schedules posts (up to 50), each for the version and time the person said yes to in this chat or ticked on Klyphe's card. | Changes | `posts` |
| `unschedule_post` | **Unschedule a post.** Turns a scheduled post back into a draft, so it won't go out at its time. | Changes | `post_id` |
| `prepare_publish_post` | **Prepare to publish a post now.** Prepares publishing a draft or a scheduled post now. | Prepares a card | `post_id` |
| `prepare_retry_post` | **Prepare to retry a failed post.** Prepares trying again on one account where the post failed (target id from get_post). | Prepares a card | `post_id`, `target_id` |
| `prepare_edit_published_post` | **Prepare an edit to a published post.** Prepares changing a published post on its network where the network allows it: a Facebook or X post's text (X within an hour), or a YouTube video's title or description. | Prepares a card | `post_id`, `target_id` (+3 optional) |
| `prepare_delete_published_post` | **Prepare to delete a published post.** Prepares deleting a published post from its network where Klyphe can. | Prepares a card | `post_id`, `target_id` |

## Numbers

The platforms' own numbers. Counts only: no comment text, no names.

| Tool | What it does | Effect | Main inputs |
|---|---|---|---|
| `get_account_insights` | **An account's numbers.** One Instagram account's, Facebook Page's or YouTube channel's own numbers for a range of days (start and end as YYYY-MM-DD, at most 90 days): views and reach per day as the platform reports them (YouTube: its own totals and days), followers now, and counts of … | Reads | `account_id`, `start`, `end` |
| `get_post_insights` | **Posts' numbers.** Published posts' own numbers: reach, views, likes, comments, shares and saves where the platform gives them (null where it gave none), and counts of comments unanswered now and replied by Klyphe's AI or the team. | Reads | `account_id`, `post_id`, `start`, `end` (+1 optional) |

## WhatsApp

Templates go to Meta on a yes. Campaigns are scheduled only on Klyphe's card.

| Tool | What it does | Effect | Main inputs |
|---|---|---|---|
| `list_whatsapp_templates` | **List WhatsApp templates.** The brand's WhatsApp message templates: name, language, category, Meta's status (APPROVED, PENDING, REJECTED, PAUSED, DISABLED), Meta's reason when rejected, and the text with its {{variables}}. | Reads | `status` |
| `get_whatsapp_template` | **Get a WhatsApp template.** One WhatsApp template with its status, Meta's reason when rejected, and its text. | Reads | `template_id` |
| `draft_whatsapp_templates` | **Draft WhatsApp templates.** Checks up to 20 WhatsApp message templates against Meta's rules and shows them together on Klyphe's card. | Reads | `templates` |
| `submit_whatsapp_templates` | **Submit WhatsApp templates the person said yes to.** Submits up to 20 WhatsApp templates to Meta for review, each as the person said yes to in this chat or confirmed on Klyphe's card. | Changes | `templates` |
| `list_whatsapp_audiences` | **List WhatsApp audiences.** The audiences (segments) the brand made in Klyphe, by name, to send a WhatsApp campaign to. | Reads | none |
| `list_whatsapp_campaigns` | **List WhatsApp campaigns.** The brand's WhatsApp campaigns (broadcasts), newest first: name, status (draft, scheduled, sending, paused, completed, cancelled, failed), template, audience and time. | Reads | `status` |
| `get_whatsapp_campaign` | **Get a WhatsApp campaign.** One WhatsApp campaign: its status, template, audience and time. | Reads | `campaign_id` |
| `create_whatsapp_campaign` | **Create a WhatsApp campaign draft.** Makes a draft WhatsApp campaign: a name, an approved template (list_whatsapp_templates), an audience made in Klyphe (list_whatsapp_audiences), and where each of the template's body variables comes from: first_name, name, a contact attribute (key), or fixed … | Changes | `name`, `template_id`, `audience_id` (+1 optional) |
| `update_whatsapp_campaign` | **Change a WhatsApp campaign draft.** Changes a draft campaign's name, template, audience or variables. | Changes | `campaign_id` (+4 optional) |
| `preview_whatsapp_campaign` | **Preview a WhatsApp campaign.** Shows a WhatsApp campaign on Klyphe's card: the message with the template's example values, how many people it reaches now, the estimated cost, and whether it fits the daily messaging limit. | Prepares a card | `campaign_id` |
| `get_whatsapp_insights` | **WhatsApp campaign numbers.** Totals for the WhatsApp campaigns started in a range of days (start and end as YYYY-MM-DD, at most 90 days): per campaign and per day, people sent, delivered, read, replied and failed; and the account's quality rating and daily messaging limit. | Reads | `start`, `end` |

## Klyphe's card only

Klyphe's card calls these when the person taps a button on it. An assistant can't call them.

| Tool | What it does |
|---|---|
| `preview_post_media` | **Preview images.** The small preview images of a post's first photos, for Klyphe's preview card. |
| `preview_posts_media` | **Preview images of several posts.** The first small preview image of each post, for Klyphe's card. |
| `confirm_post_action` | **Confirm on the card.** Runs what the person confirmed on Klyphe's card, for the version of the post it showed. |
| `schedule_whatsapp_campaign` | **Schedule a WhatsApp campaign.** Schedules the WhatsApp campaign the person confirmed on Klyphe's card, for the people and cost the card showed. |
| `change_whatsapp_campaign` | **Pause, resume or cancel a WhatsApp campaign.** Pauses, resumes or cancels the WhatsApp campaign the person chose on Klyphe's card. |
| `test_whatsapp_campaign` | **Send a WhatsApp campaign test.** Sends the campaign's message now to the numbers the person typed on Klyphe's card. |
