# JSON templates

> A JSON template is a list of the sections on a page type, in order, with their settings.

## Overview

Each page type, like a product page or the home page, has a template in `templates/`. In Online Store 2.0 themes, templates are JSON files: they don't hold any HTML themselves, they only say which sections appear and in what order. That's what lets merchants add, remove and reorder sections in the theme editor.

## A basic template

`templates/product.json` with two sections:

```json
{
  "sections": {
    "main": {
      "type": "main-product",
      "settings": {}
    },
    "recommendations": {
      "type": "product-recommendations",
      "settings": {
        "heading": "You may also like"
      }
    }
  },
  "order": ["main", "recommendations"]
}
```

- `sections`: every section on the page. The key (`main`) is an ID you choose, and `type` is the section's file name in `sections/`, without `.liquid`.
- `order`: the section IDs in the order they appear on the page.

⚠️ Every ID in `order` must exist in `sections`, and each ID can be used only once in the template.

## All the keys

| Key | Required | Does |
|---|---|---|
| `sections` | Yes | The sections on the page, with their settings and blocks |
| `order` | Yes | The order the sections appear in |
| `layout` | No | The layout file to use. Defaults to `theme.liquid` |
| `wrapper` | No | An HTML tag that wraps all sections: `div`, `main` or `section` |

```json
{
  "layout": "landing",
  "wrapper": "main",
  "sections": { },
  "order": [ ]
}
```

⚠️ Setting `"layout": false` removes the layout, but a template without a layout can't be edited in the theme editor.

## Blocks inside a section

A section in the template can store its blocks, in the same way: an object of blocks, and the order they appear in.

```json
"main": {
  "type": "main-product",
  "blocks": {
    "title": { "type": "title" },
    "price": { "type": "price" },
    "buy": { "type": "buy-buttons" }
  },
  "block_order": ["title", "price", "buy"]
}
```

## Hiding a section

Set `disabled` to `true` to hide a section from the page without deleting it. Merchants can still edit it in the theme editor.

```json
"recommendations": {
  "type": "product-recommendations",
  "disabled": true
}
```

## Alternate templates

You can have more than one template for the same page type. Add a name between the type and `.json`:

```
templates/product.json            the default product template
templates/product.perfume.json    an alternate one
```

Merchants then choose the template for each product in the Shopify admin.

## Limits

- Up to 25 sections per template
- Up to 50 blocks per section
- Up to 1,000 JSON templates per theme

## Gotchas

⚠️ A template can be JSON or Liquid, not both. If `product.liquid` exists, you can't add `product.json`.

⚠️ When merchants change sections in the theme editor, those changes are saved into the JSON template. Run `shopify theme pull` before you edit a template locally, or pushing your copy will overwrite their changes.

💡 You rarely write a template by hand from scratch. Add sections in the theme editor, then pull the theme to see the JSON it created.

---

[JSON templates reference](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates)

[← Previous: Layout](layout.md) · [Next: Sections →](../03-building-blocks/sections.md)
