# Installation

## Codex

Create one folder per skill:

```txt
~/.codex/skills/saas-factory-boucle-deepsec/SKILL.md
~/.codex/skills/boucle-autonome/SKILL.md
~/.codex/skills/saas-factory/SKILL.md
~/.codex/skills/deepsec-security-gate/SKILL.md
```

Copy each `SKILL.md` into the matching folder, then restart Codex.

## Claude Code or Other Agents

Use the equivalent skills directory supported by your tool. For example:

```txt
~/.claude/skills/saas-factory-boucle-deepsec/SKILL.md
```

If your tool does not support skills, paste the content of the relevant `SKILL.md` into your project instructions or agent memory.

## Recommended First Run

```txt
Use the saas-factory-boucle-deepsec skill.

Idea: a booking tool for independent hair salons.
Target: independent salon owners.
Goal: decide whether this is worth building, propose an MVP, and only then start implementation.
Constraints: no plaintext secrets, no emails to real users, no deployment without rollback, defensive security gate required.
```

