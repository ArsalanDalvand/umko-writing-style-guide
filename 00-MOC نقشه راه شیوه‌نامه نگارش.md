---
uid: "MK-00SG00"
kind: "collection"
subtype: "roadmap"
slug: "styleguide-moc"
status: "canonical"
schema_version: "2.0.0"
title_fa: "نقشه راه شیوه‌نامه نگارش یادداشت‌های ریاضی (استاندارد UMKO v2.0 — ویرایش ۲.۱)"
title_en: "Mathematical Authoring Style Guide MOC (UMKO v2.0 — Edition v2.1)"
aliases:
  - "نقشه راه شیوه‌نامه نگارش"
  - "شیوه‌نامه نگارش پایگاه دانش ریاضیات"
  - "UMKO v2.0 Style Guide"
slogan_fa: "قانون اساسی، نقشهٔ ماژول‌ها و جدول مالکیت قواعد برای نگارش، استخراج، کامپایل آزمایشگاه‌ها و انتشار وب/PDF یادداشت‌های اتمیک ریاضیات."
slogan_en: "Constitution, module roadmap, and single-source-of-truth index for web-native atomic math authoring, lab compilation, and PDF QA."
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
updated: 2026-12-20T17:30:00Z
tags:
  - شیوه‌نامه
  - استاندارد_وب_بومی
  - UMKO_v2
---

:::abstract[هدف و جایگاه این شیوه‌نامه (UMKO v2.0 — ویرایش ۲.۱ تجربه‌آزموده)]
این مجموعه **مرجع رسمی و تجربه‌آزمودهٔ استاندارد UMKO v2.0 (ویرایش ۲.۱)** برای نگارش، استخراج از جزوه‌ها و انتشار دوزبانهٔ محتوا روی **وب‌سایت پایگاه دانش ریاضیات** و **کتاب‌های چاپی XePersian/XeLaTeX** است و هم‌زمان برای **نویسندگان انسانی** و **ایجنت‌های هوش مصنوعی** تدوین شده است.
تمام قواعد بر پایهٔ تجربهٔ تولید ۴۰۰+ یادداشت دوزبانه، ۱۸ آزمایشگاه کامپایل‌شده و ۱٬۶۰۰+ صفحه PDF با **Astro 5 + React 19 + Tailwind v4**، موتور **KaTeX-First Hybrid**، دایرکتیوهای معنایی **`remark-directive`**، معماری بصری سه‌لایه (**MathPlot بومی SVG+KaTeX + Microlab [نقشهٔ راه] + GeoGebra `web3d` خودمیزبان `ggb.<domain>`**)، نمودارهای **Mermaid** با پوستر ۳۰۰ DPI، گیت **`garden compile-labs`**، چاپ دوگانهٔ ممیزی‌شده (**XeLaTeX + `pdftotext`**)، قواعد روان‌نویسی و صفر نشت متادیتا، گراف دانش و **استقرار بدون اتلاف داده** هم‌تراز شده‌اند.
:::

---

## ۱. نقشهٔ کلان ماژول‌های شیوه‌نامه

```mermaid
flowchart TD
    MOC["00 - نقشه راه شیوه‌نامه (UMKO v2.0)"] --> Core["01 - اصول اتمیک، نام‌گذاری slug و لحن علمی"]
    MOC --> YAML["02 - فرانت‌متر YAML ساختاریافته و هستی‌شناسی UMKO"]
    MOC --> MD["09 - مارک‌داون، دایرکتیوها، روان‌نویسی و چاپ/BiDi"]
    MOC --> LaTeX["03 - فرمول‌ها و نمادهای لاتک / KaTeX"]
    MOC --> Boxes["04 - کانتینرهای معنایی ریاضی و برهان تعاملی"]
    MOC --> Visual["05 - سیاست بصری ۳لایه، MathPlot و Mermaid"]
    MOC --> Labs["06 - آزمایشگاه‌های تعاملی GeoGebra، MathPlot و Pyodide"]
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
* **[[markdown-directives-typography-guide|09 - مارک‌داون، دایرکتیوهای وب، روان‌نویسی و چاپ/BiDi]]:** خطوط خالی، جدول‌های GFM و انضباط A4، دایرکتیوهای تعاملی (`::::tabs`، `::::split` با `:::pane[عنوان]`، `:cloze`، `:param`، `:sidenote`، `:::quick-check`)، استاندارد `ISIRI 6219`، روان‌نویسی (`Fluency Conventions`) و ممنوعیت نشت متادیتا.

### ب) نمایش ریاضی، کانتینرها و آزمایشگاه‌های تعاملی

* **[[latex-conventions|03 - شیوه‌نامهٔ فرمول‌ها و نمادهای لاتک (KaTeX)]]:** محصورسازی `$...$` و `$$...$$`، جدول نمادهای استاندارد، ماتریس‌ها، `amscd`، شماره‌گذاری معادلات `\eqref` و پوشش هیبریدی `\mathbb{1}`/`fletcher`/`bussproofs`.
* **[[callouts-guide|04 - کانتینرهای معنایی ریاضی و برهان تعاملی]]:** کانتینرهای `:::definition{#definition}`، `:::theorem{#statement}`، `:::::proof`/`::::step{uses="H1"}`/`:::warrant`، برچسب‌های `:hyp` و `:goal`، نمای اسکلت و حالت خودکار پازل برهان (Parsons).
* **[[mermaid-diagrams|05 - سیاست بصری سه‌لایه و نمودارهای Mermaid]]:** ماتریس انتخاب ابزار بصری (`MathPlot` SVG+KaTeX، `Microlab` [نقشهٔ راه]، `GeoGebra` خودمیزبان، `Mermaid` با یونیکد و پوستر ۳۰۰ DPI، `amscd`، SVG و نقشهٔ راه `fletcher`/Pyodide).
* **[[geogebra-lab-guide|06 - آزمایشگاه‌های تعاملی (GeoGebra، MathPlot، Microlab و Pyodide)]]:** ۱۶ قانون طلایی GeoGebra HTML5، طرحوارهٔ کامل YAML (`controls`/`readouts`/`presets`/`poe`/`missions`/`explain`)، قواعد BiDi، کامپایلر واقعی `garden compile-labs` و بازرسی بصری دو رزولوشن.

### ج) شبکهٔ دانشی و حل مسئله

* **[[wikilinks-graph-guide|07 - پیوندهای یکپارچهٔ slug، ترنسکلوژن Knowl و گراف دانش]]:** پیونددهی یکدست با `[[slug]]` و `[[slug|برچسب فارسی]]`، شناسه‌های بومی `{#id}`، ترنسکلوژن `![[slug#id]]`، پنل خودکار روابط معکوس و مقیاس‌پذیری گراف (`Sigma.js`).
* **[[problem-solving-guide|08 - حل مسئله، تست‌های کنکور و نردبان سقراطی]]:** معماری دوگانهٔ ضد-لو-رفتن پاسخ، بلوک تعاملی `quiz` با `cbm` و `pitfall_uid`، تست‌های ارشد/۷۰۷، مسائل المپیادی و نردبان ۵پله‌ای پولیا با قفل بازاندیشی.

### د) پایپ‌لاین تولید، ورک‌فلوها و بسته‌بندی دوره

* **[[notes-conversion-pipeline-roadmap|10 - الگوریتم ۸ مرحله‌ای تولید و ابزارهای garden CLI]]:** خط لولهٔ ۸ مرحله‌ای از `garden ingest-tex` و استخراج PDF/DjVu (`pdftotext`/`djvutxt`/`ddjvu`) تا `garden scaffold`، نگارش موجی، داور ۶-لایه، `garden compile-labs` و گیت چهارلایهٔ انتشار.
* **[[course-packaging-publishing-guide|11 - ساختار بستهٔ دوره (course.yaml) و انتشار در وب‌سایت]]:** پوشه‌بندی تمیز انگلیسی، `course.yaml` (با پشتیبانی چندکتابی `book_slug`/`book_entry`)، عایق `_raw/` و `_pipeline/`، استقرار بدون اتلاف داده و خروجی چاپی سه‌سطحی (`Playwright` / `Typst` / `garden export-tex`).
* **[[bilingual-translation-guide|12 - راهنمای دوزبانه‌سازی، ترجمهٔ علمی و هم‌ترازی زبانی]]:** معماری متقارن `en/` و `fa/` با `uid` و گراف واحد، فیلدهای کنترلی `source_hash`/`translation_status`، قوانین `BIL-001..006` (شامل کلیدهای قفل/قابل ترجمهٔ `BP-15` و نماد `$...$` در `[TITLE]`) و ۵ گیت کیفیت دوزبانه.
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
| ماتریس انتخاب ابزار بصری سه‌لایه، `Mermaid` (پوستر ۳۰۰ DPI)، `amscd` و SVG | [[mermaid-diagrams]] |
| آزمایشگاه‌های `GeoGebra` (۱۶ قانون طلایی و `compile-labs`)، `MathPlot`، `Microlab` و `Pyodide` | [[geogebra-lab-guide]] |
| پیوندهای یکپارچهٔ `[[slug]]`، لنگرهای `{#id}`، Knowl، ترنسکلوژن و گراف | [[wikilinks-graph-guide]] |
| حل مسئله، `quiz`، تست‌های ارشد/۷۰۷، المپیاد و نردبان ۵پله‌ای پولیا | [[problem-solving-guide]] |
| CommonMark/GFM، دایرکتیوها، `ISIRI 6219`، روان‌نویسی (`Fluency`) و چاپ/BiDi بدون نشت | [[markdown-directives-typography-guide]] |
| الگوریتم ۸ مرحله‌ای تولید، ابزارهای `garden` CLI و گیت چهارلایهٔ QA | [[notes-conversion-pipeline-roadmap]] |
| ساختار پوشه‌ها، `course.yaml` (چندکتابی)، استقرار بدون اتلاف داده و چاپ سه‌سطحی | [[course-packaging-publishing-guide]] |
| معماری دوزبانه (`en/` و `fa/`)، هم‌ترازی `BIL-001..006`، واژه‌نامهٔ قفل‌شده و ۵ گیت QA | [[bilingual-translation-guide]] |

---

## ۴. چک‌لیست سریع پیش از انتشار هر یادداشت یا دوره روی وب‌سایت

- [ ] **تمرکز، نام‌گذاری و روان‌نویسی:** یادداشت از معیار تفکیک هوشمند و قواعد روان‌نویسی (بخش ۵ سند `09`) پیروی می‌کند، نام فایل دقیقاً `<slug>.md` (یا `<slug>.ipynb`) است و هیچ `# H1` تکراری در بدنه ندارد.
- [ ] **شناسنامهٔ YAML v2.0:** `schema_version: "2.0.0"`، تمام روابط `rel_*` و `theory_scope` با `slug` خالص (بدون `"[[...]]"`) ثبت شده‌اند و ۶ زیرگراف DAG بی‌دور هستند.
- [ ] **کانتینرها، پیوندها و صفر نشت متادیتا:** بلوک‌های کلیدی با `:::directive{#id}` نوشته شده‌اند، پیوندها از `[[slug]]` یا `[[slug|برچسب]]` استفاده می‌کنند، هیچ لینکی به `_raw/` یا `_pipeline/` وجود ندارد و **هیچ نشت `is_constructive`/`#H1`/`:cloze`/`bqa-*` یا ریاضی خام ASCII در نثر و تیترها نیست**.
- [ ] **سلامت فنی و آزمایشگاه‌ها:** `./scripts/garden lint <course-dir>` (`0 errors`) و برای آزمایشگاه‌های تعاملی `./scripts/garden compile-labs <course-dir> --no-cache` (`0 errors, 0 warnings`) عبور کرده‌اند.
- [ ] **ممیزی دوگانهٔ PDF و بازرسی بصری زنده:** خروجی `garden export-tex --compile` هم در لاگ XeLaTeX (`err=0, tcb=0, fh=0, hb>25=0, tofu=0`) و هم در اسکن `pdftotext` صفر خطا دارد، و صفحهٔ زندهٔ وب در `1920×1080` و `1440×900` (روشن و تیره) بدون هم‌پوشانی برچسب یا سرریز اسلایدرها دیده شده است.
