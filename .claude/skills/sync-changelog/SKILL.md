---
name: sync-changelog
description: Mirror the Quackback changelog into the static docs page studio-docs/changelog.md.
disable-model-invocation: true
---

# Sync the Studio changelog

`docs/studio-docs/changelog.md` is a **mirror** of the published Studio announcements in Quackback at `https://support.digitalgravy.co`. Quackback is the source of truth: anything added, edited or removed there is added, edited or removed on the page.

## Steps

1. **Fetch** all published Studio announcements and their full Markdown bodies through authenticated Quackback MCP. If MCP is unavailable or unauthenticated, use Bearer-authenticated `GET https://support.digitalgravy.co/api/v1/changelog?published=true&limit=100`, following every pagination cursor. The fallback key is **Quackback Changelog Reader API Key** in Proton Pass's **Studio** vault (`pass-cli`). Retrieve and consume it in the same shell command without exposing it in output, command arguments or files; clear temporary variables afterward. If Proton Pass is logged out, ask the user to authenticate. If any request fails, stop and report it, leaving the page as it was. If public Studio eligibility is unclear, ask before copying entries: REST does not expose audience rules or product labels.
2. **Rewrite** every date section of `changelog.md` from the fetched data, in the format below. Leave the front matter and intro untouched. Done when every selected entry appears exactly once and the page has no entry the source lacks.
3. **Build.** From `docs/`, run `CI=1 npm run build`. It must finish with `[SUCCESS]`. On an MDX error, fix the escaping and build again.
4. **Report** the entries added, changed and removed (by date and title), or "No changes". Leave the changes uncommitted for the user to review.

## Format

Dates go newest first, using `displayDate ?? publishedAt` in UTC. Within a date, sort by that timestamp descending, then ID descending.

```md
## October 21, 2026 {#2026-10-21}

- **Redirects per route**

  Send a route's visitors to another address.

- **Steady search preview**

  The search preview no longer jumps around.
```

- **Date heading:** English month name, day without a leading zero, four-digit year, followed by the `{#YYYY-MM-DD}` id.
- **Type badge:** omit it; Quackback REST does not expose New/Improved/Fixed classifications.
- **Spacing:** keep a blank line between items, and indent the full Markdown body by two spaces under the title line, preserving links, images and code.
- **No body:** the item is just the title line.

## Escaping

Docusaurus compiles `.md` as MDX. Outside code spans and code blocks, write `{` as `\{`, `}` as `\}` and `<` as `\<` in any text copied from Quackback, raw HTML included. Leave code verbatim.
