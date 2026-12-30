---
name: conversation-notes
description: Compact an AI conversation into one organized Markdown note, then save or deliver it to Obsidian, Notion, or another note-taking destination. Use when the user asks to summarize, compact, hand off, archive, export, or back up a conversation; mentions Obsidian or Notion; or wants a reusable conversation-memory artifact.
---

# Conversation Notes

Turn the current conversation into a durable, provider-neutral Markdown note that a person or another AI can continue from without reading the original transcript.

The output is one complete Markdown file. Do not split it into multiple files unless the user explicitly requests that.

## Workflow

1. Determine the scope.
   - Default to the entire current conversation.
   - If the user specifies a topic, date range, task, or next-session goal, include only relevant context.
   - If a transcript was supplied, treat it as the conversation source instead.
2. Determine the destination before writing.
   - Prefer a destination already configured by the user.
   - For Obsidian, save to the user-selected vault folder when filesystem access is available.
   - For Notion, create or update the user-selected page/database when an authorized Notion tool is available.
   - For any other app, use its available file, connector, or import capability.
   - If no destination or tool is available, deliver the complete Markdown in the response or as a downloadable file and clearly say that no external backup was performed.
3. Build the note from verified conversation content.
   - Preserve decisions, outcomes, current state, constraints, and next actions.
   - Deduplicate repeated explanations.
   - Reference existing files, URLs, commits, pull requests, issues, and other artifacts instead of copying their contents.
   - Separate confirmed facts from assumptions, proposals, and user preferences.
   - Mark volatile state as requiring re-checking before action.
   - Do not invent missing context or turn suggestions into completed work.
4. Redact before saving or exporting.
   - Remove credentials, tokens, private keys, API keys, passwords, payment details, and sensitive personal data not needed for continuity.
   - Replace sensitive values with labels such as `[REDACTED]`.
   - Respect any content the user says not to save or share.
   - Do not upload the note to a third-party service without clear destination intent and the user's authorization.
5. Validate the result.
   - Confirm the note follows the required structure below.
   - Confirm every file, issue, URL, command, and result is present only if it was verified in the conversation.
   - Confirm the note can stand alone without the chat history.
   - Never claim that a file, Obsidian vault, Notion page, or other backup was saved unless the destination operation succeeded.
6. Report the destination.
   - Return the saved path or note URL when available.
   - Include a short success or failure statement.
   - If backup failed, preserve the generated note and give the user an explicit manual-save option.

## Required note structure

Use this structure and remove sections that have no verified content, except `Summary`, `Current state`, and `Next actions`, which must always remain.

```markdown
---
title: "<concise conversation title>"
created: "<ISO 8601 timestamp>"
updated: "<ISO 8601 timestamp>"
source:
  chatbot: "<provider or client>"
  model: "<model name when known>"
  conversation: "<conversation or session ID when available>"
tags:
  - conversation
  - <topic>
status: "<active|paused|completed>"
sensitive-data-reviewed: true
---

# <Concise conversation title>

## Summary

<A short, factual overview of the conversation and intended outcome.>

## Goals and acceptance criteria

- <What the user wanted.>
- <What would demonstrate completion.>

## Decisions

- **<Decision>** — <Reason and relevant constraints.>

## Confirmed outcomes

- <Completed work, verified result, or agreed fact.>

## Current state

### Working state

- <Repository, branch, deployment, or document state when relevant.>
- <Timestamp-sensitive facts that a future session must re-check.>

### Constraints and invariants

- <Rules that must not be violated.>

## Work performed

### Changes

- <Changed behavior and why.>
- <Files or artifacts changed, linked by path or URL.>

### Verification

- <Commands or checks run and their results.>

## Artifacts and references

- [<Artifact or file name>](<path-or-url>) — <Why it matters.>

## Open questions and risks

- <Unresolved question, uncertainty, blocker, or risk.>

## Assumptions

- <Assumption> — <Evidence and what would invalidate it.>

## Next actions

1. <Most important verified next action.>
2. <Following action.>

## Continuation prompt

> Resume from this note. First re-check timestamp-sensitive state and repository status, then continue with the highest-priority next action without repeating completed work.

## Preservation rules

- Facts reflect the conversation at `updated`; volatile state may have changed.
- Existing artifacts are referenced rather than duplicated.
- Sensitive data was reviewed before export.
```

## Obsidian adapter

When an Obsidian vault path is supplied:

1. Use a filename with the form `YYYY-MM-DD-conversation-slug.md`.
2. Keep paths relative to the vault root in note links.
3. Preserve the generated YAML frontmatter and use ordinary UTF-8 Markdown.
4. Reuse and update an existing note only when the user identifies the note to update; otherwise create a new note.
5. Do not create folders outside the selected vault.

If a vault path is not supplied, ask for it or return the complete note for manual save.

## Notion adapter

When an authorized Notion connector is available:

1. Use the user-selected destination page or database.
2. Create a new page unless the user identifies an existing page to update.
3. Use the note title for the page title.
4. Preserve the section hierarchy and convert Markdown to the connector's supported block format.
5. Retain the final output as one downloadable Markdown file when possible.
6. Return the created or updated page URL.

If no authorized connector is available, do not imply that Notion was backed up. Return the Markdown and state that the user must import or paste it.

## Other providers and apps

For chat clients or note apps without a direct connector:

- Use the same Markdown schema unchanged.
- Offer copy, download, clipboard, email, or file handoff only through capabilities the current client actually supports.
- Do not invent provider URLs, APIs, or prefill behavior.
- If the conversation began in another AI client, accept an exported transcript or pasted conversation as the source; do not claim direct access to that client's hidden session.

## Quality bar

A successful note:

- Is one self-contained Markdown document.
- Fits a fresh AI context without requiring the original chat.
- Distinguishes verified outcomes from proposals and assumptions.
- Omits secrets and unnecessary personal data.
- Preserves unresolved work and actionable next steps.
- References durable artifacts instead of duplicating them.
- Reports external backup status truthfully.
