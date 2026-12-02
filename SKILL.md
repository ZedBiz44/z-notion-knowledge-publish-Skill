---
name: z-notion-knowledge-publish
description: Create, move, or materially update verified knowledge records in Notion when a governed record is authorized and its live schema must be verified.
---

# Notion Knowledge Publish

Use before creating, moving, or materially updating a governed knowledge record in Notion.

For Quick-Swipes, also read [Quick-Swipes and promotion](references/quick-swipes.md) before applying code or finished-record checks.

For ZedBiz Core Content Database work, read `references/live-source-checks.md`, `references/canonical-content-master-databases.md`, `references/core-master-database-routing.md`, and `references/core-operating-properties.md` before writing. For reviews, migrations, merges or batch work, also read `references/record-review-and-completion.md`.

## ChatGPT and Codex
Read [native Notion publishing](references/chatgpt-codex.md) for connector use, identity and unavailable-allocator handling. Draft-only requests do not authorize a Notion write.

## Publish Safely

- Fetch the target database or data source and use its live schema, templates, property names, option values, and relations.
- For ZedBiz Core Content Database writes, resolve the current approved data-source IDs from the live Content-Master-Databases index using `references/canonical-content-master-databases.md`. A matching name is not proof of identity.
- Reject any destination whose title or ancestor path contains `bu-`, `backup`, or `Backup-Temp`, or whose ancestor path includes the known backup parent. Never fall back to a similarly named database.
- For ZedBiz Core Content Database work, search only the approved canonical Z-Knowledge data sources. Fetch plausible matches and confirm the same subject and purpose; a similar title alone is not proof.
- Preserve original source bodies when preservation is required; create a derivative for a synthesis or rewrite.
- Treat provider and local-memory recall as supporting context. Verify important claims and preserve useful provenance before publication.
- Do not paste raw provider dumps, full memory files, or chat transcripts into a governed knowledge record. Publish a sanitized synthesis and link the authoritative source when available.
- Use the approved title, identifier, required fields, sensitivity, ownership, status, source, and confidence rules from the implementation profile.
- On creation, resolve the approved Agent Registry entry for the accountable creator and set `Creator` to that one relation. Do not use the integration account or infer Creator from `Primary-Agent` or `Agent-Relevance`. On updates, preserve `Creator` unless correcting it is authorized. The top meta line identifies the latest editor.
- Add a relation only after fetching the candidate and confirming it represents the intended person, business, tool, venture, or other record.
- Limit concurrent mutations that touch the same database or related record package.
- After a timeout, fetch live state before retrying.
- Fetch every changed page and verify its parent, title, type, required properties, identifier, content, and relevant links.
- For Core Content records, verify that the final parent is an approved canonical data source and that `Creator` contains exactly one Agent Registry relation.
- Do not report completion while required fields are blank or the final parent is wrong. Read the saved page and apply the final field check in `references/record-review-and-completion.md`; report exact missing fields and page links instead of calling a code-only pass a finished page.
- When the calling workflow requires memory continuity, return the verified Notion URL so it can store a compact pointer through the active provider's approved procedure.

## Page-Name and Page Meta

For ZedBiz Core Content Database work, use the naming and common page rules in [Z-Knowledge-Database-Record-SOP](https://app.notion.com/p/38ca3e33d58180319f0eeada4cf5d5fc).

- Keep `Page-Name` as the full document title. The separate database-specific subject field, such as `Person-Name`, `Business-Name`, `Tool-Name` or `Video-Name`, stores the lane's exact Name-Key, not the full title or Topic-Name. Verify its live name and the linked lane before filling it. See the field map in `references/record-review-and-completion.md`.
- Use Page-Name for the exact Notion page name. Set it using the approved Name-Key, Page-Type, and Descriptor. For allocator confirmation, pass the exact saved Page-Name through the current `--record-title` input.
- Put one current meta line at the top of the page body using `Updated Date: YYYY-MM-DD | Agent: Name | Status: Current status`. Use the Alberta date and the agent or person who made the latest update. Match the Status property where one exists.
- When the same person or agent updates the page again, update the date on their line and reflect any real status change. When the editor changes, preserve the previous complete meta line immediately below the new current line under Old Meta, followed by `Replaced by: CURRENT EDITOR on YYYY-MM-DD`. Retain earlier history, newest handoff first. Never overwrite another editor's identity or invent missing history. A label-only correction preserves its original date, editor and status. Verify both lines after saving.

- Set and verify the Page Icon using the live SOP's Page Icon rules, reproduced in `references/record-review-and-completion.md`. Use the Icon list, not the Emoji list; keep icon color consistent across pages with the same Name-Key. Uploaded Page Icons are allowed. Include the icon in the final saved-page check.

## Quick-Swipes and Shared Fields

- Quick-Swipes codes are optional indefinitely. A saved uncoded swipe is valid and does not await Edith. Preserve existing codes; do not allocate, reserve, delete codes or edit registries as routine swipe filing.
- Description states what the subject/item is; Purpose states why ZedBiz saved or created it. Description remains optional unless a later approved rule makes it required; do not backfill historical blanks automatically.
- Body order is current meta, Old Meta when required, Subject identifying and defining the item, then useful content. Preserve prior editor history.
- Fetch live options. The working content statuses are Review, Active, Reference, Monitor, Move and Archive; a status change does not move a page. Do not apply these options to unrelated controlled reference databases.
- Read live Knowledge-Use and Business-Area definitions and select one to three useful values for each by content angle. Keep these limits separate from one Primary-Z-Knowledge and at most two optional secondary keys.
- Apply the linked Quick-Swipes rules for subject-record creation, collection copies, moves and source preservation. Creating a substantive record outside Quick-Swipes invokes the normal governed-code or outside-agent workflow.

## Authorized Outside-agent Handoff

- For substantive records outside Quick-Swipes, Mary, GrokBots and other outside agents explicitly authorized to create Z-Knowledge entries may save them without allocator access. Follow `references/record-review-and-completion.md` under Outside-agent Handoff. Leave a new entry's Z-Code truly blank, complete other supported fields, and return the exact page link for Edith's nightly review. Preserve codes on existing pages. This exception does not authorize invented codes, registry edits or a completed-allocation claim. Ordinary allocator-capable agents continue using the normal allocation workflow.

## Verify Governed Z-Codes

- Use the approved allocator workflow before publishing a record that requires a governed Z-Code. Load `z-code-allocation` when available; if the allocator cannot be called, follow the draft-only fallback in the native adapter or report the missing capability.
- Check the Name-Key and Knowledge-Lane under the primary Z-Knowledge-Key first. Then select the Topic-Name inside that lane. Request a new lane or topic only when the existing ones do not fit and the assignment authorizes it.
- Reserve through the central allocator. Never calculate, increment, copy, or reuse a code manually. Use the complete Z-Code and its parts exactly as issued.
- Use the unique `[Name-Key]-[Page-Type]-[Descriptor]` Page-Name. Separate words and parts with dashes and no spaces around them. Use the lane's Name-Key, the exact Page-Type, and a short Descriptor. On updates, fetch the original Notion page and verify its current parent and fields. Changing its topic or Z-Code does not by itself move it to another database.
- Read back the saved page, then confirm the allocation with the final Notion URL and exact saved Page-Name in `--record-title`. The allocator mirrors it to the `Record-Title` field.
- For an approved Page-Name-only correction, keep the current Z-Code and Old-Z-Code field. Rename the original, coordinate a changed Name-Key with `rename-lane`, then use `rename-record` from `z-code-allocation` with the exact saved Page-Name and original URL. Confirm is for allocation confirmation; it does not rename an already active record. Verify the allocator and all three registry links.
- For deletion of an approved original or merged copy, verify preserved content on the kept page, put the exact extra original in Notion Trash, then use `delete-record` from `z-code-allocation`. A deletion_pending result needs mirror verification. Confirm its Code Registry row is absent or in Trash, its removed code returns not found and the kept page still works. Do not create redirects, retired-code rows or replacement history records.
- In [Z-Code-Registry](https://app.notion.com/p/89267d1e18f84f669269c900dc730b08), verify the Z-Code, original Notion URL, Page-Type and `Topic` relation.
- In [Z-Code-Topic-Registry](https://app.notion.com/p/90ea3e33d58182f1993501fa6e50236f), verify the subject in `Topic-Identity`, the Topic-Identifier, and the `Knowledge-Lane-Record` relation. A legacy topic link does not verify a new allocation.
- In [Z-Code-Knowledge-Lane-Registry](https://app.notion.com/p/37ba3e33d581833e8c2781d032f4c6e5), verify the Name-Key, Z-Knowledge-Key, Knowledge-Family, and Knowledge-Lane number. The Name-Key is maintained at lane level. The topic shows it through the linked lane.
- The allocator maintains all three registry mirrors. If the mirror is pending, report verification as pending. Before replacing a code, save it in the original page’s `Old-Z-Code` field and keep the original page link. Preserve an existing earlier Old-Z-Code value and report any difference. Verify the current code and all three current registry links. Do not create old-code aliases, redirects, or retired-code registry rows. Keep Old-Z-Code until Jack authorizes clearing it after memory updates.
- Mark an allocation failed only when the failure is known and no original page exists. After an uncertain write, read the original before trying again. Never recycle its code.

Notion is an operational publishing surface. The technical definition of this skill remains in its matching GitHub repository.

## Governance and Operational Records

The authoritative technical copy and current deployment evidence are maintained in the [ZedBiz source repository](https://github.com/ZedBiz44/z-notion-knowledge-publish-Skill). Keep implementation, security and rollback, validation, and pilot records in its `docs/` directory. Those operational records are not runtime instructions and are excluded from the generated package.
