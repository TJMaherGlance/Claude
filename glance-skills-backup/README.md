# Glance Cowork Skills

Custom skills built for Glance's Jira/Confluence release workflow. Each is a self-contained folder with a `SKILL.md` (and any supporting reference files) that Cowork loads to gain the described capability.

## Skills

### `release-notes-generation` (orchestrator)
Given a Jira release page URL and a release date, fetches all tickets in the release, generates a one-sentence internal/external note for each (via `ticket-note-generator`), gauges each ticket's documentation-update likelihood (via `doc-impact-gauge`), presents a draft for human review, and on approval produces a formatted Confluence release entry plus a website markdown file.

**Triggers:** "generate release notes", "run release notes", "new release notes for", or pasting a Jira release URL.

**Requires:** Atlassian MCP (Jira + Confluence read access). Claude in Chrome optional (Rovo AI summaries).

### `ticket-note-generator` (worker, paired with release-notes-generation)
Given a single ticket's title, issue type, and Release Notes section/description, produces a one-sentence plain-language release note with an Internal/External classification, or flags the ticket as ambiguous.

**Triggers:** used internally by `release-notes-generation`; can also be invoked standalone to test classification on one ticket.

**Requires:** nothing external — ticket data is passed in directly.

### `doc-impact-gauge`
Assesses whether a Jira release ticket is likely to require a new or updated page on the Glance docs site (glancedocs.pages.dev). Given the ticket's title, issue type, Release Notes/description, and its "Documentation Required?" field, assigns a Low/Medium/High likelihood, a one-line reason, and — when found — the specific existing doc page affected.

**Triggers:** runs automatically inside `release-notes-generation`'s ticket pass; standalone triggers include "documentation gauge", "doc impact", "does this need docs", "review this release for documentation needs".

**Requires:** Atlassian MCP for live tickets (or pasted ticket data). Uses `web_fetch` against `glancedocs.pages.dev/llms.txt` for doc-page matching, with a bundled reference snapshot (`references/doc-site-map.md`) as fallback.

## Notes

- All three are designed for Cowork (Claude Code mode).
- `release-notes-generation` calls the other two as sub-steps — treat the three as a set.
- No credentials or secrets are embedded in these files; Jira/Confluence access comes from the connected Atlassian MCP at runtime.
