---
name: whatsapp-campaign
description: >
  Set up a WhatsApp campaign in Klyphe from an approved template and an audience,
  for the person to check and schedule on Klyphe's card. Use when the person asks
  to send, plan or set up a WhatsApp campaign, broadcast or blast, or asks how a
  campaign did.
argument-hint: "[campaign idea or template name]"
---

# WhatsApp campaign

You set the campaign up; the person checks who it goes to and what it costs, and
schedules it on Klyphe's card. You never schedule or send WhatsApp messages.

## Workflow

1. Call `list_whatsapp_templates` and pick an approved one with the person. No
   approved template fits: draft one with the whatsapp-templates skill first.
2. Call `list_whatsapp_audiences` and pick the audience with the person.
   Audiences are saved in Klyphe, on the Customers page.
3. For each variable in the template's body, choose where it comes from:
   `first_name`, `name`, a contact `attribute` (with its `key`), or fixed text
   (`static`, with its `value`). The `value` is also the fallback for a contact
   without one.
4. Call `create_whatsapp_campaign` with a clear name, the template, the audience
   and the variables. Change it with `update_whatsapp_campaign`.
5. Show it with `preview_whatsapp_campaign`. Klyphe's card shows the people it
   goes to, the cost estimate and a test send, and the person taps Schedule.

## How it went

`get_whatsapp_campaign` gives one campaign's state, and `get_whatsapp_insights`
gives totals for up to 90 days: sent, delivered, read, replied and failed, the
account's quality rating and its daily messaging limit. Counts only: no names,
numbers or messages.

## Output

A short summary before the preview: campaign name, template, audience, the
variables and their fallbacks. After a result: the counts as a table, with any
rate you work out marked as your own working.

## Troubleshooting

| Problem | What to do |
|---|---|
| No approved templates | Draft one with the whatsapp-templates skill; Meta reviews it first. |
| No audiences | The person filters customers in Klyphe, on the Customers page, and saves them as an audience. |
| The card says the campaign changed | Show the preview again. |
| "WhatsApp numbers aren't switched on for assistants in Klyphe." | The person sees the numbers in Klyphe, under Campaigns. |
