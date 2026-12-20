---
uid: "MK-00SG03"
kind: "concept"
subtype: "structure"
slug: "latex-conventions"
status: "canonical"
schema_version: "2.0.0"
title_fa: "شیوه‌نامه استاندارد فرمول‌ها و نمادهای لاتک (LaTeX و KaTeX)"
title_en: "LaTeX and KaTeX Mathematical Typesetting Specification"
aliases:
  - "شیوه‌نامه لاتک"
  - "استاندارد KaTeX"
  - "LaTeX Conventions"
slogan_fa: "قواعد جامع نگارش فرمول‌های خالص KaTeX بدون ماکروی سفارشی، نمادهای استاندارد، ماتریس‌ها، amscd، شماره‌گذاری eqref و هماهنگی فارسی با لاتک."
slogan_en: "Pure-KaTeX authoring rules without custom macros, standardized symbols, matrices, amscd, eqref numbering, and RTL/LTR math harmony."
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
updated: 2026-12-20T17:30:00Z
rel_requires:
  - "atomic-principles"
  - "markdown-directives-typography-guide"
tags:
  - شیوه‌نامه
  - لاتک
  - KaTeX
  - amscd
---

:::abstract[معماری هیبریدی KaTeX-First در وب‌سایت (`v0.19.1+`)]
موتور رندر رسمی وب‌سایت **KaTeX نسخهٔ `0.19.1+` در مسیر داغ SSR** (با ۰ KB جاوااسکریپت رندر سمت کلاینت، فونت `katex-swap.css` و افزونهٔ کپی `copy-tex`) همراه با مسیر کمکی **SVG کش‌شده در زمان بیلد** برای دیاگرام‌های مورب (`fletcher`) و درخت‌های منطق (`bussproofs`) است. تمام فرمول‌ها باید با **لاتک خالص و بدون ماکروی سفارشی نویسنده** نوشته شوند تا در وب، جستجو، خروجی `garden export-tex` / `Typst` و معلم سقراطی ۱۰۰٪ یکپارچه بمانند.
:::

---

## ۱. قواعد محصورسازی فرمول‌ها (`$` و `$$`)

### الف) فرمول‌های درون‌خطی (`$...$`)

* علامت دلار باید دقیقاً به نخستین و آخرین کاراکتر فرمول بچسبد (`$A^\top x = \mathbf{0}$` ✅ نه `$ A^\top x = \mathbf{0} $` ❌).

### ب) فرمول‌های مستقل بلوکی (`$$...$$`)

* با `$$` در خطوط مستقل باز و بسته می‌شوند و پیش و پس از آن‌ها یک خط کاملاً خالی قرار می‌گیرد:

```markdown
رابطهٔ ویژه به‌صورت زیر نوشته می‌شود:

$$
\det(A - \lambda I) = 0
$$

که در آن $\lambda$ مقدار ویژهٔ ماتریس است.
```

* درون کانتینرهای معنایی وب-بومی (`:::theorem`، `::::step` و ...) نیازی به پیشوند `>` نیست؛ فرمول بلوکی دقیقاً مانند متن عادی با یک خط خالی بالا و پایین نوشته می‌شود.
* **ممنوعیت ماکروهای سفارشی:** هرگز از `\R`، `\N` یا `\rank` استفاده نکنید؛ همواره شکل کامل استاندارد KaTeX (`\mathbb{R}`، `\operatorname{rank}`) را بنویسید.

---

## ۲. جدول مرجع نمادهای استاندارد ریاضی

| مفهوم ریاضی | نگارش الزامی | نگارش نامناسب | نمونهٔ رندر |
| :--- | :--- | :--- | :---: |
| **عمل دوتایی انتزاعی** | `x * y` یا `x \ast y` | مجاورت `xy` در معرفی ساختار انتزاعی | $x * y$ |
| **ضرب معمولی / ماتریسی** | `xy` یا `x \cdot y` | ستارهٔ برنامه‌نویسی `x * y` | $x \cdot y$ |
| **رتبه، هسته، تصویر، اثر، گستره** | `\operatorname{rank}`، `\ker`، `\operatorname{Im}`، `\operatorname{tr}`، `\operatorname{span}` | نوشتن ایتالیک خام `rank(A)` | $\operatorname{rank}(A)$ |
| **ترانهاده و مزدوج هرمیتی** | `A^\top` و `A^*` | `A^t` یا `A'` | $A^\top,\; A^*$ |
| **بردار صفر** | `\mathbf{0}` | `0` مبهم | $\mathbf{0}$ |
| **ضرب داخلی، نُرم، قدر مطلق** | `\langle u, v \rangle`، `\lVert v \rVert`، `\lvert x \rvert` | `<u, v>` یا لولهٔ خام در جدول | $\lVert v \rVert,\; \lvert G \rvert$ |
| **جمع مستقیم، تانسور، زیرگروه نرمال** | `\oplus`، `\otimes`، `H \trianglelefteq G` | `+`، `*`، `<=` | $H \trianglelefteq G$ |
| **مجموعه‌های عددی پایه** | `\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}, \mathbb{C}, \mathbb{F}` | `R`, `C` ساده | $\mathbb{R}, \mathbb{C}$ |
| **تعریف مجموعه و بخش‌پذیری** | `\{ x \in V \mid P(x) \}` و `a \mid b` | `:` یا `\|` خام | $\{ x \in V \mid P(x) \}$ |
| **نگاشت و ضابطه** | `T \colon V \to W,\; v \mapsto T(v)` | `T : V -> W` | $T \colon V \to W$ |
| **کمّی‌سازها و دیفرانسیل** | `\forall, \exists, \implies, \iff` و `\int_a^b f(x)\,\mathrm{d}x` | یونیکد خام یا `dx` چسبیده | $\int_a^b f(x)\,\mathrm{d}x$ |

---

## ۳. ماتریس‌ها، معادلات چندخطی، شماره‌گذاری `\eqref` و پوشش شاخه‌های پیشرفته

* **ماتریس استاندارد:** محیط پیش‌فرض `pmatrix`؛ دترمینان با `vmatrix`؛ ماتریس افزوده با `\left(\begin{array}{cc|c}...\end{array}\right)`؛ چندضابطه‌ای با `cases`.
* **انضباط عرض موبایل (`360px`):** معادلات نمایشی طولانی (بیش از ۱۱۰ کاراکتر در یک خط) را در `aligned` یا `multline` بشکنید (`garden lint` با قانون `MATH-005` هشدار می‌دهد).
* **شماره‌گذاری و ارجاع متقابل معادلات (`\label` / `\eqref`):** در محاسبات و براهین چندمعادله‌ای از `\label{eq:key}` و `\eqref{eq:key}` استفاده کنید؛ پلاگین دوگذری `rehype-katex-eqref` وب‌سایت به‌طور خودکار در SSR شمارهٔ `(1)` و پیوند `#eq-key` می‌سازد و `garden export-tex` آن‌ها را عیناً در LaTeX حفظ می‌کند.
* **سه استثنای پوشش شاخه‌های پیشرفته (کامپایل زمان بیلد با ۰ KB JS):**
  1. **تابع نشانگر (`\mathbb{1}_A` / `\mathds{1}_A`):** رندر مستقیم در سایت از طریق زیرمجموعهٔ فونت WOFF2.
  2. **دیاگرام‌های جابجایی مورب و ۲-سلول‌ها:** بلوک ```` ```fletcher ```` (تألیف در `quiver` + پیش‌کامپایل Typst به SVG با `currentColor` — رجوع به [[mermaid-diagrams]]).
  3. **درخت‌های استنتاج منطق (`bussproofs` / `ebproof`):** پیش‌کامپایل زمان بیلد به SVG با `currentColor`.

---

## ۴. دیاگرام‌های جابجایی مستطیلی با `amscd`

برای دیاگرام‌های افقی/عمودی ساده از محیط بومی `amscd` در KaTeX استفاده کنید (و برای فلش‌های مورب از ```` ```fletcher ````):

```latex
$$
\begin{CD}
G @>{\varphi}>> H \\
@V{\pi}VV @VV{\operatorname{id}}V \\
G / \ker(\varphi) @>>{\bar{\varphi}}> \operatorname{Im}(\varphi)
\end{CD}
$$
```

---

## ۵. هم‌نشینی فارسی با لاتک و خطاهای بحرانی KaTeX

1. **تفکیک ارقام:** ارقام فارسی (`۰–۹`) در نثر؛ ارقام لاتین (`0–9`) منحصراً درون `$...$` و `$$...$$` (`MATH-002`).
2. **نشانه‌گذاری کنار فرمول:** ویرگول و نقطه بدون فاصله به دلار پایانی می‌چسبند (*«فرض کنید $x \in G$، آنگاه...»*).
3. **پرهیز از متن طولانی فارسی درون `\text{...}` و علائم کششی روی فارسی:** هرگز `\widetilde{\text{عبارت فارسی}}` ننویسید (`MATH-004`).
4. **ممنوعیت کاراکتر یونیکد به جای دستور لاتک و `NFKC` سراسری:** به جای `ℝ`، `→`، `∈`، `≤` همواره `\mathbb{R}`، `\to`، `\in`، `\le` بنویسید و هرگز `NFKC` سراسری روی سند اجرا نکنید.
5. **دستورات ناسازگار TeX/XePersian:** در یادداشت‌های وب از `\lr{...}`، `\rl{...}`، `\cancelto` یا `tikz` خام درون `$...$` استفاده نکنید (در ورودی `.tex`، دستور `garden ingest-tex` آن‌ها را خودکار پاک‌سازی و تبدیل می‌کند).
6. **ایزوله‌سازی SSR وب‌سایت:** در موتور رندر سایت، کلون مستقل ماکرو (`structuredClone`) جلوی نشت `\gdef` را می‌گیرد و قاعدهٔ `.katex-html svg { height: inherit; display: inline; }` نمایش دقیق `\sqrt` تحت Tailwind v4 را تضمین می‌کند.
7. **ریاضی واقعی در تیتر کادرها، گام‌ها و برچسب پیوندها:** در عناوین `:::theorem[...]`، `::::step[...]` و برچسب ویکی‌لینک‌ها (`[[connected-subsets-of-r|قضیهٔ همبندی زیرمجموعه‌های $\mathbb{R}$]]`) برای نمادهای ریاضی همیشه از `$...$` کوتاه استفاده کنید و هرگز فرم خام ASCII (مانند `K_alphaها`) یا بک‌تیک (مانند `` `{x_n}` ``) را جایگزین `$...$` نکنید.
