---
title: "Release Notes Generation"
workflow: "release-notes-generation"
owner: "TJ Maher"
last_reviewed: "2026-07-06"
execution_mode: augmented
autonomy_level: guided
notion_workflow_url: ""
---

# Standard Operating Procedure
Generates a plain-language internal/external note and a documentation-impact read for every ticket in a Jira release, then publishes a Confluence release entry and a website markdown file once TJ has reviewed the draft.

---

## Execution Pattern
**Augmented + Guided** — The `release-notes-generation` skill orchestrates two worker skills, `ticket-note-generator` and `doc-impact-gauge`, across every ticket in a release. TJ supplies the release URL and date and reviews the compiled draft; the skill handles ticket fetching, note drafting, documentation gauging, and final publishing once approved.

---

## How to Start

Invoke it by pasting a Jira release page URL and a release date in Cowork chat, e.g.:

```
Generate release notes for https://glance.atlassian.net/projects/WEB/versions/{id}/tab/release-report-all-issues, releasing 2026-07-10
```

Have these ready before starting:

- [ ] Jira release page URL
- [ ] Release date
- [ ] Atlassian MCP connected (Jira + Confluence read access)

---

## Your Role at Each Checkpoint

The skill manages ticket fetching, note drafting, and doc-impact gauging on its own. You make decisions at 2 checkpoints:

| Checkpoint | What you do |
|------------|-------------|
| **Draft review** | Approve or edit each ticket's note, internal/external classification, and documentation-impact flag before it's finalized |
| **Publish approval** | Confirm the reviewed draft before the skill writes the Confluence page and generates the website markdown file |

---

## Outputs

| Output | Destination | Format |
|--------|-------------|--------|
| Release entry | Confluence release space | Confluence page |
| Release notes | Website content repo | Markdown file |

---

## When to Skip the Skill

Run the worker skills directly when you only need one piece:

| Need | Skill |
|------|-------|
| Test note wording/classification on a single ticket | `ticket-note-generator` |
| Check documentation impact for one ticket, or a whole release, without generating notes | `doc-impact-gauge` |

---

## Related

- **Skills**: [`release-notes-generation`](../glance-skills-backup/release-notes-generation/SKILL.md), [`ticket-note-generator`](../glance-skills-backup/ticket-note-generator/SKILL.md), [`doc-impact-gauge`](../glance-skills-backup/doc-impact-gauge/SKILL.md)
- **Manifest**: [`workflow.yaml`](../release-notes-generation/workflow.yaml)
- **Upstream/Downstream**: none — standalone workflow
