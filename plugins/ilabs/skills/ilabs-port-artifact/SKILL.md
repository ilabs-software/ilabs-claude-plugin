---
name: ilabs-port-artifact
description: Port an existing Claude artifact into iLabs Academy. Rewire its download links, hand-in instructions and help links to the platform's actions, upload the files behind the links as Context, and create its Assignments. Use for "port this artifact", "move this artifact to the platform", "re-port after I edited it".
---

# Port an existing artifact

The artifact already exists and already works, with its own download links and its own way of handing work in. Porting changes only that wiring so it talks to the platform. The design, copy and interactions stay as they are.

Rules for HTML, Context, Assignments, gates and limits come from `get_authoring_guide`; it wins over this skill. Publishing something new: use `ilabs-publish-artifact`. Connect the `ilabs` MCP server as described there.

## 1. Get the HTML

Done when the complete HTML sits in a local file, the claude.ai frame runtime is gone from it, and you have read its size.

Try in this order, stop at the first that yields the full page:

1. A claude.ai artifact link: the `Artifact` tool with `action: "read"`. For the user's own artifact it returns the raw HTML. For anyone else's it returns a summary plus a line "raw HTML saved to <path>": that saved file is the full page, use it.
2. Another public URL: fetch it.
3. A file path the user gives.
4. Ask the user to download the artifact from Claude and give you the path.

A summary, a truncated page or a rendered screenshot are not the HTML; go to the next option.

A page read from claude.ai carries claude.ai's own runtime, injected when it was published: one script between `<!-- frame-runtime -->` and `<!-- /frame-runtime -->` in `<head>`. Remove that block, comments included. It is never part of the artifact.

## 2. Inventory the wiring

Done when every candidate has a row and the admin has confirmed the table.

The table: `#`, `Where` (slide or section by number and title, or "page head" / "script" / "CSS"), `Points at`, `Proposed action`. Look for:

- links to files: `.zip`, `.md`, `.pdf`, Drive/Dropbox links, `download` attributes, "all the files" links
- hand-in instructions: "email it to…", `mailto:`, forms, "send it", "submit"
- the same hand-in wording inside text the page hands out: prompts behind copy buttons, inline JSON or `TEXTS` objects
- help or question channels (a contact email, "ask in…")
- copy-to-clipboard buttons
- in-class forms and QR codes (usually kept as external links: they are live exercises, not hand-ins)
- `localStorage`, `sessionStorage`, cookies
- external scripts and fonts
- a way to open the page at a given place: read its script for `location.hash` (for example `#s5` opens slide 5). Note the scheme; step 7 links with it.

Ask the admin in the same message: gates between Assignments, whether copied prompts also become Context files, and any external font or script the guide and this skill disagree on.

## 3. Fetch the files behind the links

Done when each file is a local file with its exact bytes, or the admin has chosen "keep this link as it is".

Per link: download it directly; on a share page, request the direct-download form of the URL; on a login wall or an error, ask the user for the file. Context files stay under 1 MB each, 20 per Artifact.

## 4. Rewrite the wiring

Done when no inventory row is left unresolved and no old channel (`mailto:`, the old address, "email it") is left anywhere in the page or its prompts.

Make every edit as an exact replacement in a script that asserts each old string matched exactly once, then grep the result for the old channel.

- File link → `data-ila="download" data-file="<exact file name>"`; the same name goes into `context_files`. Keep the anchor's markup and classes.
- "All the files" link → `data-ila="download-all"`.
- Hand-in by email or form → `data-ila="open-assignment"` (add `data-assignment="<key>"` when the Artifact has several). Reword the sentence only where it names the old channel. New buttons reuse the page's own button classes.
- Question or contact channel → `data-ila="open-help"`. None in the page: add one near the hand-in.
- Copy-to-clipboard button → keep it; when the admin agreed, add a `data-ila="download"` link beside it to the same text as a Context `.md` file. Extract that file from the edited page, so the copied text and the file are byte-identical.
- Storage calls without `try`/`catch` → wrap them; the page runs sandboxed and storage can throw.
- Scripts, fonts, layout, copy: unchanged. A deck is a one-screen page in the guide's terms (`position: fixed`, `vh`, scrolling inside its slides): keep it in that shape and explain the vh lint warning instead of fixing it.

## 5. Build the Assignments

Done when each hand-in described in the artifact is an Assignment with a key, a title and Markdown `instructions` (outcome line, a `**Deliverable:**` line, a short "A good hand-in" list) that names the Context files by their exact names.

## 6. Send it

Done when the HTML is on the platform as a new version, every Context file's `size_bytes` in `get_journey` equals the local file's size, and `warnings` is empty or each one is fixed or explained.

1. A new Artifact: `create_artifact` with `context_files` and `assignments`, without `html`. An existing one: `update_artifact`.
2. The HTML goes as a file, never pasted: `request_html_upload`, then `curl -X PUT -H "Content-Type: text/html; charset=utf-8" --data-binary @<file> "<upload_url>"`, then `update_artifact` with `html_upload_path`. Keep `preview_url` and `content_url` from the result.
3. `get_journey`, and compare the Context sizes.

## 7. Report

Done when the admin has one table that lets them open every change, in the original and in the port, with one click.

```
Preview (buttons work here): <preview_url>

| # | Where | Change | Original | Ported |
|---|-------|--------|----------|--------|
| 5 | Slide 41, "Log it", card 3 | Email sentence → "Hand in the exit file" (m2-exit) | [s41](<original link>#s41) | [s41](<content_url>#s41) |
| 1 | Page head | Removed the claude.ai runtime | — | — |
```

- One row per inventory row, same numbers. Rows that are not on a slide get `—`.
- Original: the artifact link the user gave (keep its `?sk=…`), with the page's own anchor. Ported: `content_url` with the same anchor; it opens the page alone for a signed-in admin, so the `data-ila` buttons stay inert there and are tested in Preview.
- No anchor scheme in the page: name the place by slide number and title and leave the link cells to Preview.
- Links are `https://` or `http://` only. A `file://` link loses its `#anchor` when clicked from a terminal, and nothing local (a file server, Python) can be assumed on the admin's machine.

Then: what was not done (not published, no teams, no mentor), and that the original artifact stays untouched where it was.

## Gotchas

- The page is sandboxed: no cookies, no persistent storage, no calls to the platform; only `data-ila` reaches it.
- `ilabs` MCP calls fail to connect: the app behind `<app>/api/mcp` is down; locally that is `npm run dev` on port 3000.
- A tool named in the guide is missing from your tool list: the MCP client loaded the list before the server changed. Ask the user to reconnect with `/mcp`.
- Copy-to-clipboard buttons need clipboard permission on the frame; confirm they work in Preview and list any that do not.
