# WordPress Development Guidance

## Environment & Target Rule

- Default all code analysis, Graphify mapping, database inspection, and HTTP
  checks strictly to the local XAMPP site and files:
  `C:\xampp\htdocs\school`, `C:\xampp\htdocs\school\wp-content`, and
  `http://localhost/school`. Keep Graphify inputs and outputs on local files.
- Never fetch, crawl, query, inspect, or modify the live production website
  `https://stskollegal.org` unless the user explicitly writes the exact phrase
  **"check live stskollegal.org"** in the prompt.

This workspace is `C:\xampp\htdocs\school\wp-content`, for the local site at
`http://localhost/school`. Use `C:\xampp\php\php.exe` for PHP commands.

## Managed code boundaries

- The plugin agent is intended to work only in
  `plugins/sts-school-manager-3.5.1/`; that configured directory is absent.
  An installed plugin copy exists at `plugins/sts-school-manager/` and reports
  version 3.5.1; do not silently treat it as the configured source path.
- The theme agent works only in `themes/sts-kollegal/`.
- The reviewer checks changes in those two paths and lints modified PHP files.
- The actual Git repository is the `wp-content` root. The theme is ignored,
  the plugin directory is absent, and neither has a nested `.git` repository.
  Do not initialize nested repositories or stage ignored theme/plugin files
  in the root repository.
- Commit `b7ec1ad` is unavailable in the local history; do not rely on it as
  evidence for current code or documentation.
- Other installed plugins, themes, `uploads/`, and generated/local WordPress
  files are intentionally ignored by the orchestrator Git repository. Never
  add them to its tracking without explicit direction.

## Local skill sets

- The root skill inventory currently contains only
  `.agents/skills/graphify/` and `.agents/skills/ponytail/`. The plugin
  copy at `plugins/sts-school-manager/` has no `.agents/skills/` catalog;
  do not assume historical skill catalogs are available.
- For focused simplification or minimal complete changes, read
  `.agents/skills/ponytail/SKILL.md`; it supplements and never overrides the
  local-only, security, accessibility, or verification requirements above.
- Read the relevant `SKILL.md` before applying a skill. Skills supplement
  but never override this file's local XAMPP boundary. Never access
  `https://stskollegal.org`.

## Required project documentation

Before proposing or editing code, read `REFERENCE.md` and documentation
actually present for the project in scope:

- **Plugin work:** the configured `plugins/sts-school-manager-3.5.1/`
  directory is absent. The installed copy at `plugins/sts-school-manager/`
  has a README, tracker, and PHP source, but its `docs/` and `sql/` folders
  are absent. Use the actual task scope and available files; do not block
  unrelated theme work on the missing configured path or treat root historical
  descriptions as source-of-truth evidence.
- **Theme work:** read `themes/sts-kollegal/README.md`,
  `themes/sts-kollegal/style.css`, and `themes/sts-kollegal/theme.json`. The
  standalone theme agent brief is absent; do not claim to have consulted it or
  infer its contents.
- **Cross-project review:** use available local evidence and explicitly mark
  unavailable project files and historical claims as unverified.

For theme work, follow the local-only rule and preserve existing content and
behavior; do not infer missing standalone-brief requirements.

## Coordinated agent workflow

Use the `orchestrator` agent to plan cross-project work. It delegates plugin
implementation to `plugin-engineer` and theme implementation to
`theme-engineer`. Delegate database schema, migration, and `$wpdb` query tasks
to `db-migration-engineer`; documentation and tracking-file updates to
`docs-sync-agent`; and read-only local XAMPP smoke checks and PHP linting to
`qa-verification-agent`. Use `issue-scanner` for a broad read-only diagnostic
scan across the workspace; `step-fixer` for sequential, one-at-a-time bug
fixes; `dedup-slimmer` for duplicate-code reduction; `structure-keeper` for
file and folder naming and placement; and `concept-keeper` for project concept
and skill tracking; and `skill-triage` to assess skill usefulness and identify
or make targeted fixes to skill guidance. Use `context-hub` to correlate
errors, files, skills, and specialist handoffs into concise execution packets
without editing application source. Require `wp-reviewer` to complete the
security review and PHP lint checks before declaring implementation tasks
complete.

## PHP and WordPress standards

- Guard directly accessible PHP files against direct access with an
  `ABSPATH` check and `exit`.
- Escape output for its context. Use `esc_html()` for HTML text and
  `esc_url()` for URLs; use the corresponding WordPress escaping function for
  other contexts.
- Sanitize and validate input, verify capabilities and nonces for privileged
  actions, and use WordPress APIs and prepared database queries.
- Keep PHP modular, with focused files and functions. Do not include a
  trailing `?>` closing tag in PHP-only files.
- Preserve existing behavior and follow the conventions in the managed code
  area. Keep changes minimal and report validation performed.

See `README.md`, `Todo.md`, and `REFERENCE.md` for workspace details and
project documentation links.

The current `.github/agents/` registry contains these 15 profiles:
`concept-keeper`, `context-hub`, `db-migration-engineer`, `dedup-slimmer`,
`docs-git-sync`, `docs-sync-agent`, `issue-scanner`, `orchestrator`, `plugin-engineer`,
`qa-verification-agent`, `skill-triage`, `step-fixer`, `structure-keeper`,
`theme-engineer`, and `wp-reviewer`. There is no `codebase-architect` profile.
