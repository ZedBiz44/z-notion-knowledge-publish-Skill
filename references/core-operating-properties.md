# Core Operating Properties

Use this reference when filling shared Notion database properties for ZedBiz Core Content Database records.

Live source of truth:
- Core-Master-Databases: https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3
- Blueprint reference: https://app.notion.com/p/389a3e33d581803fa0c8f77b4f211b99

Always fetch the live target data source before writing. Use the exact property names and existing option values Notion provides.

## Shared Database Properties

- Z-Knowledge: required routing value from the Z-Knowledge-Core master database. Use the live database options and choose the best matching folder code or knowledge area such as Z1AM, Z1ZC, ZMMS, ZVIM, ZVTR, or ZZZR.
- Creator: required linked relation to Agent Registry. Resolve the calling agent's approved Agent Registry page before writing and select exactly that one relation. Do not type creator names into free-text fields, use the connected integration user, or infer Creator from Primary-Agent or Agent-Relevance.
- Business-Area: practical business context from the Business-Area database. Use Marketing as the default only when no specific area fits. If a specific area fits, remove Marketing and choose up to two values. See "Business-Area values" below.
- Knowledge-Use: ZedBiz action-use property from the Knowledge-Use database. It answers, "What will we do with this information?" Choose up to two specific values from the live Knowledge-Use database. See "Knowledge-Use values" below.
- Purpose: one plain-language sentence describing what the record is and why it exists.
- Status: use an existing option such as Not Started, Draft, Active, Reference, In Progress, Blocked, Done, Parked, Needs Review, or Archived.
- Source: origin such as Notion, Google Drive, Evernote, Zoho WorkDrive, Asana, Email, Web, Transcript, or Agent-Generated.
- Confidence: High, Medium, or Low, based on verification strength.
- Sensitivity: Public, Internal, Client Confidential, Sensitive, or Do Not Share. Use Internal as the default unless the record clearly requires another value.
- Name: clear 3-8 word title. Avoid redundant labels already implied by the database, such as "Tool Research" inside Tools.
- Primary Agent: the one AI agent most directly responsible or affected, when the relation exists and evidence supports the choice.
- Agent Relevance: all AI agents meaningfully connected to the record.
- Primary VA: the main VA responsible or affected, when clear.
- VA Relevance: all VAs who may need the record, when clear.
- Website: primary public or internal website URL, when relevant.
- Google Drive Link: working file, folder, or asset location.
- Asana Link: execution task or project location.
- Source Links: canonical original source material.
- Tags: flexible cross-cutting labels that improve search or filtering.

## Required Shared Properties

These properties are strictly required whenever they exist on the target Core Content Database:

- Z-Knowledge
- Creator
- Business-Area
- Knowledge-Use
- Purpose
- Source
- Status
- Confidence
- Sensitivity

Use Internal as the default Sensitivity unless Public, Client Confidential, Sensitive, or Do Not Share is clearly required.

Before finalizing a row, fetch it and confirm Creator contains exactly one Agent Registry relation. A blank Creator is a failed/incomplete write, not an optional cleanup item.

If a required relation or select option is missing from live Notion, do not invent it. Stop before finalizing the row and report the missing value needed for Jack's review. Do not add new rows to Core Master Databases unless Jack explicitly approved a master-taxonomy change.

## Knowledge-Use Values

Knowledge-Use is very specific to ZedBiz needs. It answers: "What will we do with this information?"

Choose up to two values:

- Idea: new and interesting.
- Affiliate: promote and generate revenue.
- Partnership: do a project together.
- Info-Marketing: create a digital product about it.
- Non-Profit: assist them in some way.
- Testing: can assist in test and trials.
- Review: good source for reviewing my products.
- Referral: good source for getting referrals.
- Community: connected to a group of people.
- Lead-Source: can find new prospects with this.
- Personal-Learning: content that is valuable to learn for me and/or my team.
- Content-Creation: use as source material for new content.
- Vendor-Supplier: relevant for property, equipment, or business tools sourcing.
- SOP-Process: can be copied and improved.
- Tool-Integration: that ZedBiz can potentially use.
- Competitive-Intel: research related directly to ZedBiz.
- Client-Success: directly helps improve results for existing clients.
- Case-Study: could become proof, story, or example.

## Business-Area Values

Business-Area is a multi-select from the Business-Area database. Use Marketing as the default if nothing else fits. If any specific value fits, remove Marketing and choose up to two values:

- Marketing: default general marketing/business context.
- AI: AI-related items including OpenClaw, Hermes, ChatGPT, Codex, Manus, and related agent systems.
- GHL: everything GoHighLevel.
- WordPress: WordPress core, plugins, themes, and related website work.
- SEO-AEO: search engines and AI answers.
- Ads: paid ads in search and social.
- Content: anything related to content creation.
- CRM: anything related to client management.
- Automation: marketing automation.
- Client-Ops: managing and assisting clients.
- Sales: sales-related information.
- Directories: business directories including SmartDirectoryAI.
- Local: local marketing concepts and businesses.
- IM: internet marketing.
- Niche: niche-related businesses.
- Ag: agriculture-related businesses.

## Property Discipline

- Put routing, filtering, ownership, review, and status metadata in properties.
- Put the actual research, reasoning, evidence, and decision narrative in the page body.
- Do not invent property names, option values, relation targets, database IDs, or Core Master rows.
- Leave unsupported properties blank and mention the gap in the completion report.
- Never leave `Z-Knowledge` blank on a Core Content Database row when that property exists. If no existing value fits, stop before finalizing and report the missing option/value needed for Jack's review.
- Fill Business-Area and Knowledge-Use when those properties exist. Use the defaults only when no specific value fits.
- Use relations when the page naturally connects to other core records, such as clients, offers, campaigns, tools, SOPs, websites, videos, or research.
- Avoid property bloat. If a property will rarely be filtered, sorted, grouped, assigned, or reviewed, keep it in the page body.

## Memory And Wiki Alignment

Use these properties when they exist and fit the record:

- Page Type
- Created By
- Created At
- Last Reviewed At
- Last Edited Time
- Business-Area
- Confidence
- Sensitivity
- Knowledge-Use
- Source Links

These properties help Notion stay human-readable while remaining useful to agents and memory/wiki-style systems.
