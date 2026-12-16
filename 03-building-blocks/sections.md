# Sections

> Sections are the big, movable parts of a page that merchants can add, remove, reorder and edit.

## Overview

A section is a Liquid file in the `sections/` folder: a hero banner, a product grid, a testimonials slider. Each one is a reusable module. Merchants place sections on pages through the theme editor, and change their content without touching code.

## What's inside a section file

A section file has three parts: the markup, its own CSS and JS, and a schema that describes it to the theme editor.

```liquid
{% comment %} sections/hero-banner.liquid {% endcomment %}

{%- comment -%} 1. Markup {%- endcomment -%}
<div class="hero">
  <h2>{{ section.settings.heading }}</h2>
  <a href="{{ section.settings.button_link }}">{{ section.settings.button_label }}</a>
</div>

{%- comment -%} 2. CSS and JS {%- endcomment -%}
{% stylesheet %}
  .hero { padding: 4rem 1rem; text-align: center; }
{% endstylesheet %}

{%- comment -%} 3. Schema {%- endcomment -%}
{% schema %}
{
  "name": "Hero banner",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "Welcome" },
    { "type": "text", "id": "button_label", "label": "Button label", "default": "Shop now" },
    { "type": "url", "id": "button_link", "label": "Button link" }
  ],
  "presets": [{ "name": "Hero banner" }]
}
{% endschema %}
```

⚠️ A section can have only one `{% schema %}`, it must be valid JSON, and Liquid doesn't work inside it.

All schema options are covered in [04 · Customization](../04-customization/README.md).

## The `section` object

Inside a section, the `section` object holds its settings and its unique ID.

```liquid
<h2>{{ section.settings.heading }}</h2>

<div id="hero-{{ section.id }}">
```

💡 Use `section.id` when the same section appears twice on a page, so each copy gets its own ID for CSS or JavaScript.

⚠️ Variables you `assign` outside a section can't be seen inside it. Only global objects, like `shop` and `cart`, are available everywhere.

## Making it addable in the theme editor

Merchants can only add a section from the theme editor if it has `presets` in its schema.

```json
"presets": [{ "name": "Hero banner" }]
```

⚠️ A section without presets doesn't show up in the "Add section" list. It has to be added to a JSON template by hand, and merchants can't remove it from the theme editor.

## Three ways to put a section on a page

| Way | How | Merchants can move or remove it? |
|---|---|---|
| **JSON template** | Listed in `templates/*.json` | Yes |
| **Section group** | Listed in `sections/header-group.json` or `footer-group.json` | Yes |
| **Static** | `{% section 'hero-banner' %}` in a Liquid file | No |

⚠️ Avoid static sections. Merchants can't remove or reorder them, and if one appears in several places, it's still a single section: changing its settings changes it everywhere.

## Limiting where a section can be used

`enabled_on` and `disabled_on` in the schema control which templates or section groups a section can be added to.

```json
"enabled_on": {
  "templates": ["product"]
}
```

```json
"disabled_on": {
  "groups": ["header", "footer"]
}
```

⚠️ Use only one of them in a section, not both. Group names are `header`, `footer`, `aside`, or a custom group like `custom.sidebar`.

## Sections in the theme editor

When a merchant changes a setting, the theme editor reloads only that section's HTML, not the whole page.

⚠️ JavaScript that runs on page load won't run again for the new HTML. Listen for the theme editor's events, like `shopify:section:load`, to set the section up again.

```js
document.addEventListener('shopify:section:load', (event) => {
  initSlider(event.target);
});
```

## Limits

- Up to 25 sections per JSON template or section group
- Up to 50 blocks per section

---

[Sections reference](https://shopify.dev/docs/storefronts/themes/architecture/sections)

[← Previous: JSON templates](../02-theme-structure/json-templates.md) · [Next: Theme blocks →](theme-blocks.md)
