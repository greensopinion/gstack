---
name: gstack
description: Make the gstack skills available in this session.
argument-hint: "[skill]"
disable-model-invocation: true
allowed-tools: Bash(${CLAUDE_SKILL_DIR}/list-skills)
---

# gstack

For the rest of this session, the skills listed below are available. When a
request matches a skill's description, read that skill's `SKILL.md` in full and
follow it. Resolve relative paths in a skill against the directory of its
`SKILL.md`. When a skill refers to another skill by name, use the one in this
list.

!`${CLAUDE_SKILL_DIR}/list-skills`

Skill to start now: $ARGUMENTS

If no skill is named, tell the user in one line that the gstack skills are
available, and wait for a request.
