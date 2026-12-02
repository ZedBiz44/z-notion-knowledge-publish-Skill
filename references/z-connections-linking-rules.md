# Z-Connections Linking Rules

Date: 2026-06-28 | Agent: Cody | Status: Active

## Purpose
Use `Z-Connections` as the Z-Knowledge graph layer for contextual, evidence-backed links between Core Master Database records.

Live database:
- Page: https://app.notion.com/p/c3d932bbd6fa49e898d7b771f77dcd9c
- Data source: `collection://3436501a-7bd4-4b74-8b6c-8dc490038865`

Use this reference when a Notion publishing task needs to connect a new or updated record to related people, clients, prospects, videos, tools, offers, products, services, campaigns, marketing content, websites, research, files, templates, SOPs, ventures, Business-Area records, or knowledge-library records.

Before writing, read `live-source-checks.md` and fetch the live Z-Connections schema. Verify each Ref relation's actual target against the current content index; a label is not proof. If a label says one thing but its target is intake or a schema template, report the discrepancy. Use only endpoints whose actual database and role match the authorized connection; do not repoint or rename existing relations yourself.

## Direct Relations Versus Z-Connections
Use Direct Relations for stable operational backbone links that need filtering, dashboards, rollups, or repeatable workflow behavior.

Good Direct Relation candidates:
- Campaigns to Offers.
- Offers to Products or Services.
- Marketing Content to Campaigns.
- Clients or Prospects to Campaigns or Opportunities.
- Tools to SOPs or Workflows when the link is operational.

Use `Z-Connections` when the link needs context, evidence, source detail, confidence, or later human review.

Good Z-Connections examples:
- A video demonstrates a tool.
- A person is featured in a video.
- A marketing swipe inspires a campaign.
- A research page supports an offer angle.
- A client example proves a service promise.
- A website is evidence for a tool, offer, or competitive insight.

## Swipe Authors and Subject Links

Use the existing People relation for a swipe's author and the appropriate direct subject relations for ordinary entity links. Do not create a Z-Connection just to tag an author. Three or more distinct entries about a verified subject trigger the subject-record workflow in [quick-swipes.md](quick-swipes.md). Neither a direct relation nor a Z-Connection makes a source swipe require a code; Quick Swipes codes remain optional.

## Creation Decision Test
Create a Z-Connection only when all of these are true:
- The link has clear future business or research value.
- The link includes enough context for a human or agent to understand it later.
- The link is supported by a source, note, or direct observation.
- The link helps sell, build, automate, explain, research, or decide something.

If the link does not pass this test, do not create it.

## Do Not Use Z-Connections For
- Vague topic similarity.
- Generic tagging.
- Links with no context.
- Anything that only means "might be related someday."
- Duplicate versions of the same relationship.
- Permanent operating relationships that should be Direct Relations.

## Duplicate Check
Before creating a new Z-Connection:
- Search `Z-Connections` for the same two records.
- Check for the same or similar `Connection Type`.
- Update the existing connection if it already captures the relationship.
- Create a new row only when the context is genuinely different.

## Required Properties
When creating a Z-Connection, fill these properties whenever the schema allows:
- `Name`
- `Connection Type`
- `Connection Strength`
- `Status`
- `Evidence Confidence`
- `Source Type`
- `Source URL`
- `Context / Notes`
- `Created Method`
- `Created By`
- `Created Date`
- At least two distinct original record endpoints across the appropriate live Ref relation fields. Two records in the same database may share one multi-value Ref field; count endpoint records, not property names. Check live relation limits before writing.

## Property Rules

- Read the actual current options and property descriptions for Connection Type, Connection Strength, Status, Evidence Confidence, Created Method and Source Type from the live schema and owning guidance.
- Do not use a copied option catalogue or invent a select value. Explain the connection using source-supported context and the current field definitions.
- Distinguish an agent suggestion from a verified or human-reviewed relationship. Use the existing live option that expresses that state; do not claim review or verification that did not happen.
- If required semantics or relation targets cannot be confirmed, report the exact gap rather than changing schema or creating an alternative record.

## Naming Pattern
Use a plain action-oriented title:

`[Origin Record] [connection type] [Destination Record]`

Examples:
- `Digital Marketing Beginner Roadmap demonstrates GoHighLevel`
- `Allie Bloyd featured_in Webinar Replay`
- `GHL AI Studio Client Onboarding supports AI / Automation`

## Promotion Rule
If a Z-Connection becomes operational, reporting-heavy, or used constantly, promote it into a Direct Relation on the relevant Core Master Database.

Examples:
- `Video mentions Offer` stays in Z-Connections.
- `Campaign uses Offer` should usually become a Direct Relation.
- `Marketing Content supports Campaign` may start in Z-Connections, then become direct if it becomes part of the campaign workflow.

## Verification
After creating or updating a Z-Connection:
- Fetch the Z-Connection page or query the `Z-Connections` data source.
- Confirm the title, status, evidence confidence, context, source, and relation properties are populated.
- Report the Z-Connection page URL when it was created or materially updated.

If the Notion connector cannot set a relation property, report the exact blocked property and keep the page URL in `Source URL` or `Context / Notes` as a temporary fallback.
