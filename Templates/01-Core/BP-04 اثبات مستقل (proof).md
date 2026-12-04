---
uid: ""
kind: "proof"
subtype: "rigorous" # rigorous | sketch | computational
slug: ""
status: "draft"
schema_version: "2.0.0"
title_fa: ""
title_en: ""
aliases: []
slogan_fa: ''
slogan_en: ''
msc_primary: ""
msc_secondary: []
tracks: []
theory_scope: ""
level: "L3_undergrad_core"
bloom_cognitive: "evaluate"
bloom_knowledge: "procedural"
dok: 3
proof_methods:
  - "direct"
is_constructive: null # true | false | null
verification_tier: "L0_schema"
sources: []
instructor: ""
authors:
  - "human:arsalan-dalvand"
created: ""
updated: ""
rel_proves: [] # الزامی: slug گزارهٔ هدف
rel_depends_proof: []
rel_uses_technique: []
tags: []
---

:::abstract[نقشهٔ برهان و خاستگاه ایده]
* **راهبرد اصلی:** [مستقیم / برهان خلف / استقرا / اصل اکسترمال / ...]
* **مسیر سه‌خطی برهان:** ابتدا ... $\leftarrow$ سپس با ... $\leftarrow$ در پایان حکم نتیجه می‌شود.
* **چطور این ایده به ذهن می‌رسد؟** [انگیزهٔ انتخاب ترفند محوری برهان]
:::

---

## ۱. برهان صوری تعاملی

<!-- هر فرض #H1..#Hn قضیهٔ هدف باید دست‌کم در یک uses="..." مصرف شود (چک خودکار PRF-001).
     نمای اسکلت، هایلایت فرض↔گام و حالت پازل چیدمان (Parsons) خودکار توسط وب‌سایت ساخته می‌شوند! -->

:::::proof[متن کامل برهان]

::::step[گام ۱: آماده‌سازی و ساخت اشیاء کمکی]{uses="H1"}
بنابر فرض $H1$ قرار می‌دهیم ...
::::

::::step[گام ۲: اعمال تعاریف و قضایای کمکی]{uses="H2" cites="helper-lemma-slug"}
طبق [[helper-lemma-slug]] و فرض $H2$ داریم:

$$
\dots
$$

:::warrant[چرا این گام برقرار است؟ (ابتدا خودت بررسی کن)]
[توجیه دقیق: کدام پیش‌شرط قضیهٔ استنادشده در اینجا با فرض $H2$ ارضا شده است؟]
:::
::::

::::step[گام ۳: جمع‌بندی و نتیجه‌گیری حکم]{uses="H1,H2" proves="G"}
بنابراین حکم مورد نظر برقرار است. $\blacksquare$
::::

<!-- اختیاری: یک گام انحرافی صرفاً برای حالت پازل چیدمان برهان (در مطالعهٔ عادی پنهان است)
::::step[گام انحرافی: نتیجه‌گیری بدون بررسی شرط H2]{distractor reason="این استنتاج بدون فرض H2 با مثال نقض باطل می‌شود."}
::::
-->

:::::

---

* **ماهیت برهان:** [سازنده (الگوریتم ساخت شیء را می‌دهد) / غیرسازنده (صرفاً وجود را اثبات می‌کند).]
