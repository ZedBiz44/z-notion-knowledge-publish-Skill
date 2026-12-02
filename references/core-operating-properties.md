# Core Operating Properties

Use this reference when filling shared Notion database properties for ZedBiz Core Content Database records.

Live source of truth:
- Core-Master-Databases: https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3
- Blueprint reference: https://app.notion.com/p/389a3e33d581803fa0c8f77b4f211b99

Read `live-source-checks.md` and fetch the live target data source before writing. Use its exact property names, existing options and actual relation targets. Read the current related registry rows and definitions; this reference does not enumerate their contents.

## Shared Database Properties

- Primary-Z-Knowledge: required relation to Z-Knowledge-Key-Folders, exactly one main Z-Knowledge-Key selected from current definitions.
- Z-Knowledge: optional secondary keys, zero to two, never repeating the primary. Fetch the live schema; an older database may still call the secondary field Z-Knowledge2. Never require a secondary merely to avoid a blank.
- Creator: exactly one relation to the original accountable creator in Agent Registry. Preserve that relation on updates, renames, moves and merges. An editor is not a new Creator. On creation resolve the actual original creator; if an imported record's creator is unknown, report that gap rather than guessing. The editor identifies themselves in the top meta line. Never infer Creator from the integration account, Primary-Agent or Agent-Relevance.
- Business-Area: required relation to the live Business-Area registry. Select by the current row definitions and page subject; do not apply a copied category list or an unconditional remove-Marketing rule. See Business-Area lookup below.
- Knowledge-Use: required relation to the live Knowledge-Use registry. Select by its current definitions of what ZedBiz will do with the information. See Knowledge-Use lookup below.
- Description: optional factual summary of what the subject or item is. Its presence in the schema does not make historical blanks errors; do not backfill without authorization.
- Purpose: one plain-language sentence explaining why ZedBiz saved or created the record and how it will be used.
- Status: select from the destination's live schema and keep meta aligned. Working content options are Review, Active, Reference, Monitor, Move and Archive. Do not copy this set into controlled reference databases or treat Move as an executed relocation.
- Source: choose the evidence origin using an existing live option; do not treat an example list as exhaustive.
- Confidence: choose an existing live option based on verification strength and the current SOP.
- Sensitivity: follow the current SOP and live schema; use its approved default where appropriate.
- Page-Name: exact unique title in the live SOP format `[Name-Key]-[Page-Type]-[Descriptor]`. Aim for 3-8 hyphen-separated words and a 1-3-word Descriptor, maximum four. Keep the exact Page-Type even when the database also suggests the type; do not shorten a lane identity without authorization.
- Subject-name field: the exact lane Name-Key in the database-specific field listed in `record-review-and-completion.md`. It is separate from Page-Name and Topic-Name.
- Owner: Jack Zenert unless specified otherwise. Where only Z-Owner exists, use that field. If both exist, preserve existing ownership, report conflicts and do not silently invent a synchronization or delete a property.
- Primary-Agent: Marsha unless specified otherwise or the work falls directly under another agent's primary duties. Resolve the actual Agent Registry relation; do not change Creator to match it.
- Agent Relevance: all AI agents meaningfully connected to the record.
- Primary VA: the main VA responsible or affected, when clear.
- VA Relevance: all VAs who may need the record, when clear.
- Website: primary public or internal website URL, when relevant.
- Google Drive Link: working file, folder, or asset location.
- Asana Link: execution task or project location.
- Source Links: canonical original source material.
- Tags: flexible cross-cutting labels that improve search or filtering.

## Required Shared Properties

For substantive records outside Quick-Swipes, these properties are required whenever they exist on the target Core Content Database. For Quick-Swipes, read [quick-swipes.md](quick-swipes.md): retain its existing non-code requirements, but no code, numeric lane/topic allocation or Edith code handoff is required. Description is not added to the required list.

- Page-Name
- Page-Type
- Z-Code for substantive records outside Quick-Swipes, except for Jack-authorized outside-agent handoffs awaiting Edith. Leave those truly blank and report allocation as outstanding. Quick-Swipes may remain uncoded indefinitely; preserve existing codes.
- Primary-Z-Knowledge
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

## Knowledge-Use Lookup

- Fetch [Knowledge-Use](https://app.notion.com/p/c3ea466b273b40129305435f2fffc7d5) through the destination's actual relation target.
- Read the current rows, definitions and selected-row guidance. This registry answers what ZedBiz will do with the information.
- Select one to three useful existing records by content angle using their returned IDs; do not apply the secondary-filing-key limit to Knowledge-Use. Do not infer meanings from a similar old label, recreate renamed records or use a retired default.
- If no current record fits, report the classification gap for authorized review. Do not add master rows as part of ordinary publishing.

## Business-Area Lookup

- Fetch [Business-Area](https://app.notion.com/p/6950046c97a44d3585094a249ef6677d) through the destination's actual relation target.
- Read the current Description, Purpose and selected-row body guidance. Choose the areas that describe the page's actual business subject.
- Select one to three useful Business-Area records by content angle. Follow explicit inclusion, exclusion and combination rules in the live definitions and current SOP. Do not discard a relevant category because an older copied summary says to remove it.
- Use only live relation choices. If a required choice or governing rule is unclear, report it instead of inventing a value or silently changing a master definition.

## Property Discipline

- Put routing, filtering, ownership, review, and status metadata in properties.
- Put the actual research, reasoning, evidence, and decision narrative in the page body.
- Do not invent property names, option values, relation targets, database IDs, or Core Master rows.
- Leave unsupported properties blank and mention the gap in the completion report.
- Never leave Primary-Z-Knowledge blank on a completed governed record. Secondary Z-Knowledge may be empty. If no approved primary fits, report the exact gap; do not invent a key.
- Check Owner and Primary-Agent where present, using the SOP defaults above. Run the saved-page field check in `record-review-and-completion.md` before reporting completion.
- Fill Business-Area and Knowledge-Use when those properties exist. Use the defaults only when no specific value fits.
- Use relations when the page naturally connects to other core records, such as clients, offers, campaigns, tools, SOPs, websites, videos, or research.
- Avoid property bloat. If a property will rarely be filtered, sorted, grouped, assigned, or reviewed, keep it in the page body.

## Memory And Wiki Alignment

Use the actual live properties and the active implementation profile for review dates, provenance and memory/wiki links. Do not create properties from an old spelling list or treat source-author fields as replacements for the original Creator relation.
