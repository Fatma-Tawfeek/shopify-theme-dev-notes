# Filters

> Filters are small functions that change how data looks before it's shown.

## Overview

A filter takes a value, changes its format, and prints the result. The original data doesn't change.
Write the value, then a pipe `|`, then the filter. Some filters take a parameter after a colon.

```liquid
{{ value | filter }}
{{ value | filter: parameter }}
```

## Money filters

Turn a price in cents into a formatted price.

```liquid
{{ product.price }}                           → 9995
{{ product.price | money }}                   → $99.95
{{ product.price | money_with_currency }}     → $99.95 USD
```

> [!WARNING]
> The format comes from the store's currency settings, not from your code. The same filter shows `99.95 EGP` in an Egyptian store.

## String filters

Change text: case, length, and parts of it.

```liquid
{{ 'Hello, world. Goodbye world' | remove: 'world' }}        → Hello, . Goodbye
{{ 'Hello, world. Goodbye world' | remove_first: 'world' }}  → Hello, . Goodbye world
{{ 'hello' | upcase }}                                       → HELLO
{{ product.title | truncate: 20 }}                           → Rose Oud Eau de P...
{{ 'Summer Sale' | handleize }}                              → summer-sale
```

> [!WARNING]
> `remove` deletes every match, not just the first one. Use `remove_first` to delete only the first.

## Array filters

Work with lists, like a product's tags.

```liquid
{{ product.tags }}                   → Tag1Tag2Tag3
{{ product.tags | join: ', ' }}      → Tag1, Tag2, Tag3
{{ product.tags | size }}            → 3
{{ product.tags | first }}           → Tag1
```

> [!WARNING]
> Printing a list without `join` glues the items together with no spaces.

## Math filters

Do calculations and rounding.

```liquid
{{ 4.6 | floor }}             → 4
{{ 4.2 | ceil }}              → 5
{{ 4.5 | round }}             → 5
{{ 10 | plus: 5 }}            → 15
{{ 7 | divided_by: 2 }}       → 3
{{ 7 | divided_by: 2.0 }}     → 3.5
```

> [!WARNING]
> Dividing by a whole number rounds down: `7 | divided_by: 2` gives `3`. Divide by `2.0` to keep the decimal.

## Media filters

Turn an image into a URL or a full `<img>` tag.

```liquid
{{ product.featured_image }}
→ products/rose-oud.jpg

{{ product.featured_image | image_url: width: 600 }}
→ //cdn.shopify.com/s/files/.../rose-oud.jpg?width=600

{{ product.featured_image | image_url: width: 600 | image_tag }}
→ <img src="..." srcset="..." width="600" height="600" alt="Rose Oud">
```

> [!WARNING]
> `image_url` needs a `width` or a `height`. Without one, Shopify returns an error.

> [!TIP]
> `image_tag` adds `srcset`, `width`, `height` and `alt` for you, which helps both speed and accessibility.

## URL and HTML filters

Build links and load files from the `assets/` folder.

```liquid
{{ 'Shop now' | link_to: collection.url }}
→ <a href="/collections/perfumes">Shop now</a>

{{ 'base.css' | asset_url | stylesheet_tag }}
→ <link href="//cdn.shopify.com/.../base.css" rel="stylesheet">

{{ 'cart.js' | asset_url | script_tag }}
→ <script src="//cdn.shopify.com/.../cart.js"></script>
```

## Date filter

Formats a date. Use `'now'` for the current date.

```liquid
{{ article.published_at | date: '%B %d, %Y' }}   → December 12, 2026
{{ 'now' | date: '%Y' }}                         → 2026
```

## Chaining filters

You can use more than one filter on the same value. They run from left to right, and each filter gets the result of the one before it.

```liquid
{{ product.price | money | append: ' (VAT included)' }}
→ 9995 → $99.95 → $99.95 (VAT included)

{{ product.tags | join: ', ' | upcase }}
→ Tag1 Tag2 Tag3 → Tag1, Tag2, Tag3 → TAG1, TAG2, TAG3
```

> [!WARNING]
> Order matters. `{{ product.price | append: ' (VAT included)' | money }}` breaks, because `money` gets text instead of a number.

---

Translation filter `t`: see [Translations](../04-customization/translations.md) · [Liquid filters reference](https://shopify.dev/docs/api/liquid/filters)

[← Back to contents](../README.md)
