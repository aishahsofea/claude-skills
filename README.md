# claude-skills

A personal collection of [Claude Code](https://claude.com/claude-code) agent skills — practical, checklist-style playbooks for recurring engineering tasks. Structure inspired by [mattpocock/skills](https://github.com/mattpocock/skills).

## Skills

| Skill | Description |
| --- | --- |
| [plain-english](skills/plain-english/SKILL.md) | Catches dense, over-qualified "AI voice" prose in docs. A fresh-context subagent flags passages instead of rewriting them, then three checks confirm a rewrite was a real cut and not a reword. |
| [prompt-playbook](skills/prompt-playbook/SKILL.md) | Checklist methodology for writing, iterating on, and evaluating LLM/agent prompts — evals before edits, avoiding overfitting to old guardrails, tool use vs. instructions, and the generate-evaluate-repair loop. |

## Installing a skill

Copy the skill's directory into your global skills folder:

```bash
cp -r skills/<skill-name> ~/.claude/skills/<skill-name>
```

Or clone this whole repo and symlink individual skills:

```bash
git clone https://github.com/aishahsofea/claude-skills.git
ln -s "$(pwd)/claude-skills/skills/prompt-playbook" ~/.claude/skills/prompt-playbook
```

## Adding a new skill

Each skill lives in its own directory under `skills/` with a `SKILL.md` (frontmatter: `name`, `description`) and optional reference files or scripts. See existing skills for the format.

## License

MIT — see [LICENSE](LICENSE).
