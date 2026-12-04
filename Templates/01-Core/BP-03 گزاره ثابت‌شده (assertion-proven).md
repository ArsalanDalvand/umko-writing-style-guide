---
uid: ""
kind: "assertion"
subtype: "theorem" # theorem | proposition | lemma | corollary | criterion | identity | inequality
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
foundational_context: "ZFC"
verification_tier: "L0_schema"
level: "L3_undergrad_core"
bloom_cognitive: "evaluate"
bloom_knowledge: "conceptual"
dok: 3
sources: []
instructor: ""
authors:
  - "human:arsalan-dalvand"
created: ""
updated: ""
rel_depends_sig: []
rel_generalizes: []
rel_requires: []
rel_triggers_pitfall: []
tags: []
---

:::abstract[پیام محوری و بینش شهودی]
[این گزاره چه پلی میان مفاهیم می‌زند و چرا در این شاخه اهمیت بنیادین دارد؟]
:::

---

## ۱. صورت صوری گزاره

<!-- از :::theorem، :::lemma یا :::corollary متناسب با subtype استفاده کنید؛ فرض‌ها با :hyp{#H1 ce="..."} و حکم با :goal{#G} -->

:::theorem[[عنوان دقیق قضیه / لم / معیار]]{#statement}
فرض کنید :hyp[[فرض اول با تعریف کامل متغیرها و فرض‌های فصل]]{#H1 ce="counterexample-h1-slug"} و :hyp[[فرض دوم]]{#H2 ce="counterexample-h2-slug"}. آنگاه :goal[[صورت صوری حکم]]{#G}:

$$
\dots
$$
:::

---

## ۲. بررسی عکس قضیه و مرز اعتبار

<!-- اختیاری: اگر گزاره هم‌ارزی (اگر و تنها اگر) است، این بخش را حذف کنید -->

* **وضعیت عکس قضیه:** [برقرار است / برقرار نیست.]
* **شاهد یا شرط تکمیلی:** [[counterexample-converse-slug]]

---

## ۳. برهان صوری

<!-- برای براهین غیربدیهی، اتم proof (BP-04) را ترنسکلود کنید؛ برای نتایج بدیهی ۱–۳ خطی مستقیم داخل :::proof{foldable} بنویسید -->

:::proof[مشاهدهٔ برهان صوری کامل]{foldable}
![[proof-slug]]
:::
