# Syntax: output vs tags

> Liquid has two kinds of delimiters: one prints things, the other runs logic.

## Overview

Liquid is the template language of Shopify themes. It mixes with HTML: Shopify runs the Liquid on the server, and the browser only ever sees the HTML it produces.

| Syntax | Delimiters | Does |
|---|---|---|
| **Output** | `{{ ... }}` | Prints a value |
| **Tags** | `{% ... %}` | Runs logic, prints nothing by itself |

## Output

Double curly braces print a value, usually from an [object](objects.md). Add [filters](filters.md) to change how it looks.

```liquid
<h1>{{ product.title }}</h1>
<p>{{ product.price | money }}</p>
```

💡 If the value is empty, output prints nothing. It doesn't break the page.

## Tags

Curly brace and percent sign run logic: conditions, loops, variables. The tag itself never shows up on the page.

```liquid
{% if product.available %}
  <button>Add to cart</button>
{% endif %}
```

⚠️ Most tags need a closing tag: `if` → `endif`, `for` → `endfor`, `capture` → `endcapture`. Forgetting it causes a Liquid error.

💡 Some tags stand alone and never close: `assign`, `render`, `increment`, `break`, `continue`, `echo`.

All tags are explained in [Tags](tags.md).

## Whitespace control

Tags leave empty lines and spaces in the HTML where they were. Add a dash `-` inside the delimiters to remove the whitespace on that side.

```liquid
{%- if product.available -%}
  In stock
{%- endif -%}
```

The dash works with output too: `{{- product.title -}}`.

💡 Useful inside HTML attributes and in `capture`, where extra spaces can break a class name or a value.

## Data types

Liquid values can be strings, numbers, booleans, `nil` (nothing), or arrays (lists).

```liquid
{% assign name = 'Rose Oud' %}
{% assign stock = 12 %}
{% assign on_sale = true %}
{% assign sizes = 'S,M,L' | split: ',' %}
```

⚠️ You can't write an array directly, like `['S', 'M', 'L']`. Build it from a string with the `split` filter.

## Comments

Notes that never reach the page.

```liquid
{% # One-line comment %}

{% comment %}
  A longer comment
  over several lines
{% endcomment %}
```

## Where Liquid works

Liquid runs only in `.liquid` files: layouts, sections, blocks, snippets and Liquid templates.

⚠️ JSON templates (`templates/*.json`) and `config/*.json` can't contain Liquid. They only store data.

⚠️ Plain `.css` and `.js` files in `assets/` don't run Liquid. Pass values from settings through `{% style %}` or `data-` attributes instead.

---

[Liquid basics reference](https://shopify.dev/docs/api/liquid/basics)

[← Back to contents](../README.md) · [Next: Objects →](objects.md)
