# Tags

> Tags are the logic of Liquid: conditions, loops, variables and more.

## What

Liquid has two kinds of syntax:

| Syntax | Delimiters | Does |
|---|---|---|
| **Output** | `{{ ... }}` | Prints a value, usually from an [object](objects.md) |
| **Tags** | `{% ... %}` | Runs logic and prints nothing by itself |

```liquid
{{ product.title }}
{% if product.available %} ... {% endif %}
```

## Why

Tags decide *what* gets shown: show a "Sold out" badge only when a product is unavailable, loop through the products in a collection, or reuse a snippet across sections.

## Tag types

| Type | Tags | Used for |
|---|---|---|
| **Conditional** | `if` · `unless` · `case` | Showing content only when a condition is true |
| **Iteration** | `for` · `break` · `continue` · `paginate` · `tablerow` | Looping through lists, skipping or stopping early, and splitting long lists into pages |
| **Variable** | `assign` · `capture` · `increment` | Storing values to reuse later |
| **Theme** | `render` · `section` · `layout` · `content_for` · `stylesheet` · `javascript` | Bringing other theme files into the page, like calling a snippet inside a section, and adding a section's own CSS and JS |
| **HTML** | `form` · `style` | Generating Shopify forms (cart, contact, login) and editor-aware CSS |
| **Syntax** | `comment` · `liquid` · `raw` · `echo` | Comments, writing many tags in one block, and printing Liquid without running it |

## Code

```liquid
{% comment %} Conditional {% endcomment %}
{% if product.available %}
  <button>Add to cart</button>
{% else %}
  <span>Sold out</span>
{% endif %}

{% comment %} unless = "if not" {% endcomment %}
{% unless customer %}
  <a href="{{ routes.account_login_url }}">Log in</a>
{% endunless %}

{% comment %} case {% endcomment %}
{% case product.type %}
  {% when 'Perfume' %}
    <p>Free sample included</p>
  {% else %}
    <p>Free shipping over $50</p>
{% endcase %}

{% comment %} Variable + iteration {% endcomment %}
{% assign sale_label = 'On sale' %}
{% for item in collection.products %}
  <p>
    {{ forloop.index }}. {{ item.title }}
    {% if item.compare_at_price > item.price %}({{ sale_label }}){% endif %}
  </p>
{% endfor %}

{% comment %} capture stores a whole block of content, not just one value {% endcomment %}
{%- capture welcome -%}
  Hi {{ customer.first_name }}, you have {{ cart.item_count }} items in your cart.
{%- endcapture -%}
<p>{{ welcome }}</p>

{% comment %} continue skips one item, break stops the loop {% endcomment %}
{% for item in collection.products %}
  {% unless item.available %}{% continue %}{% endunless %}
  <p>{{ item.title }}</p>
  {% if forloop.index == 4 %}{% break %}{% endif %}
{% endfor %}

{% comment %} Theme: call a snippet inside a section {% endcomment %}
{% render 'price', product: product %}

{% comment %} liquid tag: many tags, no delimiters {% endcomment %}
{% liquid
  assign count = cart.item_count
  if count > 0
    echo 'You have items in your cart'
  endif
%}
```

## Gotchas

- **The tag is `paginate`, not `pagination`.** It wraps a loop: `{% paginate collection.products by 12 %} ... {% endpaginate %}`.
- **Loops over `collection.products` stop at 50 items** unless you wrap them in `paginate`.
- **`tablerow` builds the table for you.** It outputs the `<tr>` and `<td>` tags itself, so use it inside a `<table>`. It can work for a table like the cart's, but modern themes like Horizon build the cart with a plain `for` loop instead.
- **`stylesheet` vs `style`.** `{% stylesheet %}` holds a section's fixed CSS: Shopify bundles it once, and Liquid doesn't work inside it. `{% style %}` outputs a `<style>` tag where Liquid works, so use it for CSS that depends on settings, like `{{ section.settings.color }}`.
- **Use `render`, not `include`.** `include` is deprecated. See [`render` vs `include`](render-vs-include.md).
- **`assign` vs `capture`.** Use `assign` for a single value and `capture` to build text from several values, tags or HTML. `capture` keeps the spaces and line breaks inside it, so write `{%- capture -%}` or print it with `| strip`.
- **Inside `{% liquid %}` you can't use `{{ }}`.** Use `echo` to print instead.

---

[← Back to contents](../README.md)
