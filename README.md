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
  1.0.0 in the theme header (`style.css`).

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
