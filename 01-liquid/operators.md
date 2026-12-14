# Operators and truthy values

> Operators compare values inside `if`, `unless` and `case`, and decide what counts as true.

## Overview

Every condition in Liquid is built from operators: is the price above 100, does the product have the "sale" tag, is the customer logged in.
Knowing what Liquid treats as true or false matters just as much, because it's not the same as in JavaScript.

## Comparison operators

Compare two values.

| Operator | Means |
|---|---|
| `==` | equals |
| `!=` | does not equal |
| `>` `<` | greater than, less than |
| `>=` `<=` | greater or equal, less or equal |

```liquid
{% if product.price > 10000 %}
  <span>Free shipping</span>
{% endif %}

{% if product.type != 'Gift card' %}
  <span>Returns accepted</span>
{% endif %}
```

⚠️ Text comparisons are case-sensitive: `'Sale' == 'sale'` is false. Use `downcase` first when the case might differ.

## Logical operators

Combine conditions with `and` and `or`.

```liquid
{% if product.available and product.compare_at_price > product.price %}
  <span>On sale</span>
{% endif %}

{% if customer or settings.show_prices_to_guests %}
  {{ product.price | money }}
{% endif %}
```

⚠️ Liquid has no parentheses in conditions, and it reads `and` / `or` from right to left. When a condition gets long, split it into nested `if` tags.

💡 There's no `not` operator. Use `unless` or `!=` instead.

## `contains`

Checks if a string has a piece of text, or if an array has a string.

```liquid
{% if product.title contains 'Oud' %}
  <span>Signature scent</span>
{% endif %}

{% if product.tags contains 'sale' %}
  <span>Sale</span>
{% endif %}
```

⚠️ `contains` only works with strings. It can't check if an array has an object, like `collection.products contains product`.

## Truthy and falsy

In a condition, only two values count as false: `false` and `nil` (nothing). Everything else is true, including an empty string, `0` and an empty array.

```liquid
{% assign title = '' %}
{% if title %}
  This shows, even though the title is empty.
{% endif %}
```

⚠️ An empty text setting is still true. Use `blank` to check if a value is empty:

```liquid
{% if section.settings.heading != blank %}
  <h2>{{ section.settings.heading }}</h2>
{% endif %}
```

💡 `blank` covers an empty string, `nil`, `false` and an empty array, so it's the safest check for settings.

---

[Liquid operators reference](https://shopify.dev/docs/api/liquid/basics#operators)

[← Previous: Filters](filters.md) · [Next: Theme folders →](../02-theme-structure/folders.md)
