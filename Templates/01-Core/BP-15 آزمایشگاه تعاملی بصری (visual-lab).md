---
uid: ""
kind: "visual_lab"
subtype: "geogebra_2d" # geogebra_2d | geogebra_3d | geogebra_cas | interactive_canvas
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
level: "L2_calc_basic"
bloom_cognitive: "understand"
bloom_knowledge: "conceptual"
dok: 2
visual_engine: "geogebra" # geogebra | mafs | jsxgraph | canvas (انتخاب آزاد بهترین ابزار فنی)
ggb_app: "graphing" # graphing | geometry | 3d | classic | suite
# ggb_asset: "assets/ggb/example.ggb"
# ggb_schema: "assets/ggb/example.lab.json"
ggb_play_button: true
sources: []
authors:
  - "human:arsalan-dalvand"
created: ""
updated: ""
rel_visualizes: [] # الزامی: slug مفهوم یا قضیهٔ هدف
rel_requires: []
tags: []
---

:::abstract[هدف شهودی آزمایشگاه (چرخهٔ POE)]
[این آزمایشگاه کدام پدیدهٔ ریاضی را قابل لمس می‌کند و دانشجو قرار است با دستکاری اسلایدرها چه کشفی انجام دهد؟]
:::

---

## ۱. مرحلهٔ پیش‌بینی (Predict — پیش از اجرای آزمایشگاه)

:::question[پیش از لمس اسلایدرها پیش‌بینی کن]
[یک پرسش دقیق دربارهٔ رفتار شکل هنگام تغییر پارامتر کلیدی]
:::

---

## ۲. آزمایشگاه تعاملی و راهنمای مشاهده (Observe)

<!-- می‌توانید از چیدمان ::::split کنار بلوک geogebra، mafs یا jsxgraph همراه با :param استفاده کنید -->

::::split{ratio="45:55" sticky="left"}
:::pane
1. ابتدا حالت :param[مقدار پایه]{lab="lab-demo" set="a=1"} را مشاهده کن.
2. اکنون به :param[نقطهٔ بحرانی]{lab="lab-demo" set="a=0"} برو و تغییر رفتار را بررسی کن.
3. آیا پیش‌بینی تو با مشاهده هم‌خوانی داشت؟
:::

:::pane
```geogebra
id: "lab-demo"
appName: graphing
width: 800
height: 480
language: fa
showToolBar: false
showAlgebraInput: true
showResetIcon: true
showZoomButtons: true
preventFocus: true

commands:
  - "a = Slider(-3, 3, 0.1)"
  - "SetValue(a, 1)"
  - "f(x) = a * x^2"
  - "SetColor(f, \"#2563eb\")"
  - "SetLineThickness(f, 4)"
  - "ZoomIn(-5, -5, 5, 5)"

caption: 'اثر پارامتر $a$ بر دهانه و جهت سهمی $f(x) = a x^2$'
explain:
  - 'برای $a > 0$ سهمی رو به بالا و برای $a < 0$ رو به پایین است.'
```
:::
::::

---

## ۳. تبیین ریاضی (Explain)

:::success[چرا این پدیده از نظر ریاضی رخ می‌دهد؟]{foldable}
[تبیین دقیق مشاهدهٔ هندسی با پیوند به [[target-concept-slug]]]
:::
