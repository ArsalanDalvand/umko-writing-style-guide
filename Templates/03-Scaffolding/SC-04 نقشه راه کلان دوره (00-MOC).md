---
uid: ""
kind: "collection"
subtype: "roadmap"
slug: "course-overview"
status: "draft"
schema_version: "2.0.0"
title_fa: "نقشه راه کلان درس [نام رسمی درس یا کتاب]"
title_en: "Course Overview: [Course Name]"
aliases: []
slogan_fa: ''
slogan_en: ''
msc_primary: ""
msc_secondary: []
tracks:
  - "pure_university"
  - "konkur_arshad"
theory_scope: ""
level: "L3_undergrad_core"
bloom_cognitive: "understand"
bloom_knowledge: "metacognitive"
dok: 2
sources: []
instructor: ""
authors:
  - "human:arsalan-dalvand"
created: ""
updated: ""
rel_requires: []
tags: []
---

:::abstract[دربارهٔ این دوره]
[چشم‌انداز کلان درس، مخاطبان اصلی و مهارت‌هایی که پس از تکمیل دوره کسب می‌شود؛ فهرست زندهٔ فصل‌ها و سایدبار به‌طور خودکار از `course.yaml` رندر می‌شود.]
:::

---

## ۱. نقشهٔ وابستگی فصل‌ها

```mermaid
flowchart TD
    Ch1["فصل اول: مبانی"] --> Ch2["فصل دوم: ساختارهای اصلی"]
    Ch2 --> Ch3["فصل سوم: قضایای بنیادین"]
```

---

## ۲. راهنمای مطالعه بر اساس هدف (Multi-Track)

::::tabs
:::tab[مسیر دانشگاهی و مفهومی]
مطالعهٔ کامل درسنامهٔ هر فصل، براهین تعاملی و مثال‌های نقض `pivotal_bridging`.
:::

:::tab[مسیر کنکور ارشد و ۷۰۷]
تمرکز بر برگه‌های شب امتحان، تیپ‌شناسی مسائل، شگردهای زیر ۶۰ ثانیه و آزمونک‌های درهم‌آمیختهٔ `quiz`.
:::

:::tab[مسیر المپیاد و پژوهش]
تمرکز بر مسائل اثباتی، نردبان سقراطی پولیا، پیکربندی‌ها و تعمیم‌های ساختاری.
:::
::::
