# priteshkumar.com — Design Spec ("Editorial Night")

Visual reference (canvas): https://claude.ai/artifact/EsxA6ZeXj7BtpQag6zR92d
Artboards to follow: **A · Editorial Night (home)**, **Chosen · Home – light mode**, **Chosen · Blog – dark**, **Chosen · Article – dark**.

This is a **look-and-feel redesign only**. Content, data, Notion integration, URLs and behaviour stay exactly as they are.

---

## 1. Scope

### Allowed to change (presentation only)
- `tailwind.config.mjs` → **only** `theme.extend.fontFamily` and **new** keys inside `theme.extend.colors`
- `src/layouts/Layout.astro` → the Google Fonts `<link>`, the `<style is:global>` block, the `<body>` classes, the two decorative background `<div>`s
- `src/components/Nav.astro`, `src/components/Footer.astro` → markup and classes
- `src/pages/index.astro`, `src/pages/blog/index.astro`, `src/pages/blog/[slug].astro`, `src/pages/404.astro` → markup, classes and `<style>` blocks

### Never touch
- `src/lib/**` (`notion.js`, `cms.js`, `utils.js`), `src/content/site.js`, `src/pages/rss.xml.js`
- `astro.config.mjs`, `package.json`, `package-lock.json`, `.env*`, `.github/**`, `public/**` files that already exist
- In `tailwind.config.mjs`: `content`, `darkMode`, `safelist`, and the existing `primary`, `accent` and `amber` colour scales (Notion text colours depend on the safelist)
- Front-matter logic in any `.astro` page (data fetching, `getArticles`, `formatDate`, slug handling)
- Element `id`s and `data-*` attributes used by scripts: `#theme-toggle`, `#search`, category filter buttons, career modal triggers and modals
- The `<script>` blocks (theme toggle, search/filter, modals). Their behaviour must keep working unchanged.
- Meta/SEO tags, canonical, Open Graph, `<Analytics />`
- Post text, titles, excerpts, cover images and URLs (all come from Notion)

No new npm packages.

### Hidden dependencies: the blog filter reads the card markup
The script in `src/pages/blog/index.astro` finds cards and reads them like this, so the redesigned cards **must keep**:
- every list card is an `<article>` inside `#articles-list`
- the title is the card's `<h3>`; the excerpt is the card's **first** `<p>`
- the category text is in the card's **first** element with class `font-mono`, with text exactly equal to the category name (`uppercase` via CSS is fine). The date must come **after** it, or must not use `font-mono` (use `tabular-nums` + a `text-xs tracking-wide` style instead)
- filter buttons stay `<button data-category="…">` inside `#category-filters`

**The only permitted script edit:** in the category button handler, the class name strings passed to `classList.add/remove` may be swapped for the new active/inactive chip classes. Nothing else in any script changes.

---

## 2. Colour tokens

Defined once as CSS variables (RGB channels) in `Layout.astro`, exposed as Tailwind colours, so every component gets light and dark for free.

| Token | Use | Dark (default look) | Light |
|---|---|---|---|
| `canvas` | page background | `#0E0D0B` | `#F6F3EC` |
| `surface` | cards, panels | `#1A1714` | `#FFFFFF` |
| `surface-2` | code blocks, inputs | `#15130F` | `#EFEAE0` |
| `line` | hairline dividers | `#2A2722` | `#DCD6CA` |
| `line-strong` | outlined buttons, chips | `#3A362F` | `#CFC8BA` |
| `ink` | headings, main text | `#F3EEE4` | `#16202E` |
| `ink-2` | body / lead text | `#B5AFA3` | `#4A5361` |
| `muted` | meta, captions | `#A39E93` | `#5B6472` |
| `brass` | the one accent | `#E8A33D` | `#9A5A0A` |
| `brass-hover` | accent hover | `#F5C27A` | `#6E3F05` |
| `on-brass` | text on accent fill | `#0E0D0B` | `#FFFFFF` |

**Accent discipline:** `brass` appears at most 1–2 times per screen: the italic word in a headline, the primary button, small mono labels. Never as large fills or glows.
**Remove:** cyan/sky glows, the radial gradient glow, the grid overlay, gradient text, "animate-ping" status dot.

## 3. Typography

| Role | Font | Notes |
|---|---|---|
| Display / headings (`font-serif`) | **Bodoni Moda** 500 (italic 500 for the emphasised word) | Already loaded. Sentence case — no more ALL-CAPS hero |
| Body / UI (`font-sans`) | **Inter** 400/500/600 | Replaces Plus Jakarta Sans |
| Labels, dates, numbers (`font-mono`) | **JetBrains Mono** 400/500 | Small, uppercase, letter-spacing 0.14em |

Google Fonts link should load only: Bodoni Moda (ital, opsz 6..96, 500;700), Inter (400;500;600), JetBrains Mono (400;500). Drop Playfair Display, DM Serif Display and Plus Jakarta Sans.

Scale (desktop → mobile):
- Hero name: `clamp(56px, 10vw, 136px)`, line-height 0.95
- Section H2: 52px → 36px, line-height 1.05
- Article H1: `clamp(40px, 5.5vw, 60px)`; article H2: 32px
- Lead text: 19–20px; body: 17–18px, line-height 1.7 (article 1.75)
- Mono label: 12–13px, `tracking-[0.14em]`, uppercase

## 4. Layout and components

- Container: `max-w-[1160px] mx-auto px-6 sm:px-10`. Sections separated by a 1px `line` border and ~96px vertical padding (64px on mobile).
- **Nav:** not a floating pill. A full-width bar: left "P.K." in serif bold; right: About Me, Blog, theme toggle (40px round outlined button). Active link = `ink` colour + 1px `brass` underline. Keep `sticky` with a `canvas`/90 backdrop blur.
- **Buttons:** pill (`rounded-full`), 14px × 24px padding, 15px text. Primary = `ink` fill with `canvas` text; accent CTA = `brass` fill with `on-brass` text; secondary = 1px `line-strong` outline.
- **Cards:** `surface` background, 1px `line` border, `rounded` (4px — sharp, editorial). No shadows, no glow on hover; hover = title turns `brass`.
- **Images (Notion covers):** keep the real images, but frame them consistently: fixed aspect 4:3 (cards) or 16:10 (featured), `object-cover`, 1px border, 4px radius. (Optional later: designed covers in this style, made outside the code.)
- **Mono labels** above section titles (e.g. `ABOUT`, `CAREER`, `CYBER SECURITY`) in `brass`.

## 5. Page by page

**Home** (artboard A + light mode)
1. Hero: mono kicker `INFRASTRUCTURE · NETWORK · SECURITY · CLOUD`; one line "Pritesh [photo] *Kumar*", serif, sentence case, "Kumar" italic in `brass`; round photo 132px with 2px `brass` ring; lead text; two buttons (Read my articles = primary, More about me = secondary). Theme-aware (no hard-coded white or navy gradient). Remove the outlined watermark text and sparkle icon.
2. Intro paragraph: keep the text, larger (22–24px), `ink-2`, highlighted phrase in `ink` (not cyan).
3. What I work with: H2 "What I work *with*" + short line; a numbered list of the five areas (mono number in `brass` · serif title 32px · description in `muted`), rows separated by `line`. No icon boxes or watermark numbers.
4. About + Career: two columns. About = mono label, pulled quote in serif 34px ("The best infrastructure is the kind nobody notices — because it just works."), then the paragraphs. Career = simple rows (company left, mono years right), the existing info button/modals kept and restyled to `surface`/`line`.
5. From the blog: H2 "Latest writing" + "All articles →"; 3 cards (image, mono category, serif title, excerpt).
6. Contact: centred serif "Let's talk *technology.*", three pill links (Email, WhatsApp, LinkedIn — LinkedIn as the `brass` CTA).
7. Footer: one line, `muted`, mono tagline.

**Blog index** (artboard "Blog – dark")
Mono kicker `ENGINEERING INSIGHTS`, serif H1 "Technical articles & *writing*", subline. Search input (pill, `surface`) and the existing category chips (pills, `line-strong` outline; active = `ink` fill). Featured article as a two-column row. Then a 4-column → 1-column grid of cards. **Keep all ids, filter logic and data exactly as they are.**

**Article** (artboard "Article – dark")
Reading column 680px (title/meta block 760px). Back link in mono; mono category label; serif H1; lead paragraph; author row (photo 44px, name, mono date · read time) between two `line` borders; cover image wide (960px, 21:9). Body: Inter 18px/1.75 in `ink-2`; serif H2 32px in `ink`; blockquote = serif italic 26px with 2px `brass` left border; tables bordered `line` with `surface` header; code blocks `surface-2`; links `brass` underlined. Author card at the end (`surface`). Style the Notion-rendered HTML **only through CSS** in the page's `<style is:global>` block.

## 6. Quality bar
- Text contrast ≥ 4.5:1 in both themes (tokens above pass).
- Works at 390px width: hero name wraps cleanly, nav fits, no horizontal scroll.
- Light and dark both look intentional — check every page in both.
- `npm run build` passes with zero errors; no console errors.
- Lighthouse performance not worse than before (fewer fonts should help).
