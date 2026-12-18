# Triage Labels

## Canonical labels

| Role | Label | Meaning |
|---|---|---|
| Needs triage | needs-triage | Waiting for maintainer evaluation |
| Needs information | needs-info | Waiting for additional information |
| Ready for agent | ready-for-agent | Fully specified and ready for an AI agent |
| Ready for human | ready-for-human | Requires human implementation or judgment |
| Won't fix | wontfix | Will not be actioned |

## Rules

- Use the canonical label names exactly.
- Every triaged issue should have one state label.
- Do not assign conflicting state labels.
- An unlabeled issue normally starts at needs-triage.
- When additional information is received, move needs-info back to needs-triage.
- Ask the maintainer before applying an unusual or conflicting transition.

## Category labels

Use bug for defects and enhancement for new features or improvements.
Category labels are separate from state labels.
