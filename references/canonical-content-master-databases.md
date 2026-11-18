# Verify the Current Content Database

The current approved list is [Content-Master-Databases](https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3). Read `live-source-checks.md`. Do not maintain another fixed database catalogue in this file.

## Destination Check

- Fetch the current index and resolve the intended working database from its live Primary or Secondary content links and the user's assignment.
- Fetch that exact database and its actual data-source schema. Use the returned collection ID, not a matching title found elsewhere.
- Confirm the final original's parent is that same data source. A database name, folder name or page type alone is not proof.
- Treat intake, schema templates, archived copies and controlled reference databases according to their actual roles. A schema template is never an alternative content destination; intake does not imply finished-record requirements.
- Reject backup destinations and the known backup ancestor `cc7a3e33-d581-82bb-9eea-8150d531f945`. Do not fall back to a similarly named database after a failed fetch.
- If an intended target is absent from the current index or its role is unclear, report the exact link and unresolved destination. A newly approved index entry does not require copying its ID into a second list.

## Creator and Saved-page Check

- Preserve the original Creator on updates, moves, renames and merges. Resolve the actual original creator on creation, using the live Agent Registry target.
- Keep exactly the required Creator relation. Do not infer it from the integration user, Primary-Agent or the current editor. Report an unknown original creator rather than substituting the caller.
- Identify the editor in current meta and preserve the previous editor's full line with the replacement note required by the current SOP.
- After creation or movement, read the saved original back and confirm its intended parent, identity, required fields and relevant links.
