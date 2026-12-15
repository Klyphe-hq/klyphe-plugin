# Klyphe's messages and what to do

Klyphe's connector sends these words back. Say them as they are, then the fix.

| Klyphe says | What it means | What to do |
|---|---|---|
| "Klyphe isn't set up to let this assistant read …" or "… draft for …" | An owner hasn't switched that channel on for this assistant. | An owner switches it on in Klyphe, under Settings › Connected assistants. If it's on already, connect Klyphe again in the assistant: a sign-in covers only the channels on when it was made. |
| "No channel is switched on for this assistant in Klyphe." | No channel is on for this assistant. | As above. |
| "Instagram isn't switched on for this assistant in Klyphe." | The search tools need Instagram. | As above. |
| "WhatsApp isn't set up in this Klyphe workspace." | No WhatsApp number is connected. | Connect WhatsApp in Klyphe, under Channels. |
| "WhatsApp numbers aren't switched on for assistants in Klyphe." | WhatsApp campaign numbers are off for assistants. | Klyphe switches these on. The person can see the numbers in Klyphe, under Campaigns. |
| "Scheduling and publishing from the assistant is off." | Klyphe's card can't schedule or publish right now. | Schedule or publish in Klyphe. Drafts still work. |
| "Too many requests to Klyphe this minute." | Rate limit. | Wait a minute, then try again. |
| "Schedule at least 5 minutes ahead, or publish now." | The time is too soon. | Pick a later time, or publish now on the card. |
| "Schedule at most 75 days ahead." | The time is too far. | Pick a time within 75 days. |
| "… changed since the card showed it. Look at it again." | Someone changed it after the card was shown. | Show the preview again and ask again. |
| "Only a draft can be changed here. Change a scheduled post in Klyphe." | The post is scheduled or published. | `unschedule_post` turns it back into a draft, or change it in Klyphe. |
| "This workspace has used all … of its storage …" | Storage is full. | Delete Planner files or knowledge documents in Klyphe. `storage_usage` shows what's used. |
| "Up to 20 templates at a time." | Too many WhatsApp templates in one call. | Send them in batches of 20. |
| An account with `reconnect_needed` or `missing_permissions` | The platform stopped Klyphe's access. | Reconnect the account in Klyphe and allow what it asks. |
| An account with `uploads_left_today` at 0 | YouTube's daily uploads are used up. | Schedule for after midnight Pacific time. |
| An account with `x_cap_reached` | The workspace's X allowance is used up. | Wait until it resets, or post on X from Klyphe later. |
| The assistant keeps asking to sign in, or can't reach Klyphe | The sign-in didn't finish. | In Claude Code run `/mcp` and pick Klyphe; in the apps, remove the Klyphe connector and add it again. |
