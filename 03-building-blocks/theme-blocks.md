# Theme blocks

> Theme blocks are small, reusable pieces, like a heading or a button, that any section in the theme can use.

## Overview

A section is the big part of a page. Blocks are the pieces inside it: a heading, a paragraph, a button, a price.

Older themes like Dawn define blocks *inside* each section's schema, so a block belongs to one section only. Theme blocks live in their own files in the `blocks/` folder, so you write a block once and every section can use it. This is the architecture Horizon is built on.

## A block file

Each theme block is a `.liquid` file in `blocks/`, with the same parts as a section: markup, optional CSS, and a schema.

```liquid
{% comment %} blocks/text.liquid {% endcomment %}
<div class="text-block text-{{ block.settings.alignment }}">
  {{ block.settings.text }}
</div>

{% stylesheet %}
  .text-block { margin-block: 1rem; }
{% endstylesheet %}

{% schema %}
{
  "name": "Text",
  "settings": [
    { "type": "richtext", "id": "text", "label": "Text", "default": "<p>Write something</p>" },
    { "type": "text_alignment", "id": "alignment", "label": "Alignment", "default": "left" }
  ],
  "presets": [{ "name": "Text" }]
}
{% endschema %}
```

Inside a block, the `block` object holds its settings, like `block.settings.text`. The parent `section` object and global objects are available too.

⚠️ A block without `presets` doesn't show up in the theme editor's block picker, so merchants can't add it.

## Letting a section accept theme blocks

Add `@theme` to the section's `blocks` in the schema. Add `@app` too if apps should be able to add their blocks.

```json
"blocks": [{ "type": "@theme" }, { "type": "@app" }]
```

## Rendering the blocks

`{% content_for 'blocks' %}` outputs all the blocks a merchant added, in the order saved in the JSON template.

```liquid
{% comment %} sections/custom-section.liquid {% endcomment %}
<div class="custom-section">
  {% content_for 'blocks' %}
</div>

{% schema %}
{
  "name": "Custom section",
  "blocks": [{ "type": "@theme" }],
  "presets": [{ "name": "Custom section" }]
}
{% endschema %}
```

⚠️ A section can either define its own blocks in its schema or accept theme blocks, not both.

## Static blocks

Sometimes a block must always be in a fixed place, like the price on a product page. Render it directly with `content_for 'block'`, giving its `type` (the file name in `blocks/`) and an `id` you choose.

```liquid
{% content_for 'block', type: 'text', id: 'intro-text' %}
```

Merchants can edit and hide a static block, but they can't remove, duplicate or move it.

⚠️ The `id` is required, and it must be a fixed string you write, not a variable.

💡 Static blocks don't count toward the section's `max_blocks` limit.

## Variables don't go in

⚠️ A theme block can't see variables created outside it, and you can't pass variables to it the way you pass them to a snippet with `render`. Everything a block needs must come from its own settings, the `section` object or global objects.

If you need to pass data in, use a [snippet](snippets.md) instead.

---

[Theme blocks reference](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks)

[← Previous: Sections](sections.md)
