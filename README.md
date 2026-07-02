# Agentic SaaS Factory Skills

Public, generic AI-agent skills for building small SaaS products and internal business tools with a safer workflow:

- autonomous execution loop;
- market and MVP factory;
- defensive security gate inspired by DeepSec-style reviews;
- go/no-go discipline before spending too much time on a weak idea.

These skills are Markdown instructions intended for agentic coding tools such as Codex, Claude Code, or any tool that supports a `SKILL.md` convention.

## Skills

| Skill | Path | Purpose |
|---|---|---|
| SaaS Factory + Boucle + DeepSec | `skills/saas-factory-boucle-deepsec/SKILL.md` | Complete orchestration skill: market analysis, MVP spec, build loop, security gate, final verdict. |
| Boucle autonome | `skills/boucle-autonome/SKILL.md` | Autonomous closed-loop protocol for verifiable tasks. |
| SaaS Factory | `skills/saas-factory/SKILL.md` | Market scoring, wedge, product spec, technical spec, build plan and go/no-go. |
| DeepSec Security Gate | `skills/deepsec-security-gate/SKILL.md` | Defensive pre-release checklist for AI-generated apps. |

## Install

Copy the skill folder you want into your agent's skills directory.

For Codex:

```txt
~/.codex/skills/saas-factory-boucle-deepsec/SKILL.md
~/.codex/skills/boucle-autonome/SKILL.md
~/.codex/skills/saas-factory/SKILL.md
~/.codex/skills/deepsec-security-gate/SKILL.md
```

For Claude Code or another agent that supports skills:

```txt
~/.claude/skills/saas-factory-boucle-deepsec/SKILL.md
~/.claude/skills/boucle-autonome/SKILL.md
~/.claude/skills/saas-factory/SKILL.md
~/.claude/skills/deepsec-security-gate/SKILL.md
```

Restart the agent after copying the files.

## Example Prompt

```txt
Use the saas-factory-boucle-deepsec skill.

Idea: [describe your SaaS or internal tool idea]
Target: [who uses it / who pays]
Goal: analyze the market, propose an MVP, build iteratively, and pass the security gate.
Constraints: no plaintext secrets, no irreversible action, defensive security review required.
```

## Safety Scope

This repository is defensive and product-oriented.

It does not contain:

- credentials;
- infrastructure details;
- private server paths;
- private workflows;
- customer or user data;
- exploit instructions;
- instructions for attacking third-party systems.

The security gate is a checklist for your own code, your own applications, and authorized test environments only.

## Attribution

See [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md).

## License

MIT. See [LICENSE](LICENSE).

