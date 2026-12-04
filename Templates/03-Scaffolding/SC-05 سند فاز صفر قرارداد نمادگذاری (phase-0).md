<!--
  سند فاز صفر — قرارداد نمادگذاری، فرض‌های سراسری و خطوط قرمز فصل (_pipeline/phase-0.md)
  هشدار: این فایل صرفاً درون _pipeline/ نگهداری می‌شود و هرگز در یادداشت‌های عمومی لینک نمی‌شود.
-->

## ۱. مشخصات منبع و پروفایل فصل

* **عنوان دوره / کتاب:** `[نام کتاب یا درس]` (`course_slug`)
* **شناسهٔ فصل:** `ch01-<slug>` — `[عنوان فارسی فصل]`
* **پروفایل منبع:** `lecture_notes` | `textbook` | `exam_mcq_707` | `olympiad` | `computational_cs`
* **نظریهٔ حاکم (`theory_scope`):** `<theory-slug>`
* **استاد درس (`instructor`):** `[نام استاد یا خالی]`
* **پیشوند منبع (`sources`):** `[مثلاً alaeian-algebra#Ch2]`

---

## ۲. قراردادهای تعریفی فعال (`conv_*`) و فرض‌های پنهان فصل (`standing_assumptions`)

* `conv_nat`: `includes_zero` | `positive_only`
* `conv_ring`: `unital` | `rng_general`
* `conv_compact`: `open_cover_only` | `compact_hausdorff`
* `conv_matrix_action`: `left_column` | `right_row`
* `conv_composition_order`: `right_to_left` | `left_to_right`

### فرض‌های سراسری فصل (برای تزریق صریح در اتم‌ها):

* [مثلاً: در سراسر این فصل تمام فضاهای برداری متناهی‌بعد روی میدان $\mathbb{F} \in \{\mathbb{R}, \mathbb{C}\}$ فرض می‌شوند.]

---

## ۳. جدول قرارداد نمادگذاری (KaTeX خالص)

| مفهوم | دستور مصوب KaTeX | واژهٔ مصوب فارسی | نگارش ممنوع |
| :--- | :--- | :--- | :--- |
| عمل دوتایی انتزاعی | `*` یا `\ast` | عمل دوتایی | مجاورت خام پیش از تعریف |
| زیرگروه نرمال | `H \trianglelefteq G` | زیرگروه نرمال | `H <= G` |
| مرتبهٔ گروه | `\lvert G \rvert` | مرتبهٔ گروه | `\|G\|` خام |

---

## ۴. خطوط قرمز واژگان و اشتباهات حساس فصل

* [فهرست معادل‌های یکدست انجمن ریاضی و اختصارات خاص جزوهٔ استاد]

---

## ۵. نقشهٔ اولیهٔ `reuse_core`، `bridge_prereq` و آزمایشگاه‌ها

* **مفاهیم مشترک موجود در هسته (`reuse_core`):** `[فهرست slugها]`
* **پیش‌نیازهای جاافتاده (`bridge_prereq`):** `[فهرست مفاهیم لازم]`
* **نامزدهای آزمایشگاه تعاملی (GeoGebra / Mafs / JSXGraph / `fletcher` / Pyodide / `quiz`):** `[فهرست]`
