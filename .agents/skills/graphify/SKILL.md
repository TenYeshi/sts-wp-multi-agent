---
name: graphify
description: Build or query local knowledge graphs for STS schemas, architecture, workflows, and project concepts.
---

# Graphify for local STS project work

Use when the user asks to map or query relationships among local project files, such as database schemas, plugin/theme architecture, workflows, or concept notes.

## Workflow

- Limit inputs to explicitly relevant local files under `C:\xampp\htdocs\school`, especially `wp-content`, `plugins/sts-school-manager-3.5.1`, and `themes/sts-kollegal`.
- If a local `graphify-out/graph.json` already exists, query it first for architecture questions. Cite the local source paths supporting each finding and distinguish extracted facts from inferences.
- When the user asks to build or refresh a graph, use an already installed Graphify command and keep every output under the local project. Exclude secrets, credentials, generated uploads, `.git`, vendor packages, and unrelated data.
- Do not install or download Graphify dependencies automatically. If the local tool is unavailable, explain that and offer a manual Mermaid or Markdown map from the inspected files.
- Prefer a compact Mermaid diagram or concept map when it answers the request. Keep schema names, file paths, and direction of relationships faithful to local evidence.

## Environment & target rule (mandatory)

- Operate only on local XAMPP files in `C:\xampp\htdocs\school` and `C:\xampp\htdocs\school\wp-content`; if an HTTP check is requested, use `http://localhost/school` only.
- Never access or request `https://stskollegal.org`.
- Do not fetch remote repositories, URLs, or hosted graph databases as part of local graph work.
