# Process

Work phase by phase, in order. At the end of each phase: append to `docs/progress-log.md`, then give the user a short report. Phases 1–3 may run back-to-back; from Phase 4 build only what the user assigns.

## Phase 1 — Audit & plan
- [ ] Verify connections (all must pass; else see `setup-first-time.md`):
  - Figma MCP: open the file from `project.md`, list top-level frames.
  - Claude in Chrome: tabs context works; wp-admin loads logged in.
  - Elementor MCP: `elementor-get-system-info` → site URL **must equal** `project.md` Site URL.
  - Gravity Forms MCP: list forms & create forms works.
  - WP-CLI (first time only): installed (`<wp-cli> --version`) and `<wp-cli> option get siteurl` matches; if missing, install per `setup-first-time.md` → Local WP-CLI.
- [ ] Inventory site: WP/Elementor/Pro/GF versions, plugins, active theme, existing pages.
- [ ] From Figma: list every design frame (name + node id), ignore hidden/old frames.
- [ ] Plan: pages to create, shared parts (header, footer, heroes, CTAs, testimonials, FAQ…), CPTs + ACF field groups, Theme Builder templates (single/archive/loop), Gravity Forms needed, any custom code.
- [ ] Study the theme: Hello Elementor parent + child active; in the child theme locate/create `functions.php`, `inc/`, `style.css`, `assets/`, `acf-json/`.
- [ ] Log the plan.

## Phase 2 — Performance baseline
- [ ] Experiments ON: Atomic Editor (V4), Container, Optimized Markup, Inline Font Icons, Nested elements/Menu, Additional breakpoints if design needs them.
- [ ] Settings → Performance: CSS print method = External, Element caching = on, Lazy load background images = on, Optimized image loading = on, Optimized Gutenberg loading = on, Google Fonts = off, Font Awesome 4 shim = off.
- [ ] Hello Elementor → Settings: disable the theme's own header/footer, description meta tag and any CSS not needed (Theme Builder header/footer replace them).
- [ ] Leave alpha experiments off unless needed. Flush CSS (`wp elementor flush-css`). Log what was set.

## Phase 3 — Globals, fonts, header & footer
- [ ] Extract all colors + type styles from Figma (`get_variable_defs` / design context).
- [ ] Create V4 global variables (colors + font families) AND V3 Kit globals (primary/secondary/text/accent, typography, container width).
- [ ] Self-host fonts (see rules.md → Fonts); register with Elementor.
- [ ] Create pages from the plan (published, Elementor Full Width / Canvas as appropriate), set front page, site title.
- [ ] Create WP menus with real page links.
- [ ] Build Header and Footer as Theme Builder templates (display: entire site). Upload logos/icons as WebP.
- [ ] Visually compare header/footer to Figma at desktop, tablet, mobile. Log IDs.

## Phase 4 — Pages (as assigned)
For each page/template:
1. Screenshot + design context of the Figma frame.
2. Reuse global classes/variables/components; create new classes only for new patterns.
3. Build with Atomic elements via MCP; publish.
4. Verify in Chrome at desktop/tablet/mobile against the Figma screenshot; fix spacing/typography diffs.
5. Log page ID, new classes, media IDs, placeholders left.

## Phase 5 — QA / pre-launch (when asked)
- [ ] No `#`/dead links (crawl the site; check menus, buttons, footer).
- [ ] Every Gravity Form submits; notifications go to the client email.
- [ ] Responsive pass on all pages; console free of errors.
- [ ] PageSpeed/Lighthouse mobile check; fix the largest issues.
- [ ] Remaining placeholders, font licenses, and other launch TODOs listed for the user.
