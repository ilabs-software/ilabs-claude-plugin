---
name: ilabs-publish-artifact
description: Publish into iLabs Academy through the `ilabs` MCP server. Turn a Claude artifact (HTML), a document or an idea into a Journey of Artifacts with Context files and Assignments. Use for "publish this artifact", "make a Journey from this", "add an Assignment or Context to an Artifact".
---

# Publish to iLabs Academy

`get_authoring_guide` holds every rule for HTML, Context, Assignments, gates and limits. This skill is the route through it; on any conflict the guide wins. Vocabulary is in `GLOSSARY.md` (Journey, Artifact, Content, Context, Assignment, Gate). An artifact that already exists with its own links and hand-in instructions goes through `ilabs-port-artifact`.

## 1. Connect

Done when `get_authoring_guide` answers.

The `ilabs` server comes with this plugin. Its tools are missing or answer 401? Give the admin these steps and stop until it answers:

1. Admin → Settings → Connect Claude → generate a token (shown once).
2. In a terminal: `claude plugin configure ilabs@ilabs`, set `mcp_token` to that token (and `app_url` to `http://localhost:3000` when working on the app locally; production is the default), then start a new session.

The token goes into the plugin's settings only, never into the chat. An `ilabs` server the admin once added by hand with `claude mcp add` duplicates the plugin's; `claude mcp remove ilabs` removes it.

## 2. Read the guide

Done when you can state the size limits and name the tools that need an explicit request, without looking.

## 3. Look before creating

Call `list_journeys`, then `get_journey` for any candidate. Done when you know whether this extends an existing Journey or starts a new one.

## 4. Plan the split

Several Artifacts: show the admin one line per Artifact (title, what the HTML is, what goes in Context, which Assignments) and wait for a yes. A single Artifact needs no plan.

## 5. Prepare the HTML

Done when the page is one self-contained file under the limit, every `data-file` names a Context file you will send, and every `data-assignment` names an Assignment key you will send.

- A Claude artifact: save it as a file, inline its CSS and JS, then run it through that check.
- An existing Artifact: fetch it with `get_artifact_content`, edit, send it back as a new version.

## 6. Create as a draft

`create_journey`, then `create_artifact` per Artifact with `html`, `context_files` and `assignments`. Done when every call succeeded and `warnings` is empty or each warning is fixed or explained to the admin.

HTML that sits in a local file, or that carries large inline images, goes as a file instead of `html`: create the Artifact without it, call `request_html_upload`, `curl -X PUT -H "Content-Type: text/html; charset=utf-8" --data-binary @<file> "<upload_url>"`, then `update_artifact` with `html_upload_path`.

## 7. Verify

Call `get_journey`. Then give the admin the `preview_url` from the last `create_artifact` or `update_artifact` result and ask what the preview shows. Done when the page renders, the Assignment list matches what you sent, and every Context file's `size_bytes` equals the size you sent.

## 8. Report

List what exists (ids), what was not done (not published, no teams enrolled, no mentor), and the next steps the admin can ask for.

`publish_journey`, `unpublish_journey`, `enroll_team`, `unenroll_team`, `assign_mentor`, `remove_mentor` and `remove_context_file` run only when the admin asked for exactly that in this conversation, with their words in `admin_request`. Everything else stays a draft.

## Gotchas

- The page runs sandboxed: no cookies, no storage that persists, no calls to the platform. It reaches the platform only through `data-ila` attributes.
- Assignment `instructions` render as simple Markdown: blank-line paragraphs, `-` and `1.` lists, `**bold**`, `` `code` ``, `[links](https://…)`. HTML in them is reduced to its words.
- A skill goes into Context as `kind: "skill"` with `skill_files`; the server zips it.
- No MCP tool deletes. To fix a mistake, send a new HTML version, or ask the admin to remove it in the admin UI.
- Size limits: 2 MB as inline `html`, 4 MB through `request_html_upload`, 4 MB by hand (Admin → Journey → Artifact → "Upload or replace HTML").
- A tool the guide names is missing from your tool list: the MCP client loaded the list before the server changed. Ask the user to reconnect with `/mcp`.
