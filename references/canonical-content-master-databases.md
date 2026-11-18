# Canonical Content Master Databases

Use this allowlist whenever creating, moving, or materially updating a ZedBiz Core Content Database record.

## Canonical Parent

- Canonical Content-Master-Databases page: https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3
- Canonical parent page ID: `38ca3e33-d581-81dd-98e4-fb8ab31ce3c3`
- Known backup parent page ID: `cc7a3e33-d581-82bb-9eea-8150d531f945`

The database name is not proof of identity. Search may return a duplicated database with the same or similar title.

## Approved Data Sources

- Business: `collection://e23e5c40-a886-49e1-bc85-05fd0b3004e9`
- Products: `collection://764fff95-a1ff-4aca-a8c6-50d34cc0482a`
- Services: `collection://ebaf5d62-8624-4184-ad8e-bb8ee84acb6d`
- Templates: `collection://2d199557-e1fd-499d-926a-1f7e13f22a61`
- SOPs: `collection://22888a40-645a-4764-9e89-2fb5efc3e756`
- Ventures: `collection://30bd2bbc-6f54-4b98-b7f9-578e7a37a52d`
- Tools: `collection://e67608c5-65a8-4844-8ed1-78b828a3563a`
- Guides-Courses: `collection://d1aa3e33-d581-830a-abed-87cca6a75595`
- People: `collection://2df1c19b-ed68-4d57-b426-2dd551432fcb`
- Knowledge-Library: `collection://9fb25e44-520f-46bf-9989-07d2ba357656`
- Offers: `collection://6341bb3d-7418-4de6-90df-0bd2e2ef631d`
- Campaigns: `collection://dc9a8e65-31a9-461f-8e85-82321bc06731`
- Marketing-Ideas: `collection://5dfbb7ed-0d56-47fe-ac72-81786e0aa4f5`
- Quick-Captures-Land-Here: `collection://cf9da23e-8817-4c26-ae51-73e1e727e456` (intake only; follow its live intake SOP, not finished-record requirements)
- Marketing-Content: `collection://eb5078d6-8c64-46d4-897e-c13ad4d47d2c`
- Websites: `collection://069cce24-4063-425d-af51-b88c362fe788`
- Videos: `collection://6552cc88-c642-4d8f-99a9-81f81d022615`
- Research: `collection://92c48a76-aba2-49e6-b5a8-e8e2ce0765e4`
- External-Info: `collection://de497ed8-d9dc-4e23-bbe1-1f30f16d3890`
- zz-Blank template: `collection://fb7165fb-ef89-44df-affa-7090dba41d26` (schema template only; never file working records here)

Marketing Swipes is not listed as a working target in the current Content-Master-Databases links. Do not use Quick Capture as a substitute or infer a destination ID from an old label.

## Destination Gate

Before any write:

- Fetch the canonical parent page and the selected data source.
- Confirm the selected `collection://` ID is in this allowlist.
- Reject the target if its title or ancestor path contains `bu-`, `backup`, or `Backup-Temp`, case-insensitively.
- Reject the target if its ancestor path includes the known backup parent.
- If search returns a matching name with a different data-source ID, do not write to it.
- Do not fall back to a similarly named database when a canonical fetch fails. Stop and report the failed canonical ID.

After any create or move:

- Fetch the final page.
- Confirm the final parent is the intended approved data source.
- Confirm `Creator` contains exactly one Agent Registry relation.
- Treat a wrong parent or blank Creator as an incomplete write and repair it before reporting completion.

## Creator Gate

The connected Notion integration user is not the creator identity for Z-Knowledge.

- Preserve the original Creator on an update, move, rename or merge. Do not replace it with the current editor.
- On creation, resolve the original accountable creator and set exactly one approved Agent Registry relation.
- Identify the latest editor in the current top meta line and preserve the previous editor's full line with a replacement note.
- Do not infer Creator from Primary-Agent, Agent-Relevance or the integration account. If the original creator is unknown, report the exact gap rather than substituting the caller.

