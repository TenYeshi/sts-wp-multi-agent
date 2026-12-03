# Local Development Reference

## Environment & Target Rule

- Default all code analysis, Graphify mapping, database inspection, and HTTP
  checks strictly to the local XAMPP site and files:
  `C:\xampp\htdocs\school`, `C:\xampp\htdocs\school\wp-content`, and
  `http://localhost/school`. Keep Graphify inputs and outputs on local files.
- Never fetch, crawl, query, inspect, or modify the live production website
  `https://stskollegal.org` unless the user explicitly writes the exact phrase
  **"check live stskollegal.org"** in the prompt.

## Environment

| Item | Value |
| --- | --- |
| Local site | `http://localhost/school` |
| WordPress root | `C:\xampp\htdocs\school` |
| Workspace | `C:\xampp\htdocs\school\wp-content` |
| PHP executable | `C:\xampp\php\php.exe` |

Run a PHP syntax check:

```powershell
& 'C:\xampp\php\php.exe' -l 'C:\xampp\htdocs\school\wp-content\path\to\file.php'
```

## Existing plugins and themes

| Type | Existing folder | WordPress name | Version |
| --- | --- | --- | --- |
| Expected/configured plugin workspace (absent locally) | `plugins/sts-school-manager-3.5.1/` | STS School Manager (configured identity) | 3.5.1 (documented) |
| Installed plugin copy | `plugins/sts-school-manager/` | STS School Manager | 3.5.1 (README and bootstrap) |
| Theme | `themes/sts-kollegal/` | STS Kollegal | 1.2.2 (theme header/module) |

The theme and installed plugin copy exist locally. The configured
`plugins/sts-school-manager-3.5.1/` path is absent, while
`plugins/sts-school-manager/` contains a README, tracker, and PHP source; its
`docs/`, `sql/`, and `.agents/skills/` folders are absent. The workspace file
lists the intended path and does not establish that it exists. The theme
metadata and module constant declare version 1.2.2. The theme standalone
agent brief is absent.
The requested `assets/css/icons.css`,
`assets/fonts/fonts.css`, and `assets/icons/*.svg` theme assets are absent;
the theme enqueue module does not enqueue those paths. The actual Git
repository is the `wp-content` root; the theme is ignored and no nested
repositories exist for the theme or plugin. Commit `b7ec1ad` is unavailable in
the local history.

## Managed development paths

- Orchestrator: `.` (root folder)
- Plugin: `plugins/sts-school-manager-3.5.1/` (intended ownership:
  `plugin-engineer`; directory absent locally)
- Theme: `themes/sts-kollegal/` (owned by `theme-engineer`)
- Review: `wp-reviewer` audits security, escaping, and separation of concerns
  in the plugin and theme changes, then lints every modified PHP file.

## Coding requirements

- Use `ABSPATH` guards for directly accessible PHP files.
- Escape rendered output, including `esc_html()` for text and `esc_url()` for
  URLs; select the escaping function for the output context.
- Organize PHP into focused modules and omit trailing `?>` closing tags from
  PHP-only files.
- Validate and sanitize input; apply capability and nonce checks to privileged
  operations.

## STS School Manager plugin

**Evidence limitation:** The configured plugin directory
`plugins/sts-school-manager-3.5.1/` is absent, but the installed copy at
`plugins/sts-school-manager/` exists and identifies itself as version 3.5.1.
Its README, task tracker, and PHP source are locally available; `docs/`,
`sql/`, and the documented plugin skill catalog are not. This theme task did
not perform a plugin audit, so detailed architecture, security, database, and
roadmap claims below remain unverified against the available source.

### Source documentation

The installed copy provides these local entry documents:

- [Installed plugin README](./plugins/sts-school-manager/README.md)
- [Installed plugin task tracker](./plugins/sts-school-manager/Todo.md)

The configured `plugins/sts-school-manager-3.5.1/` path is absent. The
installed copy does not contain its documented `docs/` or `sql/` artifacts:
- `docs/DEVELOPER-GUIDE.md`
- `docs/USER-GUIDE.md`
- `docs/LIVE_SITE_AUDIT_REPORT.md`
- `sql/db-migration-v3.1.sql`
- `sql/db-indexes-production.sql`
- `composer.json`
- `package.json`

### Architecture and interfaces

The following architecture, shortcode, handler, build, and database
descriptions are retained from prior documentation and are not independently
validated against local plugin source.

The plugin is a modular WordPress application for enrollment, staff/class/
subject assignments, exams and CBSE grading, marks entry, result publishing,
report cards, and seating allocation. `sts-school-manager.php` loads shared
helpers and database setup first, followed by models, notifications, PDF and
exam-seating modules, then public result and teacher-portal modules. Admin
menus and views provide CRUD, CSV, exam, marks, results, and report-card
workflows. Teacher access is capability-checked and varies by class-teacher
versus subject-teacher assignments.

The documented bootstrap sequence is `functions-table-fix.php` →
`database.php` → dashboard-stat and CSV handlers → core functions and models
→ integrity helpers → notifications, PDF generator, v3.1 fixes, and exam
seating → public result shortcode and teacher-portal compatibility/redirect
modules. Admin modules register menus and dashboard, student, teacher, class,
exam, marks, results, report-card, and shortcode-manager views.

The developer guide documents these five shortcodes:

| Shortcode | Purpose |
| --- | --- |
| `[sts_login_gate]` | Role-aware staff/student portal and teacher registration |
| `[sts_login_form]` | Staff login form |
| `[sts_teacher_portal]` | Teacher dashboard and marks-entry portal |
| `[sts_display_results]` | Public student results lookup |
| `[sts_shortcuts]` | Teacher navigation shortcuts |

The plugin's responsibilities separate into WordPress-facing shortcode and
AJAX/admin-post handlers, reusable database helpers in `includes/models.php`,
and presentation in `admin/views/` and `public/`. Admin views call model
helpers rather than querying `$wpdb` directly. Result publication state is
controlled through the results admin view and publication helpers; public
lookup is rendered by `[sts_display_results]` only for published results.
The documented parent-alert dispatch path is the privileged
`sts_manual_send_notifications` AJAX action into the notification module.
The root task tracker records WhatsApp/SMS provider work and its consent,
template, destination, and secret-handling follow-ups; it says the follow-up
fixes passed reviewer verification, while live provider delivery has not been
attempted.

Historical documentation states that no `register_rest_route()` declarations
were found in plugin PHP files; this was not rechecked against local source.
That documentation describes WordPress `admin-post.php` and AJAX action
handlers instead. Documented `admin-post.php` actions are
`sts_export_students_csv`, `sts_download_demo_student_csv`,
`sts_download_demo_teacher_csv`, `sts_download_single_pdf`,
`sts_download_class_pdf`, and `sts_clean_orphans`. Documented AJAX actions are
`sts_teacher_marks_entry`, `sts_teacher_roster`, `sts_teacher_exam_mgmt`,
`sts_teacher_exam_schemes`, `sts_teacher_profile`, `sts_export_settings`,
`sts_manual_send_notifications`, and `sts_toggle_result_publication`.

Build entry points are `./build.sh`, `./build.sh --versioned`, `npm run build`,
`npm run build:versioned`, `npm run build:zip`, and `npm run clean`. The
Composer manifest requires PHP `>=7.4`; the primary build uses `git archive`
and validates that development-only files are excluded.

### Database tables

The plugin uses the active WordPress table prefix followed by `sts_` (the
documentation uses `wp_` in examples; replace it if the site prefix differs).

| Table suffix | Purpose |
| --- | --- |
| `sts_classes` | Classes and class-teacher assignment |
| `sts_subjects` | Subjects associated with classes |
| `sts_students` | Student roster, academic year, contact and photo details |
| `sts_teachers` | Teacher-to-WordPress-user mapping and approval status |
| `sts_teacher_assignments` | Teacher/class/subject/year assignments |
| `sts_class_subject_exams` | Exam components, marks limits, weightage, publication |
| `sts_marks` | Student scores by class, subject, exam, and academic year |

The v3.1 migration adds academic-year fields, a student class/roll index, and
teacher approval status. The production index script targets the same seven
tables. Review both SQL files before running them against a database.

### Open plugin tasks

The root [Todo.md](./Todo.md) retains the documented v3.6.0 roadmap as
historical tracking. A local tracker exists at
`plugins/sts-school-manager/Todo.md`; the configured suffixed plugin path is
absent. The root and installed trackers have not been compared for
synchronization in this theme task.

## STS Kollegal standalone theme

### Source documentation

- [Theme README](./themes/sts-kollegal/README.md)
- Standalone theme agent brief:
  `themes/sts-kollegal/STS-Kollegal-Standalone-Theme-Agent-Brief.md`
  (absent locally; its contents cannot be checked).
- [Theme header and metadata](./themes/sts-kollegal/style.css)
- [Block editor settings and palette](./themes/sts-kollegal/theme.json)

The theme is a standalone institutional presentation layer. Its `functions.php`
loads setup, enqueue, widget, template-function, and customizer modules from
`inc/`. Keep school-management business logic in the plugin.

### Design tokens and template hierarchy

The active palette uses indigo `#1d4ed8`, deep slate `#1e293b` / `#0f172a`,
saffron/marigold `#d97706` / `#f59e0b`, soft saffron `#fef3c7`, heritage red
`#991b1b`, soft background `#f8fafc`, and white `#FFFFFF`. Legacy `maroon`
and `gold` names remain compatibility aliases in the current theme. Shared
glass tokens include `--sts-glass-bg: rgba(255,255,255,.74)`,
`--sts-glass-bg-elevated: rgba(255,255,255,.88)`,
`--sts-glass-border: rgba(255,255,255,.58)`,
`--sts-glass-shadow: 0 12px 32px -6px rgba(15,23,42,.08)`, and
`--sts-glass-blur: blur(14px) saturate(160%)`. Solid surfaces and
`@supports not` rules provide no-backdrop fallbacks. Typography uses local
Inter for body/UI, Poppins for headings, and local Jomolhari for Tibetan;
the Tibetan stack is
`'Jomolhari', 'Noto Sans Tibetan', 'Tibetan System Fallback', 'Microsoft Himalaya', 'Open Sans', sans-serif`.
Noto Sans Tibetan is **not bundled** because no supported/licensed webfont
endpoint was confirmed; Jomolhari is the local Tibetan face and Noto remains a
system fallback.
`theme.json` sets a 1200px content width and 1440px wide width. CSS also defines
6/10/16px radius tokens, a pill radius, and small/medium/large shadows.

The current theme root provides `index.php`, `page.php`, `single.php`,
`archive.php`, `search.php`, `404.php`, `header.php`, and `footer.php`, with
`content`, `content-page`, `content-single`, and `content-none` template parts.
It does not currently provide `front-page.php` or `home.php`; rely on the
standard WordPress template hierarchy and preserve Elementor's `the_content()`
rendering. The theme README's example tree shows an `sts-kollegal/` wrapper;
the installable theme files are at the root of the local theme folder.

### Elementor integration and theme rules

`sts_is_elementor_page( $post_id = null )` uses `get_the_ID()` when no ID is
passed and returns the boolean value of the `_elementor_edit_mode` post meta.
The page template passes the current post ID. Preserve Elementor content and
layouts. The `[sts_teacher_portal]` and `[sts_login_gate]` integrations are
historically documented plugin interfaces and are unverified against this
checkout because the plugin is absent.

The following safeguards are retained historical documentation, not a
verified quotation of the absent standalone-theme brief: evidence-first,
read-only discovery; local/staging development; explicit user approval before
production changes;
verified backup and rollback before any approved production deployment; and
preservation of content, IDs, URLs, media, forms, and existing themes. Do not
delete or regenerate images, move plugin business logic into the theme, or
remove the old parent theme without separate approval. Maintain a change log,
label evidence honestly, and test accessibility, responsive behavior,
Elementor, and plugin integrations.

## Git tracking

`wp-content/.gitignore` is allowlist-based. Only the workspace documentation,
`.github/**`, and `sts-school.code-workspace` are intended for tracking.
`plugins/*`, `themes/*`, uploads, and other generated or local files remain
ignored by the orchestrator repository.

## Specialist agent responsibilities

The 14 current agent profiles are stored in `.github/agents/`:

| Agent | Responsibility |
| --- | --- |
| `orchestrator` | Plans cross-project work and routes bounded tasks to specialists. |
| `plugin-engineer` | Implements plugin changes only in `plugins/sts-school-manager-3.5.1/`. |
| `theme-engineer` | Implements theme changes only in `themes/sts-kollegal/`. |
| `db-migration-engineer` | Handles plugin schema, migrations, and prepared `$wpdb` queries. |
| `wp-reviewer` | Read-only security, escaping, separation-of-concerns, and PHP lint review. |
| `issue-scanner` | Read-only broad diagnostics with actionable findings. |
| `qa-verification-agent` | Read-only local XAMPP checks, PHP lint, logs, and endpoints. |
| `step-fixer` | Reproduces and fixes reported issues one at a time. |
| `dedup-slimmer` | Reduces duplicate files and repeated logic after checking references. |
| `structure-keeper` | Reviews file naming, placement, and references before moves. |
| `docs-sync-agent` | Keeps project docs and trackers aligned without editing application source. |
| `concept-keeper` | Maintains project concepts, terminology, and reusable skill guidance. |
| `context-hub` | Correlates errors, files, skills, and specialist handoffs. |
| `skill-triage` | Assesses skill usefulness and identifies or makes targeted guidance fixes. |

There is currently no `codebase-architect.agent.md` profile in `.github/agents/`.
The orchestrator provides the documented architecture-planning role unless a
separate codebase-architect profile is added.

## Root skill inventory

The only skill folders currently present at the workspace root are
`.agents/skills/graphify/` and `.agents/skills/ponytail/`. Read the relevant
`SKILL.md` before applying a skill. The plugin directory (and its documented
`.agents/skills/` catalog) is absent locally, so plugin skill availability and
previously documented plugin skill lists are unverified and must not be
treated as installed resources. No root `.github/skills/` directory is
present.

| Skill | Current location |
| --- | --- |
| Graphify | `.agents/skills/graphify/` |
| Ponytail | `.agents/skills/ponytail/` |

Both available root skills remain subject to the local XAMPP boundary and the
production-site restriction above.

All code and HTTP work remains scoped to local XAMPP paths and
`http://localhost/school`. The exact phrase `check live stskollegal.org` is the
only documented exception to the production-site prohibition; absent that
phrase, no request may be made to `https://stskollegal.org`. This prevents
accidental production reads or writes during development and verification.
