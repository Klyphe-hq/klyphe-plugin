---
name: using-klyphe
description: >
  How to work with a brand's Klyphe workspace through the Klyphe connector: which
  tool to use, what needs the person's yes, and what Klyphe's messages mean. Use
  whenever the person asks about their Klyphe accounts, Planner, posts, drafts,
  scheduling, numbers or WhatsApp templates and campaigns, or when a Klyphe tool
  refuses something.
---

# Using Klyphe

Klyphe is a brand's social media and customer messaging workspace. The connector
reads the brand's connected Instagram, Facebook, YouTube and X accounts, its
Planner and the platforms' own numbers, makes drafts, and drafts WhatsApp
templates and campaigns. For every tool, what it does and its inputs, read
`references/tools.md`. For a message Klyphe sends back, read
`references/messages.md`.

## Start here

1. Call `list_accounts` first. It lists each account this assistant may use, with
   `read` and `draft`, and `channels_not_enabled` lists the channels a workspace
   owner hasn't switched on for this assistant.
2. Use only what the person can see in Klyphe. Never invent accounts, posts,
   numbers, products, prices or offers.
3. Give each post's `review_url` so the person can open it in Klyphe.

## What needs the person's yes

| Action | How it happens |
|---|---|
| Make or change a draft | Directly, once the person asked for it. |
| Schedule posts | Ask once, then `confirm_scheduled_posts` on a yes in the chat. |
| Publish now, retry, edit or delete a published post | The tool prepares it; the person taps the button on Klyphe's card. |
| Submit WhatsApp templates to Meta | Ask once, then `submit_whatsapp_templates` on a yes, or the person taps Submit all on the card. |
| Schedule, pause or test a WhatsApp campaign | Only on Klyphe's card. You never schedule or send WhatsApp messages. |
| Delete a draft | Ask first. `delete_post_draft` also deletes its files. |
| Unschedule a post | Ask first, and say it won't go out until it's scheduled again. Then `unschedule_post`. |

## Times

Use the workspace's time zone, `card.timezone` from a preview, unless the person
names another. Times Klyphe returns, such as `scheduled_at`, are in UTC. Ask when
the day, time or zone is unclear.

## Numbers

`get_account_insights`, `get_post_insights` and `get_whatsapp_insights` give the
platforms' own counts, `null` where the platform gave none. A `null` isn't zero:
say the platform didn't give it. Rates, changes and comparisons are your own
working: say how you worked them out. There are no X numbers, and no comment
text or names.

## When Klyphe refuses

Read the message to the person in Klyphe's words, then the fix from
`references/messages.md`. Don't retry a refusal unchanged, and don't work round
a switch an owner turned off.
