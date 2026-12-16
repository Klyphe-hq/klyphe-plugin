---
name: post-from-product
description: >
  Turn one of the brand's products into a social post draft in Klyphe, tagged with
  the product on Instagram where the shop allows it. Use when the person asks to
  post about, promote, launch or feature a product.
argument-hint: "[product name or SKU]"
---

# A post from a product

## Workflow

1. **Find it.** Call `list_accounts`, then `search_products` with the Instagram
   account and the product's name or SKU. If there are none, say the reason it
   gives (no approved Shop, no catalog, a missing permission) and carry on
   without a product tag.
2. **Ask once** which accounts and format (feed post, carousel, Reel or Story),
   and whether they have their own photos or video. Add a public link with
   `upload_media_from_url`. For a file on their device, give the link from
   `get_upload_link`, or they tap Add photos on Klyphe's card.
3. **Write the caption** in the brand's voice from what the person said and the
   product's details. Don't invent prices, offers, stock or claims.
4. **Offer** what fits: the product tag on Instagram photos (`product_tags`), a
   first comment, a location (`search_places`), collaborators.
5. **Create it** with `create_post_draft` and show it once with `preview_post`.
6. **To schedule**, call `check_post`, ask once with its time, accounts and
   anything it asks you to show, and call `confirm_scheduled_posts` on a yes.
   Publishing now is confirmed on Klyphe's card (`prepare_publish_post`).

## Output

The preview card, then one line: the accounts, the format, what's tagged and the
`review_url`.

## Troubleshooting

| Problem | What to do |
|---|---|
| The product isn't found | Try its SKU or a shorter name. It must be in the Shop the Instagram account is linked to. |
| No photos yet | Make the draft without them; the person adds them on Klyphe's card. |
