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
  documented as **STS School Manager**, version 3.5.1. The workspace path is
  listed in `sts-school.code-workspace`, but the plugin directory is currently
  absent locally; its contents and version cannot be verified here.
- Theme: `themes/sts-kollegal/` — **STS Kollegal**, documented as version
  1.0.0 in the theme header (`style.css`).

The [sts-school.code-workspace](./sts-school.code-workspace) lists these
intended folders alongside the orchestrator root (`.`). The theme folder
exists; the plugin folder does not currently exist locally. The actual Git
repository is this `wp-content` root; the theme is ignored and neither it nor
the absent plugin has a nested `.git` repository. The local history does not
contain commit `b7ec1ad`. Agent instructions are indexed in `.github/agents/`;
the only root skill folders currently present are `.agents/skills/graphify/`
and `.agents/skills/ponytail/`.

Agent instructions are in `.github/agents/`. The orchestrator repository
allowlist includes this workspace file, documentation, and `.github/**`;
`plugins/*`, `themes/*`, uploads, and other local content remain ignored.

Follow `AGENTS.md` for coding rules and `REFERENCE.md` for paths and commands.
