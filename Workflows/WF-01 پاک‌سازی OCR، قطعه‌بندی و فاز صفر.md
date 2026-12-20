---
uid: "MK-00WF01"
kind: "remark"
subtype: "open_commentary"
slug: "wf-01-ingest-ocr-phase-0"
status: "canonical"
schema_version: "2.0.0"
title_fa: "دستورالعمل اجرایی WF-01: پاک‌سازی منبع، قطعه‌بندی ردگیر و تدوین فاز صفر"
title_en: "Workflow Prompt WF-01: Source Ingestion, Chunking, and Phase 0 Concordance"
slogan_fa: "پرامپت استاندارد مراحل ۱ و ۲ برای ۵ کانال ورودی همراه با garden ingest-tex صفر-توکنی و تدوین _pipeline/phase-0.md."
slogan_en: "Stage 1 & 2 agent workflow across 5 input channels with zero-token garden ingest-tex and _pipeline/phase-0.md."
msc_primary: "68P05"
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
created: 2026-12-03T01:18:00Z
updated: 2026-12-20T17:30:00Z
rel_requires:
  - "notes-conversion-pipeline-roadmap"
tags:
  - شیوه‌نامه
  - پرامپت_اجرایی
  - فاز_صفر
---

:::abstract[جایگاه در الگوریتم ۸ مرحله‌ای و ابزار صفر-توکنی]
این دستورالعمل **مراحل ۱ و ۲** از [[notes-conversion-pipeline-roadmap]] را اجرا می‌کند.
* **کانال `.tex` (۰ توکن کامل):** مستقیماً `./scripts/garden ingest-tex ./book/main.tex --out ./course/_raw/ch01 --chapter 1` را اجرا کنید (کامپایل `tikz`/`tikzcd` به SVG با `currentColor`، تولید `dependency_graph.json` و گیت سخت KaTeX).
* **کانال PDF دیجیتال / اسکن / DjVu:** انگلیسی ← `pdftotext` (متن دیجیتال)، `PaddleOCR-VL-1.6` یا `Docling 2.155 --pipeline vlm --vlm-model granite_docling_v2_2b`؛ فایل `.djvu` ← `djvutxt` یا `ddjvu` + OCR؛ فارسی ← `Marker v2.2` / `dots.mocr`؛ اسکن دوستونه ← `OpenCV` + `docuwarp` + `LAB` (بدون `Otsu` پیش‌فرض) + `RTL XY-Cut` + `Chandra OCR 2`/`olmOCR 2`.
* **کانال دست‌نویس استاد:** `Gemini 3 Flash Batch` (`media_resolution=high`) و تشدید ~۲۰٪ صفحات سخت به `Gemini 3.1 Pro Batch`.
:::

---

## ۱. ورودی‌های لازم پیش از اجرا

* مسیر پوشهٔ منبع خام در `_raw/<chapter>/`
* کانال ورودی (`tex_folder` | `typed_pdf` | `scanned_book` | `handwritten_notes` | `slides_markdown`) و پروفایل منبع (`lecture_notes` | `textbook` | `exam_mcq_707` | `olympiad` | `computational_cs`)
* نام درس/کتاب، نام استاد، `source_prefix` و `theory_scope` (`slug` خالص)

---

## ۲. متن دستورالعمل قابل تزریق به ایجنت

```markdown
تو «مهندس پیش‌پردازش ریاضی و معمار نمادگذاری» هستی. هیچ یادداشت نهایی دانشجویی در این مرحله ننویس؛ صرفاً دو خروجی تمیز بساز:
1. `_raw/<chapter>/متن-پاکسازی-شده.md` (دارای شناسه‌های پیوستهٔ `[Txx-By]` یا `[Pxx-By]`)
2. `_pipeline/phase-0.md` (مطابق قالب `Templates/03-Scaffolding/SC-05`)

### قوانین کانال ورودی:
- سورس LaTeX (`.tex`): خروجی `./scripts/garden ingest-tex` و `dependency_graph.json` را بازبینی کن تا صفر خطای KaTeX باقی بماند.
- PDF دیجیتال / اسکن کتاب: متن و فرمول‌ها را بدون اعتماد به CMap خراب XePersian استخراج کن؛ قضایای شکسته‌شده میان دو صفحه را بدوز (`[P12-B3+P13-B1]`) و پیوستگی شماره‌ها (`Thm 5.4 → 5.6`) را چک کن؛ نسخهٔ انگلیسی کتاب‌های خارجی در `_raw/` به زبان اصلی بماند.
- اسکن دست‌نویس استاد: دو پاس (رونویسی + ممیزی ریاضی برابر تصویر)؛ هر مورد ناخوانا را صریح با `[UNREADABLE: توضیح]` یا `[VERIFY: دو احتمال]` بزن و تذکرات شفاهی استاد را با `[Pxx-REMARK]` حفظ کن.

### خروجی دوم (`_pipeline/phase-0.md`):
- جدول کامل قرارداد نمادگذاری فصل (نماد، دستور خالص KaTeX، واژهٔ مصوب انجمن ریاضی، نگارش ممنوع).
- قراردادهای تعریفی فعال فصل (`conv_nat`، `conv_ring`، `conv_compact`، `conv_matrix_action`، `conv_composition_order`) و فهرست **فرض‌های پنهان و سراسری فصل (`standing_assumptions`)**.
- نرمال‌سازی حساس به مرز ریاضی: هرگز `NFKC` سراسری اجرا نکن؛ `U+200C` حفظ شود و ارقام فارسی درون `$...$` به لاتین برگردند.
- فهرست اولیهٔ مفاهیم مشترک (`reuse_core`)، پیش‌نیازهای جاافتاده (`bridge_prereq`) و نامزدهای آزمایشگاه تعاملی (`MathPlot` / `Microlab` / `GeoGebra` / `fletcher` / Pyodide / `quiz`).
```

---

## ۳. دروازه‌های تأیید خروجی (Gate 1 & Gate 2)

- [ ] تمام قطعات با شناسه‌های پیوسته و بدون افتادگی شماره‌گذاری شده‌اند و تمام `[UNREADABLE]`/`[VERIFY]` تعیین تکلیف شده‌اند.
- [ ] صفر ماکروی بسط‌نیافته و صفر خطای KaTeX در متن خام وجود دارد.
- [ ] `_pipeline/phase-0.md` با [[latex-conventions]] و [[atomic-principles]] هم‌خوانی ۱۰۰٪ دارد.
