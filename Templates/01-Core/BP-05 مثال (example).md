---
uid: ""
kind: "example"
subtype: "worked" # canonical | worked | boundary
slug: ""
status: "draft"
schema_version: "2.0.0"
title_fa: ""
title_en: ""
aliases: []
slogan_fa: ''
slogan_en: ''
msc_primary: ""
msc_secondary: []
tracks: []
theory_scope: ""
level: "L3_undergrad_core"
bloom_cognitive: "apply"
bloom_knowledge: "procedural"
dok: 2
sources: []
instructor: ""
authors:
  - "human:arsalan-dalvand"
created: ""
updated: ""
rel_illustrates: []
rel_has_trait: []
rel_requires: []
tags: []
---

:::abstract[هدف آموزشی مثال]
[این مثال دقیقاً کدام تعریف یا قضیه را ملموس می‌کند و چه نکتهٔ ظریفی را روشن می‌سازد؟]
:::

---

## ۱. معرفی شیء یا داده‌های مثال

:::example[صورت مثال]
[بیان شفاف داده‌ها، دامنه و هدف محاسبه یا بررسی]
:::

---

## ۲. بررسی و محاسبهٔ گام‌به‌گام (با محو تدریجی `fade-step`)

1. **گام ۱ (تنظیم اولیه):** ...
2. **گام ۲ (اعمال تعریف/قضیه):** ...

:::fade-step[گام ۳: تکمیل استنتاج نهایی (Backward Fading)]{level=2}
[گام پایانی محاسبه یا استنتاج؛ با رشد تسلط دانشجو، وب‌سایت این گام را به چالش خودآزمایی تبدیل می‌کند.]
:::

<!-- اختیاری: راستی‌آزمایی زنده با پایتون؛ در صورت عدم نیاز حذف شود -->

```python runnable
import sympy as sp

# بررسی محاسبات مثال
x = sp.Symbol("x")
print(sp.factor(x**2 - 1))
```

---

## ۳. خودتوضیحی ساختاریافته

:::quick-check[چرا شرط کلیدی مثال در گام ۲ برقرار بود؟]{answer="true"}
[توضیح کوتاه و دقیق دربارهٔ علت صدق شرط]
:::
