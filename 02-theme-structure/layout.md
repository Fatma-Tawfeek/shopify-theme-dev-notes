# Layout

> The layout is the shell that wraps every page: `<html>`, `<head>`, and the header and footer.

## Overview

Every page in the store shares the same outer structure. Instead of repeating it in every template, you write it once in a layout file in the `layout/` folder. Each page's own content is then placed inside it.

## `theme.liquid`

The default layout, used by every page unless you say otherwise. Every theme must have it.

```liquid
<!doctype html>
<html lang="{{ request.locale.iso_code }}">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ page_title }}</title>
    {{ 'base.css' | asset_url | stylesheet_tag }}

    {{ content_for_header }}
  </head>

  <body class="template-{{ template.name }}">
    {% sections 'header-group' %}

    <main>
      {{ content_for_layout }}
    </main>

    {% sections 'footer-group' %}
  </body>
</html>
```

## The two required objects

- `{{ content_for_header }}` goes inside `<head>`. It loads the scripts Shopify and installed apps need.
- `{{ content_for_layout }}` goes inside `<body>`. It's where each page's content appears: the product page on a product, the cart on the cart page.

⚠️ If either one is missing from `theme.liquid`, Shopify won't let you save the file, in the code editor or with Shopify CLI.

💡 Put the CSS and fonts the page needs first above `content_for_header`. Shopify can start sending the page to the browser from that point, so they load sooner.

## Header and footer

The header and footer appear on every page, so they live in the layout, not in templates. The `sections` tag renders a section group: a set of sections merchants can edit together in the theme editor.

```liquid
{% sections 'header-group' %}
{% sections 'footer-group' %}
```

The groups are defined in `sections/header-group.json` and `sections/footer-group.json`.

## Styling one page type

`template.name` tells you which page type is showing. Add it as a class on `<body>` to target a page type from CSS.

```liquid
<body class="template-{{ template.name }}">
```

```css
.template-product main { padding-top: 0; }
```

## Alternate layouts

Some pages need a different shell, like a landing page without the normal header. Make another file in `layout/`, such as `layout/landing.liquid`, then choose it per template.

In a JSON template, set the `layout` key:

```json
{
  "layout": "landing",
  "sections": { },
  "order": [ ]
}
```

In a Liquid template, use the `layout` tag:

```liquid
{% layout 'landing' %}
```

💡 Most themes already have a second layout, `layout/password.liquid`, for the "coming soon" page a store shows before it opens.

---

[Layouts reference](https://shopify.dev/docs/storefronts/themes/architecture/layouts)

[← Previous: Theme folders](folders.md) · [Next: JSON templates →](json-templates.md)
