---
name: z-notion-knowledge-publish
description: Create, move, or materially update verified knowledge records in Notion using the live schema and approved implementation profile.
---

# Notion Knowledge Publish

Use before creating, moving, or materially updating a governed knowledge record in Notion.

## Publish Safely

- Fetch the target database or data source and use its live schema, templates, property names, option values, and relations.
- Search before creating and fetch plausible matches before deciding they are duplicates.
- Preserve original source bodies when preservation is required; create a derivative for a synthesis or rewrite.
- Treat provider and local-memory recall as supporting context. Verify important claims and preserve useful provenance before publication.
- Do not paste raw provider dumps, full memory files, or chat transcripts into a governed knowledge record. Publish a sanitized synthesis and link the authoritative source when available.
- Use the approved title, identifier, required fields, sensitivity, ownership, status, source, and confidence rules from the implementation profile.
- Limit concurrent mutations that touch the same database or related record package.
- After a timeout, fetch live state before retrying.
- Fetch every changed page and verify its parent, title, type, required properties, identifier, content, and relevant links.
- Do not report completion while required fields are blank or the final parent is wrong.
- When the calling workflow requires memory continuity, return the verified Notion URL so it can store a compact pointer through the active provider's approved procedure.

Notion is an operational publishing surface. The technical definition of this skill remains in its matching GitHub repository.
