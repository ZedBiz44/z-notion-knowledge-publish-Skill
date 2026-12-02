# Notion Knowledge Publish

This repository is the technical source of truth for `z-notion-knowledge-publish`, which creates, moves, or materially updates verified knowledge records in Notion when publication is authorized and the live schema must be checked.

## Maintained Notion SOP

- [Z-Notion-Knowledge-Publish-Skill-SOP](https://app.notion.com/p/3b2a3e33d5818130b35cd2667cdcd3a1)

Notion maintains the operating SOP; this repository maintains the skill files and supporting resources. Read the complete current skill folder, including the references required by the task. GitHub publication does not prove installation or a live runtime test.


## When to Use This Skill

- Publish a verified, governed knowledge record to the correct Notion destination.
- Move or materially update an existing Notion knowledge page after checking the live database or page schema.
- Apply approved routing, canonical content, and required operating properties to a record.

## When Not to Use It

- Do not use this skill for unverified research, temporary notes, or material that has not been authorized for publication.
- Assume database fields, parent pages, or access permissions without inspecting the live Notion structure.
- Publish restricted, private, or credential-bearing information into an inappropriate workspace location.

## Authoritative Source and Repository Contents

`SKILL.md` is the authoritative runtime guide. The repository root is the authoritative technical source, while operational SOPs or governed business records remain in their approved operational systems.

- `SKILL.md` is the authoritative runtime guide and defines the skill contract.
- `agents/openai.yaml` provides runtime discovery metadata for supported OpenAI-compatible environments.
- `references/` contains focused guidance that the runtime instructions may load when needed.
- `docs/` records implementation, pilot, validation, deployment, or operational context where applicable.
- `scripts/` contains deterministic validation and, where required, package-build helpers.

## Validation and Deployment

Run the repository validation before release or installation. Build a deployable package only when the target runtime or approved rollout requires one.

```bash
python3 <z-ai-skill-developer-root>/scripts/validate_skill.py --repository .
bash scripts/build_package.sh
python3 <z-ai-skill-developer-root>/scripts/validate_skill.py dist/z-notion-knowledge-publish
```

Validate on the actual target runtime after installation. Do not assume discovery paths, credentials, or platform behaviour without checking the live environment.

## Safety and Approval Boundaries

Verify authorization, destination, and live schema before material changes. For Z-Knowledge work, search only approved canonical data sources, preserve source content when required, and confirm record identities before adding relations. Keep secrets out of governed records and obtain required approval for destructive or broadly visible changes.

## Status and Contributions

Keep this README aligned with the actual skill contract and file structure. Make changes through version control, validate them before release, and document material deployment or governance decisions in the repository’s approved records.
