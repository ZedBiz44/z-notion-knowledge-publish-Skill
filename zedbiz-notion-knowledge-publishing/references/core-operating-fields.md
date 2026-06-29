# Core Operating Fields

Use this reference when filling shared Notion database properties for ZedBiz Core Master Database records.

Live source of truth:
- Core-Master-Databases: https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3
- Blueprint reference: https://app.notion.com/p/389a3e33d581803fa0c8f77b4f211b99

Always fetch the live target data source before writing. Use the exact property names and existing option values Notion provides.

## Shared Fields

- Name: clear 3-8 word title. Avoid redundant labels already implied by the database, such as "Tool Research" inside Tools.
- Z-Knowledge: required Core Master routing value. Use the live database options and choose the best matching folder code or knowledge area such as Z1AM, Z1ZC, ZMMS, ZVIM, ZVTR, or ZZZR.
- Business Area: practical business context such as AI/OpenClaw, GHL, WordPress, SEO, Ads, Content, CRM, Automation, Client Ops, Sales, Directories, or Local Marketing.
- Knowledge Lane: routing lane such as ZedBiz Research, Client Intelligence, Marketing Strategy, Tools & Systems, AI/Automation, Sales & Offers, Competitive Intelligence, Training/Swipe File, or Memory Wiki.
- Primary Agent: the one AI agent most directly responsible or affected, when the relation exists and evidence supports the choice.
- Agent Relevance: all AI agents meaningfully connected to the record.
- Primary VA: the main VA responsible or affected, when clear.
- VA Relevance: all VAs who may need the record, when clear.
- Purpose: one plain-language sentence describing what the record is and why it exists.
- Website: primary public or internal website URL, when relevant.
- Google Drive Link: working file, folder, or asset location.
- Asana Link: execution task or project location.
- Status: use an existing option such as Not Started, Draft, Active, Reference, In Progress, Blocked, Done, Parked, Needs Review, or Archived.
- Creator: current creator such as Cody, Jack, Manus, Amanda, Victor, VA, or External, only if the option/relation exists.
- Source: origin such as Notion, Google Drive, Evernote, Zoho WorkDrive, Asana, Email, Web, Transcript, or Agent-Generated.
- Source Links: canonical original source material.
- Sensitivity: Public, Internal, Client Confidential, Sensitive, or Do Not Share.
- Confidence: High, Medium, or Low, based on verification strength.
- Tags: flexible cross-cutting labels that improve search or filtering.

## Property Discipline

- Put routing, filtering, ownership, review, and status metadata in properties.
- Put the actual research, reasoning, evidence, and decision narrative in the page body.
- Do not invent property names, option values, relation targets, or database IDs.
- Leave unsupported fields blank and mention the gap in the completion report.
- Never leave `Z-Knowledge` blank on a Core Master Database row when that property exists. If no existing value fits, stop before finalizing and report the missing option/value needed for Jack's review.
- Fill Business Area and Knowledge Lane when those properties exist and the evidence supports a clear choice.
- Use relations when the page naturally connects to other core records, such as clients, offers, campaigns, tools, SOPs, websites, videos, or research.
- Avoid property bloat. If a field will rarely be filtered, sorted, grouped, assigned, or reviewed, keep it in the page body.

## Memory And Wiki Alignment

Use these fields when they exist and fit the record:

- Page Type
- Created By
- Created At
- Last Reviewed At
- Last Edited Time
- Business Area
- Confidence
- Sensitivity
- Knowledge Lane
- Source Links

These fields help Notion stay human-readable while remaining useful to agents and memory/wiki-style systems.
