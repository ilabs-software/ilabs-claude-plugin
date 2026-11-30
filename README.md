# iLabs Academy plugin for Claude Code

One install gives Claude Code everything it needs to author iLabs Academy curriculum:

- the **`ilabs` MCP server** (create and update Journeys, Artifacts, Context and Assignments as drafts)
- the skill **`publish-artifact`**: turn a Claude artifact, a document or an idea into a Journey
- the skill **`port-artifact`**: move an existing claude.ai artifact onto the platform, rewiring only its downloads, hand-ins and help links

Everything stays a draft. Publishing, enrolling teams and assigning Mentors happen only when you ask for exactly that.

## Install

You need read access to this repository on GitHub.

```sh
claude plugin marketplace add ilabs-software/ilabs-claude-plugin
claude plugin install academy@ilabs
```

Claude Code asks for one setting when the plugin is enabled:

| Setting | What to enter |
|---|---|
| `app_url` | Leave the default (`https://new3.innovationlabsacademy.ro`) for production. Use `http://localhost:3000` when working on the app locally. |

Change it later with `claude plugin configure academy@ilabs`, then start a new session.

## Connect

No token to copy. The first time, in Claude Code: `/mcp` → `plugin:academy:ilabs` (under **Plugin MCPs**) → **Authenticate**. Claude Code names every server a plugin brings `plugin:<plugin>:<server>`, so this is the `ilabs` server of the `academy` plugin. Your browser opens iLabs Academy; sign in with your admin account and press **Allow**. Claude Code keeps the connection from then on. It shows up under Admin → Settings → Connect Claude as "Claude Code (connected)", where you can revoke it.

Production and local are separate connections: switching `app_url` means authenticating once more, with your account on that platform.

Added the `ilabs` server by hand before (`claude mcp add … ilabs …`)? Remove it with `claude mcp remove ilabs`, so Claude does not see the same tools twice.

## Use

Ask in plain words, or call a skill by name:

- "Port this artifact: https://claude.ai/artifact/…" or `/academy:port-artifact <link>`
- "Make a Journey from this document" or `/academy:publish-artifact`

## Update

```sh
claude plugin marketplace update ilabs
claude plugin update academy@ilabs
```

## Changing the skills

The skills live in `plugins/academy/skills/`. The rules they follow (HTML, Context, Assignments, limits) come from the server's `get_authoring_guide`, which ships with the app; change rules there, and workflow here. Bump `version` in `plugins/academy/.claude-plugin/plugin.json` with every change, so `claude plugin update` picks it up, add a line to `CHANGELOG.md`, and tag the release with `claude plugin tag plugins/academy`.
