---
name: "zedbiz-notion-knowledge-publishing"
description: "Publish assigned key knowledge into the correct Notion Core Master Database using Core-Master-Databases routing and Page/Research-Templates."
metadata:
  short-description: Publish ZedBiz knowledge to Notion
---

# zedbiz-notion-knowledge-publishing

## Purpose
Publish assigned key knowledge into Notion for human retrieval so humans can review, filter, use, and act on it.

Use this skill when research, a useful finding, a business summary, a client or prospect note, a tool review, a website review, a video review, a product review, or an SOP needs a human-readable Notion record.

## Official Notion Routing
Use the official Core-Master-Databases page as the routing index:
https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3

Use the official Page/Research-Templates page to choose the matching template:
https://app.notion.com/p/383a3e33d581808cab86f2971570ad3d

## Reference Navigation
Keep live Notion as the source of truth for current database schemas, data-source IDs, template pages, and property options. Use these bundled references only as quick decision support:

- `references/core-master-database-routing.md` - read when deciding which Core Master Database should own a record.
- `references/core-operating-fields.md` - read when filling shared properties or deciding what belongs in properties versus the page body.
- `references/z-knowledge-folder-map.md` - read when choosing Z-Knowledge area codes, Business Area context, or folder-style routing.
- `references/research-template-rules.md` - read when drafting or evaluating the research page body, template depth, source rules, or done criteria.
- `references/z-connections-linking-rules.md` - read when creating, updating, or deciding whether to skip cross-record links between Core Master Database pages.

## Critical Rule
"Put it in the correct Core Master Database" means the Notion page's actual parent must be the correct Core Master database data source.

It is not enough to:

- Place the page under a folder such as `ZVMP-Marketing-People`.
- Add a link to a Core Master Database.
- Mention the Core Master Database in the page body.
- Set a property value that looks correct while the page still lives somewhere else.

Always verify the real parent by fetching the page after creation or move. The ancestor path must show the expected Core Master data source or database.

## Core Master Memory Wiki Mirror Rule
Every Notion Core Master Database record must have a corresponding Memory Wiki entry for agent retrieval.

When creating or updating a Core Master record, also create or update the matching wiki page in the same run:

- People: create or update a Memory Wiki `entities/` page for each person.
- Companies, clients, prospects, tools, platforms, products, services, offers, and projects: create or update a Memory Wiki `entities/` page.
- Ideas, frameworks, strategies, methods, templates, SOP patterns, and reusable concepts: create or update a Memory Wiki `concepts/` page.
- Research summaries, reviews, recommendations, comparisons, and decision briefs: create or update a Memory Wiki `syntheses/` page.
- Raw evidence or source notes: create or update a Memory Wiki `sources/` page.

For Notion People records, the Memory Wiki entity page is mandatory. Use `wiki/entities/<person-slug>.md` unless the active wiki instructions require a people subfolder.

Do not mark Notion publishing complete until each Core Master page has a paired Memory Wiki file listed in the completion report. If many Core Master records are being created, process them as pairs: Notion record plus wiki mirror, then the next record.

If a wiki mutation tool cannot create the required page type, manually create the Markdown file with proper frontmatter. If the wiki cannot be written at all, stop before bulk-creating Core Master records and ask Jack whether to proceed with a Notion-only partial.

## Publishing Steps
### Use small-bite publishing by default
For a new broad research topic or first assignment, create or update the one best Notion record first.

Do not create a broad Core Master record set, multiple database pages, or a Z-Connections network unless Jack explicitly asks for full staged publishing or tells the agent to continue after the first bite.

Use Z-Connections only for evidence-backed links that are useful now. Leave speculative relationships as follow-up recommendations.

### Search before creating
Check Notion for an existing record on the topic.

Use the Core-Master-Databases page to identify the likely target database, then search that database or the relevant Notion workspace area.

If a matching Notion page already exists, update that record instead of creating a duplicate.

Create a new page only when no suitable record exists, the existing record is about a different item, or the research needs a separate standalone record.

### Identify the knowledge type
Use the closest practical fit, such as Tool, Person, Video, Website, Client, Prospect, Product, Service, Offer, Campaign, Marketing Content, Marketing Idea, Template, Marketing Swipe, Research, External File, SOP, Venture, or Knowledge Note.

### Select the correct Core Master Database
Use the Core-Master-Databases page. Do not guess from memory if the routing page is available.

For person research, use the Core Master `People` database unless there is a stronger reason to use another Core Master database.

For tools, websites, videos, clients, prospects, products, offers, services, campaigns, templates, SOPs, or swipes, use the matching Core Master database.

### Create, move, or update the Notion record
If no matching page exists, create the page directly inside the correct Core Master database data source.

If a matching page exists outside the correct Core Master database, move that existing page into the correct Core Master database data source, then update it.

If the page is already in the correct Core Master database, update it in place.

After each Core Master create, move, or update, create or update the paired Memory Wiki artifact before moving on to the next Core Master record.

### Select the matching Research Template
Use Page/Research-Templates. If an exact template is unavailable, use the closest practical template and explain the choice.

### Fill required database properties
Use the database schema exactly as Notion provides it. Do not invent option values.

For every Core Master Database page created or updated, `Z-Knowledge` is mandatory when that property exists. Select the best matching Z-Knowledge value from the live database options, using `references/z-knowledge-folder-map.md` and the record's primary business purpose.

Do not leave `Z-Knowledge` blank on a Core Master row. If no existing option fits, stop before finalizing the record and report the missing option/value needed for Jack's review.

Fill `Business Area` and `Knowledge Lane` when those properties exist and the evidence supports a clear choice.

Also fill other obvious fields such as `Status`, `Source Links`, `Confidence`, `Sensitivity`, `Source`, `Purpose`, or next action when available.

If the database does not have the agent's name as a valid option, do not force an invalid value. Keep authorship in the page body/frontmatter and report the missing option.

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
- that `Z-Knowledge` is filled when that property exists
- that `Business Area` and `Knowledge Lane` are filled when those properties exist and the evidence supports a clear choice
- that the body contains a useful Decision Brief and Research Header or closest matching template sections

If the final fetched parent is a folder page, category page, or non-Core database, the Notion task is not done.

If `Z-Knowledge` exists and is blank, the Core Master Database task is not done.

### 2. Wiki Verification, When Wiki Was Also Used
If a Core Master Database page was created or updated, wiki verification is required because the Memory Wiki mirror is mandatory. Do not summarize wiki lint loosely.

Report these checks separately:

- Standard OpenClaw wiki lint: exact `Errors` and `Warnings` counts.
- Per-file wiki warnings: list warnings for changed files, including open-question warnings.
- ZedBiz custom frontmatter lint: exact report result and whether changed files appear.

If the custom lint wrapper is missing inside the container, do not manual-pass it. Say host-side custom lint is required, or run it from the host if a host execution path is available.

A manual frontmatter field check may be included only as a fallback observation, not as a replacement for the required custom lint result.

### 3. Memory Note Verification
If claiming a memory note was saved, include the exact memory path and, when available, the line or section name.

## Completion Report
Report:

- Notion search performed and whether an existing record was found.
- Core Master Database used.
- Final fetched parent database or data source and ancestor path.
- Template used or closest template chosen.
- Direct Notion page link.
- Paired Memory Wiki file for each Core Master page created or updated.
- Properties filled.
- Z-Connections created or updated, when relevant, including status and evidence confidence.
- Any invalid or unavailable property values.
- Standard wiki lint exact counts if wiki was used.
- Per-file warnings for changed wiki files if wiki was used.
- ZedBiz custom frontmatter lint exact result if wiki was used, or a clear note that host-side custom lint is required.
- Exact memory path if a daily memory note is claimed.
- Any unclear routing choices or follow-up review needed.
