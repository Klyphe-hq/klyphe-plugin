# WhatsApp template rules

Klyphe checks these before a template goes to Meta. Meta can still reject a
template after review.

| Part | Rule |
|---|---|
| Name | Lowercase letters, digits and `_`. Unique for its language. |
| Language | A code such as `en`, `en_US` or `hi`. |
| Category | `MARKETING` or `UTILITY`. |
| Header | Optional text, up to 60 characters, with at most one variable and its example in `header_example`. |
| Body | Up to 1,024 characters. Variables are `{{named}}`, each with an example in `examples`. |
| Footer | Optional text, up to 60 characters. |
| Buttons | Up to 10: `quick_reply`, `url` (with `url_example` if the link has a variable), `phone_number` or `copy_code` (with its `example`). Button text is up to 25 characters. |

## Meta's limits

- A business can submit 100 new templates an hour for each WhatsApp account.
- An approved template can be changed once in 24 hours and 10 times in 30 days, and
  its category can't change.
- Meta charges for marketing and utility messages sent to customers outside a
  conversation the customer started. Klyphe's campaign card shows the estimate
  before anything is scheduled.

## Writing ones Meta approves

- Say who's writing and why, in plain words. Don't threaten, pressure or mislead.
- Put variables inside sentences, not at the very start or end of the body.
- Give realistic example values, such as `Asha` for `{{first_name}}`.
- Keep an order or account update free of offers, or Meta will treat it as
  marketing.
