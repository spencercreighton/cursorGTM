# AGENTS.md

## Cursor Cloud specific instructions

`cursorGTM` is the home repo for Cursor GTM automations. It is a
configuration/automations repository, **not** a traditional software project.

Key facts for future agents:

- On `main` the repo contains only `README.md` (plus this `AGENTS.md`). There is
  no application source code, no test suite, no linter config, and no build
  system.
- There is no dependency manifest (no `package.json`, `requirements.txt`,
  `pyproject.toml`, `go.mod`, etc.), so there is nothing to install. The startup
  update script is intentionally a no-op.
- There is nothing to build, lint, test, or run locally. Do not spend time
  looking for a dev server, test command, or build step — none exists.
- Automation config lives under `.cursor/` on feature branches (for example
  `.cursor/mcp.json` defines MCP server integrations such as Salesforce). These
  are consumed by the Cursor platform, not run as a local service.

If real application code, tests, or a dependency manifest are added later, update
this section and the startup update script accordingly (e.g. add the matching
install command guarded by a check that the manifest exists).
