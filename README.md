# claim-verification

A vendor-neutral **Agent Skill** for verifying second-hand information — tweets, hot-takes, news, research notes, and *other AIs' conclusions* — instead of taking them at face value.

It turns "this person/tweet/AI says X" into a disciplined process: **decompose → triage → verify against primary sources → label → log**.

## Why

LLMs and humans both tend to accept plausible-sounding claims, especially when "another AI already concluded it." But long theses are usually **true-skeleton + false-details** mixed together. This skill encodes a repeatable workflow and a checklist of the most common distortion patterns so claims get verified instead of amplified.

## What it gives the agent

- **5-step workflow**: decompose → triage → verify → label → log
- **Evidence ladder** (S/A/B/C): only primary sources count as "fact"; *another AI's output is a lead list, not evidence*
- **8 distortion patterns** to flag: misattribution, circular citation, inference→fact, selective framing, stale data, marketing≠contract, unverified magnitude, conflation
- **Confidence labels**: ✅ confirmed / 🟡 partial / 🔴 wrong / ⚠️ unverified
- **Relationship-strength tiers**: contract > stake > partnership PR > demo > rumor
- **Three self-checks** before concluding (designed to also work as an always-apply rule)
- **Output template**: a verification matrix

## Install

This is a standard `SKILL.md`. Drop it into any agent's skills directory.

```bash
# Cursor (personal / global)
mkdir -p ~/.cursor/skills/claim-verification
cp SKILL.md ~/.cursor/skills/claim-verification/

# Claude Code
mkdir -p ~/.claude/skills/claim-verification
cp SKILL.md ~/.claude/skills/claim-verification/

# Project-scoped (shared via the repo)
mkdir -p .cursor/skills/claim-verification
cp SKILL.md .cursor/skills/claim-verification/
```

Works with any agent that supports the `SKILL.md` convention (Cursor, Claude Code, Codex, etc.).

## Skill vs Rule

A skill is **loaded at the agent's discretion** based on its description — powerful, but not guaranteed to trigger every time. To *guarantee* the self-checks run, pair this skill with a short **always-apply rule** (workspace `.cursor/rules/` for one workspace, or a User Rule for all conversations) that restates the three checks. Skill = detailed playbook; Rule = always-on hook.

## License

[MIT](LICENSE)
