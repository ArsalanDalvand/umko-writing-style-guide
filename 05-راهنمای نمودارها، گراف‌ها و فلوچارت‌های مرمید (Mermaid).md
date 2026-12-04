---
uid: "MK-00SG05"
kind: "concept"
subtype: "structure"
slug: "mermaid-diagrams"
status: "canonical"
schema_version: "2.0.0"
title_fa: "راهنمای سیاست ابزارهای بصری، دیاگرام‌های fletcher و نمودارهای مِرمِید (Mermaid)"
title_en: "Visual Architecture Policy, Fletcher Diagrams, and Mermaid Specification"
aliases:
  - "سیاست ابزارهای بصری"
  - "راهنمای مرمید"
  - "Mermaid & Fletcher Guide"
slogan_fa: "ماتریس فنی انتخاب ابزار بصری (GeoGebra، Mafs، JSXGraph، fletcher، amscd، Mermaid، Pyodide و SVG) و استاندارد نمودارهای سازگار با تم روشن و تیره."
slogan_en: "Technical visual tool selection matrix (GeoGebra, Mafs, JSXGraph, fletcher, amscd, Mermaid, Pyodide, SVG) and theme-safe diagram standards."
msc_primary: "68U15"
tracks:
  - "pure_university"
  - "applied_eng"
  - "konkur_arshad"
  - "olympiad"
theory_scope: "knowledge-graph-ontology"
level: "L3_undergrad_core"
bloom_cognitive: "apply"
bloom_knowledge: "procedural"
dok: 2
authors:
  - "human:arsalan-dalvand"
created: 2026-11-19T21:30:00Z
updated: 2026-12-03T16:00:00Z
rel_requires:
  - "atomic-principles"
  - "markdown-directives-typography-guide"
tags:
  - شیوه‌نامه
  - مرمید
  - fletcher
  - استاندارد_بصری
---

:::abstract[اصل انتخاب ابزار بصری در وب‌سایت]
انتخاب ابزار بصری در پایگاه دانش منحصراً بر پایهٔ **بهترین کیفیت آموزشی ریاضی، سرعت بارگذاری صفحه، سازگاری با تم روشن/تیره و عدم اتلاف داده (`Zero Round-Trip Loss`)** انجام می‌شود. هر ابزار در قلمرو تخصصی خودش به‌کار می‌رود تا نمودارهای ساده صفر کیلوبایت جاوااسکریپت مصرف کنند و آزمایشگاه‌های سنگین فقط با کلیک دانشجو بارگذاری شوند.
:::

---

## ۱. ماتریس سیاست انتخاب ابزارهای بصری (SSOT)

| قلمرو محتوای بصری | ابزار استاندارد وب‌سایت | نحو ذخیره در مارک‌داون | ملاحظات فنی و کارایی |
| :--- | :--- | :--- | :--- |
| **۱. فلوچارت، درخت تصمیم، سلسله‌مراتب ساختارها** | **Mermaid.js** | ```` ```mermaid ```` | پیش‌کامپایل به SVG در بیلد (یا بارگذاری کاملاً شرطی)؛ اعتبارسنجی آفلاین در `garden lint` |
| **۲. دیاگرام‌های جابجایی مورب، منحنی و ۲-سلول‌ها** | **`quiver` $\to$ Typst `fletcher:0.6.0`** | ```` ```fletcher ```` (با لینک `?q=...` در خط اول) | **۰ KB JS سمت مرورگر**؛ تبدیل خودکار `#000000 → currentColor`؛ ۱۰۰٪ قابل ویرایش مجدد در `quiver` |
| **۳. دیاگرام‌های جابجایی مستطیلی ساده** | **`amscd` در KaTeX** | `\begin{CD}...\end{CD}` | رندر مستقیم در SSR (رجوع به [[latex-conventions]]) |
| **۴. آزمایشگاه‌های جامع ۲بعدی/۳بعدی، هندسهٔ پیشرفته و CAS** | **GeoGebra `web3d` محلی** | ```` ```geogebra ```` یا `.ggb` + `.lab.json` | کامل‌ترین محیط هندسی/۳بعدی/CAS؛ بارگذاری محلی Click-to-Load (`ggb_play_button: true`) + کنترل زنده با `:param` (رجوع به [[geogebra-lab-guide]]) |
| **۵. نمودارهای تعاملی فوق‌سبک ۲بعدی آنالیز و جبر خطی** | **`Mafs` (`0.21.0`)** | ```` ```mafs ```` (YAML/JSON) | فوق‌سبک (`62.9 KB` ESM)، بومی React 19 و Tailwind v4 OKLCH، ایده‌آل برای چیدمان `::::split` |
| **۶. هندسهٔ اقلیدسی سبک، منحنی ضمنی و ODE** | **`JSXGraph` (`1.14.3`)** | ```` ```jsxgraph ```` (`JessieCode`) | سبک (`< 100 KB`)، اعلانی بدون اجرای JS دلخواه، سازگار با `::::tabs` و `::::split` |
| **۷. آزمایش‌های محاسباتی و نمودارهای عددی/نمادین** | **Pyodide (`314.x`)** | ```` ```python runnable ```` یا `.ipynb` | اجرای ایمن در زیردامنهٔ سندباکس بدون کوکی (رجوع به [[geogebra-lab-guide]]) |
| **۸. شکل‌های برداری ایستا و درخت‌های `bussproofs`** | **SVG (`currentColor`)** | `![[course-ch-desc.svg]]` در `assets/images/` | تبدیل خودکار TikZ منابع `.tex` با `garden ingest-tex` (`xelatex -no-pdf` + `dvisvgm --currentcolor`) |

### ممنوعیت‌های قطعی

1. **ممنوعیت شبه‌فلوچارت در لاتک:** ساخت سلسله‌مراتب یا درخت تصمیم با زنجیرهٔ `\longrightarrow` ممنوع است؛ از `mermaid` استفاده کنید.
2. **ممنوعیت تصاویر بی‌هویت و اسکرین‌شات بی‌کیفیت:** تمام فایل‌های رسانه‌ای باید با نام انگلیسی معنایی `<course>-<topic>.svg` در `assets/images/` ذخیره شوند.

---

## ۲. پنج قانون طلایی نگارش Mermaid در وب‌سایت

1. **گیومهٔ دوتایی برای تمام متن‌های فارسی:** `A["ماتریس وارون‌پذیر"]` و `A -->|"+ شرکت‌پذیری"| B` (هرگز بدون `""` ننویسید — `MMD-005`).
2. **ممنوعیت `style ... fill:#...` ثابت (`MMD-003`):** رنگ‌بندی گره‌ها را به تم روشن/تیرهٔ خودکار سایت بسپارید.
3. **پرهیز از فرمول لاتک سنگین و دستور `click` (`MMD-004`):** عبارات کوتاه متنی بنویسید (`det(A) ≠ 0`, `rank(A) = n`) و لینک‌ها را بیرون نمودار بیاورید.
4. **شکست خط با `<br>` و خط خالی اطراف بلوک:** پیش و پس از ```` ```mermaid ```` حتماً یک خط خالی بگذارید.
5. **سقف ۱۵ گره (`MMD-006`):** برای خوانایی موبایل، نمودارهای بزرگ‌تر را به دو نمودار متمرکز بشکنید (`flowchart TD` برای درخت تصمیم، `flowchart LR` برای سلسله‌مراتب ساختارها).

```mermaid
flowchart LR
    Magma["ماگما<br>(بسته بودن)"] -->|"+ شرکت‌پذیری"| Semigroup["نیم‌گروه"]
    Semigroup -->|"+ عضو همانی"| Monoid["مونوئید"]
    Monoid -->|"+ عضو معکوس"| Group["گروه"]
    Group -->|"+ جابجایی"| Abelian["گروه آبلی"]
```

---

## ۳. بلوک ```` ```fletcher ```` و استاندارد تصاویر SVG

### الف) دیاگرام‌های جابجایی مورب با ```` ```fletcher ````

````markdown
```fletcher
// https://quiver.local/?q=WzAsMyxbMCwwLCJHIl0sWzIsMCwiSCJdLFswLDEsIkcvXFxrZXIoXFx2YXJwaGkpIl0sWzAsMSwiXFx2YXJwaGkiXSxbMCwyLCJcXHBpIiwyXSxbMiwxLCJcXGJhcntcXHZhcnBoaX0iLDJdXQ==
#diagram(
  node((0, 0), $G$),
  node((2, 0), $H$),
  node((0, 1), $G / ker(phi)$),
  edge((0, 0), (2, 0), "->", $phi$),
  edge((0, 0), (0, 1), "->", $pi$, label-side: right),
  edge((0, 1), (2, 0), "-->", $overline(phi)$, label-side: right),
)
```
````

در زمان بیلد سایت، `typst` آفلاین این بلوک را با کش SHA-256 و تبدیل هوشمند `#000000 → currentColor` به `<figure class="umko-diagram" dir="ltr">` تبدیل می‌کند.

### ب) استاندارد SVG ایستا (`assets/images/`)

1. برای خطوط و برچسب‌های اصلی از `stroke="currentColor"` و `fill="currentColor"` استفاده کنید.
2. پس‌زمینهٔ سفید سخت‌کد حذف شود و ابعاد با `viewBox` واکنش‌گرا تنظیم گردد.
3. هر SVG دارای `aria-label` فارسی و فاقد `<script>` یا `<foreignObject>` باشد.
