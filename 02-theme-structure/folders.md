# Theme folders

> Every Shopify theme has the same set of folders, and each one has a single job.

## Overview

A theme is a set of files in fixed folders. Shopify knows what to do with a file from the folder it sits in, so you can't rename folders or invent new ones.

```
your-theme/
├── layout/      the page shell
├── templates/   one per page type
├── sections/    the big, movable parts of a page
├── blocks/      reusable pieces inside sections
├── snippets/    reusable code
├── assets/      CSS, JS, images, fonts
├── config/      theme settings
└── locales/     translations
```

⚠️ Folders can't have subfolders, except `templates/customers/` and `templates/metaobject/`. A file in `snippets/cards/product-card.liquid` won't work. Use clear names instead, like `snippets/card-product.liquid`.

## How they fit together

A page is built from the outside in:

```
layout/theme.liquid              the shell: <html>, <head>, header and footer
 └── templates/product.json      which sections this page type has
      └── sections/main-product.liquid
           ├── blocks/price.liquid
           └── snippets/icon.liquid
```

## `layout/`

The basic skeleton every page shares: `<html>`, `<head>`, and the header and footer. Most themes have one main file, `theme.liquid`.

```liquid
<!doctype html>
<html lang="{{ request.locale.iso_code }}">
  <head>
    {{ content_for_header }}
  </head>
  <body>
    {{ content_for_layout }}
  </body>
</html>
```

⚠️ `{{ content_for_header }}` and `{{ content_for_layout }}` are required in `theme.liquid`. The first goes inside `<head>` and loads Shopify's scripts and apps. The second goes inside `<body>` and is where each page's content appears.

## `templates/`

One file per page type: `product.json`, `collection.json`, `index.json` (the home page), `cart.json` and so on. A template lists which sections appear on that page, in which order.

💡 You can make more than one template for the same page type, like `product.perfume.json`. Merchants then choose it per product in the admin.

⚠️ Templates are JSON, not Liquid. A few must stay `.liquid`, like `gift_card.liquid` and `robots.txt.liquid`.

## `sections/`

The big, custom parts of a page: a hero banner, a product grid, a testimonials slider. Merchants can add, remove, reorder and edit them in the theme editor.

💡 This folder also holds section groups, like `header-group.json` and `footer-group.json`, which control the header and footer areas.

## `blocks/`

Theme blocks: smaller reusable pieces, like a heading, a button or a price, that can be added inside sections and even inside other blocks. This folder is part of the newest theme architecture, used by themes like Horizon.

## `snippets/`

Reusable components in code: a product card, an icon, a price. You call them with `{% render %}`.

```liquid
{% render 'card-product', product: product %}
```

⚠️ Merchants never see snippets in the theme editor. If something needs settings, make it a section or a block.

## `assets/`

Static files: CSS, JavaScript, images, fonts. Load them with the `asset_url` filter.

```liquid
{{ 'base.css' | asset_url | stylesheet_tag }}
```

## `config/`

Theme-wide settings, like colors, fonts and social links. It has two files:

- `settings_schema.json`: **defines** which settings exist in the theme editor
- `settings_data.json`: **stores** the values the merchant chose

⚠️ Don't edit `settings_data.json` by hand. The theme editor overwrites it every time a merchant saves.

## `locales/`

Translation files, one per language: `en.default.json`, `ar.json`, `fr.json`. Use them with the `t` filter instead of hardcoding text.

```liquid
{{ 'products.product.add_to_cart' | t }}
```

More in [Translations](../04-customization/translations.md).

---

[Theme architecture reference](https://shopify.dev/docs/storefronts/themes/architecture)

[← Previous: Operators](../01-liquid/operators.md) · [Next: Layout →](layout.md)
