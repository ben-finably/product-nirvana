# Rules for this repository

- Files under `masters/` are master presentations with the author's hand-made design. Never modify, regenerate,
  restyle or replace them unless the author explicitly asks to change that specific master.
- `series-02/slides/*.webp` are exact renders of `masters/series-02/10X-Agile-finably_V3.pptx`. Only re-render them
  from the master (LibreOffice → PDF → 1920×1080 images); never edit or redesign them.
- `series-03/es/slides/*.webp` are exact renders of `masters/series-03/10X-Agile-Introduction-ES.pptx`.
- `series-03/slides/*.webp` are exact renders of the visible slides of `masters/series-03/10X-Agile-Introduction.pptx`.
  Same rule: only re-render from the master, never edit or redesign them.
- New decks follow the Finably brand: Raleway, the finably logo (vector), purple #BA00FF / blue #0A50FF with the
  after-style vivid accents (amber #FFB23F, orange #FF6B2C), dark/light alternation.
- Each new deck lives in its own `series-XX/` folder, and the hub (`index.html`, `SERIES` array) gets a card for it.

## 10X Agile has two versions — keep both live
- Long version: Series 02 (`series-02/`, master `masters/series-02/10X-Agile-finably_V3.pptx`, 99 slides).
- Short version: Series 03 "10X Agile — Introduction" (`series-03/`, master `masters/series-03/10X-Agile-Introduction.pptx`,
  54 visible slides; hidden slides stay in the master but are not shown on the web).
- Publishing or updating one must never remove, overwrite or replace the other.
- Spanish variation of the short version: `series-03/es/` (master `masters/series-03/10X-Agile-Introduction-ES.pptx`,
  62 slides, all visible). It is a variation of Series 03, not its own series: no separate hub card; the EN/ES
  viewers link to each other. Same preservation rules as every master.
