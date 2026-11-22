# Claude → Elementor Pro starter

Starter kit for building a Figma design into a WordPress site with Elementor Pro, driven by Claude Code.
For every new project, copy these files into the WordPress root of the local site and run Claude Code from there.

## 1. Prepare the local dev site (manual, before Claude)

1. **Local WordPress**: create the site in any local dev tool — we use **Laravel Herd** with a `.test` domain (e.g. `https://<project>.test`), but Local (Flywheel), DevKinsta, DDEV, Lando, wp-env etc. work the same. Make sure WP-CLI works for it.
   - **Herd notes:** Herd doesn't ship WP-CLI — Claude installs it on the first run ([official guide](https://make.wordpress.org/cli/handbook/guides/installing/)) and asks you to run the one `sudo mv` step. It also needs a MySQL server (Herd Pro services or DBngin). Run `herd secure <site>` for HTTPS.
2. **`wp-config.php`**: add `define( 'WP_ENVIRONMENT_TYPE', 'local' );` (lets Application Passwords work on a local domain).
3. **Plugins** (install + activate):
   - Elementor + **Elementor Pro** → connect the Pro license.
   - **Gravity Forms** → add the license key. (Its MCP endpoint is used for forms.)
   - **Advanced Custom Fields** (custom fields; ACF Pro if you need repeaters/options pages).
4. **Theme**: install **Hello Elementor** (parent) plus its child theme ([hello-theme-child](https://github.com/elementor/hello-theme-child)), rename the child folder after the project, and activate the child. All custom CSS/PHP goes in the child theme. Delete unused default themes/plugins and the sample content.
5. **WordPress MCP Adapter**: make sure the Elementor MCP endpoint responds at `<site-url>/wp-json/mcp/mcp-adapter-default-server`.
6. **Access**:
   - If the site uses a self-signed HTTPS cert, make sure Claude Code's MCP client trusts it (see `docs/gotchas.md` → Local environment).
   - Log in to wp-admin in Brave (Claude in Chrome uses that session).
   - Create a WordPress **Application Password** for Claude (Users → Profile).
7. **Figma**: make sure the Figma MCP is connected and you have access to the design file.

## 2. Start the project

> **Important:** Claude Code must run from the **WordPress root** of your local site (the folder that contains `wp-config.php` and `wp-content/`), not from this starter folder. All paths in the docs (`wp-content/themes/<child-theme>`, WP-CLI commands, backups in `../theme-backups/`) assume that working directory.

1. **Copy the kit into the WordPress root** — only `CLAUDE.md` and the `docs/` folder are needed (not this README):
   ```bash
   # replace <wp-root> with your site's WordPress root, e.g. ~/Herd/<project>
   cp CLAUDE.md <wp-root>/
   cp -R docs <wp-root>/
   ```
   Check: `<wp-root>` should now contain `wp-config.php`, `wp-content/`, `CLAUDE.md` and `docs/` side by side.
   - Where the WordPress root usually is: Herd → `~/Herd/<site>`; Local → `~/Local Sites/<site>/app/public`; DDEV/Lando → the project folder (or its docroot, e.g. `web/`); DevKinsta → `~/DevKinsta/public/<site>`.
2. Fill in every `TODO` in `<wp-root>/docs/project.md` (site URL, Figma URL, local environment, WP-CLI command, child theme folder, MCP server names, notification email).
3. Open Claude Code **in the WordPress root** and say: **"Start Phase 1."**
   ```bash
   cd <wp-root>
   claude
   ```
   - First run only: Claude connects the Elementor and Gravity Forms MCP servers (`docs/setup-first-time.md`); restart Claude Code when asked.
4. Claude works phase by phase (`docs/process.md`) and logs progress in `docs/progress-log.md`. After Phase 3, assign pages one by one.

## Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Entry point Claude loads every session |
| `docs/project.md` | Per-project values (the only file you edit per project) |
| `docs/rules.md` | Build rules (Atomic, Gravity Forms, ACF, CSS in style.css, no `#` links…) |
| `docs/process.md` | Phases 1–5 with checklists |
| `docs/gotchas.md` | Lessons from past builds — add new ones as you hit them |
| `docs/setup-first-time.md` | MCP / WP-CLI connection steps (first run only) |
| `docs/progress-log.md` | Build log; empty in the starter |

## Keep the starter clean
- Never commit credentials (app passwords, auth headers). MCP servers are added in Claude Code's local scope, outside the repo.
- Improvements to rules/process/gotchas found on a project → copy them back into this starter.

## Contributing

Pull requests are welcome! If you've improved the rules, process, or gotchas on a real build — or fixed a bug in the docs — open a PR. For bigger changes, open an issue first to discuss the idea. Please keep project-specific values and credentials out of your PR.
