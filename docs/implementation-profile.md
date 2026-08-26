# z-notion-knowledge-publish Implementation Profile

**Status:** Source package standardized; target-platform pilot and VPS1/VPS2 rollout verified on 2026-08-26 MDT.

## Identity and Ownership

| Field | Value |
|---|---|
| Owner | ZedBiz |
| Canonical identifier | `z-notion-knowledge-publish` |
| Authoritative source | [z-notion-knowledge-publish-Skill](https://github.com/ZedBiz44/z-notion-knowledge-publish-Skill) |
| Runtime package | `dist/z-notion-knowledge-publish/` |

## Purpose and Scope

Publish verified governed knowledge records to the approved live Notion data source without writing to backup or ambiguous destinations.

The skill must stay within the authorization conveyed by its invoking task. It does not grant access, approval, publication authority, or permission to alter unrelated systems.

## Platforms and Packaging

| Field | Requirement |
|---|---|
| Shared core | Codex, OpenClaw, and Hermes-compatible `SKILL.md` frontmatter with `name` and `description` only |
| Build command | `bash scripts/build_package.sh` |
| Structural validation | `python3 scripts/validate_skill.py dist/z-notion-knowledge-publish` |
| Regression check | `bash scripts/test_default_package_build.sh` |
| Pilot scope | Inga on VPS1 for live governed publishing and Harry on VPS2 for isolated discovery before VPS2 fleet rollout |

## Operating Controls

Fetch live Notion schema, search candidate records, and create, move, or materially update an authorized governed knowledge record.

Changes to the skill source, production deployment, privileges, secrets, or external integrations require the approval applicable to that environment. Do not treat this profile as a substitute for environment-specific authorization.

## Completion Evidence

| Evidence | Location |
|---|---|
| Source and static validation | [Validation record](validation-record.md) |
| Security and rollback review | [Security and rollback review](security-rollback-review.md) |
| Pilot and trigger evidence | [Pilot and trigger-test record](pilot-test-record.md) |
| VPS2 deployment evidence | [2026-08-26 deployment record](deployment-record-2026-08-26.md) |
| Release source | Git commit and deployment record |
