# Core Content Database Routing

Use this reference to choose the correct ZedBiz Core Content Database before creating, moving, or updating a working Notion record.

Live source of truth:
- Core-Master-Databases: https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3
- Blueprint reference: https://app.notion.com/p/389a3e33d581803fa0c8f77b4f211b99

Always fetch the live Core-Master-Databases page before writing, because it contains the current database and data-source links.

## Core Master Database Guardrail

Core Master Databases are controlled lookup/reference databases used by relation fields. Agents may read them, but must not add, rename, archive, delete, merge, or otherwise change rows unless Jack explicitly asks for a master-taxonomy update.

Core Master Databases:
- Z-Knowledge-Core: top-level ZedBiz knowledge areas and folder codes.
- Business-Area: master taxonomy, business folder structure, ownership, review cycles, and Drive-folder context.
- Knowledge-Use: controlled ZedBiz action-use taxonomy that answers what ZedBiz will do with the information, such as Idea, Affiliate, Partnership, Info-Marketing, Lead-Source, Personal-Learning, Content-Creation, Tool-Integration, Competitive-Intel, Client-Success, or Case-Study.
- VA-Team: controlled VA registry for Primary VA and VA Relevance relations.
- Z-Connections: controlled graph layer for evidence-backed relationships between records.
- Agent-Registry: controlled source for Creator, Primary Agent, and Agent Relevance relations.

## Core Content Routing Rules

- Knowledge Library: durable business knowledge, strategy notes, SOP-like reference material, frameworks, decisions, lessons learned, and summaries.
- Ventures: active business projects, campaigns, rollouts, venture ideas, strategic initiatives, and new business directions.
- People: creators, experts, partners, influencers, vendors, media contacts, competitors as individuals, and other relationship-based records.
- Clients: active, paused, past, or strategic client account records.
- Prospects: leads, referrals, sales opportunities, discovery notes, proposals, and follow-up context.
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
- Research: dated web research, competitive intelligence, market findings, source-backed scans, and research that has not yet become a more specific record type.
- Websites: ZedBiz, client, directory, funnel, landing-page, portfolio, and info-site web properties.
- Videos: YouTube, social clips, course videos, client explainers, ads, webinars, tutorials, interviews, and training videos.

## Tie Breakers

- If the main decision is software adoption, use Tools.
- If the main decision is market fit, positioning, or offer structure, use Products, Offers, or Services.
- If the item is a durable reusable business lesson, use Knowledge Library.
- If the item is an early idea, use Marketing Ideas until it is validated.
- If the item is a specific source-backed investigation, use Research unless a more specific Core Content Database clearly fits.
- If the item is a file outside Notion, use External Files and link the permanent storage location.
- If the item is a person connected to marketing, partnership, reputation, or influence, use People.
- If a page already exists in the wrong location, move it into the correct Core Content Database rather than creating a duplicate.

## Verification

After creating or moving a record, fetch the final page and confirm the ancestor path shows the intended Core Content database or data source. A folder page, index page, or related property is not enough.
