---
name: z-notion-knowledge-publish
description: Create, move, or materially update verified knowledge records in Notion when a governed record is authorized and its live schema must be verified.
---

# Notion Knowledge Publish

Use before creating, moving, or materially updating a governed knowledge record in Notion.

For ZedBiz Core Content Database work, read `references/canonical-content-master-databases.md`, `references/core-master-database-routing.md`, and `references/core-operating-properties.md` before writing.

## Publish Safely

- Fetch the target database or data source and use its live schema, templates, property names, option values, and relations.
- For ZedBiz Core Content Database writes, use only the canonical data-source IDs in `references/canonical-content-master-databases.md`. A matching name is not proof of identity.
- Reject any destination whose title or ancestor path contains `bu-`, `backup`, or `Backup-Temp`, or whose ancestor path includes the known backup parent. Never fall back to a similarly named database.
- For ZedBiz Core Content Database work, search only the approved canonical Z-Knowledge data sources. Fetch plausible matches and confirm the same subject and purpose; a similar title alone is not proof.
- Preserve original source bodies when preservation is required; create a derivative for a synthesis or rewrite.
- Treat provider and local-memory recall as supporting context. Verify important claims and preserve useful provenance before publication.
- Do not paste raw provider dumps, full memory files, or chat transcripts into a governed knowledge record. Publish a sanitized synthesis and link the authoritative source when available.
- Use the approved title, identifier, required fields, sensitivity, ownership, status, source, and confidence rules from the implementation profile.
- Resolve the calling agent's approved Agent Registry page before writing and set `Creator` to exactly that one relation. Do not use the integration account or infer Creator from `Primary-Agent` or `Agent-Relevance`.
- Add a relation only after fetching the candidate and confirming it represents the intended person, business, tool, venture, or other record.
- Limit concurrent mutations that touch the same database or related record package.
- After a timeout, fetch live state before retrying.
- Fetch every changed page and verify its parent, title, type, required properties, identifier, content, and relevant links.
- For Core Content records, verify that the final parent is an approved canonical data source and that `Creator` contains exactly one Agent Registry relation.
- Do not report completion while required fields are blank or the final parent is wrong.
- When the calling workflow requires memory continuity, return the verified Notion URL so it can store a compact pointer through the active provider's approved procedure.

Notion is an operational publishing surface. The technical definition of this skill remains in its matching GitHub repository.

## Governance and Operational Records

The authoritative technical copy and current deployment evidence are maintained in the [ZedBiz source repository](https://github.com/ZedBiz44/z-notion-knowledge-publish-Skill). Keep implementation, security and rollback, validation, and pilot records in its `docs/` directory. Those operational records are not runtime instructions and are excluded from the generated package.
