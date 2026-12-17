# Pricing Policy settings: prompt

Theme settings > Pricing Policy (product page "Comp value" popup).

## Task

1. **Enable Pricing Policy** must be on by default.
2. **Content alignment** must offer four options: Left, Center, Right, Justify.
3. The default content alignment must be **Justify**.

## Rules

- Keep the existing setting IDs: `enable_pricing_policy`, `pricing_policy_alignment`.
- Shopify's `text_alignment` setting type only supports left, center and right, so use a `select` setting.
- Alignment applies to the popup content only. The heading and subheading stay left aligned.

## Files

| File | Change |
| --- | --- |
| `config/settings_schema.json` | `enable_pricing_policy` default `true`; `pricing_policy_alignment` is a `select` with default `justify` |
| `snippets/pricing-policy-modal.liquid` | Fallback alignment is `justify` |
| `assets/custom.css` | `.pricing-policy-modal__text--justify` styles |

## Check

- With no saved values, the toggle is on and the alignment is Justify.
- Each of the four options changes the popup content alignment.
- A value already saved in the theme editor overrides the default, so select Justify once on stores that saved Left.
