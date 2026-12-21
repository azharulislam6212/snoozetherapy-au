# Pricing Policy ("Comp value" link + popup): prompt

Theme settings > Pricing Policy. Product page "Comp value ⓘ" link under the crossed-out compare-at price, opening the
Pricing Policy popup. Designs: `policy-modal.svg` (with button), `Pricing-Policy.svg` (right card: close X, no button).

This theme is not Dawn. Its equivalents:

| Dawn | This theme |
| --- | --- |
| `snippets/price.liquid` | `snippets/price-list.liquid` (parameter `pricing_policy_id`) |
| `sections/main-product.liquid` price block | `snippets/product-info.liquid`, `when 'price'` (main product page only, via `update_url`) |
| `<modal-dialog>` / `<modal-opener>` | `<pricing-policy-modal>` extending the theme's `DialogElement` (`assets/custom.js`), opened by `[aria-controls]` |
| `component-price.css` | `assets/custom.css` |
| `products.product.price.*` | `product.price.*` |
| `locales/en.default.schema.json` | none: the schema uses plain English labels, so the new settings do too |

## Design

- White card, max 508px wide, 25px corners, centered; overlay 25% black.
- Heading "Pricing Policy" (25px bold, store text color: Theme settings > Colors > Text, `--text-primary`) with a 1px `#C0C0C0` divider under it.
- Bold "Comparable value" subheading (16px, same store text color).
- Grey rich text content (`#6F6D6D`, 16px / 21px).
- Full-width dark pill **"Got it"** button (`#242735`, 45px tall, white 17px bold) that closes the popup.
- **Show button** off: no button, a black 16px close (X) at the top right in line with the heading. Only one of the two
  is ever shown. Esc and clicking the overlay also close it.
- Opens and closes smoothly; `html { scrollbar-gutter: stable; }` stops the page shifting sideways.

## Settings (in this order)

| type | id | Label | Default | Notes |
| --- | --- | --- | --- | --- |
| checkbox | `enable_pricing_policy` | Enable Pricing Policy | `true` | Link + popup only when a variant has a compare-at price above its price |
| text | `pricing_policy_title` | Popup heading | none | Blank uses the translated "Pricing Policy" |
| text | `pricing_policy_subheading` | Popup subheading | `Comparable value` | Blank hides it |
| richtext | `pricing_policy_content` | Popup content | `<p>“Market Average / Comp. Value” refers to the price previously charged for this product on this website.</p><p>T&Cs apply.</p>` | No "Comparable value" line (that is the subheading) |
| select | `pricing_policy_alignment` | Content alignment | `left` | Left, Center, Right, Justify. `select`, not `text_alignment`. Content only; heading and subheading stay left |
| checkbox | `pricing_policy_show_button` | Show button | `true` | Off shows the close X instead |
| text | `pricing_policy_button_label` | Button text | `Got it` | Blank uses the translated "Got it". Visible only when Show button is on |

All but the first use `"visible_if": "{{ settings.enable_pricing_policy }}"`; Button text uses
`"{{ settings.enable_pricing_policy and settings.pricing_policy_show_button }}"`.

## Rules

- Main product page only. Product cards, quick buy, search and cart show no link, and their price layout is unchanged.
- Per variant: the link hides with the compare-at price for variants that are not on sale and comes back for those that are.
- Feature off: no link and no popup markup.
- Reuse the theme's dialog (`DialogElement`): same focus trap, Esc, scroll lock. No new popup JavaScript; any
  `[data-pricing-policy-close]` element closes it.

## Files

| File | Change |
| --- | --- |
| `config/settings_schema.json` | New defaults (subheading, content, alignment `left`); new `pricing_policy_show_button`, `pricing_policy_button_label` |
| `snippets/pricing-policy-modal.liquid` | Heading, subheading, content, "Got it" button or close X (never both); button text falls back to the translation |
| `assets/custom.css` | Popup restyled to the design; button, close X, alignment and smooth open/close rules |
| `assets/custom.js` | Initial focus goes to the "Got it" button, or the X when the button is off |
| `locales/*.json` (28 files) | `product.price.pricing_policy_close` ("Got it", translated) |

Step-by-step transfer to the live theme: `LIVE-TRANSFER.md`.

## Check

- All touched JSON files parse; `shopify theme check` shows no new offenses.
- Sale variant: "Comp value ⓘ" right under the compare-at price, in the compare-at color. Non-sale variant: hidden.
- Popup matches `policy-modal.svg`. Heading blank: translated "Pricing Policy". Subheading blank: hidden.
- Heading and subheading follow Theme settings > Colors > Text.
- Alignment changes only the popup content.
- Show button on: button, no X. Off: X, no button, Button text hidden in the editor. Both close the popup, as do Esc
  and the overlay.
- Button text blank: translated "Got it".
- Values already saved in the theme editor override the new defaults.
