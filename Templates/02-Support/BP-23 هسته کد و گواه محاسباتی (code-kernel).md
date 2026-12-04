---
uid: ""
kind: "code_kernel"
subtype: "symbolic_cas" # symbolic_cas | numerical_experiment | formal_snippet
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
kernel_lang: "python" # python | sage | julia | lean4 | isabelle
sources: []
authors:
  - "human:arsalan-dalvand"
created: ""
updated: ""
rel_witness_for: []
rel_requires: []
tags: []
---

:::abstract[هدف گواه محاسباتی]
[این کد کدام ادعا، مثال یا الگوریتم را به‌صورت زنده در سندباکس Pyodide بررسی یا اثبات می‌کند؟]
:::

---

## ۱. کد اجرایی و تحلیل خروجی

::::split{ratio="45:55" sticky="left"}
:::pane
* **مفهوم یا قضیهٔ هدف:** [[target-slug]]
* **آزمایش پیشنهادی برای دانشجو:** پارامتر ورودی در خط اول کد را تغییر دهید و خروجی جدید را تحلیل کنید.
:::

:::pane
```python runnable
import sympy as sp

# پارامترهای قابل تغییر توسط دانشجو
n = 6
print("تعداد مقسوم‌علیه‌ها:", len(sp.divisors(n)))
```
:::
::::
