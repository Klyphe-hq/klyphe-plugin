---
name: tidy-calendar
description: Clean up the brand's Klyphe Planner, finding posts that clash on one account, empty days, old or empty drafts and drafts that repeat each other. Use when someone asks to tidy, clean up or sort out their Planner, calendar or drafts.
argument-hint: "[period, e.g. next 14 days]"
---

# Tidy the calendar

Look first, change nothing until the person says yes.

## Workflow

1. Call `list_accounts`, then `list_posts` with statuses `draft` and `scheduled` and the period the person names (the next 14 days if they don't). Follow `next_cursor` until there are no more.
2. Use the workspace's time zone for days and times: `card.timezone` from a `preview_post` result, unless the person names another. `scheduled_at` is in UTC.
3. Look for:
   - **Clashes:** two scheduled posts within an hour on the same channel. `list_posts` gives channels, not accounts, so call `get_post` on those posts to see whether they're on the same account.
   - **Gaps:** days in the period with nothing scheduled on an account that usually posts.
   - **Old drafts:** drafts not changed in 30 days or more (`updated_at`).
   - **Empty drafts:** no caption and no files.
   - **Not ready:** for the drafts you open with `get_post`, its `check` names the first thing stopping it going out (for example an Instagram post with no photo). Say what's missing.
   - **Repeats:** drafts whose captions start the same way. `list_posts` shows only a caption's first line, so call `get_post` before calling two drafts the same.
4. Show what you found once, as a short table: what, which posts (caption's first words and review link), and what you suggest. Suggestions are moving a post, deleting a draft, or merging two drafts into one. Gaps are for the person to fill; offer to plan them.
5. Make only the changes the person agrees to:
   - **Delete a draft:** `delete_post_draft`. It removes the draft and its files.
   - **Change a draft:** `update_post_draft` with the version from the last result.
   - **Move a scheduled post:** `unschedule_post` turns it back into a draft, then ask once with the new time, its accounts and anything `check_post` asks you to show, and call `confirm_scheduled_posts` on a yes. Say first that it won't go out until it's scheduled again.
6. A change refused because a channel isn't switched on for drafting: name the channel and say an owner can switch it on under Settings › Connected assistants.
7. Posts going to a channel this assistant can't use aren't listed, so the tidy covers only the channels it can see. Say which those are.

## Output

One table, before changing anything:

| What | Posts | Suggestion |
|---|---|---|

Then a line per change once it's made, with its `review_url`.

## Troubleshooting

| Problem | What to do |
|---|---|
| A change is refused for a channel | Draft is off for that channel: an owner switches it on in Klyphe, under Settings › Connected assistants. |
| "Only a draft can be changed here." | Unschedule it first with `unschedule_post`, then change it. |
| "… changed since the card showed it." | Read the post again with `get_post` and use its new `version`. |
