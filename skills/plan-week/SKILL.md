---
name: plan-week
description: >
  Plan a brand's social posts for the coming week or days in Klyphe, draft them and
  schedule them on the person's yes. Use when the person asks to plan, fill or
  review the week's posts, a content calendar or the next few days.
argument-hint: "[week, dates or accounts]"
---

# Plan the week

## Workflow

1. **Accounts.** Call `list_accounts` to see which accounts are connected and
   which you may draft for (`draft`).
2. **What's planned.** Call `list_posts` with the week's `start` and `end` and
   statuses `draft` and `scheduled`, following `next_cursor` until there are no
   more. `list_external_posts` shows what the brand posted outside Klyphe. Don't
   plan over what exists.
3. **When to post.** For Instagram, call `best_times`. Plan in the `timezone` it
   returns, unless the person names another. If it gives no times, say so and
   suggest times from when the account's recent posts reached the most people
   (`get_post_insights`). If it gives no time zone either, ask the person.
4. **Propose the plan** as a table, then ask the person to change or approve it in
   one message. Don't draft until they say so.
5. **Draft.** For each approved post, ask once for anything missing (photos or
   video, caption) and create it with `create_post_draft`. Make every post before
   showing any; never preview them one by one.
6. **Schedule on a yes.** Once the drafts are made, call `check_post` for each,
   then ask once:
   - each post's day, time and accounts; past 5 posts, a summary naming only the
     posts that differ;
   - a line per YouTube video such as "YouTube: Not made for kids";
   - YouTube's upload notice word for word and X's link price, where `check_post`
     asks for them;
   - whether to schedule them or see a preview first. A preview is
     `preview_posts`, one card for all of them.

   On a yes, call `confirm_scheduled_posts` once with every post's id, version and
   time.

## Output

The plan, before anything is drafted:

| Day | Time | Account | Format | Idea |
|---|---|---|---|---|

Formats are feed post, carousel, Reel or Story. Below the table, note gaps and
days with two posts on one account. After scheduling, list each post with its
time and `review_url`.

## Troubleshooting

| Problem | What to do |
|---|---|
| An account has `draft` false | An owner switches Draft on for that channel in Klyphe, under Settings › Connected assistants. |
| `best_times` gives nothing | Instagram gives this only for accounts with 100 followers or more, a few days late. Use recent posts' reach instead. |
| A post can't be scheduled | Say the reason `confirm_scheduled_posts` gives for it, fix the draft and ask again. |
