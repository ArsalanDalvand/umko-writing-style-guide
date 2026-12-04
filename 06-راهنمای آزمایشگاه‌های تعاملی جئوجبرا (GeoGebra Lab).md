---
uid: "MK-00SG06"
kind: "concept"
subtype: "structure"
slug: "geogebra-lab-guide"
status: "canonical"
schema_version: "2.0.0"
title_fa: "راهنمای آزمایشگاه‌های تعاملی: GeoGebra، Mafs، JSXGraph و Pyodide"
title_en: "Interactive Labs Specification: GeoGebra, Mafs, JSXGraph, and Pyodide"
aliases:
  - "راهنمای جئوجبرا"
  - "راهنمای آزمایشگاه‌های تعاملی"
  - "راهنمای نوت‌بوک ژوپیتر"
  - "Interactive Labs Guide"
slogan_fa: "استاندارد آزمایشگاه‌های تعاملی وب (GeoGebra با ۱۰ قانون طلایی و .lab.json، Mafs، JSXGraph، کنترل زندهٔ متن با :param و اجرای Pyodide)."
slogan_en: "Web-native interactive labs specification: GeoGebra (10 golden rules + .lab.json), Mafs, JSXGraph, :param text bindings, and Pyodide."
msc_primary: "97G80"
tracks:
  - "pure_university"
  - "applied_eng"
  - "konkur_arshad"
  - "olympiad"
theory_scope: "knowledge-graph-ontology"
level: "L2_calc_basic"
bloom_cognitive: "understand"
bloom_knowledge: "conceptual"
dok: 2
authors:
  - "human:arsalan-dalvand"
created: 2026-11-19T21:30:00Z
updated: 2026-12-03T16:00:00Z
rel_requires:
  - "atomic-principles"
  - "mermaid-diagrams"
  - "course-packaging-publishing-guide"
tags:
  - شیوه‌نامه
  - جئوجبرا
  - Mafs
  - JSXGraph
  - Pyodide
---

:::abstract[چهار ستون آزمایشگاه‌های تعاملی و اصل آموزشی POE ($g = 0.98$)]
پایگاه دانش برای دستیابی به برترین تجربهٔ بصری و محاسباتی در وب، چهار ابزار مکمل را به‌طور بومی در اختیار نویسندگان می‌گذارد: (۱) **GeoGebra `web3d` محلی** برای آزمایشگاه‌های جامع ۲بعدی/۳بعدی، هندسه و CAS با دکمهٔ Play (`ggb_play_button: true`)؛ (۲) **جزایر فوق‌سبک `Mafs` و `JSXGraph`** برای نمودارهای سریع درون‌متنی و چیدمان دوتایی چسبان `::::split`؛ (۳) **پیوند زندهٔ متن به پارامترها (`:param`)** به سبک *Distill.pub / Mathigon*؛ و (۴) **سندباکس زندهٔ پایتون (`Pyodide 314.x`)** برای `python runnable` و نوت‌بوک‌های `.ipynb`.
هر آزمایشگاه باید بر مدار **«پیش‌بینی $\leftarrow$ مشاهده $\leftarrow$ تبیین (POE)»** طراحی شود (حداکثر ۲ تا ۳ اسلایدر کلیدی در نمای اولیه، بارگذاری Click-to-Launch و قفل نرم پیش‌بینی پیش از دستکاری، همراه با گزینهٔ رد شدن برای مرور).
:::

---

## ۱. اتصال زندهٔ متن به اسلایدرهای آزمایشگاه (`:param` و `::::split`)

به‌جای جدا کردن متن توضیحی از نمودار، به هر بلوک آزمایشگاه یک `id` بدهید (مثلاً `id: "span-3d"`) و در متن کنار آن (ترجیحاً درون `::::split{ratio="55:45" sticky="left"}`) از دایرکتیو درون‌خطی `:param` استفاده کنید:

```markdown
با تنظیم :param[روی محور اول]{lab="span-3d" set="k1=1,k2=0"} بردار حاصل دقیقاً هم‌راستای $u$ می‌شود؛
اما با :param[ترکیب خطی دلخواه]{lab="span-3d" set="k1=1.5,k2=-1"} مشاهده می‌کنید بردار قرمز همچنان روی صفحهٔ آبی می‌ماند.
```

با کلیک دانشجو روی عبارت رنگی، وب‌سایت مقادیر `k1` و `k2` را نرم روی همان آزمایشگاه GeoGebra، Mafs یا JSXGraph اعمال می‌کند و اگر آزمایشگاه هنوز بارگذاری نشده باشد، ابتدا آن را فعال می‌نماید.

---

## ۲. آزمایشگاه‌های جئوجبرا (GeoGebra Lab)

### الف) قواعد ساختاری و سقف‌های مهندسی

1. **صرفاً YAML خالص درون ```` ```geogebra ```` یا ```` ```ggb ````:** هرگز `<iframe>` یا `<script>` خام ننویسید.
2. **حذف کلیدهای خالی:** کلیدهای اختیاریِ بدون مقدار (`filename` یا `materialId`) باید به‌طور کامل حذف شوند. برای فایل `.ggb` در `assets/ggb/`، فقط نام فایل خالص (`filename: "calc1-gradient-3d.ggb"`) بنویسید.
3. **سقف‌ها:** `width` بین `200` تا `1600`، `height` بین `200` تا `1000`، حداکثر **۱۰۰ دستور** در `commands`، سقف حجم `.ggb` برابر **۵ مگابایت**، و ترجیحاً **۱ تا ۳ آزمایشگاه متمرکز** در هر صفحه.
4. **متن `caption` و `explain`:** برای هر مدل، عنوان گویا (با پشتیبانی از KaTeX درون‌خطی) و ۲ تا ۴ نکتهٔ راهنمای مشاهده بنویسید.

### ب) ده قانون طلایی کدهای ۱۰۰٪ بدون خطا در GeoGebra

1. نام دستورات دقیقاً **PascalCase** باشد (`Intersect`، `Derivative`، `Integral`، `Slider`، `SetColor`، `ZoomIn`).
2. تمام سطرهای `commands` در گیومهٔ دوتایی باشند (`- "eq1: x^2 + y^2 = 25"`).
3. ترتیب وابستگی خط‌به‌خط رعایت شود (اشیاء پایه و اسلایدرها پیش از اشیاء وابسته).
4. `appName` با بُعد تطابق داشته باشد (`3d` برای `Sphere`/`Plane`/`Surface`، `graphing` برای توابع، `geometry` یا `suite` برای هندسهٔ مسطحه، `classic` برای CAS همه‌کاره).
5. صرفاً اسکریپت خالص جئوجبرا بنویسید (بدون JS، پایتون یا `\frac` لاتک).
6. ضرب متغیرها را صریح با `*` بنویسید (`2*a*x + b`).
7. نام دستورات حتی با `language: fa` همیشه انگلیسی رسمی باشد.
8. شمارهٔ تقاطع‌های چندگانه را صریح بدهید (`P_1 = Intersect(f, g, 1)`).
9. دوربین را با `ZoomIn(minX, minY, maxX, maxY)` کادربندی کنید.
10. خطوط کمکی را با `SetLineStyle(h, 1)` متمایز و نقاط پایه را با `SetFixed(O, true)` قفل کنید.

### ج) کلیدهای مجاز YAML و نمونهٔ استاندارد

```yaml
id: "span-3d"              # اختیاری: شناسه برای اتصال دایرکتیو :param
appName: "3d"              # graphing | geometry | 3d | suite | classic | evaluator | scientific | notes
# filename: "span-3d.ggb"  # فقط در صورت استفاده از فایل .ggb در assets/ggb/
width: 800
height: 480
language: "fa"
showToolBar: false
showAlgebraInput: true
showResetIcon: true
showZoomButtons: true
preventFocus: true
transparentGraphics: false

commands:
  - "O = (0, 0, 0)"
  - "u = Vector(O, (2, 0, 1))"
  - "v = Vector(O, (0, 2, 1))"
  - "SpanPlane = Plane(O, u, v)"
  - "k1 = Slider(-2, 2, 0.1)"
  - "k2 = Slider(-2, 2, 0.1)"
  - "SetValue(k1, 1)"
  - "SetValue(k2, 1)"
  - "w = k1 * u + k2 * v"
  - "SetFixed(O, true)"
  - "SetColor(u, \"#2563eb\")"
  - "SetColor(v, \"#16a34a\")"
  - "SetColor(w, \"#dc2626\")"
  - "SetColor(SpanPlane, \"#93c5fd\")"
  - "SetFilling(SpanPlane, 0.35)"

caption: 'تجسم زیرفضای $\operatorname{span}(u, v)$ به‌صورت صفحهٔ گذرنده از مبدأ در $\mathbb{R}^3$'
explain:
  - 'با تغییر اسلایدرهای $k_1$ و $k_2$ ببینید بردار قرمز $w = k_1 u + k_2 v$ همواره روی صفحهٔ آبی می‌ماند.'
```

---

## ۳. آزمایشگاه‌های فوق‌سبک `Mafs` و `JSXGraph`

برای نمودارهای سریع ۲بعدی درون درسنامه‌ها و چیدمان `::::split` که به بارگذاری آنی (`< 100 KB`) و تطابق کامل با توکن‌های رنگی OKLCH روشن/تیره نیاز دارند:

* **بلوک ```` ```mafs ````:** YAML اعلانی برای نمودار توابع، بردارها، تبدیل‌های خطی ۲بعدی و نقاط قابل کشیدن (`movablePoint`) با برچسب‌های KaTeX HTML Overlay.
* **بلوک ```` ```jsxgraph ````:** کد اعلانی ایمن `JessieCode` (بدون اجرای جاوااسکریپت دلخواه) برای هندسهٔ اقلیدسی، مکان هندسی و میدان شیب ODE.

---

## ۴. اجرای زندهٔ پایتون (Pyodide `314.x`: `python runnable` و `.ipynb`)

* **ایمنی تولید (`CVE-2026-59214`):** Pyodide صرفاً درون `<iframe>` روی زیردامنهٔ بدون کوکی (`sandbox.<domain>` با هدرهای `COOP`/`COEP`/`CORP` و آینهٔ محلی هرس‌شده) اجرا می‌شود، با توقف دوسطحی (`SIGINT` روی `SharedArrayBuffer` $\to$ پس از `1500ms` ری‌استارت Worker)، محدودسازی `stdout` و پاک‌سازی خروجی با `DOMPurify` و KaTeX (`trust: false`).
* **بلوک ```` ```python runnable ````:** کوتاه (۵ تا ۳۰ خط)، ۱۰۰٪ خودبسنده (تمام `import`ها داخل همان بلوک)، وابسته صرفاً به بسته‌های آینهٔ محلی (`sympy`, `numpy`, `scipy`, `matplotlib`, `networkx`) و بدون دسترسی شبکه/فایل محلی؛ `garden lint` نحو آن را استاتیک با `ast.parse` چک می‌کند (`PY-001`).
* **نوت‌بوک `.ipynb` (`SC-01`):**
  1. نخستین سلول Markdown حاوی فرانت‌متر کامل UMKO v2.0 (`kind: code_kernel`، بدون `# H1` تکراری).
  2. یکتایی `cell.id` در تمام سلول‌ها (`NB-003`) و `nbformat >= 4` (`NB-002`).
  3. پیش از انتشار حتماً با `jupyter nbconvert --execute` اجرا و با خروجی ذخیره شود تا نمودارها و نتایج بدون معطلی بارگذاری Pyodide دیده شوند (`NB-004`). سقف حجم: **۱۰ مگابایت**.

---

## ۵. پروتکل `.lab.json` و اتصال به معلم سقراطی (`AG-UI`)

هر آزمایشگاه `visual_lab` می‌تواند یک فایل قرارداد سبک JSON در `assets/ggb/<slug>.lab.json` (ثبت‌شده در `ggb_schema`) داشته باشد که فهرست سفید `interactive_params`، `observable_outputs` و `guided_experiments` را مشخص می‌کند تا معلم سقراطی با پیام‌های زیر ۲۰۰ توکن وضعیت آزمایشگاه را بخواند و مأموریت‌های اکتشافی بدهد (راستی‌آزمایی نهایی همیشه در سندباکس سروری `SymPy/Z3` انجام می‌شود).
