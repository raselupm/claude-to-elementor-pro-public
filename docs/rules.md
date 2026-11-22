# Rules (hard constraints — follow exactly)

## Design fidelity (Figma is the source of truth)
- Match exactly: font family, size, weight, line-height, letter-spacing, colors, padding/gaps, radius, shadows.
- Full-width sections: background full width, content centered at the design's container width (set as Kit container width).
- Static sections use the real Figma images: export → convert to optimized WebP (`cwebp -q 80`, 2x for logos/icons) → upload via MCP. No placeholder/stock images.
- Use the design's copy. Never invent content; keep design placeholders as-is and list them in the progress log.

## Build method
- Elementor Atomic (V4) elements + flexbox containers only. No legacy sections/columns. Minimum nesting — every container must earn its place.
- Prefer Elementor / Elementor Pro widgets for everything. Use Atomic where an Atomic element exists.
- Reusable styling = global classes (prefix per project, e.g. `xx-title`, `xx-btn`) + global variables. No per-element one-off styles when a class fits.
- Colors and fonts: always reference Kit globals/variables — never hard-coded hex or font names on elements.
- Menus: Elementor Pro Nav Menu widget bound to a WP menu (dropdowns via WP menu children). Never plain link lists.
- Custom Elementor widget: last resort only, and **ask the user first**. If approved: `<child-theme>/inc/elementor/addons.php`, registered on `elementor/widgets/register`, content + style controls, Kit globals, escaped output, assets enqueued only when the widget renders.

## Forms
- **Gravity Forms only.** Never the Elementor Form widget or Atomic `e-form`.
- Build forms via the Gravity Forms MCP; place with the GF shortcode/widget; style to match Figma with CSS in child theme `style.css`.

## Data
- Custom post type only when the same data repeats across pages (testimonials, team, services…) so it's edited in one place. Register in code: `<child-theme>/inc/custom-posts.php`.
- Custom fields: **ACF** only. Save field groups as Local JSON in `<child-theme>/acf-json/` so they're versioned. Use field types Elementor Pro dynamic tags can read (text, textarea, WYSIWYG, image, URL, link, number, select…).

## Code & CSS
- Never edit the Hello Elementor parent theme — all code goes in the child theme.
- All custom CSS → child theme `style.css` (scoped, minimal). Never Elementor custom CSS, page CSS, or inline `<style>`.
- PHP → child theme `functions.php` / `inc/`. Back up a theme file before editing it (see gotchas.md).
- No extra addon plugins. No unused widget assets.

## Links
- No `#` or dead links anywhere. Every link points to a real page/post on the dev site — create the page if it doesn't exist yet.

## Fonts
- Self-hosted only: WOFF2 in `<child-theme>/assets/fonts/`, `@font-face` in `style.css`, preload above-the-fold weights, register with Elementor so it never loads Google Fonts.
- If a font has no web license (system/free-personal font), tell the user and log it as a launch TODO.

## Performance
- Fast site is a priority: fewer containers, fewer widgets, WebP images, lazy loading, no render-blocking extras.
- Each page must have only one h1 & make sure it have.
- If you found a repeat section, use that as template & use.
