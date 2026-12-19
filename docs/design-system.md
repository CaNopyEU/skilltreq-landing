# Design System — Skilltreq Landing

> Moved from `CLAUDE.md`. Linked from `AGENTS.md`.

> **Source of truth: [`../skilltreq/DESIGN_SYSTEM.md`](../skilltreq/DESIGN_SYSTEM.md)**
> Pred implementáciou akéhokoľvek komponentu si prečítaj celý DESIGN_SYSTEM.md z hlavnej appky.

Landing stránka zdieľa vizuálnu identitu appky. Tokeny sú skopírované z `assets/css/main.css` a **musia zostať v sync**.

### Pravidlá (rovnaké ako v appke)

- **Nikdy hardcoded hex/rgb** — vždy CSS vars (`var(--bg-surface)`) alebo Tailwind tokeny (`bg-surface`)
- **Odvodené farby cez `color-mix()`** — nie `rgba()` s hardcoded hodnotami
- **Všetky veľkosti v `rem`** — výnimka: `1px` borders
- **Dark mode povinný** — každý komponent musí fungovať v oboch témach
- **Dark mode via `.dark` class na `<html>`** — rovnaký mechanizmus ako appka

### Farby — aktuálne tokeny (Geist-inspired, čisté neutrály)

#### Backgrounds

| CSS var        | Light     | Dark      | Usage              |
| -------------- | --------- | --------- | ------------------ |
| `--bg-page`    | `#ffffff` | `#000000` | Page background    |
| `--bg-surface` | `#fafafa` | `#111111` | Cards, sections    |
| `--bg-muted`   | `#f5f5f5` | `#1a1a1a` | Subtle backgrounds |
| `--bg-hover`   | `#ebebeb` | `#232323` | Hover states       |

#### Text

| CSS var            | Light     | Dark      | Usage           |
| ------------------ | --------- | --------- | --------------- |
| `--text-primary`   | `#0a0a0a` | `#ededed` | Headings        |
| `--text-secondary` | `#404040` | `#b4b4b4` | Subheadings     |
| `--text-body`      | `#666666` | `#8f8f8f` | Body text       |
| `--text-muted`     | `#8f8f8f` | `#6e6e6e` | Captions, hints |
| `--text-faint`     | `#b4b4b4` | `#525252` | Subtle labels   |

#### Borders

| CSS var          | Light     | Dark      | Usage           |
| ---------------- | --------- | --------- | --------------- |
| `--border`       | `#e5e5e5` | `#2e2e2e` | Primary borders |
| `--border-muted` | `#d4d4d4` | `#3a3a3a` | Subtle lines    |

#### Accent & Danger

| CSS var          | Light                      | Dark                       | Usage              |
| ---------------- | -------------------------- | -------------------------- | ------------------ |
| `--accent`       | `#7553ff`                  | `#8b6fff`                  | CTA buttons, links |
| `--accent-hover` | `#6344e6`                  | `#7c5ef0`                  | CTA hover          |
| `--accent-glow`  | `rgba(117, 83, 255, 0.35)` | `rgba(139, 111, 255, 0.4)` | Hover glow         |

#### Status colors (pre feature showcases)

| Status      | CSS var                | Light     | Dark      |
| ----------- | ---------------------- | --------- | --------- |
| Locked      | `--status-locked`      | `#4a506a` | `#2f3342` |
| In Progress | `--status-in-progress` | `#3b82f6` | `#5b9cf6` |
| Completed   | `--status-completed`   | `#22c55e` | `#4ade80` |
| Mastered    | `--status-mastered`    | `#f59e0b` | `#fbbf24` |

### Typografia

- **Font**: `'Geist Variable', system-ui, sans-serif` — self-hosted cez `@fontsource-variable/geist`
- **Scale**: Tailwind default (`text-sm` → `text-5xl`)
- **Weights**: `font-normal` (400) / `font-medium` (500) / `font-semibold` (600) / `font-bold` (700)

### Logo

- SVG icon: modrý zaoblený štvorec (`#3b82f6`) s bielym "ST" textom
- Skopírovať z appky: `/public/icon.svg`
- Použiť ako favicon a v headeri

### Buttons

Rovnaké triedy ako v appke (`.btn-primary`, `.btn-secondary`) — skopírovať definície z `assets/css/main.css`:

```css
/* Primary CTA — purple raised, glow on hover */
.btn-primary { background: var(--accent); color: #ffffff; ... }
.btn-primary:hover { background: var(--accent-hover); box-shadow: 0 4px 16px var(--accent-glow); }

/* Secondary — flat outlined */
.btn-secondary { background: var(--bg-surface); border: 1px solid var(--border); ... }
```

### AI-slop anti-patterns

These patterns make a page read as AI-generated. One alone is fine; the pile-up is what gives it away. Check this list before adding any of them, and prefer the "Use instead" column.

#### Visual

| Don't                                                 | Use instead                                                                                 |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| One highlighted word in a headline (gradient, italic) | One color for the whole headline; let the product visual below carry the emphasis           |
| Blurry glow or radial gradient behind the hero        | Plain page background; frame a demo with a 1px border or a real app frame                   |
| Floating badges or pills around a visual              | Nothing; if a legend is needed, a static row under the visual                               |
| Pills or eyebrow labels above a heading               | Plain text in the meta line (type, date)                                                    |
| Everything in a card                                  | Cards only for self-contained, clickable items; sections and lists use spacing and dividers |
| Rows of three icon cards                              | Screenshot and text rows; an icon only when it says something the text doesn't              |
| Arrow on every button                                 | Arrow only on the primary CTA into the app; none on `mailto:` or secondary actions          |
| Pulsing dots, CTAs that pulse forever                 | Static; animate only to signal state (e.g. an in-progress node in the skill tree demo)      |
| Sections fading in on scroll                          | Content visible on load; at most a one-off entrance in the hero                             |
| Sparkle icons, dithering, colored left borders        | Don't use                                                                                   |
| Numbered sections (01 / 02 / 03), dots between words  | Don't use; numbers only for real sequential steps                                           |
| Cream backgrounds, Instrument Serif                   | Neutral tokens above and Geist                                                              |

#### Copy

| Don't                                                 | Use instead                                                           |
| ----------------------------------------------------- | --------------------------------------------------------------------- |
| "Real" ("real progress", "real data", "real coaches") | The concrete thing: what gets logged, what the user sees              |
| "X, not Y" contrasts ("track, not grind")             | Say what it is; drop the strawman                                     |
| "Quiet" / "quietly"                                   | Don't use                                                             |
| Two-word sentences for drama                          | Full sentences                                                        |
| Made-up or hand-typed stats                           | Numbers from live data or computed at build time; otherwise no number |
| Em-dashes in UI copy                                  | Comma or period                                                       |
