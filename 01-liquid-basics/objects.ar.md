<div dir="rtl">

[English](objects.md) | **العربية**

# الكائنات (Objects)

> الـ objects حاويات تحمل بيانات متجرك، لتعرضها داخل Liquid.

## ما هي؟

الـ object حاوية لجزء واحد من بيانات المتجر، مثل منتج أو سلة المشتريات أو المتجر نفسه.
تقرأ خصائصه باستخدام النقطة (dot notation) بين قوسين معقوصين مزدوجين:

</div>

```liquid
{{ shop.name }}
{{ product.title }}
```

<div dir="rtl">

## لماذا نستخدمها؟

كل شيء متغيّر في واجهة المتجر يأتي من object: اسم المنتج وسعره، وعدد المنتجات في السلة، واسم المتجر في الفوتر، ورسالة "مرحبًا بعودتك" للعميل المسجّل دخوله.

## أين تتوفر الـ objects؟

| النوع | أين يتوفر | أمثلة |
|---|---|---|
| **عام (Global)** | في كل ملفات Liquid تقريبًا، ما عدا فولدر `assets/` | `shop`، `cart`، `customer`، `settings`، `request`، `routes`، `linklists` |
| **خاص بقالب معيّن** | في الصفحة المطابقة فقط | `product` في صفحات المنتجات، `collection` في صفحات المجموعات، `article` في صفحات المقالات |
| **متداخل (Nested)** | داخل object آخر | `product.variants`، `collection.products`، `blog.articles` |
| **داخل الحلقات** | داخل `for` فقط | `forloop.index`، `forloop.first`، `forloop.last` |

## الكود

هذه section يمكنك إضافتها لصفحة المنتج لترى الـ objects وهي تعمل:

</div>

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

<div dir="rtl">

مكان الملف: فولدر `sections/`، ثم أضفه لقالب المنتج من محرر الثيم (Theme Editor).

## انتبه

- **الأسعار بالسنت.** `{{ product.price }}` يعرض `2500` وليس `25.00`. أضف فلتر `money` دائمًا.
- **الـ `customer` فارغ للزوار.** ضعه داخل `{% if customer %}` قبل استخدام خصائصه.
- **الـ `product` موجود في صفحات المنتجات فقط.** في أي صفحة أخرى يكون فارغًا. لعرض منتج في صفحة أخرى، استخدم إعدادًا من نوع `product` في الـ schema الخاص بالـ section.
- **الـ `settings` لإعدادات الثيم فقط.** إعدادات الـ section موجودة في `section.settings`، وإعدادات الـ block في `block.settings`.

## للمزيد

- البيانات المخصّصة باستخدام metaobjects: راجع [05 · Metafields و Metaobjects](../05-metafields-metaobjects/README.md)
- [مرجع Liquid objects](https://shopify.dev/docs/api/liquid/objects)

---

[→ العودة للفهرس](../README.ar.md)

</div>
