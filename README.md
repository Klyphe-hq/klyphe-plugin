# Klyphe for Claude, ChatGPT, Perplexity, Google Antigravity, Gemini CLI, and Grok

Plan, draft and schedule a brand's social posts, see how they did, and draft WhatsApp templates and campaigns, from Claude, ChatGPT, Perplexity, Google Antigravity, Gemini CLI, or Grok. Klyphe's plugin connects your assistant to your Klyphe workspace and teaches it Klyphe's workflows.

- **Connector:** `https://mcp.klyphe.com/mcp`. You sign in with your Klyphe account the first time it's used.
- **Channels:** Instagram, Facebook, YouTube and X posts, and WhatsApp templates and campaigns.
- **Nothing goes out on its own.** Posts are scheduled and templates sent to Meta only on your yes. Publishing now and WhatsApp campaigns are confirmed on Klyphe's card.

## Before you start

- A [Klyphe](https://www.klyphe.com) workspace with at least one account connected.
- A workspace owner sets this up in Klyphe, under **Settings › Connected assistants**:
  - **Let your team connect AI apps** is on.
  - **What they may use:** one set of channel switches for every AI app your team connects. **Read** lets the assistant see a channel, **Draft** lets it make drafts.
  - An owner can block any app there. Nobody needs to approve an app first.
- Your sign-in covers the channels that are on when you connect. If an owner switches a channel on later, connect Klyphe again in your assistant.

## Install

### Claude

**Claude Code:**

```
/plugin marketplace add Klyphe-hq/klyphe-plugin
/plugin install klyphe@klyphe-plugin
```

Then run `/mcp` and pick Klyphe to sign in.

**Claude apps:** add the Klyphe plugin once your team has added it for your organization, then sign in when it asks.

**Claude without the plugin:** [add Klyphe to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Klyphe&connectorUrl=https%3A%2F%2Fmcp.klyphe.com%2Fmcp). Claude opens its connector form with Klyphe filled in; check it, add it and sign in to Klyphe. On a Claude Team or Enterprise plan, an owner adds connectors for everyone: they [add it for the organization](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Klyphe&connectorUrl=https%3A%2F%2Fmcp.klyphe.com%2Fmcp). Use either the plugin or this link, so Klyphe isn't added twice.

### ChatGPT

**The Klyphe plugin:** once Klyphe is listed in ChatGPT's plugin directory, add it there and sign in to Klyphe when it asks.

**Until then, as a custom connector:** add `https://mcp.klyphe.com/mcp` as a custom MCP server, if your ChatGPT plan and workspace allow custom MCP servers. On a business workspace, an admin may need to add it or allow it. Sign in to Klyphe when it asks. A custom connector gives ChatGPT Klyphe's tools, and the eight skills below come with the listed plugin.

In ChatGPT, ask for what you want in your own words. The `/klyphe:...` commands in the Skills table are for Claude Code.

### Perplexity

In Perplexity, open **Plugins**, then **Add custom**, then **Import plugin from GitHub**, and paste `https://github.com/Klyphe-hq/klyphe-plugin`. Check that Klyphe's skills and connector are listed, then connect the Klyphe connector and sign in to your Klyphe account. Skills need a Perplexity plan that includes Perplexity Computer.

### Google Antigravity

**Antigravity App / IDE:** once Klyphe is listed in the Antigravity Marketplace, open **Customizations › Marketplace**, add Klyphe, and sign in to your Klyphe account when prompted.

**Antigravity CLI (from the Marketplace, once listed):**

```
agy plugin install klyphe@antigravity-plugins-partners
```

**From GitHub (before Marketplace listing):**

```
agy plugin install https://github.com/Klyphe-hq/klyphe-plugin
```

Then run `/mcp` in an Antigravity CLI session (or open **Customizations › Installed › MCP Servers** in the Antigravity App), select `klyphe`, and choose **Authenticate** to sign in to Klyphe.

### Gemini CLI

```
gemini extensions install https://github.com/Klyphe-hq/klyphe-plugin
```

Then run `/mcp auth klyphe` inside Gemini CLI to sign in to Klyphe.

### Grok

In Grok, open **Settings**, then **Connect Apps**, then **Add a custom connector**. Name it Klyphe, paste `https://mcp.klyphe.com/mcp`, choose **Add MCP**, and sign in to your Klyphe account when Grok asks. Grok gets Klyphe's tools; the skills below aren't loaded in Grok, so ask for what you want in your own words.

## Check it works

Ask your assistant: "List my Klyphe accounts."

| What comes back | What to do |
|---|---|
| Your accounts, each saying whether the assistant can read and draft for it | It works. |
| No accounts, and every channel listed as not switched on | An owner switches channels on under Settings › Connected assistants. If they're on already, connect Klyphe again. |
| No accounts, and no channel listed as not switched on | Connect an account in Klyphe first. |
| An account that needs reconnecting, or is missing permissions | Reconnect that account in Klyphe and allow what it asks. |
| No answer from Klyphe, or a request to sign in | Sign-in didn't finish. In Claude Code, run `/mcp` and pick Klyphe. In Antigravity, run `/mcp` and select `klyphe` › **Authenticate** (or open **Customizations › Installed › MCP Servers** in the App). In Gemini CLI, run `/mcp auth klyphe`. In the Claude apps, ChatGPT, Perplexity or Grok, open the Klyphe connector and connect again. |

## Skills

Each skill runs when you ask for what it does. In Claude Code, you can also run it by `/klyphe:<skill>`. In Google Antigravity, you can also run it by `/<skill>` (for example, `/plan-week`).

| Skill | Command in Claude Code | What it does |
|---|---|---|
| **Using Klyphe** | runs by itself | Which tool to use, what needs your yes, and what Klyphe's messages mean. |
| **Plan the week** | `/klyphe:plan-week [week, dates or accounts]` | A plan around what's already scheduled and your best times, drafts once you approve, and scheduling on one yes. |
| **Post from a product** | `/klyphe:post-from-product [product]` | A post from a Shop product, tagged on Instagram, in your brand's voice. |
| **How it went** | `/klyphe:weekly-report [period]` | Each account's and post's numbers, top and weakest posts, WhatsApp campaign totals, and suggestions. |
| **Fix failed posts** | `/klyphe:fix-failed-posts [post or period]` | Why a post didn't go out, in Klyphe's words, and the fix: a retry or a corrected copy. |
| **Tidy the calendar** | `/klyphe:tidy-calendar [period]` | Clashes, gaps, old, empty and repeated drafts, changed only with your yes. |
| **WhatsApp templates** | `/klyphe:whatsapp-templates [what they're for]` | Templates checked against Meta's rules, shown together, and sent to Meta on your yes. |
| **WhatsApp campaign** | `/klyphe:whatsapp-campaign [idea or template]` | A campaign from an approved template and an audience, ready for you to check and schedule on the card. |

## Try these first

| Ask | What you get |
|---|---|
| "What's in my Klyphe Planner for next week, drafts and scheduled?" | Your drafts and scheduled posts for next week, each with its link in Klyphe. |
| "Plan next week's Instagram posts around our best times. Show me the plan before you draft anything." | A table of days, times, formats and ideas. Nothing is drafted until you approve it. |
| "Write a caption for this Reel and save it as a draft on our Instagram. Show me the preview." | A draft in your Planner and its preview. In the apps, add the video on Klyphe's card. |
| "How did our Instagram and YouTube posts do last week?" | Each account's numbers, its top and weakest posts, and a few suggestions. |
| "Why didn't yesterday's post go out?" | Each account's status and Klyphe's error, and the fix. |
| "Draft three WhatsApp templates for our Diwali sale." | Three templates checked against Meta's rules on one card, sent to Meta when you say yes. |

## What the assistant can and can't do

| | |
|---|---|
| **Reads** | Connected accounts, the Planner, posts made outside Klyphe, best times to post, the platforms' own numbers, WhatsApp templates, audiences and campaigns. |
| **Changes, when you ask** | Drafts and their photos and videos, WhatsApp template and campaign drafts. |
| **Only with your yes in the chat** | Scheduling posts, and taking a scheduled post back to a draft. Sending WhatsApp templates to Meta for review. |
| **Only on Klyphe's card** | Publishing now, retrying, editing or deleting a published post. Scheduling, pausing or testing a WhatsApp campaign. |
| **Never** | Sending WhatsApp messages itself, replying to customers, changing settings, connecting accounts, or seeing other workspaces. |

**In terminal apps** (Claude Code, Gemini CLI, and Antigravity's CLI and editor), Klyphe's card doesn't show. Publish now, retry, edit or delete a published post, and schedule a WhatsApp campaign in Klyphe, from the link the assistant gives for each post.

Every tool is listed in [skills/using-klyphe/references/tools.md](skills/using-klyphe/references/tools.md).

## Your data

- The assistant sees only the channels an owner switched on, and acts as the person who signed in, with their role in Klyphe.
- Numbers are counts only: no comment text, no customers' names, phone numbers or messages.
- An owner can switch a channel off, block an app, switch off AI apps for the whole workspace, or revoke any person's connection, in Klyphe under Settings › Connected assistants.
- What the assistant does with what it reads is covered by your assistant provider's terms. Klyphe's privacy policy: https://www.klyphe.com/privacy

## If something goes wrong

| The assistant says | What to do |
|---|---|
| "Klyphe isn't set up to let this assistant read …" or "No channel is switched on for this assistant in Klyphe." | An owner checks the switches under Settings › Connected assistants. If the channel is on, connect Klyphe again. If Settings shows "Not available yet", that channel isn't open to assistants yet. |
| "… can't connect to this workspace: an owner has blocked this app, or switched off AI apps." | An owner checks **Settings › Connected assistants**: **Let your team connect AI apps** must be on, and the app must not be under **Blocked**. |
| "Scheduling and publishing from the assistant is off." | Schedule the post in Klyphe. Drafts still work from the chat. |
| "Too many requests to Klyphe this minute." | Wait a minute and try again. |
| "Schedule at least 5 minutes ahead, or publish now." or "Schedule at most 75 days ahead." | Pick a time inside that window. |
| "This post changed since the card showed it. Look at it again." | Ask for the preview again, then confirm. |
| "Only a draft can be changed here. Change a scheduled post in Klyphe." | Unschedule it first, or change it in Klyphe. |
| "This workspace has used all … of its storage …" | Delete Planner files or knowledge documents in Klyphe. |
| "WhatsApp isn't set up in this Klyphe workspace." | Connect WhatsApp in Klyphe, under Channels. |
| Your assistant keeps asking you to sign in, or can't reach Klyphe | Remove the Klyphe connector and add it again, or sign out and authenticate again under `/mcp` (Claude Code / Antigravity CLI) or **Customizations › Installed › MCP Servers** (Antigravity App). |

The full list is in [skills/using-klyphe/references/messages.md](skills/using-klyphe/references/messages.md).

## Support

Email support@klyphe.com.

## Licence

MIT, see [LICENSE](LICENSE). The Klyphe name and logo are trademarks of Bodhelios Private Limited and aren't covered by this licence.
