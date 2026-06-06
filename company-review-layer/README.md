# Company Review Layer

Company Review Layer is the final company-level quality supervisor.

It does not create content.
It checks whether a creator team's output deserves approval, hold, rejection, or memory update.

## Responsibilities

```text
audit reference discipline
audit source discipline
audit creator OS fit
audit material strength
audit copy boundary
audit AI smell and ad smell
audit platform fit
confirm rejection memory
confirm RUN_AGENT_DECISION_SUMMARY.md
send failures back to the right agent or gate
```

## Review Inputs

```text
Creator OS
Creator Agent Team output
candidate files
rejected candidates
AGENT_DECISION_REPORT.md
RUN_AGENT_DECISION_SUMMARY.md
memory update draft
```

## Review Outputs

```text
COMPANY_APPROVED
COMPANY_HOLD
COMPANY_REJECTED
RETURN_TO_AGENT
MEMORY_UPDATE_REQUIRED
```

## Core Rule

```text
Company Review is not a creator.
Company Review is a supervisor.
```
