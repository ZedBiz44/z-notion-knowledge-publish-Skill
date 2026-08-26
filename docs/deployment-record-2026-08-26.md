# 2026-08-26 VPS2 Deployment Record

## Scope

- Targets: Harry, Frank, and Suzy on VPS2.
- Changed: `skills.entries.notion.enabled` in each `openclaw.json`; canonical `z-notion-knowledge-publish` runtime package.
- Deleted: each exact `backups/autonomy-fix-20260720` tree containing obsolete skill backups.
- Excluded: all core Markdown content. No `AGENTS.md`, `TOOLS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md`, `HEARTBEAT.md`, or KEY file was edited.

## Pilot

Harry was changed and restarted first. Verification showed:

- generic `notion`: disabled, ineligible, not model-visible;
- governed publisher: eligible and model-visible;
- fresh session listed only `z-notion-knowledge-publish`;
- normal `READY` response;
- zero tool failures.

Frank and Suzy were changed only after Harry passed.

## Fleet Verification

- All three publisher packages have the same Git blob hashes.
- All publisher source files match the authoritative GitHub package used for deployment.
- All three services are active after restart.
- All three generic Notion skills are disabled and invisible.
- All three governed publishers are eligible and visible from canonical workspace paths.
- Backup directories contain zero `SKILL.md` or `SKILL.md.bak-*` files.
- Before/after hashes prove every core Markdown file was unchanged.

## Functional Evidence

Jack reported that his post-repair Inga test works correctly. That closes the live governed-publishing behavior concern that remained after the earlier OAuth read-only proof.

## Tracking

- Fleet issue: https://github.com/ZedBiz44/ZedBiz-openclaw-ai-agents-vps1-vps2/issues/179
- Notion audit: https://app.notion.com/p/3c7a3e33d5818147b828c03f1d846a34
- 2026-08-26 Tech Updates journal: https://app.notion.com/p/3c8a3e33d58181839bfde0d6fbc50bd4
