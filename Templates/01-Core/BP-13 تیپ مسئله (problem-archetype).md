---
uid: ""
kind: "problem_archetype"
subtype: "exam_type" # olympiad_family | exam_type | canonical_template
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
bloom_cognitive: "analyze"
bloom_knowledge: "procedural"
dok: 3
sources: []
authors:
  - "human:arsalan-dalvand"
created: ""
updated: ""
rel_requires: []
rel_triggers_pitfall: []
tags: []
---

:::abstract[شناخت الگوی ساختاری این تیپ مسئله]
[چگونه مسائل این خانواده را در نگاه اول شناسایی کنیم و راهبرد استاندارد آن‌ها چیست؟]
:::

---

## ۱. درخت تصمیم برخورد با این تیپ مسئله

```mermaid
flowchart TD
    Start(["تشخیص فرم مسئله"]) --> Check{"شرط کلیدی برقرار است؟"}
    Check -->|"بله"| PathA["اعمال تکنیک استاندارد"]
    Check -->|"خیر"| PathB["تبدیل به فرم کانونی"]
```

---

## ۲. نمونهٔ شاخص و دام‌های پرتکرار

* **تکنیک محوری:** [[technique-slug]]
* **دام پرتکرار:** [[pitfall-slug]]
