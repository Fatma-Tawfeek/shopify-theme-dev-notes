**English** | [العربية](README.ar.md)

# Shopify Theme Development Notes

Short, practical notes on building Shopify themes: Liquid, Online Store 2.0, Horizon theme blocks, metafields, and the JavaScript APIs you'll use every day.

Every topic is one short page with four parts:

- **What**: what it is, in plain words
- **Why**: when you'd actually use it in a real store
- **Code**: a small, tested example you can drop into any theme
- **Gotchas**: the mistakes and surprises I ran into while learning

> I'm a front-end developer learning Shopify theme development and documenting it as I go.
> If you spot a mistake or something outdated, please [open an issue](../../issues).

---

## Before you start

- A free [Shopify Partner](https://www.shopify.com/partners) account and a development store
- [Shopify CLI](https://shopify.dev/docs/storefronts/themes/tools/cli) installed
- Basic HTML, CSS and JavaScript

Examples are tested on **Horizon**, Shopify's current default theme, unless a page says otherwise.
Copy them into your theme's `sections/`, `blocks/` or `snippets/` folder.

---

## Contents

New topics are added regularly. Checked items are published.

### 01 · Liquid basics
- [x] [Objects](01-liquid-basics/objects.md)
- [ ] [Tags](01-liquid-basics/tags.md)
- [ ] [Filters](01-liquid-basics/filters.md)
- [ ] [`render` vs `include`](01-liquid-basics/render-vs-include.md)

### 02 · Theme structure
- [ ] [Theme folders explained](02-theme-structure/folders-explained.md)

### 03 · Sections and schema
- [ ] [JSON templates](03-sections-and-schema/json-templates.md)
- [ ] [Schema settings](03-sections-and-schema/schema-settings.md)
- [ ] [Blocks and presets](03-sections-and-schema/blocks-and-presets.md)

### 04 · Theme blocks (Horizon)
- [ ] [Theme blocks](04-theme-blocks-horizon/theme-blocks.md)
- [ ] [Nested blocks](04-theme-blocks-horizon/nested-blocks.md)
- [ ] [Section vs block vs snippet](04-theme-blocks-horizon/section-vs-block-vs-snippet.md)

### 05 · Metafields and metaobjects
- [ ] [Metafields](05-metafields-metaobjects/metafields.md)
- [ ] [Metaobjects](05-metafields-metaobjects/metaobjects.md)
- [ ] [Dynamic sources](05-metafields-metaobjects/dynamic-sources.md)

### 06 · JavaScript
- [ ] [Cart AJAX API](06-javascript/cart-ajax-api.md)
- [ ] [Section Rendering API](06-javascript/section-rendering-api.md)
- [ ] [Variant picker](06-javascript/variant-picker.md)
- [ ] [Web components](06-javascript/web-components.md)

### 07 · Tools
- [ ] [Shopify CLI](07-tools/shopify-cli.md)
- [ ] [Theme Check](07-tools/theme-check.md)
- [ ] [Git workflow for themes](07-tools/git-workflow.md)

### 08 · Performance
- [ ] [Images](08-performance/images.md)
- [ ] [Lighthouse](08-performance/lighthouse.md)

### 09 · Extras
- [ ] [App blocks](09-extras/app-blocks.md)
- [ ] [Checkout Extensibility](09-extras/checkout-extensibility.md)
- [ ] [Hydrogen](09-extras/hydrogen.md)

---

## License

Code examples are under the [MIT License](LICENSE). Feel free to use them in your own themes.
