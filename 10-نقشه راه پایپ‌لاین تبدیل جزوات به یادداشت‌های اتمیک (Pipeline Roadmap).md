---
uid: "MK-00SG10"
kind: "concept"
subtype: "structure"
slug: "notes-conversion-pipeline-roadmap"
status: "canonical"
schema_version: "2.0.0"
title_fa: "الگوریتم ۸ مرحله‌ای استخراج، نگارش و انتشار پایگاه دانش ریاضی"
title_en: "8-Stage Mathematical Knowledge Extraction, Wave Authoring, and Publishing Algorithm"
aliases:
  - "نقشه راه پایپ‌لاین تبدیل جزوات به یادداشت‌های اتمیک"
  - "الگوریتم ۸ مرحله‌ای تولید جزوه"
  - "Pipeline Roadmap"
slogan_fa: "الگوریتم مهندسی‌شدهٔ ۸ مرحله‌ای از استخراج صفر-توکنی و مانیفست YAML تا نگارش موجی، داور ۶-لایهٔ SymPy، ترکیب روایی و انتشار با ابزارهای garden."
slogan_en: "End-to-end 8-stage algorithm from 0-token ingestion and YAML manifests to wave authoring, 6-layer SymPy verification, and garden CLI publishing."
msc_primary: "68P05"
tracks:
  - "pure_university"
  - "applied_eng"
  - "konkur_arshad"
  - "olympiad"
  - "cs_theory"
theory_scope: "knowledge-graph-ontology"
level: "L3_undergrad_core"
bloom_cognitive: "apply"
bloom_knowledge: "procedural"
dok: 3
authors:
  - "human:arsalan-dalvand"
created: 2026-11-22T20:00:00Z
updated: 2026-12-20T17:30:00Z
rel_requires:
  - "styleguide-moc"
  - "atomic-principles"
  - "yaml-frontmatter-spec"
  - "course-packaging-publishing-guide"
tags:
  - شیوه‌نامه
  - الگوریتم_تولید
  - پایپ‌لاین
  - نگارش_موجی
  - garden_cli
---

:::abstract[فلسفهٔ الگوریتم ۸ مرحله‌ای (Traceable, Wave-Ordered & Verified)]
تبدیل جزوهٔ کلاسی، کتاب مرجع دانشگاهی، بانک تست کنکور یا منبع المپیادی به صدها یادداشت اتمیک وب-بومی بدون الگوریتم دروازه‌دار به چهار شکست منجر می‌شود: سرایت خطای OCR، افتادگی یا انفجار فایل‌های پوچ، پوسیدگی کانتکست (`Context Rot`) و نشت خطاهای ریاضی. این سند الگوریتم ۸ مرحله‌ای را همراه با **ابزارهای خط فرمان `./scripts/garden`** (`ingest-tex`، `scaffold`، `context-packet`، `compile-labs`، `lint`، `export-tex`) و ۶ دستورالعمل آماده در `Workflows/` تعریف می‌کند.
:::

---

## ۱. نمای کلان الگوریتم ۸ مرحله‌ای

```mermaid
flowchart TD
    S1["مرحلهٔ ۱: دریافت منبع، تبدیل و قطعه‌بندی<br>(garden ingest-tex یا OCR در _raw/)"] --> S2["مرحلهٔ ۲: پروفایل منبع و فاز ۰ نمادگذاری<br>(_pipeline/phase-0.md)"]
    S2 --> S3["مرحلهٔ ۳: تطبیق Core، تفکیک هوشمند و پوشش ۱۰۰٪<br>(_pipeline/manifest.yaml)"]
    S3 --> S4["مرحلهٔ ۴: داربست‌بندی خودکار (۰ توکن)<br>(garden scaffold: <slug>.md + course.yaml + xref)"]
    S4 --> S5["مرحلهٔ ۵: نگارش موجی امواج ۱ تا ۵<br>(garden context-packet 16.5K + WF-03)"]
    S5 --> S6["مرحلهٔ ۶: داور ریاضی خصمانهٔ ۶-لایه + SymPy/Z3<br>(WF-04 + Fresh Critic)"]
    S6 --> S7["مرحلهٔ ۷: موج ۶ — درسنامه، شب امتحان و course.yaml<br>(BP-16، BP-26 و WF-05)"]
    S7 --> S8["مرحلهٔ ۸: ممیزی garden lint و انتشار/چاپ<br>(وب‌سایت + garden export-tex / Typst)"]
```

---

## ۲. شرح مراحل ۸گانه و ابزارهای اجرایی

### مرحلهٔ ۱: دریافت منبع و قطعه‌بندی ردگیر (`WF-01`)

تمام منابع خام درون `_raw/<chapter>/` عایق می‌شوند و بسته به کانال ورودی پردازش می‌گردند:

| کانال ورودی | ابزار و پروتکل اثبات‌شده | الگوی قطعه |
| :--- | :--- | :---: |
| **۱. سورس LaTeX/XePersian (`.tex`)** | **۰ توکن با `./scripts/garden ingest-tex`:** `latexpand` $\to$ بازنویسی `\DeclareMathOperator`/`\let\Re\relax`/`\NewDocumentCommand` + شیم XePersian $\to$ کامپایل `tikz`/`tikzcd` به SVG با `xelatex -no-pdf` + `dvisvgm --currentcolor` $\to$ `Pandoc` + `math_kb.lua` (`dependency_graph.json`) $\to$ گیت سخت KaTeX | `[T01-B1]` |
| **۲. PDF تایپ‌شده (دیجیتال)** | انگلیسی: `pdftotext` (ممیزی/استخراج سریع متن دیجیتال)، `PaddleOCR-VL-1.6` یا `Docling 2.155+ --pipeline vlm --vlm-model granite_docling_v2_2b`؛ فارسی: `Marker v2.2` (`Surya 2.5`) یا `dots.mocr` (هرگز به لایهٔ متن خام XePersian PDF اعتماد نشود!) | `[P01-B1]` |
| **۳. اسکن کتاب مرجع چاپی / DjVu** | برای فایل‌های `.djvu`: استخراج لایهٔ متن با `djvutxt` یا تبدیل صفحه‌به‌صفحه با `ddjvu` و سپس OCR. برای اسکن تصویری: `OpenCV` Deskew + `docuwarp` + نرمال‌سازی نور `LAB` (بدون `Otsu` پیش‌فرض!) + `RTL XY-Cut` برای دوستونهٔ فارسی (۷۰۷) + `Chandra OCR 2`/`olmOCR 2` + دوخت مرزهای مبهم با `Flash-Lite` | `[P01-B1]` |
| **۴. اسکن دست‌نویس استاد / تخته** | `Gemini 3 Flash Batch` (`media_resolution=high`) با برچسب `[UNCLEAR]` + تشدید ~۲۰٪ صفحات سخت به `Gemini 3.1 Pro Batch` | `[P01-B1]` |
| **۵. اسلاید یا ویدیو** | `faster-whisper` آفلاین + یکپارچه‌سازی با شمارهٔ اسلاید/زمان | `[S01-B1]` |

* **دروازهٔ ۱:** صفر خطای KaTeX (`throwOnError: true`)، تعیین تکلیف تمام `[UNCLEAR]`/`[VERIFY]` و پیوستگی شماره‌گذاری منبع.

### مرحلهٔ ۲: پروفایل منبع و قرارداد نمادگذاری فاز ۰ (`WF-01` + `SC-05`)

* تدوین `_pipeline/phase-0.md`: پروفایل منبع (از ۵ پروفایل بخش ۳)، قراردادهای تعریفی فعال (`conv_*`)، فرض‌های پنهان و سراسری فصل (`standing_assumptions`) و جدول خطوط قرمز واژگان.

### مرحلهٔ ۳: تطبیق بین‌کتابی، تفکیک هوشمند و مانیفست ۱۰۰٪ (`WF-02` + `SC-03`)

* **تطبیق ۴-حالته و متقارن** با هستهٔ موجود سایت (`IDENTICAL_MERGE`، `EQUIVALENT_VARIANT`، `STRICT_SPECIALIZATION`، `DISTINCT_HOMONYM`).
* **ذخیرهٔ دوگانه (`verbatim_source` + `standing_assumptions`)** و **قیف ۴-لایهٔ کشف یال‌ها** با ثبت صریح `provenance` (`deterministic_ref`، `term_match_d4`، `llm_proof_dag`) درون ساختار بومی یال‌های YAML.
* **پوشش ۱۰۰٪ (`coverage_map`):** هر چانک `_raw/` دقیقاً در یکی از ۴ حالت `extract`، `merge_into`، `reuse_core` یا `skip` (با دلیل صریح) ثبت می‌شود.
* **دروازهٔ ۳ (قطعی با `garden scaffold`):** پوشش ۱۰۰٪ چانک‌ها، یکتایی `uid`/`slug`، اعتبار Enumها، منع `rel_depends_sig` به `is_disambiguation_hub: true` و صفر دور در ۶ زیرگراف هم‌جهت‌شدهٔ DAG.

### مرحلهٔ ۴: داربست‌بندی خودکار با ۰ توکن (`./scripts/garden scaffold`)

* اجرای `./scripts/garden scaffold ./course/_pipeline/manifest.yaml --vault ./course`:
  1. تخصیص قفل‌شدهٔ `uid` (`secrets.choice` در `_pipeline/uid-registry.json`).
  2. ساخت پوشه‌های تمیز فصل (`ch01-.../`) و فایل‌های `<slug>.md` / `<slug>.ipynb` پیش‌پرشده از قالب‌های UMKO v2.0.
  3. تولید/به‌روزرسانی **`course.yaml`** در ریشهٔ دوره و فایل فشردهٔ **`_pipeline/umko.xref.json`** (~۲۵ توکن به ازای هر اتم).

### مرحلهٔ ۵: نگارش موجی-توپولوژیک امواج ۱ تا ۵ (`./scripts/garden context-packet` + `WF-03`)

* ساخت بسته‌های سه‌ناحیه‌ای `16.5K` با سقف درجهٔ هاب (`--max-hub-degree 15`) و کش فریز‌شدهٔ موج (`Zone 1: 8K` قرارداد ایستا + `Zone 2: 5–6K` `phase-0.md` و `umko.xref.json` امواج قبلی + `Zone 3: 2–2.5K` دستهٔ ۳ تا ۱۰ اتم و والدهای ۱-گامه).
* **موج ۱:** `theory`، `axiom`، `symbol`، `bridge_prereq`، `concept`، `property` ← قفل `#definition`/`#axiom`/`#property`.
* **موج ۲:** `assertion` ← قفل `#statement` و برچسب‌های `:hyp{#H1..#Hn}` و `:goal{#G}`.
* **موج ۳:** `proof` (`:::::proof`/`::::step{uses=...}`/`:::warrant`)، `counterexample` (`ce_role: pivotal_bridging`)، `pitfall`.
* **موج ۴:** `example` (`:::fade-step`)، `visual_lab` (`MathPlot` / `Microlab` / `GeoGebra` + `:param` / `::::split` + `garden compile-labs`)، `algorithm`، `code_kernel`.
* **موج ۵:** `problem` (`quiz` + `cbm`)، `hint_ladder` (`#tier-0..4`)، `solution`، `technique`، `problem_archetype`، `comparison`، `remark`.
* **اصل Patch-Over-Scaffold:** ایجنت فایل داربست را مستقیم ویرایش می‌کند و فیلدهای قفل‌شدهٔ YAML را بازتولید نمی‌نماید.

### مرحلهٔ ۶: موتور داوری خصمانهٔ ۶-لایه + راستی‌آزمایی `SymPy/Z3` (`WF-04`)

* **لایهٔ ۰ و ۲ (۰ توکن):** `garden lint` (`UNUSED_HYPOTHESIS` روی `uses="H1..Hn"`، ۶ DAG، خوش‌تعریفی دامنه‌ها و نحو Python/GeoGebra/`quiz`).
* **لایهٔ ۳ (`SymDiag` با ۴ گاردریل):** راستی‌آزمایی محاسبات، نامساوی‌ها، مثال‌های نقض و کلید تست‌های `quiz` در `SymPy`/`Z3` (استخراج مخرج با `evaluate=False`، ممنوعیت `force=True`، `Rational` به‌جای اعشار، رمزگذاری مستقل دوم برای تفکیک خطای ترجمه از باگ ریاضی).
* **لایهٔ ۵ (`OSVerify` ناهم‌خانواده + `Fresh Critic`):** پیشنهاددهندهٔ خطا از خانوادهٔ مدلی متفاوت با نویسنده (AUC تا ۸۹٫۶٪)، رده‌بندی `FATAL_INVALIDATES` / `MINOR_GAP` / `FALSE_ALARM`، ریست تاریخچه پس از ۳ دور و امضای نهایی با `Fresh Critic` + ثبت `verification_tier`.

### مرحلهٔ ۷: موج ۶ — درسنامه، شب امتحان و `course.yaml` (`WF-05`)

* تولید درسنامهٔ روایی فصل (`BP-16` با ترتیب مثال پیش از دام، `:::quick-check`، `:cloze` و ترنسکلوژن `![[slug#id]]`)، برگهٔ جمع‌بندی شب امتحان (`BP-26` دوحالته با Blur-to-Recall)، و نهایی‌سازی **`course.yaml`**.

### مرحلهٔ ۸: دروازهٔ چهارلایهٔ کیفیت پیش از انتشار و پس از استقرار (4-Tier QA Gate)

هیچ به‌روزرسانی‌ای بدون عبور کامل از این ۴ لایهٔ تجربه‌آزموده روی محیط تولید منتشر نمی‌شود:

1. **لایهٔ ۱ (ایستا و واحد):** `./scripts/garden lint <course-dir> --fix` (`0 errors`)، `pnpm tsc`، `pnpm test` و `.venv/bin/pytest -q`.
2. **لایهٔ ۲ (کامپایلر واقعی آزمایشگاه‌ها):** `./scripts/garden compile-labs <course-dir> --no-cache --posters <dir>` (`0 errors, 0 warnings`) به‌همراه بازرسی چشمی پوسترهای PNG (رجوع به [[geogebra-lab-guide]]).
3. **لایهٔ ۳ (ممیزی دوگانهٔ PDF):** `./scripts/garden export-tex <course-dir> --out <dir> --mode full|cheatsheet [--book <slug>] --compile` با کنترل دوگانه:
   * **لاگ XeLaTeX:** `err=0, tcb=0, fh=0, hb>25=0, tofu=0`.
   * **اسکن متنی `pdftotext` روی کل PDF:** صفر نشت `[[`/`]]`، `:::`/`:cloze`/`:param`/`:sidenote`، `is_constructive`/`#H1`/`#H2`/`bqa-*`، `§` وارونه، ریاضی خام ASCII (`K_alpha`/`{x_n}`) و `??` + نمونه‌بینی تصویری با `pdftoppm`.
4. **لایهٔ ۴ (بازرسی زندهٔ مرورگر در چند نما):** اسکرین‌شات و ممیزی DOM با Playwright در `1920×1080` و `1440×900` در **هر دو تم روشن و تیره** (صفر خطای کنسول/صفحه، صفر سرریز اسلایدرها/دِک کنترل و نمایش صحیح تامبنیل‌های `/labs`) همراه با استقرار بدون اتلاف داده (رجوع به [[course-packaging-publishing-guide]]).

---

## ۳. جدول ۵ پروفایل تطبیقی منبع و حالت تدریجی جلسه-به-جلسه

| پروفایل منبع | اولویت لایهٔ غنی‌سازی (`origin: synthesis`) | قالب‌های غالب |
| :--- | :--- | :--- |
| **۱. جزوهٔ کلاسی و دست‌نویس** | پل‌های پیش‌نیاز، پر کردن گام‌های جاافتاده، مثال نقض `pivotal_bridging`، حفظ شهود استاد | `BP-01`–`BP-06`، `BP-14`، `BP-16`، `BP-26` |
| **۲. کتاب مرجع دانشگاهی** | پل‌های پیش‌نیاز پایه، شهود `:::abstract`، نردبان پولیا برای تمرین‌ها، آزمایشگاه GeoGebra/Mafs | `BP-01`–`BP-09`، `BP-11`، `BP-15`، `BP-16` |
| **۳. بانک تست کنکور ارشد و ۷۰۷** | تیپ‌بندی (`BP-13`)، شگرد زیر ۶۰ ثانیه (`BP-10`)، بلوک `quiz` با `cbm` و اتصال `rel_isomorphic_variant` | `BP-08`، `BP-10`، `BP-12`–`BP-14`، `BP-26` |
| **۴. مسائل المپیاد و مسابقات** | روایت کشف ایده (`heuristic_walkthrough`)، نردبان ۵پله‌ای، پیکربندی المپیادی، مقیاس MOHS | `BP-07`، `BP-09`، `BP-11`–`BP-13` |
| **۵. ریاضی محاسباتی، عددی و CS** | الگوریتم‌ها، چیدمان `::::split` با `python runnable` و نوت‌بوک‌های `.ipynb` پیش‌اجراشده | `BP-22`، `BP-23`، `SC-01`، `BP-15`، `BP-24` |

* **حالت افزودن تدریجی جلسه-به-جلسه:** فایل‌های `_pipeline/phase-0.md`، `manifest.yaml` و `umko.xref.json` موجود را بارگذاری کنید، مفاهیم جدید را با `uid` تازه اضافه و صرفاً روی اتم‌های جدید و فرزندان متأثر (`Desc_G(v)`) امواج ۵ و ۶ و `garden lint` را اجرا نمایید.

---

## ۴. قرارداد اجرایی فشردهٔ ۱۴بندی برای ایجنت‌های نگارنده (UMKO v2.0)

1. **عایق اسناد داخلی:** هیچ لینکی به `_raw/` یا `_pipeline/` در یادداشت‌های عمومی ندهید.
2. **نام فایل = `<slug>.md` (یا `.ipynb`):** الگوی `^[a-z0-9-]+$`؛ بدون `# H1` تکراری در بدنه (`title_fa` هدر صفحه است).
3. **YAML v2.0 خالص:** `schema_version: "2.0.0"`؛ هدف تمام `rel_*`، `theory_scope` و `superseded_by` منحصراً `slug` خالص یا آبجکت ساختاریافته (بدون `"[[...]]"` و بدون `edge_notes` رشته‌ای)؛ لاتک درون YAML فقط در تک‌کوتیشن `'...'`.
4. **پیوند یکپارچه در متن:** `[[slug]]` (عنوان خودکار) یا `[[slug|برچسب فارسی]]`؛ ترنسکلوژن با `![[slug#id]]` (عمق $\le 3$).
5. **کانتینرهای معنایی `:::` (صفر `>` و صفر `^id`):** رعایت قانون دونقطهٔ بیرونی > درونی (`:::::` > `::::` > `:::`) و شناسه‌های کانونی `{#definition}`، `{#statement}`، `{#property}`، `{#axiom}`، `{#problem}`، `{#algorithm}`، `{#counterexample}`، `{#pitfall}`.
6. **برهان تعاملی بدون حشو:** در `BP-03` فرض‌ها با `:hyp[...]{#H1 ce="..."}` و حکم با `:goal[...]{#G}`؛ در `BP-04` گام‌ها با `::::step[...]{uses="H1,H2"}` و `:::warrant[...]` (صفر `UNUSED_HYPOTHESIS` و صفر جدول دستی تکراری).
7. **تفکیک هوشمند و صفر متغیر آزاد:** تزریق صریح `standing_assumptions` فصل؛ حذف کامل بخش‌های اختیاریِ بی‌مصداق و حذف بخش دستی «پیوندهای مرتبط».
8. **لحن کتاب درسی، روان‌نویسی و صفر نشت متادیتا (`STY-001..007`):** نثر روان و فعال مطابق بخش ۵ و ۶ [[markdown-directives-typography-guide]]؛ بدون دست‌تکان‌دادن اثباتی (`STY-001`)، بدون ارجاع خطی در اتم (`STY-002`) و بدون نشت `is_constructive`/`#H1`/`:cloze`/`bqa-*` یا ریاضی خام ASCII در نثر و تیترها.
9. **لاتک خالص KaTeX (`v0.19+`):** بدون ماکروی سفارشی؛ شکستن معادلات طولانی در `aligned`؛ ارقام فارسی در نثر و انگلیسی در ریاضی.
10. **یادآوری فعال بومی:** `:cloze[...]` و `:::quick-check` در درسنامه و `BP-26`؛ `:::fade-step` در `BP-05`؛ بلوک `quiz` با `cbm: true` و `pitfall_uid` در `BP-08`؛ پله‌های `#tier-0..4` با `gate="reflective"` در `BP-11`.
11. **ابزارهای بصری سه‌لایه و آزمایشگاه‌ها:** انتخاب بر پایهٔ [[mermaid-diagrams]] (`MathPlot` برای محور حقیقی/بازه‌ها/۲بعدی، `Microlab` برای ساختارهای گسسته، `GeoGebra` خودمیزبان با `language: "en"`، `showZoomButtons: false` و نسبت ۵:۳ برای هندسه/مختلط/۳بعدی، `Mermaid` با یونیکد تمیز و پوستر ۳۰۰ DPI) + عبور اجباری از `garden compile-labs --no-cache`.
12. **ساختار دورهٔ واحد:** ثبت ترتیب و فصل‌ها در یک فایل `course.yaml` در ریشهٔ دوره.
13. **تایپوگرافی `ISIRI 6219`:** نیم‌فاصلهٔ دقیق، گیومهٔ `«...»`، ویرگول `،` و نقطه‌ویرگول `؛` (قابل اطمینان با `garden lint --fix`).
14. **تکمیل ۱۰۰٪:** صفر جای‌نگهدار `[...]` یا `\dots` در خروجی نهایی.
