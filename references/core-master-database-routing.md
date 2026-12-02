# Core Master Database Routing

Use this reference to choose the correct ZedBiz Core Master Database before creating, moving, or updating a Notion record.

Live source of truth:
- Content-Master-Databases: https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3
- Canonical data-source allowlist: `canonical-content-master-databases.md`
- Blueprint reference: https://app.notion.com/p/389a3e33d581803fa0c8f77b4f211b99

Always fetch the live Content-Master-Databases page before writing, because it contains the current database and data-source links. Then apply the live destination checks in `canonical-content-master-databases.md`; the current index supplies the approved data-source IDs.

## Destination Identity

- Route by the exact current data-source ID resolved from the live index, not by database name alone.
- Reject titles or ancestor paths containing `bu-`, `backup`, or `Backup-Temp`, case-insensitively.
- Reject the known backup parent `cc7a3e33-d581-82bb-9eea-8150d531f945`.
- If a search result has the right name but a different ID from the live index's target, do not write to it.
- Scope Z-Knowledge record and duplicate searches to the approved canonical Z-Knowledge data sources. Do not treat workspace-wide search results as records to update.
- If the canonical target cannot be fetched, stop. Do not use a similarly named fallback.

## Read Current Definitions

- Read `live-source-checks.md` and fetch the current index, candidate database descriptions and relevant key definitions.
- The owning entity or initiative selects the content database; the requested deliverable selects Page-Type; the source medium is evidence.
- Resolve Business-Area and Knowledge-Use from their current relation-target databases and definitions. Examples are not allowed-value lists.
- Prospect businesses belong in the current Business content database; do not treat an old Prospects label on a template relation as proof of a working content database.
- Use the actual current database titles and IDs. Do not maintain a parallel list of database names, purposes or taxonomy values in this reference.

## Quick-Swipes, Subject Records and Collections

Read [quick-swipes.md](quick-swipes.md). Small saved sources may stay in Quick-Swipes without codes indefinitely. A tool homepage or person profile routes to its subject's database; an article or swipe about it can stay a source capture. Three or more distinct entries about a verified subject trigger searching for and reusing or creating a substantive subject record with supported facts. Collections may copy material with links while leaving originals untouched. A relation does not move a source or make it require a code. Apply normal code/handoff requirements to substantive records outside Quick-Swipes.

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
- If the item is a file outside Notion, use the current External-Info destination when appropriate and link the permanent storage location.
- If the item is a person connected to marketing, partnership, reputation, or influence, use People.
- If a page already exists in the wrong location, move it into the correct Core Master Database rather than creating a duplicate.

## Verification

Before writing, state the source examined, requested purpose, owning entity or initiative, destination database, and Page-Type separately. Confirm the destination is justified by ownership and intended use. After creating or moving a record, fetch the final page and confirm the ancestor path shows the intended Core Master database or data source. A folder page, index page, Page-Type, source type, or related property is not enough.
