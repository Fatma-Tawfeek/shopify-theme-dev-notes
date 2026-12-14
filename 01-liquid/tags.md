# Tags

> Tags are the logic of Liquid: conditions, loops, variables and more.

## Overview

Liquid has two kinds of syntax:

| Syntax | Delimiters | Does |
|---|---|---|
| **Output** | `{{ ... }}` | Prints a value, usually from an [object](objects.md) |
| **Tags** | `{% ... %}` | Runs logic and prints nothing by itself |

Tags decide *what* gets shown: a "Sold out" badge only when a product is unavailable, a list of products in a collection, a snippet reused across sections.

```liquid
{{ product.title }}
{% if product.available %} ... {% endif %}
```

## Conditional tags

`if`, `unless` and `case` show content only when a condition is true.

```liquid
{% if product.available %}
  <button>Add to cart</button>
{% else %}
  <span>Sold out</span>
{% endif %}

{% unless customer %}
  <a href="{{ routes.account_login_url }}">Log in</a>
{% endunless %}

{% case product.type %}
  {% when 'Perfume' %}
    <p>Free sample included</p>
  {% else %}
    <p>Free shipping over $50</p>
{% endcase %}
```

💡 `unless` means "if not". `{% unless customer %}` reads easier than `{% if customer == blank %}`.

## Iteration tags

### `for`

Loops through a list. Inside it, `forloop` tells you the current position.

```liquid
{% for item in collection.products %}
  <p>{{ forloop.index }}. {{ item.title }}</p>
{% endfor %}
```

⚠️ A loop over `collection.products` stops at 50 items unless you wrap it in `paginate`.

### `continue` and `break`

`continue` skips the current item. `break` stops the loop.

```liquid
{% for item in collection.products %}
  {% unless item.available %}{% continue %}{% endunless %}
  <p>{{ item.title }}</p>
  {% if forloop.index == 4 %}{% break %}{% endif %}
{% endfor %}
```

⚠️ `forloop.index` counts every item, including the ones you skipped. This loop stops at the 4th product in the collection, not after showing 4 available ones.

### `paginate`

Splits a long list into pages.

```liquid
{% paginate collection.products by 12 %}
  {% for item in collection.products %}
    <p>{{ item.title }}</p>
  {% endfor %}
  {{ paginate | default_pagination }}
{% endpaginate %}
```

⚠️ The tag is `paginate`, not `pagination`.

### `tablerow`

Loops through a list and builds an HTML table.

```liquid
<table>
  {% tablerow item in collection.products cols: 3 %}
    {{ item.title }}
  {% endtablerow %}
</table>
```

⚠️ `tablerow` outputs the `<tr>` and `<td>` tags itself, so put it inside a `<table>`. Modern themes like Horizon rarely use it and build layouts with a plain `for` loop instead.

## Variable tags

### `assign`

Stores a single value.

```liquid
{% assign sale_label = 'On sale' %}
<span>{{ sale_label }}</span>
```

### `capture`

Stores a whole block of content, built from several values, tags or HTML.

```liquid
{%- capture welcome -%}
  Hi {{ customer.first_name }}, you have {{ cart.item_count }} items in your cart.
{%- endcapture -%}
<p>{{ welcome }}</p>
```

⚠️ `capture` keeps the spaces and line breaks inside it. Write `{%- capture -%}` with dashes, or print it with `| strip`.

### `increment`

Creates a counter that goes up by one each time you call it.

```liquid
{% increment card_id %}  {% comment %} 0 {% endcomment %}
{% increment card_id %}  {% comment %} 1 {% endcomment %}
```

## Theme tags

### `render`

Brings a snippet into the page, usually inside a section.

```liquid
{% render 'price', product: product %}
```

⚠️ A rendered snippet can't see your variables. Pass everything it needs, like `product: product` above.

⚠️ Use `render`, not `include`. `include` is deprecated.

### `section`, `layout` and `content_for`

`section` adds a section to a Liquid file, `layout` picks the layout file a template uses, and `content_for` renders theme blocks or the page content. These are covered in [02 · Theme structure](../02-theme-structure/README.md) and [03 · Building blocks](../03-building-blocks/README.md).

### `stylesheet` and `javascript`

Hold a section's, block's or snippet's own CSS and JS. Shopify bundles them and loads them once.

```liquid
{% stylesheet %}
  .featured-product { padding: 2rem; }
{% endstylesheet %}

{% javascript %}
  console.log('Featured product loaded');
{% endjavascript %}
```

⚠️ Liquid doesn't work inside `stylesheet` or `javascript`. For CSS that depends on settings, use `style` (below).

## HTML tags

### `form`

Generates Shopify forms, such as add to cart, contact and login, with the right action URL and hidden fields.

```liquid
{% form 'product', product %}
  <input type="hidden" name="id" value="{{ product.selected_or_first_available_variant.id }}">
  <button type="submit">Add to cart</button>
{% endform %}
```

The first line has three parts:

```liquid
{% form   'product',   product %}
   ①         ②           ③
```

1. `form`: the tag name.
2. `'product'`: the **form type**, a string in quotes. It tells Shopify what the form does, so it sets the right `action`. Other types include `'contact'` and `'customer_login'`.
3. `product`: the **object** the form belongs to, with no quotes because it's a variable. Shopify uses its ID.

💡 Not every form type needs an object. A contact form isn't tied to anything: `{% form 'contact' %}`.

The browser receives a normal HTML form. Shopify adds the `method`, the `action`, an `id`, a `class` and hidden fields, and keeps your content as it is:

```html
<form method="post" action="/cart/add" id="product_form_6786188247105"
      class="shopify-product-form" enctype="multipart/form-data">
  <input type="hidden" name="form_type" value="product">
  <input type="hidden" name="utf8" value="✓">

  <input type="hidden" name="id" value="41234567890">
  <button type="submit">Add to cart</button>
</form>
```

💡 The `id` input you add is the variant ID. It tells Shopify which variant to add to the cart.

### `style`

Outputs a `<style>` tag where Liquid works. The theme editor updates it live when a merchant changes a setting.

```liquid
{% style %}
  .banner { background: {{ section.settings.background_color }}; }
{% endstyle %}
```

## Syntax tags

### `comment`

Notes that never reach the page.

```liquid
{% comment %} This text is not rendered {% endcomment %}
```

### `doc`

Documents a snippet: what it does, which parameters it takes, and how to call it. Nothing inside it reaches the page, but editors use it for autocomplete and Theme Check uses it to catch wrong parameters.

```liquid
{% doc %}
  Renders a product price.

  @param {product} product - The product to show
  @param {boolean} [show_compare] - Optional. Shows the old price when on sale

  @example
  {% render 'price', product: product, show_compare: true %}
{% enddoc %}
```

💡 Square brackets `[ ]` mark an optional parameter.

### `liquid` and `echo`

`liquid` lets you write many tags in one block without delimiters. Use `echo` to print inside it.

```liquid
{% liquid
  assign count = cart.item_count
  if count > 0
    echo 'You have items in your cart'
  endif
%}
```

⚠️ Inside `{% liquid %}` you can't use `{{ }}`. Use `echo` instead.

### `raw`

Prints Liquid code as text without running it. Useful for showing code examples.

```liquid
{% raw %}{{ product.title }}{% endraw %}
```

---

[Liquid tags reference](https://shopify.dev/docs/api/liquid/tags)

[← Previous: Objects](objects.md) · [Next: Filters →](filters.md)
