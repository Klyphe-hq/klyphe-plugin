---
name: whatsapp-templates
description: >
  Draft WhatsApp message templates in Klyphe and send them to Meta for review.
  Use when the person asks to write, create, draft or submit WhatsApp templates,
  for example for a sale, an order update or a reminder, or asks why a template
  was rejected.
argument-hint: "[what the templates are for]"
---

# WhatsApp templates

A business needs a template Meta has approved before it can message customers who
haven't written in the last 24 hours. Klyphe checks templates against Meta's
rules, the person says yes, and Meta reviews them, usually within a day. Meta's
rules are in `references/template-rules.md`.

## Workflow

1. **What exists.** Call `list_whatsapp_templates` to see the templates and their
   status, so you don't repeat a name or write what's already approved.
2. **Ask once** for what the person hasn't said: what each template is for, its
   language, and any links, phone numbers or codes for buttons. Don't invent
   offers, prices, dates or links.
3. **Draft all of them in one call** to `draft_whatsapp_templates`. For each:
   - `name`: lowercase letters, digits and `_`, saying what it's for, such as
     `diwali_sale_2026`.
   - `category`: `MARKETING` for offers and news, `UTILITY` for an order, booking
     or account the customer already has. Meta moves a template it thinks is
     marketing into `MARKETING`.
   - `body` with `{{named}}` variables such as `{{first_name}}`, and an example
     for every variable in `examples`.
   - Optional `header_text`, `footer` and up to 10 `buttons`.
   Klyphe's card shows them together. A template that fails a check comes back
   with the reason: fix it and draft again.
4. **Ask once before submitting.** List each template's name, category and
   language. For up to 5 templates, show each one's text with its example values;
   for more, give the count and the names.
5. **On a yes**, call `submit_whatsapp_templates` once with all of them, or the
   person taps Submit all on the card. Each comes back with Meta's status or why
   it wasn't submitted. One refusal doesn't stop the others.

## Changing a template

Use `get_whatsapp_template`, then `draft_whatsapp_templates` with its
`template_id`. Meta lets an approved template change once a day and 10 times in
30 days, and never its category.

## Output

- After drafting: a short table of name, category, language and Klyphe's check.
- After submitting: each template with Meta's status, and when to look again.

## Troubleshooting

| Problem | What to do |
|---|---|
| "The same name and language is already in this list." | Give one of them a different name. |
| Meta rejected a template | Read the reason from `get_whatsapp_template` or `list_whatsapp_templates`, change the wording, and submit it again. |
| A template stays in review | Meta's review usually takes up to 24 hours. Check again later. |
| "WhatsApp isn't set up in this Klyphe workspace." | Connect WhatsApp in Klyphe first. |
