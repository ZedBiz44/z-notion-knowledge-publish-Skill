# Core Master Database Routing

Use this reference to choose the correct ZedBiz Core Master Database before creating, moving, or updating a Notion record.

Live source of truth:
- Content-Master-Databases: https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3
- Canonical data-source allowlist: `canonical-content-master-databases.md`
- Blueprint reference: https://app.notion.com/p/389a3e33d581803fa0c8f77b4f211b99

Always fetch the live Content-Master-Databases page before writing, because it contains the current database and data-source links. Then confirm the selected `collection://` ID is present in `canonical-content-master-databases.md`.

## Destination Identity

- Route by the exact canonical data-source ID, not by database name alone.
- Reject titles or ancestor paths containing `bu-`, `backup`, or `Backup-Temp`, case-insensitively.
- Reject the known backup parent `cc7a3e33-d581-82bb-9eea-8150d531f945`.
- If a search result has the right name but a non-canonical data-source ID, do not write to it.
- Scope Z-Knowledge record and duplicate searches to the approved canonical Z-Knowledge data sources. Do not treat workspace-wide search results as records to update.
- If the canonical target cannot be fetched, stop. Do not use a similarly named fallback.

## Routing Rules

- Z-Knowledge-Key-Folders: controlled top-level ZedBiz knowledge areas and Z-Knowledge-Keys. Finished content uses exactly one Primary-Z-Knowledge and zero to two secondary keys; do not repeat the primary.
- Business-Area: master taxonomy, business folder structure, ownership, review cycles, and Drive-folder context.
- Knowledge-Use: controlled ZedBiz action-use taxonomy that answers what ZedBiz will do with the information, such as Resource, Idea, Affiliate, Partnership, Info-Marketing, Lead-Source, Personal-Learning, Content-Creation, Tool-Integration, Competitive-Intel, Client-Success, or Case-Study.
- Knowledge Library: durable business knowledge, strategy notes, SOP-like reference material, frameworks, decisions, lessons learned, and summaries.
- Ventures: active business projects, campaigns, rollouts, venture ideas, strategic initiatives, and new business directions.
- People: creators, experts, partners, influencers, vendors, media contacts, competitors as individuals, and other relationship-based records.
- Business: companies and operating businesses, including active, paused, past, or strategic client businesses. Use client properties and Z-Knowledge values inside the Business record; there is no separate Clients Core Master Database.
- Prospect businesses belong in Business, with prospect classification and the appropriate Z-Knowledge-Key; do not treat the zz-Blank schema template as a Prospects content database.
- Offers: packages, bundles, promises, price logic, funnel strategy, and sales offers.
- Products: productized offers, digital products, templates, courses, info products, and build/adopt/recommend product decisions.
- Services: services ZedBiz sells, improves, packages, retires, compares, or recommends.
- Marketing Content: content themes, ad ideas, lead magnets, posts, emails, scripts, articles, and reusable message assets.
- Campaigns: coordinated marketing initiatives, launches, awareness drives, lead-generation campaigns, and nurture plans.
- Marketing Ideas: rough ideas, opportunity scouting, agent-generated ideas, and items not yet approved for the operating brain.
- External Files: PDFs, documents, spreadsheets, screenshots, exports, Drive files, templates, media assets, and other file references.
- SOPs: repeatable procedures, automations, agent workflows, checklists, operating playbooks, and tested recurring tasks.
- Templates: reusable structures, checklists, document frameworks, prompt structures, client deliverable shells, and internal execution templates.
- Marketing Swipes: external marketing examples, emails, posts, ads, headlines, sales pages, CTAs, and persuasion examples.
- Tools: software, SaaS, plugins, AI tools, WordPress themes, CRM systems, automation platforms, reporting tools, and technical resources.
- Research: a research project, study, investigation, comparison, or cross-topic evidence package that is itself the durable subject and does not belong to a more specific Core.
- Websites: ZedBiz, client, directory, funnel, landing-page, portfolio, and info-site web properties.
- Videos: YouTube, social clips, course videos, client explainers, ads, webinars, tutorials, interviews, and training videos.

## Tie Breakers

- Treat each Master Content Database as an encapsulating entity or operating context.
- Route to the entity or initiative that owns and will use the output, not automatically to the source examined. Research is a method, not the automatic destination.
- Decide the destination database independently from Page-Type. `Research` may be the Page-Type while Tools, People, Business, Websites, or another subject Core remains the destination database.
- A website used as evidence does not automatically belong in Websites. Use `People / Website` when analyzing how a person presents themselves, `People / Content` for general content ideas about that person, and `Ventures / Content` when the output exists to advance an established venture.
- Use Websites when the web property itself is the entity being catalogued, managed, compared, or improved.
- For generic research without a clearly requested output, identify the owning entity and choose the Page-Type that matches the useful result. The requested deliverable selects Page-Type. Do not create a Brief merely because one is missing. Create or update a Brief only when the requested result is an overview, the durable-record gates pass, and publication is authorized.
- If the main decision is software adoption, use Tools.
- If the main decision is market fit, positioning, or offer structure, use Products, Offers, or Services.
- If the item is a durable reusable business lesson, use Knowledge Library.
- If the item is an early idea, use Marketing Ideas until it is validated.
- Use Research only when the investigation itself is the reusable record, spans subjects, or no more specific Core clearly owns it.
- If the item is a file outside Notion, use External Files and link the permanent storage location.
- If the item is a person connected to marketing, partnership, reputation, or influence, use People.
- If a page already exists in the wrong location, move it into the correct Core Master Database rather than creating a duplicate.

## Verification

Before writing, state the source examined, requested purpose, owning entity or initiative, destination database, and Page-Type separately. Confirm the destination is justified by ownership and intended use. After creating or moving a record, fetch the final page and confirm the ancestor path shows the intended Core Master database or data source. A folder page, index page, Page-Type, source type, or related property is not enough.


