---
name: weekly-report
description: >
  Report how a brand's social accounts, posts and WhatsApp campaigns did over a
  week or another period, from the platforms' own numbers in Klyphe. Use when the
  person asks how posts, accounts or campaigns performed, what worked, or for a
  weekly or monthly report.
argument-hint: "[period, e.g. last week]"
---

# How it went

## Workflow

1. **Period.** Use the period the person names, last 7 days if they don't. Dates
   are `YYYY-MM-DD`, at most 90 days.
2. **Accounts.** Call `list_accounts`, then `get_account_insights` for each
   Instagram account, Facebook Page and YouTube channel with `read`.
3. **Posts.** Call `get_post_insights` with each account and the period.
4. **WhatsApp**, if the person uses it: `get_whatsapp_insights` for the period.
5. **Report** only what the platforms gave. A `null` means the platform gave no
   number for it: say so, and leave it out of totals and averages. Name the
   source: Meta, YouTube or WhatsApp. X numbers aren't available.

## Output

1. One line per account: reach, views and followers now.
2. A table of the top 3 and weakest 3 posts: first words of the caption, format,
   date, reach, views, likes, comments, shares, saves.
3. WhatsApp campaigns: sent, delivered, read, replied and failed.
4. Two or three suggestions for next time (formats, times, topics), marked as
   suggestions.

Rates and changes you work out yourself are your own working: say how you got
them.

## Troubleshooting

| Problem | What to do |
|---|---|
| Numbers are `null` | The platform didn't give them for that day or post. Some numbers arrive a few days late. |
| An account is missing | Its channel's Read switch is off for this assistant, or Klyphe hasn't switched its numbers on. |
| "WhatsApp numbers aren't switched on for assistants in Klyphe." | Leave WhatsApp out; the person sees it in Klyphe, under Campaigns. |
