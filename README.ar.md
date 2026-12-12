<div dir="rtl">

[English](README.md) | **العربية**

# ملاحظات تطوير ثيمات Shopify

ملاحظات قصيرة وعملية عن بناء ثيمات Shopify: لغة Liquid، و Online Store 2.0، و theme blocks في ثيم Horizon، و metafields، وواجهات JavaScript التي ستستخدمها كل يوم.

كل موضوع صفحة قصيرة من أربعة أجزاء:

- **ما هو؟** شرح بكلمات بسيطة
- **لماذا نستخدمه؟** متى تحتاجه في متجر حقيقي
- **الكود:** مثال صغير مُجرَّب يمكنك وضعه في أي ثيم
- **انتبه:** الأخطاء والمفاجآت التي واجهتها أثناء التعلّم

> أنا مطوّرة front-end أتعلّم تطوير ثيمات Shopify وأوثّق ما أتعلّمه.
> إن وجدت خطأ أو معلومة قديمة، [افتح issue](../../issues).

---

## قبل أن تبدأ

- حساب مجاني على [Shopify Partners](https://www.shopify.com/partners) ومتجر تطوير (development store)
- تثبيت [Shopify CLI](https://shopify.dev/docs/storefronts/themes/tools/cli)
- أساسيات HTML و CSS و JavaScript

الأمثلة مُجرَّبة على ثيم **Horizon**، الثيم الافتراضي الحالي في Shopify، إلا إذا ذكرت الصفحة غير ذلك.
انسخها إلى فولدر `sections/` أو `blocks/` أو `snippets/` في الثيم.

---

## الفهرس

تُضاف مواضيع جديدة باستمرار. المواضيع المعلَّمة منشورة بالعربية.

### 01 · أساسيات Liquid
- [x] [الكائنات (Objects)](01-liquid-basics/objects.ar.md)
- [ ] [الوسوم (Tags)](01-liquid-basics/tags.ar.md)
- [ ] [الفلاتر (Filters)](01-liquid-basics/filters.ar.md)
- [ ] [`render` أم `include`](01-liquid-basics/render-vs-include.ar.md)

### 02 · بنية الثيم
- [ ] [شرح فولدرات الثيم](02-theme-structure/folders-explained.ar.md)

### 03 · الـ Sections والـ Schema
- [ ] [قوالب JSON](03-sections-and-schema/json-templates.ar.md)
- [ ] [إعدادات الـ Schema](03-sections-and-schema/schema-settings.ar.md)
- [ ] [الـ Blocks والـ Presets](03-sections-and-schema/blocks-and-presets.ar.md)

### 04 · Theme blocks في Horizon
- [ ] [Theme blocks](04-theme-blocks-horizon/theme-blocks.ar.md)
- [ ] [الـ Blocks المتداخلة](04-theme-blocks-horizon/nested-blocks.ar.md)
- [ ] [الفرق بين section و block و snippet](04-theme-blocks-horizon/section-vs-block-vs-snippet.ar.md)

### 05 · Metafields و Metaobjects
- [ ] [Metafields](05-metafields-metaobjects/metafields.ar.md)
- [ ] [Metaobjects](05-metafields-metaobjects/metaobjects.ar.md)
- [ ] [المصادر الديناميكية (Dynamic sources)](05-metafields-metaobjects/dynamic-sources.ar.md)

### 06 · JavaScript
- [ ] [Cart AJAX API](06-javascript/cart-ajax-api.ar.md)
- [ ] [Section Rendering API](06-javascript/section-rendering-api.ar.md)
- [ ] [اختيار الـ Variant](06-javascript/variant-picker.ar.md)
- [ ] [Web components](06-javascript/web-components.ar.md)

### 07 · الأدوات
- [ ] [Shopify CLI](07-tools/shopify-cli.ar.md)
- [ ] [Theme Check](07-tools/theme-check.ar.md)
- [ ] [استخدام Git مع الثيمات](07-tools/git-workflow.ar.md)

### 08 · الأداء
- [ ] [الصور](08-performance/images.ar.md)
- [ ] [Lighthouse](08-performance/lighthouse.ar.md)

### 09 · إضافات
- [ ] [App blocks](09-extras/app-blocks.ar.md)
- [ ] [Checkout Extensibility](09-extras/checkout-extensibility.ar.md)
- [ ] [Hydrogen](09-extras/hydrogen.ar.md)

---

## الترخيص

أمثلة الكود مرخّصة تحت [MIT License](LICENSE). يمكنك استخدامها في ثيماتك بحرّية.

</div>
