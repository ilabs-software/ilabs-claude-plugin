# Changelog

Versions are the `version` in `plugins/academy/.claude-plugin/plugin.json`; each release is tagged `academy--v<version>` (`claude plugin tag plugins/academy`).

- **patch** (0.2.x): skill wording and fixes
- **minor** (0.x.0): settings or the way Claude connects change; reinstall or reconfigure may be needed
- **1.0.0**: handed to admins as stable

## 0.2.1

- Docs: in `/mcp` the server is listed as `plugin:academy:ilabs` (Claude Code's name for a plugin's server), not `ilabs`.

## 0.2.0

- Sign in with OAuth: `/mcp` → `ilabs` → Authenticate, then Allow on iLabs Academy. No token to copy.
- Removed the `mcp_token` setting; `app_url` (production or local) is the only one left.
- Needs iLabs Academy with OAuth (app release of 2026-11-30 or later).

## 0.1.0

- First version: the `ilabs` MCP server (token in the plugin's settings) and the skills `publish-artifact` and `port-artifact`.
