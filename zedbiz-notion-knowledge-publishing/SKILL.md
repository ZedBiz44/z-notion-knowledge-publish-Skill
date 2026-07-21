---
name: "zedbiz-notion-knowledge-publishing"
description: "Publish every meaningful ZedBiz assignment, reusable finding, user-supplied durable fact, deliverable, newly encountered durable entity, and uncaptured historical agent result into the correct Z-Knowledge Core Content Database with the proper Page-Type, template, fields, Z-Code, and Memory Wiki mirror. Use for work, observations, capability statements, relationships, decisions, corrections, and backfill even when the user never says Z-Knowledge, save, publish, or research."
metadata:
  short-description: Publish ZedBiz knowledge to Notion
---

# zedbiz-notion-knowledge-publishing

## Mandatory Notion Access Route

ZedBiz agents access Notion through the Codex OAuth passthrough. This is the authoritative Notion route and provides the same full Notion access available to Cody.

- Use the Notion tools from the Codex Apps connector for every Notion search, fetch, database query, create, update, move, and verification step.
- If the Notion tools are deferred, use `tool_search` to load the Codex Apps Notion tools before doing any Notion work.
- Do not use `/app/skills/notion`, `ntn`, `NOTION_API_TOKEN`, or the standalone integration named `openclaw` for ZedBiz Notion work.
- Do not use a standalone integration `404 object_not_found` as evidence that the agent lacks Notion access.
- If the Codex OAuth passthrough or Codex Apps Notion tools cannot be loaded, report that exact passthrough failure. Do not silently fall back to the standalone integration.
- Do not ask Jack to share pages or databases with the `openclaw` integration unless he explicitly directs the agent to use that separate route.

## Purpose
Publish assigned key ZedBiz knowledge into the Z-Knowledge Teamspace in Notion in an organized fashion so it can be referenced and displayed in the Z-Knowledge main folder/page system.

AI agents use this skill to publish assigned key knowledge into Notion for human retrieval. The goal is for Jack and the ZedBiz team to review, filter, use, and act on the information.

Use this process for every meaningful ZedBiz assignment or reusable finding. Do not wait for a request to mention Z-Knowledge, saving, publishing, research, or documentation. A substantive answer that remains only in chat is incomplete.

If a new durable entity appears while completing another project, search for its Core record and create its foundational Brief when absent unless the assignment clearly requires another Page-Type. Publish the useful sanitized result; do not publish secrets, raw transient logs, or duplicated chatter.

Treat a meaningful user statement as publishable knowledge even when it contains no request. Update the appropriate Brief and Wiki mirror. If historical research or analysis is discovered without its pair, backfill it and record both the original activity date and the later publication date honestly.

Use this skill when research, a useful finding, a business summary, a client or prospect note, a tool review, a website review, a video review, a product review, or an SOP needs a human-readable Notion record.

## Official Notion Routing
Use the official Core-Master-Databases page as the routing index:
https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3

Use the official Page/Research-Templates page to choose the matching template:
https://app.notion.com/p/383a3e33d581808cab86f2971570ad3d

## External Memory Provider Interaction Rule

Use the active external memory provider as the agent's Quick Recall Activity Index and first recall surface, not as the final source of truth.

- Use Hindsight for shared working memory across related agents or groups.
- Use Mem0 for preferences, decisions, lessons learned, and handoff cues.
- Use LanceDB for semantic recall and search across an agent's working memory.
- Before every meaningful assignment, research request, client interaction, system update, decision, handoff, or continuation of earlier work, recall related activity from the applicable provider first. Do not wait for the user to ask whether prior context exists.
- During the same interaction, create or update one compact activity memory when meaningful work is assigned, important information or operating instructions are supplied, or the work's status changes. Record the subject, what happened, current status, agent or source, timestamp, authoritative location when one exists, and next action or handoff.
- Save the quick-recall index even when no Memory Wiki, Notion, or GitHub artifact is required. A response such as `no memories were changed` is incorrect when meaningful context or instructions were received and should be remembered later.
- Update an existing activity memory when practical instead of creating duplicates. Do not store full research, documents, transcripts, raw logs, secrets, trivial chatter, disposable calculations, or redundant copies in the provider.
- Verify the memory write or update succeeded before reporting completion. If it fails, report the memory-capture failure instead of implying the work is fully recorded.
- Do not declare the provider write tool unavailable merely because it is absent from a general retained-knowledge interface or was not used automatically. Attempt the active provider's explicit store or ingest tool first. If the attempt cannot run, name the exact tool and error or policy block. Automatic turn retention is not proof of explicit capture. For asynchronous Hindsight writes, verify the operation completed or the memory appears in the bank; an immediate empty recall is not proof that the write failed.
- Treat the provider as the first recall surface, not the highest authority. Verify important claims before publishing them.
- External memory can inform a Notion record; it cannot replace the required Notion parent, properties, template sections, sources, verification, or corresponding Memory Wiki artifact.
- When Jack or other ZedBiz humans need to review, use, decide on, or act from the knowledge, create or update the correct Z-Knowledge Notion record.
- Do not paste raw conversations or full provider records into Notion. Publish the smallest useful human-readable decision, summary, or action record with the necessary evidence.

External memory may surface context, patterns, or prior decisions, but durable ZedBiz knowledge is not complete until it is promoted to the correct Memory Wiki artifact and, when human review or use is needed, the correct Z-Knowledge Notion record.

## Reference Navigation
Keep live Notion as the source of truth for current database schemas, data-source IDs, template pages, and property options. Use these bundled references only as quick decision support:

- `references/core-master-database-routing.md` - read when deciding which Core Content Database should own a record and which Core Master Database values should be used as relations.
- `references/core-operating-properties.md` - read when filling shared properties or deciding what belongs in properties versus the page body.
- `references/z-knowledge-folder-map.md` - read when choosing Z-Knowledge area codes or understanding folder-style context.
- `references/research-template-rules.md` - read when drafting or evaluating the research page body, template depth, source rules, or done criteria.
- `references/z-connections-linking-rules.md` - read when creating, updating, or deciding whether to skip cross-record links between Core Content Database pages.

## Critical Rule
Create, move, or update working Notion records inside the correct Core Content Database data source.

Core Master Databases are controlled lookup/reference databases used for relational fields in the Core Content Databases. Do not add, rename, archive, delete, or otherwise change Core Master Database rows unless Jack explicitly asked for a master-taxonomy update.

Use the live Core-Master-Databases routing page before writing:
https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3

Always verify the real parent by fetching the page after creation or move. The ancestor path must show the expected Core Content data source or database. If the parent is not the intended Core Content Database, the publishing task is not complete.

## Core Content Memory Wiki Mirror Rule
Every Notion Core Content Database record must have a corresponding Memory Wiki entry for agent retrieval.

When creating or updating a durable Core Content record, also create or update the matching wiki page in the same run:

- People: create or update a Memory Wiki `entities/` page for each person.
- Companies, clients, prospects, tools, platforms, products, services, offers, and projects: create or update a Memory Wiki `entities/` page.
- Ideas, frameworks, strategies, methods, templates, SOP patterns, and reusable concepts: create or update a Memory Wiki `concepts/` page.
- Research summaries, reviews, recommendations, comparisons, and decision briefs: create or update a Memory Wiki `syntheses/` page.
- Raw evidence or source notes: create or update a Memory Wiki `sources/` page.

For Notion People records, the Memory Wiki entity page is mandatory. Use `wiki/entities/<person-slug>.md` unless the active wiki instructions require a people subfolder.

Do not mark Notion publishing complete until every changed Core Content page has a paired Memory Wiki file listed in the completion report. If many Core Content records are being created, process them as pairs: Notion record plus wiki mirror, then the next record.

If a wiki mutation tool cannot create the required page type, manually create the Markdown file with proper frontmatter. If the wiki cannot be written at all, stop before bulk-creating durable Core Content records and ask Jack whether to proceed with a Notion-only partial.

## Publishing Steps
### Use autonomous small-bite publishing by default
For a new broad research topic or first assignment, create or update one paired Notion/Wiki record at a time, verify it, save progress, and continue through the justified records.

Do not create unnecessary database pages or speculative Z-Connections. Create only what the assignment justifies, but never ask Jack to say "continue" between ordinary records or stages. The assignment authorizes the routine publishing sequence through completion.

Use Z-Connections only for evidence-backed links that are useful now. Leave speculative relationships as follow-up recommendations.

Evaluate the obvious stable relationships for every new record. Create a Z-Connection when the counterpart exists, its identity is verified, and the relationship is useful. If none are created, report the exact candidate relationships checked and why they were skipped; do not merely say "none were created."

### Search before creating
Check Notion for an existing record on the topic.

Search broadly enough to find an existing Core Content record, related page, or prior draft before creating anything new.

If a matching Notion page already exists, update that record instead of creating a duplicate.

Create a new page only when no suitable record exists, the existing record is about a different item, or the research needs a separate standalone record.

### Complete the Z-Code allocator gate

- Load `request-z-code` before creating a new Core Content record or completing an existing Core record with a blank, questionable, or conflicting Z-Code.
- Use allocator lookup before allocation and reuse only an allocator-authoritative complete topic identity that matches the record.
- For a new record, reserve the Z-Code before the Notion create, write the exact reserved code, fetch and verify the page, then confirm the allocation.
- For an existing valid record, verify its current allocation and retain it.
- Never calculate, guess, copy, increment, or manually invent a Z-Code.
- Never create or report a Core Content record as complete with a blank Z-Code.
- If the approved allocator or `request-z-code` skill cannot be invoked, stop before creating the new record and report that genuine blocker. "No approved allocator was invoked" is not an acceptable post-publication completion state.

### Create, move, or update the Notion record
Decide the record action after search:

- Create a new page only when no suitable record exists.
- Move an existing page when the right record exists outside the correct Core Content Database.
- Update the existing page in place when it already lives in the correct Core Content Database.

Do not execute the write yet. First select the correct Core Content Database, matching Research Template, Knowledge-Use, Business-Area, Z-Knowledge, and required properties below.

### Select the Core Content Database and matching Research Template
Use the Core-Master-Databases page to select the correct database. Do not guess from memory if the routing page is available.

Select the destination database as the encapsulating entity or operating context that owns and will use the output, independently from Page-Type and from the source examined. A website may supply evidence for `People / Website`, `People / Content`, or `Ventures / Content`; use Websites only when the web property itself owns the record. For generic research without definitive output criteria, use the owner's existing foundational Brief or create it when absent. Use Research only for a separate investigation/evidence package when no more specific Page-Type or owning Core fits. Before writing, state `Source Examined`, `Requested Purpose`, `Owning Entity Or Initiative`, `Destination Database`, and `Page-Type` explicitly.

Use the Page/Research-Templates page at the same time and select the matching template for the chosen database and record type:
https://app.notion.com/p/383a3e33d581808cab86f2971570ad3d

If an exact template is unavailable, use the closest practical template and explain the choice.

### Build And Validate The Page-Name

- Use the allocator-authoritative Name-Key; do not extend it with the descriptor or Page-Type.
- Choose the actual Page-Type from the live target schema.
- Add a concise descriptor that distinguishes this record from sibling records.
- Compose the exact title as `[Name-Key]-[Page-Type]-[Descriptor]`.
- Require 3-8 dash-separated words total. Capitalize meaningful words and remove filler.
- The Page-Name must begin exactly with `${Name-Key}-${Page-Type}-`.
- Do not insert `Person`, `Tool`, `Business`, or another subject label as a fake Page-Type when the actual Page-Type is Brief, Research, Biz-Plan, Source, or another live value.
- The Page-Type sent to the allocator must equal the final Notion Page-Type. If it does not, stop before allocator confirmation and correct it through `request-z-code`.

Examples:

- `Emily-Hirsh-Brief-Embodied-Marketing-Profile`
- `Emily-Hirsh-Website-Positioning-Review`
- `Emily-Hirsh-Content-Website-Ideas`
- `Doug-Boughton-Brief-Community-Marketing-Profile`

### Identify Knowledge-Use, Business-Area, and Z-Knowledge
Read `references/core-operating-properties.md` and follow its property instructions exactly.

Choose `Knowledge-Use` to answer what ZedBiz will do with the information. Choose up to two specific values from the live Knowledge-Use database.

Choose `Business-Area` from the Business-Area database. Use Marketing only when no specific area fits; otherwise remove Marketing and choose up to two values.

Choose the `Z-Knowledge` key from the live options. Prefer one Z-Knowledge key. Choose up to three only when the record genuinely spans multiple knowledge homes.

### Fill required database properties
Use the database schema exactly as Notion provides it. Do not invent option values.

These properties are strictly required whenever they exist on the target database:

- `Z-Knowledge`
- `Creator`
- `Business-Area`
- `Knowledge-Use`
- `Purpose`
- `Source`
- `Status`
- `Confidence`
- `Sensitivity`

Set `Sensitivity` to Internal by default unless the source clearly requires Public, Client Confidential, Sensitive, or Do Not Share.

`Creator` must use the linked Agent Registry relation. Select exactly one creator when the Notion property supports a one-page relation limit. Do not type creator names into free-text fields or create new master values without approval.

For every Core Content Database page created or updated, `Z-Knowledge` is mandatory when that property exists. Select the best matching Z-Knowledge value from the live database options, using `references/z-knowledge-folder-map.md` and the record's primary business purpose.

Do not leave `Z-Knowledge` blank on a Core Content row. If no existing option fits, stop before finalizing the record and report the missing option/value needed for Jack's review.

Fill `Knowledge-Use` using the instructions in `references/core-operating-properties.md`.

Also fill other obvious properties such as `Source Links`, next action, owner, review date, or related links when available.

If the database does not have the agent's name as a valid option, do not force an invalid value. Keep authorship in the page body/frontmatter and report the missing option.

### Execute the Notion write
If no matching page exists, create the page directly inside the correct Core Content database data source.

If a matching page exists outside the correct Core Content database, move that existing page into the correct Core Content database data source, then update it.

If the page is already in the correct Core Content database, update it in place.

After each durable Core Content create, move, or update, create or update the paired Memory Wiki artifact before moving on to the next Core Content record when agent retrieval is required.

### Complete the template body
Prioritize the Decision Brief and Research Header.

The page should explain what was researched, why it matters, what decision it supports, what evidence was checked, what is uncertain, and what action should happen next.

### Link related records
Link to related wiki files, source pages, client or prospect records, tools, products, offers, campaigns, or SOPs when useful.

For contextual cross-record links, read `references/z-connections-linking-rules.md` and use the live `Z-Connections` database. Use Direct Relations only for stable operational backbone relationships that need filtering, dashboards, or rollups.

## Verification
Before reporting completion:

### 1. Final Notion Parent
Fetch the final Notion page.

Confirm and report:

- final ancestor path
- final parent database or data source name
- final parent data source ID when available
- that the title property is populated using the actual title property for that database
- that the Page-Name exactly follows `[Name-Key]-[Page-Type]-[Descriptor]`, begins with the allocator-authoritative Name-Key plus the actual Page-Type, and contains 3-8 dash-separated words
- that allocator Page-Type equals final Notion Page-Type
- that `Z-Knowledge` is filled when that property exists
- that `Business-Area` and `Knowledge-Use` are filled when those properties exist
- that all required properties are filled in
- that the body contains a useful Decision Brief and Research Header or closest matching template sections

If the final fetched parent is a folder page, category page, or non-Core Content database, the Notion task is not done.

If `Z-Knowledge` exists and is blank, the Core Content Database task is not done.

If any required property exists and is blank, the Core Content Database task is not done unless the missing value is unavailable in live Notion options and is reported for Jack's review.

### 2. Wiki Verification, When Wiki Was Also Used
If a durable Core Content Database page was created or updated and mirrored to the wiki, wiki verification is required. Do not summarize wiki lint loosely.

Report these checks separately:

- Standard OpenClaw wiki lint: exact `Errors` and `Warnings` counts.
- Per-file wiki warnings: list warnings for changed files, including open-question warnings.
- ZedBiz custom frontmatter lint: exact report result and whether changed files appear.
- Z-Knowledge transfer: confirm the Notion `Z-Knowledge` property was transferred properly to the wiki `zKnowledge` frontmatter property.

If the custom lint wrapper is missing inside the container, do not manual-pass it. Report that host-side custom lint is required, or execute it using the Docker Alpine workaround: `docker run --rm -v /opt/openclaw:/opt/openclaw alpine sh /opt/openclaw/scripts/run-zedbiz-wiki-lint.sh`. This workaround runs as root inside the container and can access host volume mounts without requiring sudo on the host.

A manual frontmatter property check may be included only as a fallback observation, not as a replacement for the required custom lint result.

### 3. Memory Note Verification
If claiming a memory note was saved, include the exact memory path and, when available, the line or section name.

## Completion Report
Report:

- Notion search performed and whether an existing record was found.
- Core Content Database used.
- Final fetched parent database or data source and ancestor path.
- Template used or closest template chosen.
- Direct Notion page link.
- Paired Memory Wiki file for each durable Core Content page created or updated.
- Properties filled.
- Z-Connections created or updated, when relevant, including status and evidence confidence.
- Any invalid or unavailable property values.
- Standard wiki lint exact counts if wiki was used.
- Per-file warnings for changed wiki files if wiki was used.
- ZedBiz custom frontmatter lint exact result if wiki was used, or a clear note that host-side custom lint is required.
- Exact memory path if a daily memory note is claimed.
- Any unclear routing choices or follow-up review needed.

