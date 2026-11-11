# AGENTS.md

This is a published Obsidian knowledge vault.

The Obsidian vault root is this folder (the directory containing this `AGENTS.md`), not the Content-Published parent.

## Local skills

Canonical skills live in the Content-Published parent:

`../.agents/skills/`

This vault's `.agents/skills/` folders are pointers. Each local `SKILL.md` refers to the matching root `SKILL.md`.

When asked about local skills, or what AI can do at this vault or knowledge base:

1. List this vault's `.agents/skills/` at query time. Do not hardcode the skill list.
2. For each listed skill, read the local `SKILL.md` pointer, then read the root `SKILL.md` it refers to (name, description, and when to use it).
3. Answer from those live folders so new or removed skills are reflected automatically.
4. If a listed skill matches the current task, follow the root `SKILL.md`, not the pointer. If a local `SKILL.md` is not a pointer, follow the local file.

If both a Content-Published root skill and this vault's pointer appear, use the root skill.

When adding or changing a shared skill, edit the root `SKILL.md` in `../.agents/skills/`. Update this vault's pointer only if the skill `name` or `description` changed, or to add a new pointer folder.
