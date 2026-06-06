# Creator Factory

Creator Factory is the layer that creates new AI-agent creators.

It is not a production run.
It decides whether a creator deserves to exist.

## Responsibilities

```text
define creator candidate
check reference market
check platform fit
check format fit
check agent-team requirements
check growth or monetization logic
check domain spread when owner did not restrict domain
approve, hold, or reject creator creation
```

## Required Inputs

```text
owner direction
reference market notes
platform target
creator category
example accounts or content types
expected production format
```

## Required Outputs

```text
creator-candidate-brief.md
factory-gate-report.md
creator-os draft
agent-team draft
domain spread check
creation decision
```

## Core Rules

```text
No Reference, No Creator.
No Market, No Creator.
No New Creator Without Owner Direction Alignment.
No Creator OS Before Owner Alignment.
No Domain Lock Without Owner Domain Restriction.
No Creator OS, No Production Run.
No Dedicated Agent Team, No Creator Launch.
```

## Owner-Guided Creator Creation

새 크리에이터는 에이전트가 혼자 확정하지 않는다.

```text
candidate proposal
-> owner direction alignment
-> narrowed recommendation
-> Creator Factory Gate
-> Creator OS draft
-> Agent Team draft
-> first autonomous trial
```

See:

```text
owner-guided-creator-creation-protocol-v1.md
```

## Domain-Agnostic Candidate Spread

If the owner asks for a new creator but does not explicitly name a domain, Creator Factory must propose candidates across multiple domains.

```text
platform preference is not domain restriction
shorts/reels preference is not music restriction
creator-001 music rules do not define company identity
```

See:

```text
domain-agnostic-candidate-spread-rule-v1.md
```

## Relationship To Company OS

Company OS defines how the company operates.
Creator Factory decides which creators should be created under that operating system.

Company OS does not decide Instagram or Shorts details.
Creator Factory routes those details into Creator OS.
