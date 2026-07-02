# Skill Spec Guide

Use this when converting a workflow spec into a Codex skill.

## Shape

Create:

```text
<skill-name>/
  SKILL.md
  agents/openai.yaml          optional, recommended
  references/*.md             optional, only for conditional detail
  scripts/*                   optional, only for deterministic automation
  assets/*                    optional, only for reusable output resources
```

Do not add README, changelog, installation guide, or other auxiliary docs unless the user explicitly asks.

## SKILL.md Frontmatter

```yaml
---
name: <hyphen-case-name>
description: Use when the user wants... Include concrete trigger phrases and task shapes.
---
```

The description is the invocation surface. Make it specific enough for future Codex sessions to pick the skill automatically.

## Body

Keep only the execution-critical material:

1. What the skill does.
2. The ordered workflow.
3. Branching rules.
4. Validation criteria.
5. Pointers to references when needed.

Prefer strong completion criteria over generic advice.

## References

Move details to `references/` when they are:

- Long examples.
- Domain vocabulary.
- Templates.
- Provider-specific instructions.
- Rare branches.

The main `SKILL.md` must say exactly when to read each reference.

## Validation Checklist

- `SKILL.md` exists.
- Frontmatter includes `name` and `description`.
- Description includes real trigger language.
- Referenced files exist.
- The workflow has a checkable completion condition.
- The skill does not depend on hidden chat context.
- New local skills are placed under `C:\Users\gongjx\.codex\skills`.
