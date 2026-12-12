# Shopify Theme Development Notes

Short, practical notes on building Shopify themes: Liquid, Online Store 2.0, Horizon theme blocks, metafields, and the JavaScript APIs you'll use every day.

Every topic is one short page, split into small parts. Each part has a plain explanation, a small tested example right under it, and the mistakes and surprises that belong to it.

The folders follow the order you'd learn in: the language first, then how a theme is built, then how merchants customize it, and finally JavaScript, tools and performance.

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

### [01 · Liquid](01-liquid/README.md)
- [ ] [Syntax: output vs tags](01-liquid/syntax.md)
- [x] [Objects](01-liquid/objects.md)
- [x] [Tags](01-liquid/tags.md)
- [x] [Filters](01-liquid/filters.md)
- [ ] [Operators and truthy values](01-liquid/operators.md)

### [02 · Theme structure](02-theme-structure/README.md)
- [ ] [Theme folders](02-theme-structure/folders.md)
- [ ] [Layout](02-theme-structure/layout.md)
- [ ] [JSON templates](02-theme-structure/json-templates.md)

### [03 · Building blocks](03-building-blocks/README.md)
- [ ] [Sections](03-building-blocks/sections.md)
- [ ] [Theme blocks](03-building-blocks/theme-blocks.md)
- [ ] [Nested blocks](03-building-blocks/nested-blocks.md)
- [ ] [Snippets](03-building-blocks/snippets.md)
- [ ] [Section, block or snippet?](03-building-blocks/when-to-use-which.md)

### [04 · Customization](04-customization/README.md)
- [ ] [Schema settings](04-customization/schema-settings.md)
- [ ] [Setting types](04-customization/setting-types.md)
- [ ] [Presets](04-customization/presets.md)
- [ ] [Translations](04-customization/translations.md)

### [05 · Custom data](05-custom-data/README.md)
- [ ] [Metafields](05-custom-data/metafields.md)
- [ ] [Metaobjects](05-custom-data/metaobjects.md)
- [ ] [Dynamic sources](05-custom-data/dynamic-sources.md)

### [06 · JavaScript](06-javascript/README.md)
- [ ] [Cart AJAX API](06-javascript/cart-api.md)
- [ ] [Section Rendering API](06-javascript/section-rendering.md)
- [ ] [Variant picker](06-javascript/variant-picker.md)
- [ ] [Web components](06-javascript/web-components.md)

### [07 · Workflow](07-workflow/README.md)
- [ ] [Shopify CLI](07-workflow/shopify-cli.md)
- [ ] [Theme Check](07-workflow/theme-check.md)
- [ ] [Git for themes](07-workflow/git.md)

### [08 · Performance](08-performance/README.md)
- [ ] [Images](08-performance/images.md)
- [ ] [Lighthouse](08-performance/lighthouse.md)

### [09 · Beyond themes](09-beyond-themes/README.md)
- [ ] [App blocks](09-beyond-themes/app-blocks.md)
- [ ] [Checkout Extensibility](09-beyond-themes/checkout-extensibility.md)
- [ ] [Hydrogen](09-beyond-themes/hydrogen.md)

---

## License

Code examples are under the [MIT License](LICENSE). Feel free to use them in your own themes.
