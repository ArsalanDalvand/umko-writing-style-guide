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
visual_engine: "geogebra" # mathplot | geogebra | microlab
ggb_app: "geometry" # geometry | 3d | graphing | classic | suite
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
[این آزمایشگاه کدام پدیدهٔ ریاضی را قابل لمس می‌کند و دانشجو قرار است با دستکاری کنترل‌ها چه کشفی انجام دهد؟ یادآوری: برای محور حقیقی، بازه‌ها و نمودارهای ۲بعدی ساده از `engine: mathplot` و برای هندسهٔ پیوسته، مکان هندسی مختلط و ۳بعدی از `geogebra` استفاده کنید.]
:::

---

## ۱. مرحلهٔ پیش‌بینی (Predict — پیش از باز کردن آزمایشگاه)

:::question[پیش از لمس اسلایدرها پیش‌بینی کن]
[پرسش کوتاه هم‌سو با کلید `poe` داخل بلوک آزمایشگاه تا دانشجو پیش از مشاهده فرضیه بسازد.]
:::

---

## ۲. آزمایشگاه تعاملی و راهنمای مشاهده (Observe)

<!-- برای آزمایشگاه‌های ۲بعدی محور حقیقی/بازه‌ها می‌توانید از بلوک ```mathplot استفاده کنید -->

::::split{ratio="35:65" sticky="left"}
:::pane[راهنمای گام‌به‌گام مشاهده]
1. ابتدا حالت :param[مقدار پایه $a = 1$]{lab="lab-demo" set="a=1"} را مشاهده کن.
2. اکنون به :param[نقطهٔ مرزی $a = 0$]{lab="lab-demo" set="a=0"} برو و تغییر رفتار را بررسی کن.
3. آیا پیش‌بینی تو با مشاهده هم‌خوانی داشت؟
:::

:::pane[آزمایشگاه تعاملی]
```geogebra
id: "lab-demo"
appName: geometry
width: 800
height: 480
bounds: [-5, 5, -3, 3]
equalAxes: true
language: "en"
showToolBar: false
showAlgebraInput: false
showResetIcon: false
showZoomButtons: false
showCanvasSliders: false
preventFocus: true
posterState:
  a: 1

watch:
  - a

controls:
  - name: a
    type: slider
    label: 'ضریب دهانهٔ سهمی $a$'
    min: -2
    max: 2
    step: 0.25
    default: 1
    ticks: [-2, -1, 0, 1, 2]
    play: true
    playIntervalMs: 600

readouts:
  - label: 'مقدار در $x = 1$'
    vars: [a]
    formula: '$f(1) = {a:.2f}$'
    accent: "#2563eb"
  - label: 'وضعیت تقعر'
    vars: [a]
    cases:
      - when: "a > 0"
        text: 'رو به بالا (محدب ✓)'
      - when: "a < 0"
        text: 'رو به پایین (مقعر)'
      - when: "a == 0"
        text: 'حالت خطی ($y = 0$)'

presets:
  - id: pos
    label: 'حالت مثبت'
    set: { a: 1 }
    note: 'برای $a > 0$، رأس کمینهٔ مطلق است.'
  - id: zero
    label: 'حالت مرزی $a = 0$'
    set: { a: 0 }
    note: 'منحنی به خط افقی فرو می‌کاهد.'

poe:
  prompt: 'با تغییر علامت $a$ از مثبت به منفی، رفتار رأس $(0, 0)$ چه تغییری می‌کند؟'
  type: choice
  expected: "flip"
  options:
    - value: "same"
      label: 'همچنان کمینهٔ مطلق می‌ماند'
    - value: "flip"
      label: 'به بیشینهٔ مطلق تبدیل می‌شود'
  revealNote: 'قرینه‌شدن علامت $a$ سهمی را نسبت به محور $x$ بازتاب می‌دهد.'

missions:
  - id: degenerate-line
    title: 'یافتن حالت مرزی'
    prompt: 'مقدار $a$ را به حالتی برسان که منحنی به یک خط راست تبدیل شود.'
    check: "abs(a) < 0.01"
    success: 'درست است؛ برای $a = 0$ تابع به $f(x) = 0$ تبدیل می‌شود.'

commands:
  - "ShowAxes(true)"
  - "ShowGrid(true)"
  - "a = Slider(-2, 2, 0.25)"
  - "SetValue(a, 1)"
  - "SetVisibleInView(a, 1, false)"
  - "f(x) = a * x^2"
  - "SetColor(f, \"#2563eb\")"
  - "SetLineThickness(f, 4)"
  - "V = (0, 0)"
  - "SetFixed(V, true)"
  - "ShowLabel(V, false)"
  - "lblV = Text(\"V(0, 0)\", (0.18, 0.35), false, true)"

caption: 'اثر پارامتر $a$ بر دهانه و جهت سهمی $f(x) = a x^2$'
explain:
  - text: 'برای $a > 0$ سهمی رو به بالا و برای $a < 0$ رو به پایین است.'
    color: "#2563eb"
    style: line
    tag: 'سهمی'
    set: { a: 1 }
  - text: 'در حالت مرزی $a = 0$ منحنی به خط افقی $y = 0$ فرو می‌کاهد.'
    color: "#64748b"
    style: dashed
    tag: 'حالت مرزی'
    when: "abs(a) < 0.01"
    set: { a: 0 }
```
:::
::::

---

## ۳. تبیین ریاضی (Explain)

:::success[چرا این پدیده از نظر ریاضی رخ می‌دهد؟]{foldable}
[تبیین دقیق مشاهدهٔ هندسی با پیوند به [[target-concept-slug]]]
:::
