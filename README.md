# UMKO v2.0 Writing Style Guide (Edition v2.1) | آیین‌نامه و شیوه‌نامهٔ نگارش باغ ریاضی

Official battle-tested authoring constitution, YAML ontology specification, visual lab standards, pipeline playbooks, and templates (**UMKO v2.0 — Edition v2.1**) for authoring, compiling, printing, and translating bilingual Persian/English atomic mathematical notes in [Math Digital Garden](https://github.com/ArsalanDalvand/math-digital-garden).

## Structure

- **`00-MOC نقشه راه شیوه‌نامه نگارش.md`** — Master roadmap, module index, single-source-of-truth table, and final pre-publish QA checklist
- **`01`–`09`** — Atomic authoring principles & zero metadata leakage, UMKO v2.0 YAML frontmatter & ontology (`21` kinds, `75` subtypes, typed edges, `mathplot`/`microlab` engines), LaTeX/KaTeX conventions (including math in titles/aliases), semantic containers/callouts (`:::remark[شهود:]`, `$H_1$`/`$H_2$` prose rule), **3-layer visual architecture policy** (`MathPlot`, `Microlab` roadmap, self-hosted `GeoGebra`, `Mermaid` 300-DPI Unicode posters), **interactive labs specification** (16 battle-tested GeoGebra HTML5 rules, full YAML schema, BiDi readouts, `garden compile-labs`, cross-viewport visual audit), slug links & Knowl transclusion, problem-solving & Socratic ladders, Markdown directives (`::::split` with `:::pane[title]`), Persian typography (`ISIRI 6219`), **Fluency Conventions**, and **Print/PDF BiDi Hygiene**
- **`10`–`12`** — 8-stage extraction pipeline (`pdftotext`/`djvutxt`/`ddjvu`, `garden` CLI including `compile-labs`, **4-Tier QA Gate**), repository & multi-book `course.yaml` packaging (`book_slug`, `book_entry`, zero-data-loss deployment), and scientific bilingual (`fa`/`en`) translation & parity standard (`BIL-001..006`, full `BP-15` key parity, dual PDF audit)
- **`Templates/`** — Ready-to-use core, support, and scaffolding note templates (`01-Core` including modern production **`BP-15`**, `02-Support`, `03-Scaffolding` including multi-book/bilingual **`SC-02`**)
- **`Workflows/`** — Agent & editorial workflows (`WF-01` through `WF-06`) synced with `compile-labs`, fluency/zero-leak rules, multi-book `course.yaml`, and Dual PDF Audit (`XeLaTeX` + `pdftotext`)
