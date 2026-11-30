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

- The plugin agent works only in `plugins/sts-school-manager-3.5.1/`.
- The theme agent works only in `themes/sts-kollegal/`.
- The reviewer checks changes in those two paths and lints modified PHP files.
- Keep plugin and theme changes and Git operations within their respective
  directories. Do not stage their files in the orchestrator repository.
- Other installed plugins, themes, `uploads/`, and generated/local WordPress
  files are intentionally ignored by the orchestrator Git repository. Never
  add them to its tracking without explicit direction.

## Local skill sets

- The local `graphify` skill is in `.agents/skills/graphify/`; use it to map
  schemas, architecture, workflows, and concepts from local project files.
- Plugin skill entries live in
  `plugins/sts-school-manager-3.5.1/.agents/skills/`. UI/UX skills support
  plugin admin/public screens and `themes/sts-kollegal/`; Tibetan/font/content
  skills support bilingual report cards and theme typography/content; code
  simplification skills apply to focused plugin maintenance.
- For focused simplification or minimal complete changes, read
  `.agents/skills/ponytail/SKILL.md`; it supplements and never overrides the
  local-only, security, accessibility, or verification requirements above.
- Read the relevant `SKILL.md` before applying a skill. Every skill remains
  subject to this file's local XAMPP boundary; the added/updated entries also
  state the `http://localhost/school`-only rule. Never access
  `https://stskollegal.org`.

## Required project documentation

Before proposing or editing code, read `REFERENCE.md` and the documentation for
the project in scope:

- **Plugin work:** read
  `plugins/sts-school-manager-3.5.1/README.md`,
  `plugins/sts-school-manager-3.5.1/Todo.md`, and all project documentation in
  its `docs/` and `sql/` directories.
- **Theme work:** read `themes/sts-kollegal/README.md`,
  `themes/sts-kollegal/STS-Kollegal-Standalone-Theme-Agent-Brief.md`,
  `themes/sts-kollegal/style.css`, and `themes/sts-kollegal/theme.json`.
- **Cross-project review:** read both projects' documentation listed above,
  plus `REFERENCE.md`, before proposing findings.

Follow the standalone-theme brief's production approval, backup, preservation,
and evidence-labeling rules for any theme-related work.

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
