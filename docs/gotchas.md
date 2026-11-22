# Gotchas (learned on past builds — add new ones here)

## MCP
- Several Elementor MCP servers may exist on this machine from old projects. Use ONLY the server named in `project.md`, and confirm its site URL via `elementor-get-system-info` before the first write of a session.
- After adding an MCP server, Claude Code must be restarted before its tools load.

## Elementor
- Pages created via WP-CLI need `_elementor_edit_mode=builder` and `_elementor_data=[]` meta before MCP edits; otherwise publish silently drops content. Run `wp elementor flush-css` once afterwards.
- Atomic `e-form` exists but is forbidden here — Gravity Forms only.
- SVG uploads are blocked (unfiltered uploads off) → use 2x WebP for logos/icons.

## Local environment / WP-CLI
- The child theme is at `wp-content/themes/<child-theme>` (relative to the working directory = WP root): edit files directly (never the `hello-elementor` parent — updates overwrite it). Before editing a theme file, copy it to `../theme-backups/<file>.<timestamp>` — outside the web root, so backups are never served — or keep the theme under git and commit first.
- Run WP-CLI with the command from `project.md` (e.g. `ddev wp …`); plain `wp` may hit the wrong PHP/DB or fail to connect to the local database.
- Never name a shell variable `HOME` in scripts (breaks WP-CLI / opcache).
- Application Passwords require HTTPS unless `WP_ENVIRONMENT_TYPE` is `local` → add `define( 'WP_ENVIRONMENT_TYPE', 'local' );` to `wp-config.php`.
- MCP over HTTPS with a self-signed local cert can fail with a certificate error (Node ignores the macOS keychain) → export `NODE_EXTRA_CA_CERTS=<path to the tool's CA .pem>` in your shell profile, then restart Claude Code. Herd: secure the site (`herd secure <site>`), CA at `~/Library/Application Support/Herd/config/valet/CA/LaravelValetCASelfSigned.pem`. Other tools: Local → SSL → Trust; DDEV → `mkcert -CAROOT`; DevKinsta → its HTTPS setting. Or use plain `http://` for the site.
- Version `style.css` by `filemtime()` so CSS changes bust caches (the Hello child theme enqueues it with a fixed version constant — change that to `filemtime()`). If a caching plugin is active, purge it after CSS/PHP changes.
- `?m=` is a WP query var (returns 404) — don't use it as a cache-buster; use `?v=`.
