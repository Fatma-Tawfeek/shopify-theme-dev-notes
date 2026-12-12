**English** | [العربية](objects.ar.md)

# Objects

> Objects are containers that hold your store's data, so you can display it in Liquid.

## What

An object is a container for one piece of store data: a product, the cart, the shop itself.
You read its properties with dot notation inside double curly braces:

```liquid
{{ shop.name }}
{{ product.title }}
```

## Why

Every dynamic thing on a storefront comes from an object: the product title and price, the number of items in the cart, the store name in the footer, the "Welcome back" message for a logged-in customer.

## Where objects are available

| Type | Available | Examples |
|---|---|---|
| **Global** | In almost every Liquid file (not in `assets/`) | `shop`, `cart`, `customer`, `settings`, `request`, `routes`, `linklists` |
| **Template-specific** | Only on the matching page | `product` on product pages, `collection` on collection pages, `article` on article pages |
| **Nested** | Inside a parent object | `product.variants`, `collection.products`, `blog.articles` |
| **Loop** | Only inside a `for` loop | `forloop.index`, `forloop.first`, `forloop.last` |

## Code

A section you can add to the product page to see objects in action:

```liquid
{% comment %} sections/objects-demo.liquid {% endcomment %}
<div class="page-width">
  <h2>{{ product.title }}</h2>
  <p>{{ product.price | money }}</p>

  {% if customer %}
    <p>Welcome back, {{ customer.first_name }}!</p>
  {% endif %}

  <p>Items in your cart: {{ cart.item_count }}</p>
  <p>&copy; {{ 'now' | date: '%Y' }} {{ shop.name }}</p>
</div>

{% schema %}
{
  "name": "Objects demo",
  "presets": [{ "name": "Objects demo" }]
}
{% endschema %}
```

Where to put it: `sections/`, then add it to the product template from the theme editor.

## Gotchas

- **Prices are in cents.** `{{ product.price }}` outputs `2500`, not `25.00`. Always add the `money` filter.
- **`customer` is empty for guests.** Wrap it in `{% if customer %}` before using its properties.
- **`product` only exists on product pages.** Anywhere else it's empty. To show a product on another page, use a `product` setting in your section's schema.
- **`settings` is for theme settings only.** Section settings live in `section.settings`, and block settings in `block.settings`.

## Learn more

- Custom structured data with metaobjects: see [05 · Metafields and metaobjects](../05-metafields-metaobjects/README.md)
- [Liquid objects reference](https://shopify.dev/docs/api/liquid/objects)

---

[← Back to contents](../README.md)
