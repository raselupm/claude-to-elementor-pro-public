# First-time setup (only when a connection check fails)

Values come from `docs/project.md`. Never write credentials into this repo — it's a git repo.

## Elementor MCP (WordPress MCP Adapter)
1. Make sure the local site is running. In Chrome (Brave), wp-admin → Users → Profile → Application Passwords → create one named after the project. (Or ask the user for an existing one.)
2. Add the server in **local scope** (bound to this WP root only, so other sites never point at the wrong server):
   ```bash
   AUTH=$(printf '%s' '<wp-username>:<app-password-no-spaces>' | base64)
   claude mcp add --scope local --transport http <elementor-server-name> \
     "<site-url>/wp-json/mcp/mcp-adapter-default-server" \
     --header "Authorization: Basic $AUTH"
   ```
3. Ask the user to restart Claude Code, then verify with `elementor-get-system-info`.

## Gravity Forms MCP
Same as above with endpoint `<site-url>/wp-json/mcp/gravityforms` and the GF server name from `project.md` (same app password is fine). Load the `gravity-forms-abilities` skill before using its tools.

## Figma MCP / Claude in Chrome
- Figma: `whoami` must succeed and the Figma file must open; if not, ask the user to connect/authorize.
- Chrome: if tools fail, ask the user to open Brave with the Claude extension connected.

## Local WP-CLI
Check once, during Phase 1 — not every session. Skip this section if the progress log already records a passing WP-CLI check.

1. **Installed?** `<wp-cli> --version` (command from `project.md`). If it prints a version → go to step 3.
2. **Install** (only if missing; Herd and plain-PHP setups — DDEV/Lando ship their own `wp`). Follow the official guide https://make.wordpress.org/cli/handbook/guides/installing/ (Phar method):
   ```bash
   mkdir -p <scratchpad>/wpcli && cd <scratchpad>/wpcli
   curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
   curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar.sha512
   echo "$(cat wp-cli.phar.sha512)  wp-cli.phar" | shasum -a 512 -c   # must print OK
   php wp-cli.phar --info                                              # must run
   chmod +x wp-cli.phar
   ```
   Moving it onto the PATH needs the user's password — don't try `sudo` yourself. Ask the user to run:
   `! sudo mv <scratchpad>/wpcli/wp-cli.phar /usr/local/bin/wp`
   Then confirm with `wp --info`.
3. **Connects to this site?** `<wp-cli> option get siteurl` must print the Site URL. If it fails, ask the user to start the local site and its database first.
4. Log the WP-CLI version in `docs/progress-log.md` so later sessions skip this.
