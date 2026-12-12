# Objects

> Objects are containers that hold your store's data, so you can display it in Liquid.

## Overview

An object is a container for one piece of store data: a product, the cart, the shop itself.
Every dynamic thing on a storefront comes from one: the product title and price, the number of items in the cart, the store name in the footer.

## Reading an object

Use dot notation inside double curly braces to read a property.

```liquid
{{ shop.name }}
{{ product.title }}
```

## Global objects

Available in almost every Liquid file (everywhere except `assets/`): `shop`, `cart`, `customer`, `settings`, `request`, `routes`, `linklists`.

```liquid
<p>&copy; {{ 'now' | date: '%Y' }} {{ shop.name }}</p>
<p>Items in your cart: {{ cart.item_count }}</p>

{% if customer %}
  <p>Welcome back, {{ customer.first_name }}!</p>
{% endif %}
```

> [!WARNING]
> `customer` is empty for guests. Always wrap it in `{% if customer %}` before using its properties.

> [!WARNING]
> `settings` holds theme settings only. Section settings live in `section.settings`, and block settings in `block.settings`.

## Template objects

Available only on the matching page: `product` on product pages, `collection` on collection pages, `article` on article pages.

```liquid
<h1>{{ product.title }}</h1>
<p>{{ product.price | money }}</p>
```

> [!WARNING]
> Prices are in cents. `{{ product.price }}` outputs `2500`, not `25.00`. Always add the `money` filter.

> [!WARNING]
> `product` is empty outside product pages. To show a product somewhere else, add a `product` setting to your section's schema.

## Nested objects

Some objects live inside others, like a product's variants or a collection's products.

```liquid
{% for variant in product.variants %}
  <p>{{ variant.title }}: {{ variant.price | money }}</p>
{% endfor %}
```

## Loop objects

`forloop` exists only inside a `for` loop and tells you where you are in it.

```liquid
{% for item in collection.products %}
  <p>{{ forloop.index }}. {{ item.title }}</p>
{% endfor %}
```

More on loops in [Tags](tags.md#iteration-tags).

## Try it yourself

Save this as `sections/objects-demo.liquid`, then add it to a product page from the theme editor.

```liquid
<div class="page-width">
  <h2>{{ product.title }}</h2>
  <p>{{ product.price | money }}</p>
  {% if customer %}<p>Welcome back, {{ customer.first_name }}!</p>{% endif %}
  <p>Items in your cart: {{ cart.item_count }}</p>
</div>

{% schema %}
{
  "name": "Objects demo",
  "presets": [{ "name": "Objects demo" }]
}
{% endschema %}
```

---

Custom structured data lives in [05 · Custom data](../05-custom-data/README.md) · [Liquid objects reference](https://shopify.dev/docs/api/liquid/objects)

[← Back to contents](../README.md)
