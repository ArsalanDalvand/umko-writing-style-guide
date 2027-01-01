---
uid: "MK-00SG02"
kind: "concept"
subtype: "structure"
slug: "yaml-frontmatter-spec"
status: "canonical"
schema_version: "2.0.0"
title_fa: "مشخصات فنی فرانت‌متر و شناسنامه YAML (استاندارد UMKO v2.0)"
title_en: "YAML Frontmatter and Metadata Specification (UMKO v2.0 Web-First)"
aliases:
  - "راهنمای فرانت‌متر و شناسنامه YAML"
  - "استاندارد UMKO v2.0"
  - "UMKO v2.0 Specification"
slogan_fa: "مشخصات کامل فیلدهای عمومی و اختصاصی، ۲۱ نوع سند، ۷۵ زیرنوع، روابط rel_* با slug خالص و متادیتای ساختاریافتهٔ یال‌ها در UMKO v2.0."
slogan_en: "Complete UMKO v2.0 web-first metadata spec: 21 kinds, 75 subtypes, clean slug relations, structured edge metadata, and 6 normalized DAGs."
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
rel_requires:
  - "atomic-principles"
tags:
  - شیوه‌نامه
  - متادیتا
  - YAML
  - UMKO_v2
---

:::abstract[اصل بنیادین شناسنامهٔ وب-بومی در UMKO v2.0]
فرانت‌متر (بلوک میان دو خط `---` در ابتدای هر یادداشت) قرارداد ماشینی مستقیم میان فایل مارک‌داون، وب‌سایت **Astro 5**، پایگاه دادهٔ **PostgreSQL 16 (`JSONB` + `note_edges`)**، موتور تسلط **FSRS-FIRe** و معلم هوشمند **Graph-RAG** است.
در نسخهٔ **UMKO v2.0 (وب-بومی)**، دو محدودیت قدیمی کنار گذاشته شده‌اند:
1. هدف تمام روابط (`rel_*`، `theory_scope`، `superseded_by`) منحصراً **`slug` خالص بدون کروشه** است (`semigroup` ✅ به‌جای `"[[semigroup]]"`).
2. برای یال‌های دارای متادیتا (مانند `strength`، `provenance`، `condition`، `holds`)، به‌جای کلید رشته‌ای قدیمی `edge_notes` با جداکنندهٔ `|`، مستقیماً از **آبجکت ساختاریافتهٔ بومی YAML** درون همان فهرست `rel_*` استفاده می‌شود.
:::

---

## ۱. جدول کامل فیلدهای عمومی (Core Fields)

| کلید YAML | الزام | نوع داده | فرمت و مقادیر مجاز | نقش در وب‌سایت و پایگاه داده |
| :--- | :---: | :--- | :--- | :--- |
| `uid` | **الزامی** | Text | `^MK-[0-9A-HJKMNP-TV-Z]{6}$` | شناسهٔ تغییرناپذیر Crockford Base32 (بدون O/I/L/U)؛ تولید با `secrets.choice` در `uid-registry.json`؛ نشانی دائمی `/id/<uid>` |
| `kind` | **الزامی** | Enum | یکی از ۲۱ مقدار مصوب | کلاس اصلی سند؛ تعیین‌کنندهٔ شکل گره، رنگ، فیلدهای اختصاصی و پنل‌های UI |
| `subtype` | **الزامی** | Enum | یکی از ۷۵ زیرنوع مجاز | زیرنوع دقیق متناظر با همان `kind` |
| `slug` | **الزامی** | Text | `^[a-z0-9-]+$` | شناسهٔ انگلیسی یکتا؛ دقیقاً برابر نام فایل (`<slug>.md`) و نشانی `/notes/<slug>` |
| `previous_slugs` | اختیاری | List of Text | فهرست `slug`های قبلی | ریدایرکت تک‌گامهٔ HTTP 301 در صورت تغییر نادر `slug` |
| `status` | **الزامی** | Enum | `seed`، `draft`، `reviewed`، `verified`، `canonical`، `deprecated` | چرخهٔ اعتبار علمی؛ در `deprecated` کلید `superseded_by` الزامی است |
| `schema_version` | **الزامی** | Text | `"2.0.0"` | نسخهٔ طرحواره برای اعتبارسنجی Zod و مهاجرت بدون قطعی |
| `title_fa` | **الزامی** | Text | رشتهٔ فارسی | عنوان رسمی صفحه (`<h1>` وب‌سایت مستقیماً از همین کلید ساخته می‌شود) |
| `title_en` | **الزامی** | Text | رشتهٔ انگلیسی | عنوان بین‌المللی برای جستجوی دوزبانه و هم‌ترازی مراجع |
| `aliases` | توصیه‌شده | List of Text | آرایهٔ رشته‌ها | مترادف‌های فارسی/انگلیسی برای جستجوی `Ctrl+K` و بازیابی هیبریدی |
| `slogan_fa` | **الزامی** (جز `remark`) | Text | جملهٔ تک‌خطی فارسی | چکیدهٔ بالای صفحه، پیش‌نمایش کارت گراف و بردارسازی؛ از KaTeX پشتیبانی می‌کند |
| `slogan_en` | توصیه‌شده | Text | جملهٔ تک‌خطی انگلیسی | هم‌ترازی دوزبانه و جستجوی معنایی |
| `msc_primary` | **الزامی** (جز `remark`) | Text | `^\d{2}[A-Z-][0-9X]{2}$` | کد ۵کاراکتری MSC2020 (مانند `"20D05"` یا `"15A03"`) |
| `msc_secondary` | اختیاری | List of Text | فهرست کدهای MSC2020 | شاخه‌های فرعی |
| `tracks` | **الزامی** | List of Enum | زیرمجموعهٔ ۶ مسیر مجاز | `olympiad`، `pure_university`، `applied_eng`، `konkur_arshad`، `cs_theory`، `recreational` |
| `theory_scope` | شرطی | Pure Slug | `<theory-slug>` | نظریهٔ حاکم (مانند `zfc-foundations` یا `algebraic-structures-foundations`)؛ مبنای بنر زندهٔ `conv_*` در وب‌سایت |
| `level` | **الزامی** | Enum | ۵ سطح آموزشی | `L1_intro`، `L2_calc_basic`، `L3_undergrad_core`، `L4_grad_advanced`، `L5_research` |
| `bloom_cognitive` | **الزامی** | Enum | ۶ سطح بلوم | `remember`، `understand`، `apply`، `analyze`، `evaluate`، `create` |
| `bloom_knowledge` | **الزامی** | Enum | ۴ بُعد دانش بلوم | دقیقاً یکی از `factual`، `conceptual`، `procedural`، `metacognitive` |
| `dok` | توصیه‌شده | Number | عدد صحیح `1` تا `4` | عمق دانش وب (Webb's Depth of Knowledge) |
| `sources` | توصیه‌شده | List (Text or Object) | رشته یا آبجکت `{work, ref, page}` | مثال ساختاریافته: `{ work: rudin-pma, ref: "Thm 2.41", page: 40 }` یا کوتاه `"rudin-pma#Thm2.41"` |
| `instructor` | اختیاری | Text یا List | نام استاد درس منبع | ویژهٔ جزوه‌های کلاسی؛ تفکیک‌شده از `authors` |
| `authors` | **الزامی** | List of Text | الگوی LOKF | `["human:arsalan-dalvand"]` یا `["process:ai-agent/2.0"]` |
| `created` / `updated` | **الزامی** | DateTime | ISO-8601 UTC | زمان ایجاد و آخرین ویرایش (`2026-12-03T16:00:00Z`) |
| `superseded_by` | شرطی | Pure Slug | `<new-slug>` | الزامی هنگام `status: deprecated` (سیاست Tombstone و HTTP 301) |
| `verification_tier` | توصیه‌شده | Enum | ۵ سطح اعتبارسنجی | `L0_schema`، `L1_cas_checked`، `L2_osverify_passed`، `L3_lean_kernel`، `L4_human_audited` |
| `lang` | **الزامی در مخزن دوزبانه** | Enum | `"fa"` یا `"en"` | زبان اصلی بدنهٔ این فایل؛ مبنای رندر مسیر `/fa/notes/` یا `/en/notes/` (رجوع به [[bilingual-translation-guide]]) |
| `translation_role` | شرطی | Enum | `"source"` یا `"translation"` | تفکیک نسخهٔ مبدأ تألیف از نسخهٔ ترجمه‌شده در درخت‌های متقارن دوزبانه |
| `translation_status` | شرطی | Enum | `synced`، `outdated`، `draft`، `reviewed`، `human_audited` | وضعیت همگامی ترجمه با نسخهٔ مبدأ |
| `source_lang` | شرطی | Text | کد زبان مبدأ (مثلاً `"en"`) | الزامی برای یادداشت‌های دارای `translation_role: "translation"` |
| `source_hash` | شرطی | Text | `^sha256:[0-9a-f]{12}$` | هش بدنهٔ نسخهٔ مبدأ در لحظهٔ ترجمه برای کشف خودکار واگرایی |
| `translators` | شرطی | List of Text | الگوی LOKF | `["human:arsalan-dalvand"]` یا `["process:ai-translator/2.0"]`؛ تفکیک‌شده از `authors` |
| `tags` | اختیاری | List of Text | برچسب موضوعی | کمک به کشف موضوعی (هیچ منطق سیستمی به `tags` وابسته نیست) |

---

## ۲. رده‌بندی کامل ۲۱ نوع (`kind`) و ۷۵ زیرنوع (`subtype`)

### گروه ۱: مبانی، نظریه‌ها و نمادگذاری (۳ `kind` و ۹ `subtype`)

| `kind` | شکل گره | `subtype`های مجاز | توضیح و مصادیق |
| :--- | :---: | :--- | :--- |
| `theory` | دایرهٔ دوجداره | `foundation`، `domain_theory`، `cs_model` | بنیادهای منطقی (ZFC)، نظریهٔ شاخه (نظریهٔ گروه‌ها)، مدل‌های محاسباتی |
| `axiom` | دایرهٔ دوجداره | `foundational`، `domain_postulate` | اصول پایه‌ای منطق/مجموعه‌ها یا اصول متعارف یک نظریه |
| `symbol` | دایره | `operator`، `relation`، `constant`، `convention` | عملگرها، روابط، ثابت‌ها و قراردادهای نمادگذاری |

### گروه ۲: مفاهیم، اشیاء و ویژگی‌ها (۲ `kind` و ۷ `subtype`)

| `kind` | شکل گره | `subtype`های مجاز | توضیح و مصادیق |
| :--- | :---: | :--- | :--- |
| `concept` | دایره | `structure`، `type_concept`، `role_concept`، `object_instance` | ساختار (گروه)، نوع (عدد اول)، نقش (مقسوم‌علیه/مولد)، شیء یکتا (گراف پترسن) |
| `property` | دایره | `boolean_trait`، `invariant`، `regularity` | ویژگی بولی (فشردگی)، ناوردا (بُعد/دترمینان)، همواری (لیپشیتس) |

### گروه ۳: گزاره‌ها، اثبات‌ها و مصادیق (۴ `kind` و ۱۸ `subtype`)

| `kind` | شکل گره | `subtype`های مجاز | توضیح و مصادیق |
| :--- | :---: | :--- | :--- |
| `assertion` | شش‌ضلعی | `theorem`، `proposition`، `lemma`، `corollary`، `criterion`، `identity`، `inequality`، `conjecture`، `refuted_conjecture` | تمام گزاره‌های ریاضی، معیارها، نامساوی‌ها و حدس‌ها |
| `proof` | مربع | `rigorous`، `sketch`، `computational` | اثبات کامل صوری، طرح کلی اثبات، اثبات محاسباتی |
| `example` | لوزی | `canonical`، `worked`، `boundary` | مثال کانونی، مثال حل‌شدهٔ گام‌به‌گام (`fade-step`)، مثال مرزی |
| `counterexample` | لوزی | `hypothesis_drop`، `converse_failure`، `pathology` | مثال نقض حذف فرض، نقض عکس قضیه، شیء پاتولوژیک |

### گروه ۴: حل مسئله، المپیاد و آزمون‌های تخصصی (۶ `kind` و ۲۱ `subtype`)

| `kind` | شکل گره | `subtype`های مجاز | توضیح و مصادیق |
| :--- | :---: | :--- | :--- |
| `problem` | مثلث | `olympiad_proof`، `olympiad_short`، `university_proof`، `university_calc`، `exam_mcq` | مسائل اثباتی/کوتاه‌پاسخ المپیاد، تمرین‌های دانشگاهی، تست‌های ارشد و ۷۰۷ |
| `solution` | لوزی | `rigorous_full`، `exam_shortcut`، `heuristic_walkthrough`، `cas_assisted` | راه‌حل کامل، شگرد تستی سریع، روایت کشف ایده، راه‌حل با CAS |
| `hint_ladder` | مثلث | `socratic_polya`، `exam_cue` | نردبان ۵پله‌ای پولیا، راهنمای تشخیص تیپ تست |
| `technique` | لوزی | `proof_strategy`، `olympiad_config`، `exam_trick`، `polya_heuristic` | راهبرد اثبات، پیکربندی المپیادی، شگرد تستی، هیوریستیک پولیا |
| `problem_archetype` | مثلث | `olympiad_family`، `exam_type`، `canonical_template` | خانوادهٔ ساختاری مسائل و تیپ‌های آزمونی |
| `pitfall` | مثلث | `logical_fallacy`، `domain_edge_trap`، `misconception` | مغالطهٔ منطقی، دام دامنه و شرایط مرزی، کج‌فهمی مفهومی |

### گروه ۵: آزمایشگاه بصری، الگوریتم و محاسبات (۳ `kind` و ۱۱ `subtype`)

| `kind` | شکل گره | `subtype`های مجاز | توضیح و مصادیق |
| :--- | :---: | :--- | :--- |
| `visual_lab` | دایره | `geogebra_2d`، `geogebra_3d`، `geogebra_cas`، `interactive_canvas` | آزمایشگاه ۲بعدی/۳بعدی/CAS جئوجبرا یا شبیه‌ساز تعاملی وب (`MathPlot`/`Microlab`/`Mafs`/`JSXGraph`/Canvas) |
| `algorithm` | دایره | `exact_symbolic`، `numerical_method`، `combinatorial_graph`، `optimization_randomized` | الگوریتم‌های جبری، عددی، گرافی و بهینه‌سازی |
| `code_kernel` | مربع | `symbolic_cas`، `numerical_experiment`، `formal_snippet` | نوت‌بوک `.ipynb` یا هستهٔ کد `Python`/`SymPy`/`Lean 4` |

### گروه ۶: ترکیب، مقایسه و یادداشت تفسیری (۳ `kind` و ۹ `subtype`)

| `kind` | شکل گره | `subtype`های مجاز | توضیح و مصادیق |
| :--- | :---: | :--- | :--- |
| `collection` | هشت‌ضلعی | `chapter_handout`، `problem_set`، `roadmap`، `index_hub` | درسنامهٔ فصل، برگهٔ جمع‌بندی/تمرین، نقشهٔ مسیر و صفحهٔ کانونی |
| `comparison` | دایره | `concept_matrix`، `method_tradeoff` | ماتریس مقایسهٔ مفاهیم یا راهبردهای حل |
| `remark` | دایره | `intuition`، `historical`، `open_commentary`، `preface`، `methodology` | جستار شهودی، یادداشت تاریخی، حاشیهٔ تفسیری، پیش‌گفتار و راهنما، منابع و روش‌شناسی |

---

## ۳. فیلدهای اختصاصی بر اساس `kind`

* **ویژهٔ `kind: theory` (قراردادهای تعریفی — موتور بنر زندهٔ `conv_*` در وب‌سایت):**
  * `conv_nat`: `includes_zero` یا `positive_only`
  * `conv_ring`: `unital` یا `rng_general`
  * `conv_compact`: `open_cover_only` یا `compact_hausdorff`
  * `conv_quasicompact`: `bourbaki_non_hausdorff` یا `unused`
  * `conv_matrix_action`: `left_column` ($Av$) یا `right_row` ($vA$)
  * `conv_composition_order`: `right_to_left` یا `left_to_right`
* **ویژهٔ `kind: concept`:**
  * `is_disambiguation_hub` *(Boolean، پیش‌فرض `false`)*: برای صفحات چتری چندقراردادی (`ring`، `natural-numbers`). **خطای سخت `DEF-001`:** هیچ `assertion` یا `proof` مجاز نیست در `rel_depends_sig` مستقیماً به هاب ابهام‌زدایی اشاره کند؛ باید به گرهٔ دقیق لایهٔ ۱ (`unital-ring` یا `rng`) قفل شود.
* **ویژهٔ `kind: property` و `assertion`:** `value_type` (`boolean` | `numeric` | `cardinal` | `parametric`) و `foundational_context` (`ZFC` | `ZF` | `constructive` | `finite_dim` | `choice_dependent`).
* **ویژهٔ `kind: counterexample`:** `ce_role` (`pivotal_bridging` | `pathology`).
* **ویژهٔ `kind: proof`:** `proof_methods` (الزامی، زیرمجموعه‌ای از ۱۷ راهبرد استاندارد: `direct`، `contradiction`، `contrapositive`، `induction`، `strong_induction`، `infinite_descent`، `extremal`، `invariance`، `pigeonhole`، `bijective`، `double_counting`، `probabilistic`، `generating_function`، `analytic`، `geometric`، `algebraic`، `topological`) و `is_constructive` (`true` | `false` | `null`).
* **ویژهٔ `kind: problem`:** `spoiler_shield: true`، `answer_type` (`proof` | `find_and_prove` | `short_answer` | `calculation` | `mcq`)، `mohs` (مضرب ۵ از `0` تا `60`)، `contest`، `contest_year`، `contest_code`، `time_budget_min`؛ و برای `exam_mcq`: `exam_origin`، `correct_option` (`1..4` — قرنطینه‌شده در `spoiler_tier = 3`)، `shortcut_time_sec`.
* **ویژهٔ `kind: visual_lab`:**
  * `visual_engine`: `mathplot` | `geogebra` | `microlab` | `mafs` | `jsxgraph` | `canvas` (انتخاب بر پایهٔ معماری بصری سه‌لایه — رجوع به [[mermaid-diagrams]]).
  * ویژهٔ GeoGebra: `ggb_app` (`geometry` پیش‌فرض ترسیم‌های ترکیبی ۲بعدی با منحنی و `Segment` | `3d` | `graphing` | `classic` | `suite`)، `ggb_asset`، `ggb_schema` (مسیر `.lab.json`)، `ggb_sha256`، `ggb_play_button: true`.
* **ویژهٔ `kind: code_kernel`:** `kernel_lang` (`python` | `sage` | `julia` | `lean4` | `isabelle`) و `notebook_asset`.
* **ویژهٔ پل‌های صوری و شناسه‌های بیرونی:** `formal_system` (`lean4` | `isabelle` | `rocq`)، `formal_decls`، `formal_status` (`none` | `recorded` | `checked` | `reviewed` | `mathlibok`)، `alignment_fidelity` (`exact` | `stronger` | `weaker` | `partial` — مراقب Junk Values در Mathlib باشید!) و `ext_proofwiki`، `ext_nlab`، `ext_wikidata`، `ext_stacks`، `ext_oeis`، `ext_pibase`، `ext_aops`.

---

## ۴. اطلس ۳۲ رابطهٔ گراف در ۷ صفحهٔ متعامد

کل شبکه دارای **۳۲ رابطه** است: ۲۹ کلید `rel_*` در YAML، یک کلید `superseded_by`، و ۲ رابطهٔ استخراج‌شده از AST بدنه (`transcludes` از `![[...]]` و `local_context_uses` از `[[...]]`).

| صفحهٔ گراف | کلیدهای YAML / AST | قیود Strict DAG |
| :--- | :--- | :--- |
| **۱. استنتاجی و منطقی (۷)** | `rel_imports_theory`، `rel_depends_sig`، `rel_depends_def`، `rel_depends_proof`، `rel_proves`، `rel_implies`، `rel_refutes` | `imports_theory`، `depends_sig`، `depends_def`، `depends_proof` + `reverse(proves)` |
| **۲. هستی‌شناختی و ساختاری (۶)** | `rel_extends`، `rel_has_field`، `rel_generalizes` *(هرگز `rel_specializes` ننویسید!)*، `rel_has_trait`، `rel_role_in`، `rel_dual_of` | `extends`، `has_field`، `reverse(generalizes)` |
| **۳. حل مسئله و آزمون (۶)** | `rel_solves`، `rel_uses_technique`، `rel_matches_archetype`، `rel_isomorphic_variant`، `rel_applies_theorem`، `rel_triggers_pitfall` | جهت‌دار / متقارن (بدون قید DAG) |
| **۴. آموزشی و پیش‌نیاز (۵)** | `rel_requires`، `rel_scaffolds`، `rel_illustrates`، `rel_correlates` *(میان‌شاخه‌ای، غیرDAG)*، `rel_contrasts_with` | `rel_requires` |
| **۵. ترکیب و درون‌گنجانی (۳)** | `transcludes` (AST)، `rel_is_part_of`، `local_context_uses` (AST) | `transcludes` (عمق $\le 3$) + `reverse(is_part_of)` |
| **۶. بصری، محاسباتی و تفسیری (۳)** | `rel_visualizes`، `rel_witness_for`، `rel_annotates` | جهت‌دار |
| **۷. تبار و نسخه‌گذاری (۲)** | `rel_derived_from`، `superseded_by` | `superseded_by` |

### ۶ زیرگراف هم‌جهت‌شده برای آزمون ۱۲ قید Strict DAG در `garden lint`

برای حذف هم‌زمان منفی کاذب (اثبات‌های دوری) و مثبت کاذب (زوج‌های دوجهتهٔ `extends`/`generalizes` و `transcludes`/`is_part_of`)، `garden lint` یال‌ها را در ۶ زیرگراف زیر می‌سنجد:
1. **`SG1_proof_acyclicity`:** `rel_depends_proof` $\cup$ `reverse(rel_proves)`
2. **`SG2_sig_def_theory`:** `rel_depends_sig` $\cup$ `rel_depends_def` $\cup$ `rel_imports_theory`
3. **`SG3_structure_hierarchy`:** `rel_extends` $\cup$ `rel_has_field` $\cup$ `reverse(rel_generalizes)`
4. **`SG4_pedagogical_prereq`:** `rel_requires`
5. **`SG5a_composition`:** `transcludes` $\cup$ `reverse(rel_is_part_of)`
6. **`SG5b_versioning`:** `superseded_by`

---

## ۵. قواعد نگارش YAML بدون خطا و نمونهٔ استاندارد UMKO v2.0

1. **اسلاگ خالص بدون کروشه:** همیشه `rel_extends: [semigroup]` بنویسید، نه `["[[semigroup]]"]`.
2. **متادیتای ساختاریافتهٔ یال (بومی YAML):** هر عنصر درون هر لیست `rel_*` می‌تواند یا رشتهٔ سادهٔ `slug` باشد، یا آبجکتی با کلید الزامی `slug` و صفت‌های اختیاری (`strength`، `provenance`، `condition`، `holds`، `note`).
3. **لاتک درون YAML فقط با تک‌کوتیشن (`'...'`):** هر رشتهٔ YAML حاوی `\` (مانند `slogan_fa` و `quiz`) باید داخل تک‌کوتیشن `'...'` نوشته شود تا `\frac`، `\to` و `\neq` به کاراکترهای کنترلی خراب نشوند (`YAML-003`).

```yaml
---
uid: "MK-04HE1N"
kind: "assertion"
subtype: "theorem"
slug: "heine-borel-theorem-rn"
status: "canonical"
schema_version: "2.0.0"

title_fa: "قضیه هاینه-بورل در فضای اقلیدسی"
title_en: "Heine-Borel Theorem in Euclidean Space"
aliases:
  - "قضیه بورل-لبگ"
  - "Borel-Lebesgue Theorem"
slogan_fa: 'زیرمجموعه‌ای از $\mathbb{R}^n$ فشرده است اگر و تنها اگر بسته و کران‌دار باشد.'
slogan_en: 'A subset of $\mathbb{R}^n$ is compact if and only if it is closed and bounded.'

msc_primary: "26B05"
msc_secondary:
  - "54D30"
tracks:
  - "pure_university"
  - "konkur_arshad"
theory_scope: "real-analysis-foundations"
level: "L3_undergrad_core"
bloom_cognitive: "evaluate"
bloom_knowledge: "conceptual"
dok: 3
verification_tier: "L3_lean_kernel"

rel_depends_sig:
  - "compact-space"
  - "closed-set"
  - "bounded-set"
  - "euclidean-space"
rel_generalizes:
  - "compactness-closed-interval"
rel_requires:
  - "open-cover"
  - "bolzano-weierstrass-theorem"
  - slug: "metric-space"
    strength: "soft"
    provenance: "deterministic_ref"
rel_triggers_pitfall:
  - "pitfall-closed-bounded-implies-compact"

formal_system: "lean4"
formal_decls:
  - "Metric.isCompact_iff_isClosed_bounded"
formal_status: "mathlibok"
alignment_fidelity: "exact"

sources:
  - work: "rudin-pma"
    ref: "Thm 2.41"
    page: 40
authors:
  - "human:arsalan-dalvand"
created: 2026-04-12T09:15:00Z
updated: 2026-12-04T04:40:00Z
tags:
  - آنالیز_ریاضی
  - توپولوژی
---
```
