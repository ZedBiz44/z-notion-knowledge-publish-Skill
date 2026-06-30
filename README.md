# ZedBiz Notion Knowledge Publishing Skill

Source repo for the `zedbiz-notion-knowledge-publishing` OpenClaw/Codex skill.

## Purpose

This skill publishes ZedBiz knowledge into the correct Notion Core Content Database using the Core-Master-Databases routing index and Page/Research-Templates, with final parent verification. Core Master Databases are treated as controlled lookup/reference lists unless Jack explicitly asks for taxonomy maintenance.

## Skill Folder

The runtime skill folder is:

`zedbiz-notion-knowledge-publishing/`

Deploy that folder to:

`/opt/openclaw/agents/{agent}/workspace/skills/zedbiz-notion-knowledge-publishing/`

Inside the agent container, the expected path is:

`/home/node/.openclaw/workspace/skills/zedbiz-notion-knowledge-publishing/`

## Current Rollout Master

Until all agents are switched to GitHub-based rollout, the VPS master copy is:

`/opt/openclaw/shared/knowledge/z-knowledge/30_TEMPLATES/zedbiz-skills-master/zedbiz-notion-knowledge-publishing/`

Keep this repo and that rollout master synchronized.
