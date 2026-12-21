# Live transfer guide: Price color, Sale badge, Pricing Policy

Everything needed to move this work from the `Price-Color` branch to the live theme.

In the code below, lines starting with `+` are added and lines starting with `-` are removed. Do not paste the `+` or `-` signs.

## Which part to use

- **Live already has Theme settings > Pricing Policy:** do Part 1 only.
- **Live does not have it:** do Part 2 only. It already includes the Part 1 changes.

## Before you start

1. Duplicate the live theme in Online Store > Themes and work on the copy.
2. Compare each file with the live version before editing. The popup text and toggle description on the store differ from this repo, so the live theme may hold newer edits.
3. Edit only the lines shown here. Do not replace whole files, except `snippets/pricing-policy-modal.liquid`.
4. Do not upload `config/settings_data.json`. It would overwrite the store's saved settings.

---

## Part 1: Pricing Policy popup update

What changes:

- New popup design (`policy-modal.svg`): 508px white card, 25px corners, centered; 25px bold heading with a thin `#C0C0C0` divider and 16px bold subheading, both in the store text color (Theme settings > Colors > Text), grey `#6F6D6D` content, full-width dark `#242735` **"Got it"** pill button. Overlay 25% black.
- New settings **Show button** (default on) and **Button text** (default `Got it`, blank uses the translated "Got it").
- When **Show button** is off, a black 16px close (X) icon shows at the top right instead (`Pricing-Policy.svg`, right card). Only one of the two is ever shown. Esc and the overlay still close the popup.
- Defaults: subheading `Comparable value`, new popup content text, **Content alignment** back to **Left** (Justify stays as an option).
- New translation `product.price.pricing_policy_close` ("Got it") in every storefront locale.

### 1.1 `config/settings_schema.json`

```diff
@@ -816,7 +816,7 @@
         "type": "checkbox",
         "id": "enable_pricing_policy",
         "label": "Enable Pricing Policy",
-        "info": "Shows a \"Comp value\" link with a popup under the compare-at price on product pages. Only appears when the product has a compare-at price.",
+        "info": "Shows a \"Comp value\" link with a popup under the price on product pages. Only appears when the product has a compare-at price.",
         "default": true
       },
       {
@@ -831,14 +831,14 @@
         "id": "pricing_policy_subheading",
         "label": "Popup subheading",
         "info": "Shown under the heading. Leave blank to hide.",
-        "default": "Comparable Value",
+        "default": "Comparable value",
         "visible_if": "{{ settings.enable_pricing_policy }}"
       },
       {
         "type": "richtext",
         "id": "pricing_policy_content",
         "label": "Popup content",
-        "default": "<p>Comp. Value represents the price that was previously offered for the product or the estimated market price for comparable items elsewhere. As prices often fluctuate, we cannot guarantee that the comp value price reflects the prevailing market price at any given time.</p>",
+        "default": "<p>“Market Average / Comp. Value” refers to the price previously charged for this product on this website.</p><p>T&Cs apply.</p>",
         "visible_if": "{{ settings.enable_pricing_policy }}"
       },
       {
@@ -864,8 +864,24 @@
             "label": "Justify"
           }
         ],
-        "default": "justify",
+        "default": "left",
         "visible_if": "{{ settings.enable_pricing_policy }}"
+      },
+      {
+        "type": "checkbox",
+        "id": "pricing_policy_show_button",
+        "label": "Show button",
+        "info": "Shows a button at the bottom of the popup that closes it. When off, a close (X) icon shows at the top right instead.",
+        "default": true,
+        "visible_if": "{{ settings.enable_pricing_policy }}"
+      },
+      {
+        "type": "text",
+        "id": "pricing_policy_button_label",
+        "label": "Button text",
+        "info": "Clicking the button closes the popup. Leave blank to use the translated \"Got it\" text for each language.",
+        "default": "Got it",
+        "visible_if": "{{ settings.enable_pricing_policy and settings.pricing_policy_show_button }}"
       }
     ]
   },
```

### 1.2 `snippets/pricing-policy-modal.liquid`

Replace the whole file with the code in [2.1](#21-create-snippetspricing-policy-modalliquid).

### 1.3 `assets/custom.css`

Replace everything from the line `/* ---------- Pricing Policy popup` down to the end of the Pricing Policy block (the closing `}` of the `@media (prefers-reduced-motion: reduce)` rule) with the **Pricing Policy popup** part of the CSS in [2.7](#27-assetscustomcss). The price color, "Comp value" link and Sale badge rules above it do not change.

Optional: in the block's header comment, change `Design: snooz-Option-3.svg, snooz-pop-up.svg` to `Design: snooz-Option-3.svg, policy-modal.svg, Pricing-Policy.svg`.

### 1.4 `assets/custom.js`

```diff
@@ -246,7 +246,7 @@
       }
 
       get initialFocus() {
-        return this.querySelector('.pricing-policy-modal__close') || this;
+        return this.querySelector('.pricing-policy-modal__close-button, .pricing-policy-modal__close') || this;
       }
 
       _showTransition() {
```

### 1.5 `locales/*.json`

Add `pricing_policy_close` after `pricing_policy` in every storefront locale file (not the `*.schema.json` files). Example from `en.default.json`:

```diff
@@ -112,7 +112,8 @@
       "sale_price": "Sale price",
       "from_price_html": "From {{ price_min }}",
       "comp_value": "Comp value",
-      "pricing_policy": "Pricing Policy"
+      "pricing_policy": "Pricing Policy",
+      "pricing_policy_close": "Got it"
     },
     "quantity": {
       "label": "Quantity",
```

The text for each language is in the `pricing_policy_close` column of the table in [2.9](#29-localesjson).

---

## Part 2: Full feature

What it adds:

- Price colors for regular, sale and compare-at prices
- A "Sale" badge on product pages and product cards
- A "Comp value" link under the compare-at price that opens the Pricing Policy popup

### 2.1 Create `snippets/pricing-policy-modal.liquid`

```liquid
{%- comment -%}
----------------------------------------------------------------------------------------------------------------------
PRICING POLICY POPUP ("Comp value")
----------------------------------------------------------------------------------------------------------------------

Popup opened by the "Comp value" link under the compare-at price on the product page (see snippet "price-list",
parameter "pricing_policy_id"). Content comes from Theme settings > Pricing Policy. Design: policy-modal.svg
(with button) and Pricing-Policy.svg (right card, close X instead of the button).

It uses the theme's own dialog system: <pricing-policy-modal> extends the theme's DialogElement (assets/custom.js),
so it gets the same focus trap, Esc to close, scroll lock and [aria-controls] toggles as the other theme dialogs.
Clicking the overlay or any [data-pricing-policy-close] element closes it.

Exactly one close control is rendered: the "Got it" button when "Show button" is on, otherwise the X icon.

********************************************
Supported variables
********************************************

* id: the popup id (must match the "pricing_policy_id" passed to the "price-list" snippet)
{%- endcomment -%}

{%- liquid
  assign pricing_policy_title = settings.pricing_policy_title
  if pricing_policy_title == blank
    assign pricing_policy_title = 'product.price.pricing_policy' | t
  endif

  assign pricing_policy_button_label = settings.pricing_policy_button_label
  if pricing_policy_button_label == blank
    assign pricing_policy_button_label = 'product.price.pricing_policy_close' | t
  endif
-%}

<pricing-policy-modal id="{{ id }}" class="pricing-policy-modal" aria-label="{{ pricing_policy_title | escape }}" tabindex="-1" inert>
  <div class="pricing-policy-modal__overlay" data-pricing-policy-close></div>

  <div class="pricing-policy-modal__content{% unless settings.pricing_policy_show_button %} pricing-policy-modal__content--has-icon{% endunless %}">
    {%- unless settings.pricing_policy_show_button -%}
      <button type="button" class="pricing-policy-modal__close" data-pricing-policy-close aria-label="{{ 'general.accessibility.close' | t | escape }}">
        <svg aria-hidden="true" focusable="false" width="16" height="16" viewBox="0 0 45 45" fill="none">
          <path d="M3.75 3.75L41.25 41.25M41.25 3.75L3.75 41.25" stroke="currentColor" stroke-width="7.5" stroke-linecap="round"/>
        </svg>
      </button>
    {%- endunless -%}

    <p class="pricing-policy-modal__heading">{{ pricing_policy_title }}</p>

    {%- if settings.pricing_policy_subheading != blank -%}
      <p class="pricing-policy-modal__subheading">{{ settings.pricing_policy_subheading }}</p>
    {%- endif -%}

    {%- if settings.pricing_policy_content != blank -%}
      <div class="pricing-policy-modal__text prose pricing-policy-modal__text--{{ settings.pricing_policy_alignment | default: 'left' }}">
        {{- settings.pricing_policy_content -}}
      </div>
    {%- endif -%}

    {%- if settings.pricing_policy_show_button -%}
      <button type="button" class="pricing-policy-modal__close-button" data-pricing-policy-close>
        {{- pricing_policy_button_label | escape -}}
      </button>
    {%- endif -%}
  </div>
</pricing-policy-modal>
```

### 2.2 `config/settings_schema.json`

```diff
@@ -379,6 +379,43 @@
         "id": "product_primary_badge_background",
         "label": "Custom badge",
         "default": "#1e316a"
+      },
+      {
+        "type": "color",
+        "id": "sale_badge_background",
+        "label": "Sale badge background",
+        "default": "#FF0000"
+      },
+      {
+        "type": "color",
+        "id": "sale_badge_text",
+        "label": "Sale badge text",
+        "default": "#FFFFFF"
+      },
+      {
+        "type": "header",
+        "content": "Price color"
+      },
+      {
+        "type": "color",
+        "id": "colors_price_regular",
+        "label": "Regular price",
+        "info": "Used when a product is not on sale.",
+        "default": "#334249"
+      },
+      {
+        "type": "color",
+        "id": "colors_price_sale",
+        "label": "Sale price",
+        "info": "Used for the discounted price when a product is on sale.",
+        "default": "#FF0000"
+      },
+      {
+        "type": "color",
+        "id": "colors_price_compare",
+        "label": "Compare-at price",
+        "info": "Used for the crossed-out original price and the \"Comp value\" link.",
+        "default": "#686868"
       }
     ]
   },
@@ -670,6 +707,13 @@
         "label": "Show discount badge",
         "default": true
       },
+      {
+        "type": "checkbox",
+        "id": "show_sale_badge",
+        "label": "Show \"Sale\" badge",
+        "info": "Shows a \"Sale\" badge next to the price on product pages and on product cards when the product has a compare-at price. Colors: Theme settings > Colors > Product.",
+        "default": true
+      },
       {
         "type": "select",
         "id": "discount_mode",
@@ -765,6 +809,82 @@
       }
     ]
   },
+  {
+    "name": "Pricing Policy",
+    "settings": [
+      {
+        "type": "checkbox",
+        "id": "enable_pricing_policy",
+        "label": "Enable Pricing Policy",
+        "info": "Shows a \"Comp value\" link with a popup under the price on product pages. Only appears when the product has a compare-at price.",
+        "default": true
+      },
+      {
+        "type": "text",
+        "id": "pricing_policy_title",
+        "label": "Popup heading",
+        "info": "Leave blank to use the translated \"Pricing Policy\" text for each language.",
+        "visible_if": "{{ settings.enable_pricing_policy }}"
+      },
+      {
+        "type": "text",
+        "id": "pricing_policy_subheading",
+        "label": "Popup subheading",
+        "info": "Shown under the heading. Leave blank to hide.",
+        "default": "Comparable value",
+        "visible_if": "{{ settings.enable_pricing_policy }}"
+      },
+      {
+        "type": "richtext",
+        "id": "pricing_policy_content",
+        "label": "Popup content",
+        "default": "<p>“Market Average / Comp. Value” refers to the price previously charged for this product on this website.</p><p>T&Cs apply.</p>",
+        "visible_if": "{{ settings.enable_pricing_policy }}"
+      },
+      {
+        "type": "select",
+        "id": "pricing_policy_alignment",
+        "label": "Content alignment",
+        "info": "Aligns the popup content only. The heading and subheading stay left aligned.",
+        "options": [
+          {
+            "value": "left",
+            "label": "Left"
+          },
+          {
+            "value": "center",
+            "label": "Center"
+          },
+          {
+            "value": "right",
+            "label": "Right"
+          },
+          {
+            "value": "justify",
+            "label": "Justify"
+          }
+        ],
+        "default": "left",
+        "visible_if": "{{ settings.enable_pricing_policy }}"
+      },
+      {
+        "type": "checkbox",
+        "id": "pricing_policy_show_button",
+        "label": "Show button",
+        "info": "Shows a button at the bottom of the popup that closes it. When off, a close (X) icon shows at the top right instead.",
+        "default": true,
+        "visible_if": "{{ settings.enable_pricing_policy }}"
+      },
+      {
+        "type": "text",
+        "id": "pricing_policy_button_label",
+        "label": "Button text",
+        "info": "Clicking the button closes the popup. Leave blank to use the translated \"Got it\" text for each language.",
+        "default": "Got it",
+        "visible_if": "{{ settings.enable_pricing_policy and settings.pricing_policy_show_button }}"
+      }
+    ]
+  },
   {
     "name": "Cart",
     "settings": [
```

### 2.3 `snippets/css-variables.liquid`

```diff
@@ -194,6 +194,13 @@ note that this may have impact on different places.
     --sold-out-badge-text: {% if product_sold_out_badge_brightness < 150 %}255 255 255{% else %}0 0 0{% endif %};
     --primary-badge-background: {{ settings.product_primary_badge_background.rgb }};
     --primary-badge-text: {% if product_primary_badge_brightness < 150 %}255 255 255{% else %}0 0 0{% endif %};
+    --sale-badge-background: {{ settings.sale_badge_background | default: '#FF0000' }};
+    --sale-badge-text: {{ settings.sale_badge_text | default: '#FFFFFF' }};
+
+    /* Price colors (Theme settings > Colors > Price color) */
+    --price-regular-color: {{ settings.colors_price_regular | default: '#334249' }};
+    --price-sale-color: {{ settings.colors_price_sale | default: '#FF0000' }};
+    --price-compare-color: {{ settings.colors_price_compare | default: '#686868' }};
     --star-color: {{ settings.product_rating_color.rgb }};
     --product-card-background: {{ settings.product_card_background.rgb }};
     --product-card-text: {{ settings.product_card_text_color.rgb }};
```

### 2.4 `snippets/price-list.liquid`

```diff
@@ -17,6 +17,8 @@ Supported variables
 * size: can be either empty (assumed to be normal size) or "lg"
 * form_id: if specified, the prices are updated dynamically based on the form update
 * alignment: can be "center" to align the prices
+* pricing_policy_id: optional id of the Pricing Policy popup (snippet "pricing-policy-modal"). When set (product page only),
+  a "Comp value" link is shown under the compare-at price. It hides itself when the selected variant is not on sale.
 {%- endcomment -%}
 
 {%- case size -%}
@@ -50,15 +52,28 @@ Supported variables
       {%- endif -%}
     </sale-price>
 
-    <compare-at-price {% if form_id %}form="{{ form_id }}"{% endif %} {% unless variant.compare_at_price > variant.price %}hidden{% endunless %} class="{{ compare_at_price_classes }}">
-      <span class="sr-only">{{ 'product.price.regular_price' | t }}</span>
+    <span class="price-list__compare{% if pricing_policy_id != blank %} price-list__compare--has-comp-value{% endif %}">
+      <compare-at-price {% if form_id %}form="{{ form_id }}"{% endif %} {% unless variant.compare_at_price > variant.price %}hidden{% endunless %} class="{{ compare_at_price_classes }}">
+        <span class="sr-only">{{ 'product.price.regular_price' | t }}</span>
 
-      {%- if settings.currency_code_enabled -%}
-        {{- variant.compare_at_price | money_with_currency -}}
-      {%- else -%}
-        {{- variant.compare_at_price | money -}}
+        {%- if settings.currency_code_enabled -%}
+          {{- variant.compare_at_price | money_with_currency -}}
+        {%- else -%}
+          {{- variant.compare_at_price | money -}}
+        {%- endif -%}
+      </compare-at-price>
+
+      {%- if pricing_policy_id != blank -%}
+        <button type="button" class="pricing-policy__button" aria-controls="{{ pricing_policy_id }}" aria-haspopup="dialog" aria-expanded="false">
+          {{- 'product.price.comp_value' | t -}}
+          <svg class="pricing-policy__icon" aria-hidden="true" focusable="false" width="14" height="14" viewBox="0 0 16 16" fill="none">
+            <circle cx="8" cy="8" r="7.25" stroke="currentColor" stroke-width="1.5"/>
+            <path d="M8 7v4.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
+            <circle cx="8" cy="4.75" r="0.9" fill="currentColor"/>
+          </svg>
+        </button>
       {%- endif -%}
-    </compare-at-price>
+    </span>
   {%- elsif line_item != blank -%}
     {%- comment -%}
     --------------------------------------------------------------------------------------------------------------------
```

### 2.5 `snippets/product-badges.liquid`

```diff
@@ -10,13 +10,13 @@ Supported variables
 ********************************************
 
 * product: the product to render the badges
-* types: the types of badge to output. Can be "custom", "sold_out" or "discount" (or a combination separated by comma). If nothing is set, all badges are outputted.
+* types: the types of badge to output. Can be "custom", "sold_out", "discount" or "sale" (or a combination separated by comma). If nothing is set, all badges are outputted.
 * form_id: an optional form ID to use to update the badges when a given variant changes
 * block: an optional block to output theme editor attributes
 * class: an extra class added on the container
 {%- endcomment -%}
 
-{%- assign badge_types = types | default: 'custom, sold_out, discount' | split: ',' -%}
+{%- assign badge_types = types | default: 'custom, sold_out, discount, sale' | split: ',' -%}
 {%- assign variant = product.selected_or_first_available_variant -%}
 
 {%- capture badges -%}
@@ -40,6 +40,36 @@ Supported variables
           {%- endif -%}
         {%- endif -%} {% endcomment %}
 
+      {%- when 'sale' -%}
+        {%- comment -%}
+        "Sale" badge (Theme settings > Product card > Show "Sale" badge; colors in Theme settings > Colors > Product).
+        With a form_id (product page) it follows the selected variant through the theme's <on-sale-badge> element (no
+        discount-mode attribute, so the "Sale" text is kept). Without it (product card) it uses the same rule as the
+        card price (snippet "price-list").
+        {%- endcomment -%}
+        {%- if settings.show_sale_badge -%}
+          {%- assign is_on_sale = false -%}
+
+          {%- if form_id != blank -%}
+            {%- if variant.compare_at_price > variant.price -%}
+              {%- assign is_on_sale = true -%}
+            {%- endif -%}
+          {%- elsif product.price_varies and product.compare_at_price -%}
+            {%- assign cheapest_variant = product.variants | sort: 'price' | first -%}
+            {%- if cheapest_variant.compare_at_price > cheapest_variant.price -%}
+              {%- assign is_on_sale = true -%}
+            {%- endif -%}
+          {%- elsif product.compare_at_price > product.price -%}
+            {%- assign is_on_sale = true -%}
+          {%- endif -%}
+
+          {%- if form_id != blank or is_on_sale -%}
+            <on-sale-badge {% unless is_on_sale %}hidden{% endunless %} {% if form_id != blank %}form="{{ form_id }}"{% endif %} class="badge badge--sale">
+              {{- 'product.general.sale_badge' | t -}}
+            </on-sale-badge>
+          {%- endif -%}
+        {%- endif -%}
+
       {%- when 'discount' -%}
         {%- if settings.show_discount -%}
           {%- assign is_variant_on_sale = false -%}
```

### 2.6 `snippets/product-info.liquid`

```diff
@@ -166,13 +166,35 @@
         </div>
 
       {%- when 'price' -%}
+        {%- liquid
+          comment
+            Pricing Policy ("Comp value" link + popup): main product page only, and only when at least one variant has a
+            compare-at price. The link hides itself for variants that are not on sale (see snippet "price-list").
+          endcomment
+          assign pricing_policy_id = ''
+          if settings.enable_pricing_policy and update_url
+            for pricing_variant in product.variants
+              if pricing_variant.compare_at_price > pricing_variant.price
+                assign pricing_policy_id = 'PricingPolicy-' | append: section.id
+                break
+              endif
+            endfor
+          endif
+        -%}
         <div class="product-info__price">
           <div class="rating-with-text">
             {%- render 'price-list',
               variant: product.selected_or_first_available_variant,
               form_id: product_form_id,
               size: 'lg',
-              block: block
+              block: block,
+              pricing_policy_id: pricing_policy_id
+            -%}
+            {%- render 'product-badges',
+              types: 'sale',
+              product: product,
+              form_id: product_form_id,
+              class: 'product-info__sale-badge'
             -%}
             {%- render 'product-badges',
               types: 'sold_out, discount',
@@ -206,6 +228,10 @@
           {%- endif -%}
         </div>
 
+        {%- if pricing_policy_id != blank -%}
+          {%- render 'pricing-policy-modal', id: pricing_policy_id -%}
+        {%- endif -%}
+
       {%- when 'rating' -%}
         {%- comment -%}If the previous block is of type price, then the rating has been rendered inside it so we do not render it twice{%- endcomment -%}
```

### 2.7 `assets/custom.css`

Add at the end of the file.

```css
/* =====================================================================================================================
   PRICE COLOR + PRICING POLICY ("Comp value") + SALE BADGE
   Settings: Theme settings > Colors > Product / Price color, Theme settings > Product card > Show "Sale" badge,
   Theme settings > Pricing Policy. Fonts use the theme variables (--text-font-family / --heading-font-family) and the
   theme's type classes (.h5, .text-sm); sizes are in rem like the theme. Design: snooz-Option-3.svg, policy-modal.svg, Pricing-Policy.svg
   ===================================================================================================================== */

/* ---------- Price color (all price lists) ---------- */
.price-list sale-price {
  color: var(--price-regular-color);
}

.price-list:has(compare-at-price:not([hidden])) sale-price {
  color: var(--price-sale-color);
}

.price-list compare-at-price {
  color: var(--price-compare-color);
}

/* Compare-at wrapper: invisible everywhere (quick buy, sticky bar...) unless it holds the "Comp value" link */
.price-list__compare {
  display: contents;
}

.price-list__compare--has-comp-value {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.125rem;
}

.price-list__compare--has-comp-value:has(> compare-at-price[hidden]) {
  display: none;
}

/* ---------- "Comp value" link ---------- */
.pricing-policy__button {
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-1-5);
  margin: 0;
  padding: 0;
  background: none;
  border: 0;
  cursor: pointer;
  font-family: var(--text-font-family);
  font-size: 0.75rem; /* 12px */
  font-weight: normal;
  line-height: 1;
  letter-spacing: 0;
  color: var(--price-compare-color);
  text-decoration: none;
}

.pricing-policy__button:hover {
  opacity: 0.75;
}

.pricing-policy__icon {
  flex-shrink: 0;
  width: 0.875rem;
  height: 0.875rem;
}

/* Variant without compare-at price: hide the link with the price */
compare-at-price[hidden] + .pricing-policy__button {
  display: none;
}

/* ---------- Product page price (design: big price | compare-at + "Comp value" | Sale badge) ---------- */
.product-info__price {
  --product-price-font-size: 1.875rem; /* 30px */
  --product-compare-font-size: 1.5rem; /* 24px, no "Comp value" link */
  --product-compare-stacked-font-size: 1.125rem; /* 18px, with "Comp value" link under it */
}

.product-info__price .rating-with-text {
  align-items: center;
  flex-wrap: wrap;
  column-gap: var(--spacing-3);
  row-gap: var(--spacing-2);
}

.product-info__price .price-list--lg {
  align-items: center;
  column-gap: var(--spacing-4-5);
}

.product-info__price .price-list--lg sale-price {
  font-family: var(--text-font-family);
  font-size: var(--product-price-font-size);
  font-weight: bold;
  line-height: 1;
  letter-spacing: 0;
}

.product-info__price .price-list--lg compare-at-price {
  font-family: var(--text-font-family);
  font-size: var(--product-compare-font-size);
  font-weight: normal;
  line-height: 1;
  letter-spacing: 0;
  text-decoration-thickness: 2px;
}

.product-info__price .price-list--lg .price-list__compare--has-comp-value compare-at-price {
  font-size: var(--product-compare-stacked-font-size);
  text-decoration-thickness: 1px;
}

@media screen and (max-width: 699px) {
  .product-info__price .price-list--lg compare-at-price {
    font-size: var(--product-compare-stacked-font-size);
    text-decoration-thickness: 1px;
  }
}

/* ---------- Sale badge ---------- */
.product-info__sale-badge {
  display: flex;
  align-items: center;
}

.badge.badge--sale {
  justify-content: center;
  background: var(--sale-badge-background);
  color: var(--sale-badge-text);
  border-radius: 5px;
  font-family: var(--heading-font-family);
  font-weight: 600;
  letter-spacing: 0;
  text-transform: none;
}

/* Product page: 53 x 31px, 16px semibold (design) */
.product-info__sale-badge .badge.badge--sale {
  min-height: 1.9375rem; /* 31px */
  padding: 0.1875rem 0.625rem; /* 3px 10px */
  font-size: 1rem;
  line-height: 1.5625rem;
}

/* Product cards: same badge, sized for the card */
.product-card__badge-list .badge.badge--sale {
  padding: 0.25rem 0.5rem;
  font-size: var(--text-sm);
  line-height: 1.2;
}

/* ---------- Pricing Policy popup (design: policy-modal.svg, 508px white card, 25px corners, 25% black overlay) ---------- */
.pricing-policy-modal {
  position: fixed;
  inset: 0;
  z-index: 999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem;
  visibility: hidden;
  opacity: 0;
  transition: opacity 0.3s ease, visibility 0s linear 0.3s;
}

.pricing-policy-modal[open] {
  visibility: visible;
  opacity: 1;
  transition: opacity 0.3s ease, visibility 0s linear 0s;
}

.pricing-policy-modal__overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.25);
}

.pricing-policy-modal__content {
  position: relative;
  box-sizing: border-box;
  width: 100%;
  max-width: 508px;
  height: auto;
  max-height: calc(100vh - 4rem);
  max-height: calc(100dvh - 4rem);
  overflow-y: auto;
  margin: 0;
  padding: 28px 24px 26px;
  border: 0;
  border-radius: 25px;
  background-color: #ffffff;
  color: #000000;
  font-family: var(--text-font-family);
  text-align: left;
  transform: translateY(2rem) scale(0.97);
  transition: transform 0.3s cubic-bezier(0.2, 0.8, 0.2, 1);
}

.pricing-policy-modal[open] .pricing-policy-modal__content {
  transform: translateY(0) scale(1);
}

@media screen and (min-width: 700px) {
  .pricing-policy-modal__content {
    padding: 34px 33px 32px;
  }
}

/* Heading + divider line under it (always left aligned) */
.pricing-policy-modal__heading {
  margin: 0 0 12px;
  padding-bottom: 12px;
  border-bottom: 1px solid #c0c0c0;
  font-family: var(--heading-font-family);
  font-style: var(--heading-font-style);
  font-size: 25px;
  font-weight: bold;
  line-height: 30px;
  letter-spacing: 0;
  text-transform: none;
  text-align: left;
  color: rgb(var(--text-primary)); /* Theme settings > Colors > Text */
}

/* Keep a long heading from running under the X (the divider stays full width) */
.pricing-policy-modal__content--has-icon .pricing-policy-modal__heading {
  padding-right: 36px;
}

/* Subheading (only rendered when filled in, always left aligned) */
.pricing-policy-modal__subheading {
  margin: 0 0 20px;
  font-family: var(--text-font-family);
  font-size: 16px;
  font-weight: bold;
  line-height: 21px;
  letter-spacing: 0;
  text-align: left;
  color: rgb(var(--text-primary)); /* Theme settings > Colors > Text */
}

.pricing-policy-modal__text,
.pricing-policy-modal__text p {
  font-size: 16px;
  line-height: 21px;
  letter-spacing: 0;
  color: #6f6d6d;
}

.pricing-policy-modal__text p {
  margin: 0 0 20px;
}

.pricing-policy-modal__text > :last-child {
  margin-bottom: 0;
}

.pricing-policy-modal__text strong {
  font-weight: bold;
  color: inherit;
}

/* Popup content alignment only (Theme settings > Pricing Policy > Content alignment) */
.pricing-policy-modal__text--left,
.pricing-policy-modal__text--left * {
  text-align: left;
}

.pricing-policy-modal__text--center,
.pricing-policy-modal__text--center * {
  text-align: center;
}

.pricing-policy-modal__text--right,
.pricing-policy-modal__text--right * {
  text-align: right;
}

.pricing-policy-modal__text--justify,
.pricing-policy-modal__text--justify * {
  text-align: justify;
}

/* "Got it" button: full width dark pill, closes the popup (only when "Show button" is on) */
.pricing-policy-modal__close-button {
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  width: 100%;
  height: 45px;
  min-height: 45px;
  margin: 20px 0 0;
  padding: 0 24px;
  border: 0;
  border-radius: 999px;
  background-color: #242735;
  color: #ffffff;
  font-family: var(--text-font-family);
  font-size: 17px;
  font-weight: bold;
  line-height: 1.2;
  letter-spacing: 0;
  text-align: center;
  text-transform: none;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.pricing-policy-modal__close-button:hover {
  opacity: 0.88;
}

.pricing-policy-modal__close-button:focus-visible {
  outline: 2px solid #242735;
  outline-offset: 3px;
}

/* Close X (only when "Show button" is off): 16px black X in line with the heading, 44px tap area */
.pricing-policy-modal__close {
  position: absolute;
  top: 21px;
  right: 12px;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  color: #000000;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.pricing-policy-modal__close svg {
  width: 16px;
  height: 16px;
}

.pricing-policy-modal__close:hover {
  opacity: 0.6;
}

@media screen and (min-width: 700px) {
  .pricing-policy-modal__close {
    top: 27px;
    right: 21px;
  }
}

/* Stop the page shifting sideways when the scrollbar is hidden */
html {
  scrollbar-gutter: stable;
}

@media (prefers-reduced-motion: reduce) {
  .pricing-policy-modal,
  .pricing-policy-modal[open],
  .pricing-policy-modal__content {
    transition: none;
  }
}
```

### 2.8 `assets/custom.js`

Add at the end of the file.

```js
/*
 * Pricing Policy popup ("Comp value" link on the product page, snippet "pricing-policy-modal").
 * Extends the theme's own DialogElement (theme.js), so it gets the theme's focus trap, Esc key, scroll lock and
 * [aria-controls] open/close toggles. Only adds: centered layout with CSS transition, overlay/close-button clicks.
 */
(function () {
  if (!window.customElements || window.customElements.get('pricing-policy-modal')) return;

  window.customElements.whenDefined('dialog-element').then(function () {
    if (window.customElements.get('pricing-policy-modal')) return;

    var DialogElement = window.customElements.get('dialog-element');
    var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    class PricingPolicyModal extends DialogElement {
      connectedCallback() {
        super.connectedCallback();
        this.setAttribute('aria-modal', 'true');

        this.addEventListener('click', (event) => {
          if (event.target.closest('[data-pricing-policy-close]')) {
            event.preventDefault();
            this.hide();
          }
        }, { signal: this._abortController.signal });
      }

      get shouldLock() {
        return true;
      }

      /* Move to <body> while open so no transformed/sticky parent can clip the fixed popup */
      get shouldAppendToBody() {
        return true;
      }

      get initialFocus() {
        return this.querySelector('.pricing-policy-modal__close-button, .pricing-policy-modal__close') || this;
      }

      _showTransition() {
        return new Promise((resolve) => setTimeout(resolve, reduceMotion ? 0 : 300));
      }

      _hideTransition() {
        return new Promise((resolve) => setTimeout(resolve, reduceMotion ? 0 : 300));
      }
    }

    window.customElements.define('pricing-policy-modal', PricingPolicyModal);
  });
})();
```

### 2.9 `locales/*.json`

Add four keys to each file: `product.general.sale_badge`, `product.price.comp_value`, `product.price.pricing_policy` and `product.price.pricing_policy_close`. Example from `en.default.json`:

```diff
@@ -88,6 +88,7 @@
       "added_to_cart": "Added to your cart!",
       "sold_out_badge": "Sold out",
       "on_sale_badge": "On sale",
+      "sale_badge": "Sale",
       "discount_badge_html": "Save {{ savings }}",
       "sku": "SKU:",
       "variant": "Variant",
@@ -109,7 +110,10 @@
     "price": {
       "regular_price": "Regular price",
       "sale_price": "Sale price",
-      "from_price_html": "From {{ price_min }}"
+      "from_price_html": "From {{ price_min }}",
+      "comp_value": "Comp value",
+      "pricing_policy": "Pricing Policy",
+      "pricing_policy_close": "Got it"
     },
     "quantity": {
       "label": "Quantity",
```

| File | `sale_badge` | `comp_value` | `pricing_policy` | `pricing_policy_close` |
| --- | --- | --- | --- | --- |
| `ar.json` | تخفيض | القيمة المرجعية | سياسة التسعير | فهمت |
| `cs.json` | Výprodej | Srovnávací hodnota | Cenová politika | Rozumím |
| `da.json` | Udsalg | Sammenligningsværdi | Prispolitik | Forstået |
| `de.json` | Sale | Vergleichswert | Preisrichtlinie | Verstanden |
| `el.json` | Έκπτωση | Συγκριτική αξία | Πολιτική τιμών | Κατάλαβα |
| `en.default.json` | Sale | Comp value | Pricing Policy | Got it |
| `es.json` | Oferta | Valor comparativo | Política de precios | Entendido |
| `fi.json` | Ale | Vertailuarvo | Hinnoittelukäytäntö | Selvä |
| `fr.json` | Promo | Valeur comparative | Politique tarifaire | Compris |
| `he.json` | מבצע | ערך להשוואה | מדיניות תמחור | הבנתי |
| `it.json` | Saldi | Valore comparativo | Politica dei prezzi | Ho capito |
| `ja.json` | セール | 比較価格 | 価格ポリシー | 了解しました |
| `ko.json` | 세일 | 비교 가격 | 가격 정책 | 확인 |
| `lt.json` | Išpardavimas | Palyginamoji vertė | Kainodaros politika | Supratau |
| `lv.json` | Izpārdošana | Salīdzināmā vērtība | Cenu politika | Sapratu |
| `nb.json` | Salg | Sammenligningsverdi | Prispolicy | Skjønner |
| `nl.json` | Sale | Vergelijkingswaarde | Prijsbeleid | Begrepen |
| `pl.json` | Wyprzedaż | Wartość porównawcza | Polityka cenowa | Rozumiem |
| `pt-BR.json` | Promoção | Valor comparativo | Política de preços | Entendi |
| `ro.json` | Reducere | Valoare comparativă | Politica de prețuri | Am înțeles |
| `ru.json` | Распродажа | Сравнительная стоимость | Ценовая политика | Понятно |
| `sk.json` | Výpredaj | Porovnávacia hodnota | Cenová politika | Rozumiem |
| `sl.json` | Razprodaja | Primerjalna vrednost | Cenovna politika | Razumem |
| `sv.json` | Rea | Jämförelsevärde | Prispolicy | Uppfattat |
| `tr.json` | İndirim | Karşılaştırma değeri | Fiyatlandırma politikası | Anladım |
| `uk.json` | Розпродаж | Порівняльна вартість | Цінова політика | Зрозуміло |
| `zh-CN.json` | 促销 | 参考价值 | 定价政策 | 知道了 |
| `zh-TW.json` | 特價 | 參考價值 | 定價政策 | 知道了 |

---

## After the transfer

In the theme editor on the copy:

1. Open Theme settings > Pricing Policy and confirm **Enable Pricing Policy** is on.
2. Check **Content alignment**. A value saved earlier (for example Justify) overrides the new Left default.
3. Check the popup heading, subheading and content. Saved values override the new defaults, so update them by hand if the store should use the new text.
4. Leave **Show button** on and check **Button text** shows "Got it".

Then test:

- [ ] Product on sale: sale price color, crossed-out price, "Comp value" link and "Sale" badge all show
- [ ] Product not on sale: no "Comp value" link and no "Sale" badge
- [ ] Switching between sale and non-sale variants updates the price, link and badge
- [ ] Popup matches `policy-modal.svg`: 508px white card, 25px corners, heading with grey divider, bold subheading, grey content, dark "Got it" pill
- [ ] Heading and subheading use the store text color (change Theme settings > Colors > Text and both follow)
- [ ] "Got it", the overlay and the Esc key each close the popup
- [ ] Show button off: button gone, X at the top right closes the popup, Button text field hidden in the editor
- [ ] Button text blank: the button shows the translated "Got it"
- [ ] Left, Center, Right and Justify each change only the popup content; heading and subheading stay left
- [ ] Page does not shift sideways when the popup opens
- [ ] Product cards, quick buy, cart and mobile view look correct

Publish the copy when every check passes. To roll back, publish the previous theme again.
