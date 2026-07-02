# Workflow Spec Template

Use this when a loop needs to be clarified before becoming a skill.

```markdown
# <Workflow Name>

## Loop
What repeated activity this captures.

## Trigger
Event or schedule that starts a run.

## Inputs
Files, messages, URLs, directories, credentials, or user decisions required.

## Outputs
Concrete artifacts produced, including paths or naming rules.

## Steps
1. First action.
2. Next action.
3. Final action.

## Checkpoints
Where the user must decide or verify. Push these as late as possible.

## Brief
What the agent should show at each checkpoint: concise summary, recommendation, and links/paths to produced assets.

## Validation
How the agent knows the run succeeded.

## Failure Recovery
Common failures and what to do before asking the user.

## Open Questions
Only questions that block implementation.
```

Completion criterion: an implementer agent can build or run this workflow without asking another question.
