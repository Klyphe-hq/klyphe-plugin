---
name: fix-failed-posts
description: Find the brand's posts that didn't go out in Klyphe, say why in plain words and get them out. Use when someone asks why a post failed or didn't publish, or asks to fix or retry failed posts.
argument-hint: "[post or period]"
---

# Fix failed posts

## Workflow

1. Call `list_posts` with statuses `failed`, `partially_published` and `publishing`. Partly published means it went out on some accounts and failed on others. A post still publishing well after its time may be held on an account. Give `start` and `end` when the person names a period. Follow `next_cursor` until there are no more. If nothing comes back, say so and stop.
2. For each post, call `get_post`. It lists every account the post goes to with its status, its `error` and its id (the target id).
3. Call `list_accounts` once. An account with `reconnect_needed`, `missing_permissions`, `uploads_left_today` at 0 or `x_cap_reached` will fail again until that's fixed, so name it first: reconnect the account in Klyphe, wait for YouTube's daily uploads to come back at midnight Pacific, or wait for the X allowance to reset.
4. Tell the person, for each post: the caption's first words, which accounts failed and which went out, and Klyphe's own error message for each failed account. Use Klyphe's words; don't guess a cause it didn't give. An account that is still queued with a message is held, not failed (for example YouTube's daily uploads are used up): say what it's waiting for, and don't retry it. A post that is simply publishing right now isn't a problem; leave it out.
5. Then the fix, one per post:
   - **The account was the problem** and it's fixed now: `prepare_retry_post` with the post and the failed target id. It only prepares the retry; the person taps the button on Klyphe's card to send it.
   - **The post itself was the problem** (the file, the caption, a field a network refused): a failed post can't be changed here. Offer to make a new draft with `duplicate_post`, fix it with `update_post_draft`, and check it with `check_post`. If the post went out on some accounts, take those accounts off the copy so it doesn't post twice: `accounts` on `update_post_draft` takes the ids from `list_accounts`, not the target ids `get_post` gives, so match each account by its channel and its name or username, and pass only the ones that failed. To schedule it, ask once with its time, accounts and anything `check_post` asks you to show, and call `confirm_scheduled_posts` on a yes.
   - **Nothing can fix it now:** say so and leave it.
6. Retry or duplicate only the accounts that failed, never the ones that went out. Ask before deleting anything; `delete_post_draft` removes only a post that failed on every account, with its files.
7. Posts going to a channel this assistant can't use aren't listed. If the person expects one, say an owner can switch that channel on under Settings › Connected assistants.

## Output

One block per post: the caption's first words and `review_url`, each account with
✅ went out, ❌ failed with Klyphe's error, or ⏸ waiting with what for, and the fix
you suggest. Ask once before preparing any retry or copy.

## Troubleshooting

| Problem | What to do |
|---|---|
| Nothing comes back | No failed posts in that period on the channels this assistant can see. |
| The same account keeps failing | It needs reconnecting in Klyphe, or it's out of YouTube uploads or X allowance for today. |
| A retry fails the same way | The post itself is the problem: make a copy with `duplicate_post` and fix it. |
