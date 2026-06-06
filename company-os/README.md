# Company OS

Company OS는 Copy-First Creator Company의 운영 기준이다.

목표는 매번 사용자가 직접 감수하지 않아도, 에이전트가 기준에 맞게 크리에이터를 만들고 운영할 수 있는 구조를 만드는 것이다.

## Core Position

```text
Original-First X
Reference-First O
Copy-First O
Source-Backed O
Source-Visible X
```

우리는 빈 페이지에서 새로 창작하지 않는다.
레퍼런스와 기존 반응에서 배우고, 내부 출처를 기반으로 계정의 일관된 목소리로 재구성한다.

## Documents

1. [Company Identity](./01-company-identity.md)
2. [Core Operating Principle](./02-core-operating-principle.md)
3. [What We Never Do](./03-what-we-never-do.md)
4. [Reference Standard](./04-reference-standard.md)
5. [Copy Boundary](./05-copy-boundary.md)
6. [Good Content Standard](./06-good-content-standard.md)
7. [AI Smell Standard](./07-ai-smell-standard.md)
8. [Creator Evaluation Standard](./08-creator-evaluation-standard.md)
9. [Tooling Weapons Stack](./09-tooling-weapons-stack.md)
10. [Scope Registry](./10-scope-registry.md)
11. [Reference Sensibility and Style Mode](./11-reference-sensibility-and-style-mode.md)
12. [Autonomous Creator Operation Standard](./12-autonomous-creator-operation-standard.md)
13. [Creator Company Operating System v1.0](./13-creator-company-operating-system-v1.md)
14. [Creator Company Architecture v2.0](./14-creator-company-architecture-v2.md)
15. [Domain-Agnostic Creator Company Rule v1](./15-domain-agnostic-creator-company-rule.md)
16. [Professional Scoring Layer v0.4](./16-professional-scoring-layer-v0.4.md)
17. [Reference Operating System v0.1](./17-reference-operating-system-v0.1.md)

## v1.0 Operating System

Company OS v1.0 separates the work into three layers:

```text
Company OS
-> Creator OS
-> Production Run
```

The core change is that the company no longer starts from "make a post."
It starts from:

```text
reference-backed creator direction
-> topic gate
-> material gate
-> copy/caption
-> final output gate
```

Required gates:

```text
No Reference, No Topic.
No Topic Gate, No Run.
No Material Gate, No Copy.
No Final Output Gate, No Final Output.
No Decision Report, No Learning.
No Agent Reason, No Approval.
```

## v1.1 Decision Logging Layer

v1.1 adds owner-mode operation and agent judgment logging.

The owner can give a small direction, then agents must record why they passed, held, rejected, selected, or rewrote each part of the run.

## v1.2 Autonomous Run Layer

The owner should not be asked for routine production choices.

```text
Owner gives direction.
Agents continue through reference, material, copy, caption, music cue, scoring, rejection, and memory.
The owner sees final candidates, hold decisions, upload decisions, and decision summaries.
```

Official rule:

```text
production-harness/autonomous-run-mode-v1.md
```

## v1.3 Agent Review Board Layer

Autonomous runs must improve internally before the owner sees the work.

```text
No Owner Ask Between Agents.
No Internal Debate, No Final Candidate.
No First Draft To Owner.
No Final Candidate Without Final Director Decision.
```

Official rules:

```text
production-harness/agent-handoff-protocol-v1.md
production-harness/internal-review-board-v1.md
production-harness/multi-pass-revision-loop-v1.md
```

Required production artifact:

```text
AGENT_DECISION_REPORT.md
```

## v2.0 Creator Company Architecture

v2.0 separates the company into five durable layers:

```text
Company OS
-> Creator Factory
-> Creator OS
-> Creator Agent Team
-> Company Review Layer
-> Approved / Rejected Memory
```

Core rule:

```text
Company OS does not make formats.
Company OS creates Creator OS instances and Creator Agent Teams that can make their own formats.
```

Required gates:

```text
No New Creator Without Owner Direction Alignment.
No Creator OS Before Owner Alignment.
No Creator OS, No Production Run.
No Dedicated Agent Team, No Creator Launch.
No Creator OS Fit, No Approval.
No RUN_AGENT_DECISION_SUMMARY.md, No Company Approval.
```

## Owner-Guided Creator Creation

New creators are not created by agent impulse.

Before a new creator folder is created, the owner and agent must align on:

```text
market
platform
reference world
creator feeling
operation difficulty
why this creator should exist
```

The official protocol lives in:

```text
creator-factory/owner-guided-creator-creation-protocol-v1.md
```

## Domain-Agnostic Company Rule

The company is not a music company.

```text
Music is only the first creator category.
Company identity is Copy-First Creator Infrastructure.
Creator category is variable.
```

When the owner asks for Shorts/Reels creators, interpret that as a platform or format preference, not a music-domain restriction.

Official rule:

```text
company-os/15-domain-agnostic-creator-company-rule.md
```

## v0.4 Professional Scoring Layer

v0.4는 오너의 추상 피드백을 점수, 탈락 조건, 수정 우선순위로 번역한다.

```text
No Vague Review Without Score.
No Score Without Reason.
No Reason Without Revision Priority.
No Approval Without Scorecard.
No Rejection Without Memory.
```

Required run artifacts:

```text
POST_SCORE_REPORT.md
CARD_SCORE_TABLE.md
KILL_CRITERIA_CHECK.md
REVISION_PRIORITY.md
```

Official rule:

```text
company-os/16-professional-scoring-layer-v0.4.md
```

## Reference Operating System v0.1

Reference Operating System v0.1 turns references into production commands.

```text
No Reference Post Card, No Borrow Recipe.
No Borrow Recipe, No Candidate.
No Primary Reference, No Draft.
No Reference Fidelity Score, No Approval.
```

Official rule:

```text
company-os/17-reference-operating-system-v0.1.md
```

## Autonomy Goal

최종 목표:

```text
다음 크리에이터부터는 사용자의 참관 없이도
에이전트가 레퍼런스 조사, 계정 방향성, 후보 생성, 검수, 승인/탈락 기록, 최종 패키징까지 수행한다.
```

사용자는 모든 세부 단계에 참관하지 않는다.
사용자는 방향성, 예외, 최종 승인만 본다.
