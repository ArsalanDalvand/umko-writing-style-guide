---
uid: "MK-00SG06"
kind: "concept"
subtype: "structure"
slug: "geogebra-lab-guide"
status: "canonical"
schema_version: "2.0.0"
title_fa: "راهنمای آزمایشگاه‌های تعاملی: GeoGebra، MathPlot، Microlab و Pyodide"
title_en: "Interactive Labs Specification: GeoGebra, MathPlot, Microlab, and Pyodide"
aliases:
  - "راهنمای جئوجبرا"
  - "راهنمای آزمایشگاه‌های تعاملی"
  - "راهنمای MathPlot"
  - "راهنمای نوت‌بوک ژوپیتر"
  - "Interactive Labs Guide"
slogan_fa: "استاندارد تجربه‌آزمودهٔ آزمایشگاه‌های تعاملی وب: GeoGebra خودمیزبان (۱۶ قانون طلایی و garden compile-labs)، MathPlot بومی، طرحوارهٔ کامل YAML و قواعد BiDi."
slogan_en: "Battle-tested interactive labs spec: self-hosted GeoGebra (16 golden rules + garden compile-labs), native MathPlot, full YAML schema, and BiDi safety."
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
updated: 2026-12-20T17:30:00Z
rel_requires:
  - "atomic-principles"
  - "mermaid-diagrams"
  - "course-packaging-publishing-guide"
tags:
  - شیوه‌نامه
  - جئوجبرا
  - MathPlot
  - Microlab
  - Pyodide
  - compile_labs
---

:::abstract[معماری آزمایشگاه‌های تعاملی و چرخهٔ POE ($g = 0.98$)]
پایگاه دانش برای بیشترین کیفیت آموزشی و پایداری در وب‌سایت و PDF، از سه لایهٔ تعاملی مکمل (به‌همراه سندباکس پایتون در نقشهٔ راه) بهره می‌برد:
1. **MathPlot بومی (SVG + KaTeX):** موتور سبک و فوری در تم روشن/تیره برای بازه‌ها، سوپریمم/اینفیمم، $\varepsilon$–$N$/$\varepsilon$–$\delta$ و نمودارهای ۲بعدی.
2. **GeoGebra `web3d` خودمیزبان (`ggb.<domain>`):** برای هندسهٔ پیوستهٔ قابل کشیدن، مکان هندسی مختلط، رویه‌های ۳بعدی و CAS با بارگذاری Click-to-Launch (`ggb_play_button: true`) و گیت کامپایلر واقعی `garden compile-labs`.
3. **Microlab (React + SVG — نقشهٔ راه):** برای ساختارهای گسسته، ترکیبیاتی و پرمتن فارسی (مانند نمودار ون، کانتور و ترومینو).

انتخاب بین این موتورها تابع ماتریس [[mermaid-diagrams]] است. هر آزمایشگاه بر مدار **«پیش‌بینی $\leftarrow$ مشاهده $\leftarrow$ تبیین (POE)»** طراحی می‌شود؛ پس از ثبت پیش‌بینی یا رد کردن در حالت مرور (`dismissAsReview`)، نوار POE به‌صورت خودکار فشرده می‌شود تا تمرکز روی نمودار باقی بماند.
:::

---

## ۱. اتصال زندهٔ متن به آزمایشگاه (`:param` و `::::split`)

به هر بلوک آزمایشگاه یک `id` یکتا بدهید (مثلاً `id: "lab-parabola"`) و در متن راهنمای کنار آن از چیدمان واکنش‌گرای `::::split{ratio="35:65" sticky="left"}` همراه با دایرکتیو درون‌خطی `:param` استفاده کنید:

* **رفتار واکنش‌گرا (Container Query):** در عرض اصلی `.workspace-main >= 960px`، متن راهنما ۳۵٪ و آزمایشگاه ۶۵٪ عرض را به‌صورت چسبان (`sticky`) می‌گیرند؛ در عرض‌های کمتر از `960px` دو ستون به‌طور خودکار عمودی و تمام‌عرض می‌شوند تا اسلایدرها هرگز سرریز نشوند.
* **پشتیبانی متوازن از براکت و فرمول:** استخراج‌کنندهٔ دایرکتیو `:param` (با صفات `lab="..."` و `set="..."`) از بازه‌های تودرتو مثل `[0, 1]` و فرمول `$...$` درون برچسب `[...]` به‌طور کامل پشتیبانی می‌کند:

```markdown
با تنظیم :param[حالت مثبت $a = 1$]{lab="lab-parabola" set="a=1"} دهانهٔ سهمی رو به بالا است؛
اما با :param[حالت مرزی $a = 0$]{lab="lab-parabola" set="a=0"} منحنی به خط $y = 0$ فرو می‌کاهد.
```

با کلیک دانشجو روی عبارت رنگی، مقادیر `set` نرم روی همان آزمایشگاه GeoGebra یا MathPlot اعمال می‌شوند و اگر آزمایشگاه هنوز بارگذاری نشده باشد، ابتدا آن را فعال می‌نماید.

---

## ۲. آزمایشگاه‌های جئوجبرا (GeoGebra Lab — مشخصات کامل تولید)

### الف) سقف‌های مهندسی و پیش‌فرض‌های الزامی UI

* **صرفاً YAML خالص درون ```` ```geogebra ```` یا ```` ```ggb ````:** هرگز `<iframe>` یا `<script>` خام ننویسید. برای فایل `.ggb` در `assets/ggb/`، فقط نام فایل خالص (`filename: "calc1-gradient-3d.ggb"`) ثبت شود.
* **نسبت ابعاد دقیق ۵:۳:** پیش‌فرض استاندارد `width: 800` و `height: 480` است؛ محدودهٔ `bounds: [xmin, xmax, ymin, ymax]` نیز باید با نسبت ۵:۳ هم‌خوان باشد (مگر آنکه `equalAxes: true` برای نمایش دایره‌ها/مربع‌ها نسبت واقعی واحدها را الزام کند).
* **سقف‌های اعتبارسنجی پارسر (`obsidian-plugins.mjs`):**
  * `width`: `200..1600` | `height`: `200..1000`
  * `commands`: حداکثر **۲۲۰ دستور** (هر دستور حداکثر ۲۰۰۰ کاراکتر)
  * `controls`: ≤ ۲۴ | `readouts`: ≤ ۱۶ | `presets`: ≤ ۲۴ | `missions`: ≤ ۱۲ | `explain`: ≤ ۱۲۰ | `watch`: ≤ ۴۰
  * حجم فایل `.ggb`: حداکثر **۵ مگابایت**
* **پیش‌فرض‌های الزامی UI (تجربه‌آزموده روی سرور زنده):**
  * `language: "en"` *(الزامی برای جلوگیری از خطای ترجمهٔ نام دستورات در هستهٔ GeoGebra؛ متن‌های فارسی دانشجو در `caption`، `controls`، `readouts`، `presets`، `poe` و `explain` قرار می‌گیرند).*
  * `showToolBar: false`، `showAlgebraInput: false`، `showResetIcon: false`، **`showZoomButtons: false`** *(دکمه‌های شناور زوم در گوشهٔ پایین راست روی نمودار و برچسب‌ها می‌افتادند)*، `showCanvasSliders: false` و `preventFocus: true`.
  * `equalAxes: true` برای دایره‌ها، مربع‌ها، زوایا و مکان‌های هندسی تا دایره بیضی دیده نشود.

### ب) ۱۶ قانون طلایی تجربه‌آزموده در GeoGebra HTML5

1. نام دستورات دقیقاً **PascalCase** باشد (`Intersect`، `Derivative`، `Integral`، `Slider`، `SetColor`، `ZoomIn`، `ShowAxes`، `ShowGrid` — `GGB-007`).
2. تمام سطرهای `commands` در گیومهٔ دوتایی باشند (`- "eq1: x^2 + y^2 = 25"`).
3. ترتیب وابستگی خط‌به‌خط رعایت شود (اسلایدرها و اشیاء پایه پیش از اشیاء وابسته).
4. `appName` با نوع ترسیم تطابق داشته باشد (`3d` برای `Sphere`/`Plane`/`Surface`، **`geometry`** برای ترکیب منحنی‌ها و `Segment(...)`، `classic` برای CAS همه‌کاره).
5. صرفاً اسکریپت خالص جئوجبرا بنویسید (بدون JS، پایتون یا `\frac` لاتک بیرون `Text(...)`).
6. ضرب متغیرها را صریح با `*` بنویسید (`2*a*x + b`).
7. مقدار `language: "en"` بگذارید و نام دستورات را همیشه انگلیسی رسمی بنویسید.
8. شمارهٔ تقاطع‌های چندگانه را صریح بدهید (`P_1 = Intersect(f, g, 1)`).
9. دوربین را با `bounds: [xmin, xmax, ymin, ymax]` هم‌نسبت با ۵:۳ کادربندی کنید.
10. خطوط کمکی را با `SetLineStyle(h, 1)` متمایز و نقاط پایه را با `SetFixed(O, true)` قفل کنید.
11. **تلهٔ بردارشدن نقاط حروف کوچک (`GGB-009` / `vector_trap`):** دستور `p = (x, y)` با حرف کوچک در GeoGebra به‌جای نقطه، **بردار از مبدأ** می‌سازد! نام تمام نقاط باید با حرف بزرگ شروع شود (`P`, `HeadPt`, `SupPt`, `Z`) و فقط بردارهای واقعی با پیشوند `vec` یا `v_` نام‌گذاری شوند.
12. **ممنوعیت متغیرهای رزروشدهٔ محورها (`GGB-007`):** هرگز اسلایدر را `x`، `y` یا `z` ننامید (با مختصات محورها تداخل یا تغییرنام خاموش رخ می‌دهد)؛ از `x0`، `y0`، `eps`، `k`، `n` استفاده کنید.
13. **انتخاب `geometry` به‌جای `graphing` برای ترسیم‌های ترکیبی:** حالت `graphing` دستور `Segment(...)` را رد می‌کند؛ برای نمودارهای ۲بعدی شامل پاره‌خط، دایره و منحنی، همیشه از `appName: geometry` به همراه `ShowAxes(true)` و `ShowGrid(true)` استفاده کنید.
14. **ممنوعیت `Polygon` با رئوس پویا و گارد تقسیم بر صفر (`GGB-RT-UNDEF`):** به‌جای `Polygon` با رئوس متغیر (که در تغییرات اسلایدر `undefined` می‌شود)، از ناحیهٔ نامساوی (`epsBand: (x >= a) && (x <= b)`) استفاده کنید. تمام عبارات دارای تکینگی (مانند `1 / (1 - k^2)`) باید زیر تمام `presets` و کران‌های اسلایدر با `If(abs(k - 1) > 0.01, ..., 0)` ایمن شوند.
15. **مخفی‌سازی اسلایدرهای بومی روی بوم:** هر اسلایدر که توسط `controls` در دِک کنترل HTML مدیریت می‌شود، باید با `SetVisibleInView(a, 1, false)` از بوم گرافیکی پنهان شود تا دو اسلایدر هم‌زمان روی شکل نیفتند.
16. **هندسهٔ برچسب‌های `Text(...)` (لنگر بالا-چپ) و فرار تک‌کوتیشن YAML:** دستور `Text(str, (x, y), false, true)` در گوشهٔ **بالا-چپ `(x, y)`** لنگر می‌اندازد و حدود `0.18..0.28` واحد به پایین امتداد می‌یابد (برای عملگرهای بلند مانند `\bigcup` از `\textstyle\bigcup` استفاده کنید). برچسب خودکار نقاط شلوغ را خاموش کنید (`ShowLabel(P, false)`) و متن‌ها را در فضای باز یا حاشیهٔ راست با خط راهنمای نقطه‌چین بگذارید. علامت پریم `x'` در رشتهٔ تک‌کوتیشن YAML (`'...'`) باید به‌صورت `x''` نوشته شود.

### ج) طرحوارهٔ کامل YAML آزمایشگاه تعاملی + قواعد BiDi

| کلید | نقش و ساختار مجاز |
| :--- | :--- |
| `bounds` | آرایهٔ `[xmin, xmax, ymin, ymax]` (اعداد متناهی با نسبت ترجیحی ۵:۳) |
| `equalAxes` | `true` برای قفل مقیاس محورهای $x$ و $y$ (الزامی برای دایره/مکان هندسی) |
| `posterState` | نقشهٔ مقدار پارامترها (`{ a: 1, n: 4 }`) برای پوستر استاتیک وب و کارت `/labs` |
| `pdfStates` | آرایهٔ ۲ تا ۴ قاب کلیدی (`{ label, set: { ... } }`) که به‌صورت نوار افقی چندقابی در PDF (`visuallabbox`) رندر می‌شوند |
| `watch` | فهرست متغیرهایی که برای `readouts` و `missions` پایش می‌شوند |
| `controls` | فهرست کنترل‌های HTML (`type`: `slider` با `ticks`/`play`/`playIntervalMs: 250..4000`، `segmented`، `toggle`، `number`؛ به‌همراه `name`، `label`، `min`، `max`، `step`، `default`، `visibleWhen`) |
| `readouts` | کارت‌های محاسباتی زنده: `label`، `formula` (پشتیبانی از `{expr:.2f}` و `{expr:d}`) یا `cases: [{ when, value, text }]`، به‌همراه `vars`، `unit`، `accent: "#hex"`، `visibleWhen` |
| `presets` | دکمه‌های وضعیت آماده: `{ id, label, set: { ... }, note }` |
| `poe` | پرسش پیش‌بینی پیش از باز شدن کنترل‌ها: `{ prompt, type: "choice"\|"number", expected, tolerance, options, revealNote }` |
| `missions` | چالش‌های اکتشافی خودسنج: `{ id, title, prompt, check, success }` |
| `explain` | آرایه‌ای از رشته‌ها یا آبجکت‌های ساختاریافته `{ text, color: "#hex", style: "dot"\|"line"\|"dashed"\|"square", tag, when, set }` |

:::warning[قواعد BiDi در `caption`، `explain` و `readouts` (`GGB-008`)]
* تمام عبارات ریاضی (توان‌ها مثل `x^2`، معادلات مثل `k = 2*n`، سورها و توابع مثل `gcd(a,b)`) در `caption`، `explain` و `readouts` باید درون `$...$` باشند تا در محیط RTL وارونه نشوند.
* در `readouts[].cases[].text` هرگز نیمه‌فرمول را با واژهٔ فارسی در یک رشته درهم نریزید:
  * ✅ `'درون ناحیه ✓ ($x \in A, x \in B$)'`
  * ❌ `'$x \in A \implies x \in$ نتیجه ✓'`
:::

#### نمونهٔ کامل و استاندارد (تأییدشده توسط لینتر `geogebra-lint.mjs`)

```geogebra
id: "lab-parabola"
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
  - label: 'جهت تقعر'
    vars: [a]
    cases:
      - when: "a > 0"
        text: 'رو به بالا (محدب ✓)'
      - when: "a < 0"
        text: 'رو به پایین (مقعر)'
      - when: "a == 0"
        text: 'حالت خطی ($y = 0$)'

presets:
  - id: up
    label: 'دهانه به بالا'
    set: { a: 1 }
    note: 'برای $a > 0$، رأس $(0, 0)$ کمینهٔ مطلق است.'
  - id: flat
    label: 'حالت مرزی $a = 0$'
    set: { a: 0 }
    note: 'سهمی به محور افقی فرو می‌کاهد.'

poe:
  prompt: 'اگر $a$ از $1$ به $-1$ تغییر کند، کمینهٔ سهمی چه می‌شود؟'
  type: choice
  expected: "flip"
  options:
    - value: "stay"
      label: 'بدون تغییر می‌ماند'
    - value: "flip"
      label: 'به بیشینهٔ مطلق تبدیل می‌شود'
  revealNote: 'تغییر علامت $a$ منحنی را نسبت به محور $x$ قرینه می‌کند.'

missions:
  - id: make-linear
    title: 'یافتن حالت تباهیده'
    prompt: 'مقدار $a$ را طوری تنظیم کن که نمودار به خط افقی تبدیل شود.'
    check: "abs(a) < 0.01"
    success: 'آفرین؛ در $a = 0$ سهمی به خط $y = 0$ تبدیل می‌شود.'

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

caption: 'اثر ضریب $a$ بر جهت و دهانهٔ سهمی $f(x) = a x^2$'
explain:
  - text: 'منحنی $f(x) = a x^2$ متقارن نسبت به محور $y$ است.'
    color: "#2563eb"
    style: line
    tag: 'سهمی'
    set: { a: 1 }
  - text: 'در نقطهٔ مرزی $a = 0$ تقعر از بین می‌رود.'
    color: "#64748b"
    style: dashed
    tag: 'حالت مرزی'
    when: "abs(a) < 0.01"
    set: { a: 0 }
```

### د) گیت کامپایلر پیش‌انتشار (`garden compile-labs`) و بازرسی بصری زنده

پیش از انتشار هر تغییر در آزمایشگاه‌ها، دستور زیر بدون نیاز به سرور Astro یا دیتابیس اجرا می‌شود:

```bash
./scripts/garden compile-labs <vault-or-md> --no-cache --posters <dir>
```

این کامپایلر هر بلوک را درون **Chromium بی‌سر + کرنل واقعی GeoGebra** در ۵ گذر می‌سنجد: (۱) اجرای تک‌تک `commands` و کشف تله‌های نحو/بردار، (۲) کنترل `api.isDefined(obj)`، (۳) جاروب کامل روی همهٔ `presets`، دایرکتیوهای `:param`، کران‌های `min/default/max` کنترل‌ها و ارزیابی `readouts`/`missions`، (۴) بررسی غیرخالی بودن PNG (و نبود فروریختن نوار کناری)، و (۵) کش محتوایی `.garden-cache/ggb-compile.json` + تولید پوسترها.

**کدهای رایج لینتر آزمایشگاه (`geogebra-lint.mjs` و کامپایلر):**

| کد | شدت | معنی |
| :---: | :---: | :--- |
| `GGB-001` | `error` | خطای نحو YAML یا طرحواره در بلوک `geogebra`/`mathplot` |
| `GGB-003` | `error` | عدم توازن پرانتز، کروشه یا گیومه در دستور |
| `GGB-004` | `error` | شناسهٔ `id` تکراری در یک یادداشت |
| `GGB-005` | `warning` | ارجاع `:param` به `lab` یا متغیر ناموجود |
| `GGB-006` | `error`/`warning` | عبارت نامعتبر در `visibleWhen`، `when`، `check` یا `readouts[].formula` |
| `GGB-007` | `error` | نام دستور با حرف کوچک یا استفاده از نام رزروشدهٔ محور (`x`/`y`/`z`) |
| `GGB-008` | `warning` | ریاضی خام ASCII بیرون `$...$` در `caption` یا `explain` (خطر BiDi) |
| `GGB-009` | `error` | نقطهٔ حروف کوچک `p = (x, y)` که به‌صورت بردار از مبدأ رسم می‌شود |
| `GGB-RT-*` | `error` | خطای زمان اجرای کرنل GeoGebra (مثل `GGB-RT-UNDEF` بر اثر تقسیم بر صفر در یکی از `presets`) |

:::danger[قانون ضد-کوری تست (Cross-Viewport Visual Verification)]
عبور `garden compile-labs` با `0 errors, 0 warnings` شرط لازم است، نه کافی! همواره پوسترهای PNG تولیدشده و **صفحهٔ زندهٔ مرورگر** را در دو اندازهٔ **`1920×1080` و `1440×900`** و در **هر دو تم روشن و تیره** بررسی کنید تا از نبود هم‌پوشانی برچسب‌ها، نبود سرریز اسلایدرها در دِک کنترل و نمایش تمیز کارت‌های کاتالوگ `/labs` مطمئن شوید.
:::

---

## ۳. موتورهای `MathPlot v2` و `Microlab` (فعال در تولید)

* **بلوک ```` ```mathplot ```` (SVG + KaTeX بومی):** همان طرحوارهٔ `controls`، `readouts`، `presets`، `poe`، `missions`، `bounds`، `pdfStates` و `explain` را با لیست‌های اعلانی `plots` (دکارتی و پارامتری با `fill`)، `regions`، `intervals`، `segments`، `points` (با `draggable` ماوس/لمس/کیبورد)، `labels` (با رندر KaTeX روی بوم) و حلقه‌های اعلانی `repeat` (سقف ۶۴ تکرار) پشتیبانی می‌کند.
* **بلوک ```` ```microlab ```` (ویجت‌های اختصاصی گسسته و ترکیبیاتی):** با کلید `widget` یکی از ۴ ویجت بومی `venn` (کاوش نواحی ون)، `cantor` (مراحل $E_0\dots E_5$ با بسط مبنای سه)، `tromino` (کاشی‌کاری بازگشتی با کلیک روی هر خانهٔ صفحهٔ $2^n \times 2^n$) و `cantor-zigzag` (زیگزاگ $\mathbb{Q}^+$ + پرتوهای تکراری + حالت هتل هیلبرت) را اجرا می‌کند.
* هر دو موتور با همان لینتر `lintGeoGebraBlocks` و کامپایلر پوستر ۳۰۰ DPI (`garden compile-labs`) راستی‌آزمایی می‌شوند.

---

## ۴. اجرای زندهٔ پایتون (Pyodide `314.x` — نقشهٔ راه)

* **ایمنی تولید (`CVE-2026-59214`):** Pyodide صرفاً درون `<iframe>` روی زیردامنهٔ بدون کوکی (`sandbox.<domain>` با هدرهای `COOP`/`COEP`/`CORP` و آینهٔ محلی هرس‌شده) اجرا می‌شود، با توقف دوسطحی (`SIGINT` روی `SharedArrayBuffer` $\to$ پس از `1500ms` ری‌استارت Worker)، محدودسازی `stdout` و پاک‌سازی خروجی با `DOMPurify` و KaTeX (`trust: false`).
* **بلوک ```` ```python runnable ````:** کوتاه (۵ تا ۳۰ خط)، ۱۰۰٪ خودبسنده (تمام `import`ها داخل همان بلوک)، وابسته صرفاً به بسته‌های آینهٔ محلی (`sympy`, `numpy`, `scipy`, `matplotlib`, `networkx`) و بدون دسترسی شبکه/فایل محلی؛ `garden lint` نحو آن را استاتیک با `ast.parse` چک می‌کند (`PY-001`).
* **نوت‌بوک `.ipynb` (`SC-01`):**
  1. نخستین سلول Markdown حاوی فرانت‌متر کامل UMKO v2.0 (`kind: code_kernel`، بدون `# H1` تکراری).
  2. یکتایی `cell.id` در تمام سلول‌ها (`NB-003`) و `nbformat >= 4` (`NB-002`).
  3. پیش از انتشار حتماً با `jupyter nbconvert --execute` اجرا و با خروجی ذخیره شود تا نمودارها و نتایج بدون معطلی بارگذاری Pyodide دیده شوند (`NB-004`). سقف حجم: **۱۰ مگابایت**.

---

## ۵. پروتکل `.lab.json` و اتصال به معلم سقراطی (`AG-UI`)

هر آزمایشگاه `visual_lab` می‌تواند یک فایل قرارداد سبک JSON در `assets/ggb/<slug>.lab.json` (ثبت‌شده در `ggb_schema`) داشته باشد که فهرست سفید `interactive_params`، `observable_outputs` و `guided_experiments` را مشخص می‌کند تا معلم سقراطی (در فاز ۵) با پیام‌های زیر ۲۰۰ توکن وضعیت آزمایشگاه را بخواند و مأموریت‌های اکتشافی بدهد (راستی‌آزمایی نهایی همیشه در سندباکس سروری `SymPy/Z3` انجام می‌شود).
