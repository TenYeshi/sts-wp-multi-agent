# Local WordPress Development

This workspace supports development for **STS Kollegal School**, served at
[`http://localhost/school`](http://localhost/school).

## Local environment

- WordPress folder: `C:\xampp\htdocs\school`
- Content workspace: `C:\xampp\htdocs\school\wp-content`
- PHP CLI: `C:\xampp\php\php.exe`
- Run PHP syntax checks with `C:\xampp\php\php.exe -l <file.php>`.

## Plugin and theme workspace roots

- Expected/configured plugin workspace: `plugins/sts-school-manager-3.5.1/` —
  listed in `sts-school.code-workspace` but absent locally. The installed
  **STS School Manager** copy is at `plugins/sts-school-manager/`; its README
  and bootstrap identify version 3.5.1.
- Theme: `themes/sts-kollegal/` — **STS Kollegal**, documented as version
  1.2.2 in the theme header and module version constant (`style.css` and
  `functions.php`).

The [sts-school.code-workspace](./sts-school.code-workspace) lists the
intended folders alongside the orchestrator root (`.`). The theme and an
installed plugin copy exist locally, but the configured plugin path differs
from the installed folder. The actual Git repository is this `wp-content`
root; the theme and plugin remain ignored and have no nested `.git`
repositories. The local history does not contain commit `b7ec1ad`. Agent
instructions are indexed in `.github/agents/`; the only root skill folders
currently present are `.agents/skills/graphify/` and
`.agents/skills/ponytail/`.

Agent instructions are in `.github/agents/`. The orchestrator repository
allowlist includes this workspace file, documentation, and `.github/**`;
`plugins/*`, `themes/*`, uploads, and other local content remain ignored.

Follow `AGENTS.md` for coding rules and `REFERENCE.md` for paths and commands.

## STS Kollegal theme verification

The theme currently declares version 1.2.2. Its presentation uses the
indigo/saffron glass tokens with local font and SVG icon assets:

- Indigo/saffron palette and glass surfaces are defined by shared CSS custom
  properties, including `--sts-indigo`, `--sts-gold`, `--sts-gold-light`,
  `--sts-glass-bg`, `--sts-glass-bg-elevated`, `--sts-glass-border`,
  `--sts-glass-shadow`, and `--sts-glass-blur`.
- Glass-backed navigation, cards, and notices use solid color fallbacks and
  `@supports not` / forced-colors rules where blur or browser rendering is
  unavailable.
- Local assets use Inter for body/UI text, Poppins for headings, and
  Jomolhari for Tibetan text. Open Sans is also bundled as a Tibetan-stack
  fallback. The local files are in `themes/sts-kollegal/assets/fonts/`; license
  texts for Inter, Jomolhari, Open Sans, and Poppins are bundled beside them.
  `assets/icons/sprite.svg` supplies the local icon sprite.
- Noto Sans Tibetan is **not bundled** because no supported/licensed webfont
  endpoint was confirmed. Jomolhari is bundled locally, and Noto Sans Tibetan
  remains a system/font-stack fallback after Jomolhari, followed by the
  configured Tibetan and sans-serif fallbacks.
- The modular theme architecture includes setup, enqueue, customizer,
  template-function, and widget modules in `inc/`, root WordPress templates,
  reusable template parts, local CSS/JS assets, print styles, reduced-motion
  handling, forced-colors handling, and no-backdrop-fallback handling.

Exact local QA evidence recorded for the theme:

- Agents linted all 19 theme PHP files.
- The local homepage was tested at 1440x900, 390x844, and 320x740.
- The document and academic grids had no horizontal overflow.
- The performance observer measured CLS 0 on the homepage.
- QA reported no visible PHP warning markers and no local response failures,
  404s, or JS/console errors.
- A complete WCAG AA contrast audit was **not** performed; this evidence does
  not claim full WCAG AA contrast validation.

The complete site-wide zero-CDN/offline acceptance is not met. An external
Google Fonts `@import` for Inter remains in the installed school-manager
stylesheet `plugins/sts-school-manager/public/css/sts-public.min.css` and may
also survive in generated LiteSpeed CSS. The `@import` was not changed because
plugin and generated/cache files are outside this documentation-only scope.
Removing it requires separate scope authorization.
