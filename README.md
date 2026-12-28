# personal-skills

My personal Claude skills. Each skill has its own folder with a `SKILL.md` file.

## Skills

| Skill | What it does |
|---|---|
| [mac-disk-cleanup](mac-disk-cleanup/SKILL.md) | Frees up disk space on my MacBook: measures first, clears safe caches, asks before the rest |

## Add or change a skill

1. Edit `<skill-name>/SKILL.md`, or create a new folder with its own `SKILL.md`.
2. Keep the `name` and `description` at the top of the file. Claude uses the description to decide when to use the skill.
3. Add new skills to the table above.
4. Commit and push:

```bash
git add .
git commit -m "Update skills"
git push
```

## Use in Claude Code

Link a skill once from the root of this repo. Later edits here then apply to Claude Code too.

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/mac-disk-cleanup" ~/.claude/skills/mac-disk-cleanup
```

## Use in the Claude app

The Claude app keeps its own copy, so pushing to GitHub does not update it. After changing a skill here, update it in the app as well.
