---
uid: "MK-00SG00"
kind: "collection"
subtype: "roadmap"
slug: "styleguide-moc"
status: "canonical"
schema_version: "2.0.0"
title_fa: "نقشه راه شیوه‌نامه نگارش یادداشت‌های ریاضی (استاندارد وب-بومی UMKO v2.0)"
title_en: "Mathematical Authoring Style Guide MOC (UMKO v2.0 Web-First)"
aliases:
  - "نقشه راه شیوه‌نامه نگارش"
  - "شیوه‌نامه نگارش پایگاه دانش ریاضیات"
  - "UMKO v2.0 Style Guide"
slogan_fa: "قانون اساسی، نقشهٔ ماژول‌ها و جدول مالکیت قواعد برای نگارش، استخراج و انتشار یادداشت‌های اتمیک وب-بومی ریاضیات."
slogan_en: "Constitution, module roadmap, and single-source-of-truth index for web-native atomic mathematical authoring."
msc_primary: "68P05"
tracks:
  - "pure_university"
  - "applied_eng"
  - "konkur_arshad"
  - "olympiad"
theory_scope: "knowledge-graph-ontology"
level: "L3_undergrad_core"
bloom_cognitive: "understand"
bloom_knowledge: "metacognitive"
dok: 3
authors:
  - "human:arsalan-dalvand"
created: 2026-11-19T21:30:00Z
updated: 2026-12-04T04:40:00Z
tags:
  - شیوه‌نامه
  - استاندارد_وب_بومی
  - UMKO_v2
---

:::abstract[هدف و جایگاه این شیوه‌نامه (۱۰۰٪ وب-بومی)]
این مجموعه **مرجع رسمی و استاندارد هدف (UMKO v2.0 Web-First)** برای نگارش، استخراج از جزوه‌ها و انتشار محتوا روی **وب‌سایت پایگاه دانش ریاضیات** است و هم‌زمان برای **نویسندگان انسانی** و **ایجنت‌های هوش مصنوعی** تدوین شده است.
تنها هدف ما بیشینه کردن کیفیت یادگیری، پایداری داده و تجربهٔ تعاملی در وب‌سایت اختصاصی خودمان است؛ بنابراین هیچ قید یا سازش برآمده از ابزارهای دسکتاپ جانبی در این استاندارد وجود ندارد. تمام قواعد به‌طور یکپارچه با **Astro 5 + React 19 + Tailwind v4**، موتور رندر **KaTeX-First Hybrid (`v0.19.1+`)**، دایرکتیوهای معنایی **Generic Directives (`remark-directive`)**، پشتهٔ بصری چندلایه (**GeoGebra + Mafs + JSXGraph + Typst `fletcher` + Mermaid + SVG**)، سندباکس **Pyodide (`314.x`)**، چاپ سه‌سطحی (**Playwright + Typst + XePersian `.tex`**)، گراف **Sigma.js + PostgreSQL 16** و **معلم سقراطی Hybrid Graph-RAG + SymPy/Z3** هم‌تراز شده‌اند.
:::

---

## ۱. نقشهٔ کلان ماژول‌های شیوه‌نامه

```mermaid
flowchart TD
    MOC["00 - نقشه راه شیوه‌نامه (UMKO v2.0)"] --> Core["01 - اصول اتمیک، نام‌گذاری slug و لحن علمی"]
    MOC --> YAML["02 - فرانت‌متر YAML ساختاریافته و هستی‌شناسی UMKO"]
    MOC --> MD["09 - مارک‌داون، دایرکتیوهای وب و تایپوگرافی فارسی"]
    MOC --> LaTeX["03 - فرمول‌ها و نمادهای لاتک / KaTeX"]
    MOC --> Boxes["04 - کانتینرهای معنایی ریاضی و برهان تعاملی"]
    MOC --> Visual["05 - سیاست بصری، fletcher و Mermaid"]
    MOC --> Labs["06 - آزمایشگاه‌های تعاملی GeoGebra، Mafs، JSXGraph و Pyodide"]
    MOC --> Links["07 - پیوندهای یکپارچهٔ slug، ترنسکلوژن Knowl و گراف دانش"]
    MOC --> Problem["08 - حل مسئله، تست‌ها، quiz و نردبان سقراطی"]
    MOC --> Pipe["10 - الگوریتم ۸ مرحله‌ای تولید و ابزارهای garden CLI"]
    MOC --> Pkg["11 - ساختار بستهٔ دوره (course.yaml) و انتشار وب‌سایت"]
    MOC --> Bil["12 - راهنمای دوزبانه‌سازی، ترجمهٔ علمی و هم‌ترازی زبانی"]

    Core -.-> YAML
    Core -.-> Pkg
    LaTeX -.-> Boxes
    Problem -.-> Links
    Pipe -.-> Core
    Pipe -.-> Pkg
    YAML -.-> Bil
    MD -.-> Bil
```

---

## ۲. فهرست ماژول‌های شیوه‌نامه

### الف) معماری، نگارش علمی و استاندارد داده

* **[[atomic-principles|01 - اصول بنیادین اتمیک، نام‌گذاری و لحن علمی]]:** اصول سه‌گانهٔ زتل‌کاستن، تفکیک هوشمند، نام‌گذاری یکتای `<slug>.md`، حذف `H1` تکراری، لحن علمی فارسی (`STY-001..007`) و انضباط دوزبانه.
* **[[yaml-frontmatter-spec|02 - فرانت‌متر YAML و هستی‌شناسی UMKO v2.0]]:** فیلدهای عمومی و اختصاصی، ۲۱ نوع (`kind`) و ۷۵ زیرنوع (`subtype`)، روابط `rel_*` با `slug` خالص و متادیتای ساختاریافتهٔ یال‌ها، و ۶ زیرگراف هم‌جهت‌شدهٔ ۱۲ قید Strict DAG.
* **[[markdown-directives-typography-guide|09 - مارک‌داون، دایرکتیوهای وب و تایپوگرافی فارسی]]:** خطوط خالی، جدول‌های GFM با محافظت بومی `|`، دایرکتیوهای تعاملی (`::::tabs`، `::::split`، `:cloze`، `:param`، `:sidenote`، `:::quick-check`) و استاندارد `ISIRI 6219`.

### ب) نمایش ریاضی، کانتینرها و آزمایشگاه‌های تعاملی

* **[[latex-conventions|03 - شیوه‌نامهٔ فرمول‌ها و نمادهای لاتک (KaTeX)]]:** محصورسازی `$...$` و `$$...$$`، جدول نمادهای استاندارد، ماتریس‌ها، `amscd`، شماره‌گذاری معادلات `\eqref` و پوشش هیبریدی `\mathbb{1}`/`fletcher`/`bussproofs`.
* **[[callouts-guide|04 - کانتینرهای معنایی ریاضی و برهان تعاملی]]:** کانتینرهای `:::definition{#definition}`، `:::theorem{#statement}`، `:::::proof`/`::::step{uses="H1"}`/`:::warrant`، برچسب‌های `:hyp` و `:goal`، نمای اسکلت و حالت خودکار پازل برهان (Parsons).
* **[[mermaid-diagrams|05 - سیاست ابزارهای بصری، fletcher و Mermaid]]:** ماتریس فنی انتخاب ابزار بصری (GeoGebra، Mafs، JSXGraph، `fletcher`، `amscd`، Mermaid، Pyodide و SVG با `currentColor`).
* **[[geogebra-lab-guide|06 - آزمایشگاه‌های تعاملی (GeoGebra، Mafs، JSXGraph و Pyodide)]]:** بلوک‌های `geogebra` (۱۰ قانون طلایی و `.lab.json`)، `mafs`، `jsxgraph`، پیوند زندهٔ متن به پارامترها (`:param`)، `python runnable` و نوت‌بوک‌های `.ipynb`.

### ج) شبکهٔ دانشی و حل مسئله

* **[[wikilinks-graph-guide|07 - پیوندهای یکپارچهٔ slug، ترنسکلوژن Knowl و گراف دانش]]:** پیونددهی یکدست با `[[slug]]` و `[[slug|برچسب فارسی]]`، شناسه‌های بومی `{#id}`، ترنسکلوژن `![[slug#id]]`، پنل خودکار روابط معکوس و مقیاس‌پذیری گراف (`Sigma.js`).
* **[[problem-solving-guide|08 - حل مسئله، تست‌های کنکور و نردبان سقراطی]]:** معماری دوگانهٔ ضد-لو-رفتن پاسخ، بلوک تعاملی `quiz` با `cbm` و `pitfall_uid`، تست‌های ارشد/۷۰۷، مسائل المپیادی و نردبان ۵پله‌ای پولیا با قفل بازاندیشی.

### د) پایپ‌لاین تولید، ورک‌فلوها و بسته‌بندی دوره

* **[[notes-conversion-pipeline-roadmap|10 - الگوریتم ۸ مرحله‌ای تولید و ابزارهای garden CLI]]:** خط لولهٔ ۸ مرحله‌ای از استخراج صفر-توکنی `garden ingest-tex` و OCR تشدیدشونده تا `garden scaffold`، نگارش موجی `garden context-packet`، داور ۶-لایهٔ خصمانه و `garden lint --fix`.
* **[[course-packaging-publishing-guide|11 - ساختار بستهٔ دوره (course.yaml) و انتشار در وب‌سایت]]:** پوشه‌بندی تمیز انگلیسی، مانیفست واحد `course.yaml`، عایق `_raw/` و `_pipeline/`، موتور تسلط `KST-BKT-FSRS-FIRe`، بنر قراردادهای `conv_*` و خروجی چاپی سه‌سطحی (`Playwright` / `Typst` / `garden export-tex`).
* **[[bilingual-translation-guide|12 - راهنمای دوزبانه‌سازی، ترجمهٔ علمی و هم‌ترازی زبانی]]:** معماری متقارن `en/` و `fa/` با `uid` و گراف واحد، فیلدهای کنترلی `source_hash`/`translation_status`، شش قانون ترجمه (`BIL-001..006`)، واژه‌نامهٔ قفل‌شده و ۵ گیت کیفیت دوزبانه.
* **پوشهٔ `Workflows/` (۶ دستورالعمل اجرایی آماده):** `WF-01` تا `WF-05` + `[[wf-06-bilingual-translation-parity|WF-06]]` همگام با استاندارد UMKO v2.0 و ابزارهای `garden`.

### هـ) مخزن الگوهای ساختاری (`Templates/` — ۳۱ الگو)

* **`Templates/01-Core/` (۱۸ الگوی هسته‌ای):** `BP-01` تا `BP-17` و `BP-26` (بدون `# H1` تکراری، بدون بخش‌های دستی تکراری روابط، مجهز به دایرکتیوهای وب-بومی).
* **`Templates/02-Support/` (۸ الگوی پشتیبان):** `BP-18` تا `BP-25`.
* **`Templates/03-Scaffolding/` (۵ الگوی عملیاتی):** `SC-01` (نوت‌بوک `.ipynb`)، `SC-02` (مانیفست کلان دوره `course.yaml`)، `SC-03` (مانیفست استخراج `manifest.yaml`)، `SC-04` (متن معرفی اختیاری دوره) و `SC-05` (`phase-0.md`).

---

## ۳. جدول مالکیت قواعد (Single Source of Truth)

| حوزهٔ قاعده | سند مالک (مرجع واحد) |
| :--- | :--- |
| اصول اتمیک، تفکیک هوشمند، نام‌گذاری `<slug>.md`، حذف `H1` بدنه و لحن علمی | [[atomic-principles]] |
| فرانت‌متر YAML ساختاریافته، ۲۱ `kind`، ۷۵ `subtype`، ۳۲ رابطه و ۶ زیرگراف DAG | [[yaml-frontmatter-spec]] |
| فرمول‌های KaTeX، نمادگذاری استاندارد، ماتریس‌ها، `amscd` و `\eqref` | [[latex-conventions]] |
| کانتینرهای `:::theorem`/`:::::proof`/`::::step`/`:::warrant` و `:hyp`/`:goal` | [[callouts-guide]] |
| ماتریس انتخاب ابزار بصری، `fletcher`، Mermaid و SVG سازگار با تم | [[mermaid-diagrams]] |
| آزمایشگاه‌های GeoGebra، Mafs، JSXGraph، `:param`، `python runnable` و `.ipynb` | [[geogebra-lab-guide]] |
| پیوندهای یکپارچهٔ `[[slug]]`، لنگرهای `{#id}`، Knowl، ترنسکلوژن و گراف | [[wikilinks-graph-guide]] |
| حل مسئله، `quiz`، تست‌های ارشد/۷۰۷، المپیاد و نردبان ۵پله‌ای پولیا | [[problem-solving-guide]] |
| CommonMark/GFM، دایرکتیوهای `::::tabs`/`::::split`/`:cloze`/`:sidenote` و `ISIRI 6219` | [[markdown-directives-typography-guide]] |
| الگوریتم ۸ مرحله‌ای تولید، اقتصاد توکن و ابزارهای `garden` CLI | [[notes-conversion-pipeline-roadmap]] |
| ساختار پوشه‌ها، `course.yaml`، جداسازی `_raw/`، Mastery و چاپ سه‌سطحی | [[course-packaging-publishing-guide]] |
| معماری دوزبانه (`en/` و `fa/`)، هم‌ترازی `BIL-001..006`، واژه‌نامهٔ قفل‌شده و ۵ گیت QA | [[bilingual-translation-guide]] |

---

## ۴. چک‌لیست سریع پیش از انتشار هر یادداشت روی وب‌سایت

- [ ] **تمرکز و نام‌گذاری:** یادداشت از معیار تفکیک هوشمند پیروی می‌کند، نام فایل دقیقاً `<slug>.md` (یا `<slug>.ipynb`) است و هیچ `# H1` تکراری در بدنه ندارد.
- [ ] **شناسنامهٔ YAML v2.0:** `schema_version: "2.0.0"`، تمام روابط `rel_*` و `theory_scope` با `slug` خالص (بدون `"[[...]]"`) ثبت شده‌اند و ۶ زیرگراف DAG بی‌دور هستند.
- [ ] **کانتینرهای معنایی و پیوندها:** بلوک‌های کلیدی با `:::directive{#id}` نوشته شده‌اند، پیوندها از `[[slug]]` یا `[[slug|برچسب]]` استفاده می‌کنند و هیچ لینکی به `_raw/` یا `_pipeline/` وجود ندارد.
- [ ] **سلامت فنی:** اجرای `./scripts/garden lint <course-dir>` با صفر خطا (KaTeX، دایرکتیوها، `UNUSED_HYPOTHESIS`، `quiz`، GeoGebra، Python AST و `course.yaml`) عبور کرده است.
