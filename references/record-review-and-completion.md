# Record Review and Completion

Use for Z-Knowledge reviews, migrations, consolidation and final saved-page checks. Read `live-source-checks.md` and the live Z-Knowledge-Database-Record-SOP before applying naming or filing rules. Review-only assignments authorize findings, not source changes.

## Quick-Swipes Boundary

Read [quick-swipes.md](quick-swipes.md) before reviewing captures, subject links, collections or promotions. Quick-Swipes codes are optional indefinitely; do not mark an uncoded swipe incomplete or awaiting Edith. Preserve existing codes. The lane/topic/code checks below apply to substantive records outside that destination. Description is optional and historical blanks do not authorize backfill.

## Identity and Naming

- Keep the chosen original page ID and URL. A new Z-Code does not require a new page. Choose the survivor before merging; ask only if that choice is unresolved.
- Find the primary Z-Knowledge-Key, then the lane by Name-Key, then the Topic-Name inside that lane. A different topic does not require a new Name-Key or a database move.
- Verify the exact lane Name-Key prefix and exact Page-Type in `[Name-Key]-[Page-Type]-[Descriptor]`. Aim for 3-8 hyphen-separated words; Descriptor is preferably 1-3 words, maximum four. Shorten filler in the Descriptor first. A preferred title length does not authorize shortening the lane's Name-Key.
- Check exact Page-Name uniqueness. A similar title alone does not establish a duplicate. Describe a saved course or example accurately instead of presenting it as tested software.
- For an approved correction, coordinate original and registry updates through the supported allocator controls. Keep the current Z-Code for a Page-Name-only change. Read current state when resuming so another person's completed work is not replayed.

## Subject-name Fields

Page-Name is the full document title. Each separate field below stores the lane's exact Name-Key, not Topic-Name, a Descriptor or the full document title. These labels are database-specific names for the same kind of information. Do not infer a lane from the label: Video-Name can contain Canva when that video belongs to the Canva lane.

- People: Person-Name.
- Business: Business-Name.
- Tools: Tool-Name.
- Ventures: Venture-Name.
- Knowledge-Library: Knowledge-Name.
- Websites: Website-Name.
- Campaigns: Campaign-Name.
- Services: Service-Name.
- Products: Product-Name.
- Guides-Courses: Guide-Course-Name.
- Offers: Offer-Name.
- Marketing-Content: Marketing-Content-Name.
- Marketing-Ideas: Marketing-Idea-Name.
- SOPs: SOP-Name.
- Templates: Template-Name.
- External-Info: External-Info-Name.
- Research: Research-Name.
- Videos: Video-Name.
- Quick-Swipes (resolve the current source from the live index): Capture-Name when known; no numeric lane/topic allocation or finished-record code is required.
- zz-Blank: Name-Key is a template property; do not create working records here.

Fetch the destination schema before writing. After a move, map the full title, subject-name and knowledge relations to the destination's actual properties and verify the same original URL. Fill the subject-name from the verified lane, never by guessing from an old title. A schema-template record remains a template and is not subject to working-record completion requirements.

## Creator and Editor Meta

- Preserve the original Creator relation, including on moves, renames and merges. An updating agent identifies themselves in meta, not in Creator.
- The first body line is `Updated Date: YYYY-MM-DD | Agent: CURRENT EDITOR | Status: CURRENT STATUS`.
- If the editor changes, put the previous full date/agent/status line immediately below under Old Meta, adding `Replaced by: CURRENT EDITOR on YYYY-MM-DD`. Keep earlier handoffs, most recent first.
- If the same editor updates again, update their current date and any genuine status change; do not add a duplicate history line.
- Preserve source dates and author credit. Never invent a missing former editor or reconstruct a date without evidence. Report missing history if it cannot be recovered.
- A specifically authorized label-only correction changes Date to Updated Date without changing the saved date, editor, status, source text or codes.

## Page Icon

- Pick an appropriate Page Icon from the Icon list (NOT from the Emoji list)
  - Pick an appropriate color for the Icon
    - All pages with the same [Name-Key] should use the same color for the Icon.
  - For similar pages or even for all pages with the same [Name-Key] you can use the same Page icon.
- Uploaded Page Icons are also allowed
  - This may be something we do more of in the future.

## Outside-agent Handoff

This handoff is for substantive records outside Quick-Swipes. Do not put ordinary uncoded swipes into Edith's queue.

- Jack explicitly permits outside agents without allocator access, including Mary and GrokBots, to create authorized entries in the correct working content database. This is a narrow exception to the required-code-before-publication gate. Do not require a separate staging database or duplicate page.
- Fetch the live SOP and destination schema; search for an existing record. Follow normal naming, routing, source, Creator, meta, required-field and Page Icon rules.
- Leave a new entry's Z-Code truly blank. Do not use Pending, N/A, invented numbers or copied codes. Preserve Z-Code and Old-Z-Code on existing entries. Do not edit any registry.
- Reuse a verified lane Name-Key and Topic-Name when they fit. Propose new names under Z-Code-Updates when needed; allocate no numbers. Populate the database-specific subject-name field with the verified or clearly proposed Name-Key.
- Read the saved original back. Return its exact Page-Name, URL, proposed lane/topic where relevant and any unresolved fields or icon limitation. Clearly distinguish a saved entry awaiting Edith from a completed code allocation.
- Edith's nightly review checks the original URL for an existing allocation before allocating. It verifies the lane and topic, code and all three registry links, and other required fields. A blank property alone is not permission to allocate another code.
- This exception does not let allocator-capable agents bypass their ordinary allocation workflow. It does not authorize changing master taxonomies, deleting duplicates, fabricating an original Creator or claiming unverified facts.
- Nightly quality work may fill clear, supported missing values under SOP defaults. Preserve original Creator and source content. Flag ambiguous names, classification changes, merges, deletions and old nonblank-code migration; do not perform them as an unattended cleanup.

## Final Saved-page Field Check

- Fetch the saved original, not just the intended update or API acknowledgement. Confirm its original ID/URL and correct database.
- Check exact Page-Name, Page-Type and subject-name against the approved lane, purpose and deliverable. Do not silently rename anything outside the assignment.
- Confirm exactly one original Creator and one Primary-Z-Knowledge. Secondary Z-Knowledge is optional, at most two, and must not repeat the primary. Some older schemas call the secondary field Z-Knowledge2.
- Description, when present, states what the item is and remains optional; Purpose states why it was saved. Body order is current meta, Old Meta when required, Subject, then content. Use one to three useful Business-Area and Knowledge-Use values for each, distinct from primary/secondary filing-key limits. Check Purpose, Business-Area, Knowledge-Use, Source, Status, Confidence and Sensitivity against the actual content and live options. Read the current Business-Area and Knowledge-Use records and definitions, including inclusion, exclusion and combination guidance; use the actual selected relation IDs. Do not substitute a copied values list, fixed row count or unconditional fallback. Use approved defaults only when they exist and still apply.
- Check Owner and Primary-Agent where present. Owner defaults to Jack Zenert; Primary-Agent defaults to Marsha unless specified otherwise or another agent's primary duties apply. Preserve supported existing assignments. Where only Z-Owner exists, use it. Where both Owner and Z-Owner exist, preserve values and report conflicting assignments rather than silently deleting or synchronizing fields.
- Check the saved Page Icon as well as database fields. Confirm it is an appropriate Icon-list icon or an allowed uploaded icon, not an Emoji-list choice. Check its color against other pages with the same Name-Key. Reusing the same icon is allowed, not required. If the connector cannot inspect or set the required icon/color, report that check as incomplete with the exact page link; do not silently substitute an emoji or claim it passed. An omitted icon value is not proof that no icon exists.
- Verify the current editor meta and preserved prior editor line with its replacement note. Meta Status must agree with the page Status.
- For Quick-Swipes, verify the capture and applicable non-code fields without requiring allocation; preserve any existing code and report genuine content/media gaps separately. For an authorized outside-agent handoff outside Quick-Swipes, record that the Z-Code check remains unfinished and is assigned to Edith; do not treat the permitted blank as a failed publication or claim full allocation completion. For ordinary completed entries, verify current Z-Code in the allocator and the Code -> Topic -> Knowledge-Lane registry chain. Check exact original URL, title, type, Topic-Identifier, Name-Key, family and lane range. Verify one Code Registry row and one topic mirror for the same scoped topic; code uniqueness and registry-row uniqueness are separate checks.
- When replacing an old code, preserve the original Old-Z-Code field. Do not create redirects, old-code aliases, retired-code rows or another history database. Do not overwrite an earlier Old-Z-Code without instruction.
- Optional fields may stay blank when unknown or irrelevant, including prices, affiliate details, Website, Source-Link, People and other entity relations. Add useful supported relations after fetching their targets. Do not make up facts to fill every cell.
- Report a required missing value as `PAGE LINK: FIELD is missing; REASON; WHO can resolve it`. A missing original Creator needs identification, not automatic substitution of the editor. A missing taxonomy option needs authorized taxonomy review.
- Report code checks and whole-page completion separately. A successful code update does not mean all fields or source claims are verified. Do not execute purchases, installations, campaigns or procedures merely because the source describes them.

## Complete Searches and Readback

- Establish the expected count or ID set. Fetch every queried source schema. Collect explicit LIMIT queries using stable ORDER BY and successive OFFSET windows, then reconcile with a separate COUNT. has_more=false on a limited SQL query does not prove full coverage.
- Before allocating for a blank Z-Code field, check the original URL in the Code Registry and allocator. Avoid duplicate allocation after an incomplete write.
- Use bounded parameterized queries for known codes or IDs. Retain repeated rows until uniqueness is checked; do not deduplicate them in memory first. Reconcile partitions if a broad query disagrees with the expected set.
- Distinguish active, archived, trashed, pending and intentionally excluded originals. Concurrent changes can make a count stale; state when the inventory was checked and do not call unfinished work an error.
- Keep codes, exact titles, original URLs, parents and relation IDs strict. Ordinary rich-text readback can format a URL as a Markdown link; compare display meaning and destination before rewriting an unchanged value.
- After an uncertain write, fetch the exact original before retrying. On conflicting mirrors, report the exact rows to Edith or Marsha and stop affected allocation writes. Do not repair registries manually.

## Merges and Source Preservation

- Read every source and the selected existing survivor. Move useful unique information, attribution and source links into that survivor. Preserve its original Creator, page ID and URL. Do not create a third replacement page without authorization.
- Read back the survivor and compare coverage against every source before removing any extra copy. Preserve unique historical provenance while distinguishing it from current facts.
- Apply the action actually authorized. Status=Archived keeps the page in the database; Notion Trash removes it recoverably. Neither means permanent erasure. Do not require separate CSV exports, recovery copies or another backup database as routine standing instructions.
- For an authorized coded-copy deletion, put the exact extra original in Trash and use the supported delete-record control as Edith or Marsha. Verify the extra allocation and Code Registry row are gone and the kept page/code still work. Old complete codes belong only in the Old-Z-Code field for migration tracking, not permanent redirect records.
- Change only authorized fields. Relation-only cleanup does not authorize changing Creator, source body, classifications, ownership or meta. Preserve prior values through the existing task record when needed to resume an uncertain operation; do not create extra tracking systems by default.

## Source Coverage and Lessons

- Large DOCX byte size does not prove text is inaccessible. Extract its main-body XML when appropriate and state which paragraphs/chunks were read. Main-body text review does not establish that images, layout, comments, headers or linked sources were inspected.
- Separate historical plans, current verified behavior, proposals and unresolved questions. Preserve user wording on a requested transfer; propose improvements separately rather than deleting or rewording content without permission.
- Report exact page links, issue counts, what was changed, what remains and the responsible person. Label counts by database, stage and scope; targeted memory searches are not an exhaustive provider audit.
- Record reusable user corrections through the available governed skill-improvement workflow. Identify the local proposal or shared source changed, its validation and installation status. Local learned skills are not automatically published to GitHub or installed for the team.
