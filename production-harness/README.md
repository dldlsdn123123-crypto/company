# Production Harness

## 2026-06-04 Additions

```text
reference-style-template-lock.md
```

This rule requires visual agents to use a locked reference-style template instead of designing each card freely.

## 2026-06-05 Addition

```text
reference-operating-system-v0.1.md
reference-post-card-template.md
borrow-recipe-template.md
reference-fidelity-scorecard.md
reference-misuse-list.md
autonomous-run-mode-v1.md
agent-handoff-protocol-v1.md
internal-review-board-v1.md
multi-pass-revision-loop-v1.md
```

Reference Gate checks whether enough references exist.
Reference OS converts those references into concrete production rules.

```text
No Reference Post Card, No Borrow Recipe.
No Borrow Recipe, No Candidate.
No Primary Reference, No Draft.
No Reference Fidelity Score, No Approval.
```

Autonomous Run Mode makes owner input lighter:

```text
Owner gives direction.
Agents continue through gates without asking for micro-decisions.
If production is blocked, the agent writes the reason and next action instead of forcing a weak output.
```

See: [Autonomous Run Mode v1](./autonomous-run-mode-v1.md)

Autonomous Agent Review Board makes agents improve work before the owner sees it:

```text
No Owner Ask Between Agents.
No Internal Debate, No Final Candidate.
No First Draft To Owner.
No Final Candidate Without Final Director Decision.
```

See:

```text
agent-handoff-protocol-v1.md
internal-review-board-v1.md
multi-pass-revision-loop-v1.md
```

## v2.0 Relationship

Production Harness is no longer the place that invents a creator's format from scratch.

It receives rules from:

```text
Company OS
-> Creator Factory
-> Creator OS
-> Creator Agent Team
```

Then it runs:

```text
Topic Gate
-> Reference Gate
-> Reference Operating System
-> Material Gate
-> Copy / Caption / Music Cue
-> Quality Gate
-> Company Review Layer
-> Final Package
-> Memory Update
```

Required v2.0 rule:

```text
No Creator OS Fit, No Approval.
No RUN_AGENT_DECISION_SUMMARY.md, No Company Approval.
```

## Export Cleanup Rule

Active export folders must not keep rejected outputs.

```text
If it is not selected, it should not remain in export.
Rejected exports must be recorded with a reason, then deleted or moved to _rejected-archive/.
Approved, current, and explicitly conditional candidates are the only outputs allowed to remain in active export folders.
```

See: [Export Cleanup Rule](./export-cleanup-rule.md)

## Rights Risk Operating Policy

Rights risk is recorded, but it is not always an automatic rejection reason.

For non-commercial account tests, promotional/editorial posts, and creator-development prototypes, the operator may choose to proceed with `Risk-Accepted` images.

See: [Rights Risk Operating Policy](./rights-risk-operating-policy.md)

## Product Design Layer

Product Design Layer defines the creator as a product before the harness judges individual outputs.

It answers:

```text
Who is this creator for?
Why would someone follow it?
What promise does the account repeat?
Does each post strengthen the account's product identity?
```

See:

```text
product-design-layer.md
creator-product-brief-template.md
post-role-system.md
```

## End Of Work Checklist

Every meaningful run should end with a Second Brain sync decision.

Use this checklist whenever a task creates:

```text
important decisions
approved styles
rejected patterns
final outputs
creator definition changes
harness rule changes
```

See: [End Of Work Checklist](./end-of-work-checklist.md)

## Photo Procurement Loop

Photo-first creators must approve usable photo assets before drafting or exporting a carousel.

```text
No Approved Photo Queue, No Carousel.
Media article images are internal references until cleared.
Hold images do not count toward build readiness.
```

See: [Photo Procurement Loop](./photo-procurement-loop.md)

Production Harness는 레퍼런스, 패턴 카드, 크리에이터 방향성, 플랫폼 문법을 실제 게시 후보로 바꾸는 작업 공간이다.

## v0.1 Flow

```text
Pattern Card
+ Creator Variant
+ Platform Playbook
+ Account Direction
+ Reference Sensibility Audit
-> Content Candidate
-> Format Draft
-> Reels / Shorts / Carousel / Caption
-> Editorial Review
-> Evaluation System
-> Final Package
```

## v0.2 Flow

v0.2부터는 Final Package 앞에 Professional Quality Layer가 추가된다.

```text
Content Candidates
-> Professional Quality Layer v0.2
-> Approved Candidates
-> Final Package
```

Professional Quality Layer v0.2의 목적:

```text
후보를 최소 20개 만든다.
Copy/Art/Platform/Creative Director 관점으로 검수한다.
최종 후보를 3개 이하로 압축한다.
탈락 후보의 이유를 기록한다.
승인 후보의 게시 가능 이유를 기록한다.
승인/탈락 기억을 shared memory에 반영한다.
```

## v0.3 Flow

v0.3부터는 Professional Quality Layer 뒤에 Professional Development Loop가 추가된다.

```text
Content Candidates
-> Professional Quality Layer v0.2
-> Professional Development Loop v0.3
-> Final Lock
-> Final Package
```

Professional Development Loop v0.3의 목적:

```text
한 번 통과한 후보를 그대로 최종본으로 잠그지 않는다.
에이전트 회의가 반드시 재작성 명령으로 끝나게 한다.
2차 후보를 만들고 1차 약점이 해결됐는지 확인한다.
최종 잠금 전 최소 한 번의 개선 라운드를 강제한다.
```

See: [Professional Development Loop v0.3](./professional-development-loop-v0.3.md)

## v0.4 Professional Scoring Layer

v0.4 adds quantified review after draft output and before final review.

```text
Content Candidates
-> Professional Quality Layer v0.2
-> Professional Development Loop v0.3
-> Professional Scoring Layer v0.4
-> Revision Priority
-> Company Review Layer
-> Final Lock
-> Final Package
```

The purpose is to translate vague owner feedback into score categories.

```text
good / bad / no taste / AI smell / student assignment
-> score category
-> kill criteria
-> revision priority
-> memory update
```

Required scoring files:

```text
POST_SCORE_REPORT.md
CARD_SCORE_TABLE.md
KILL_CRITERIA_CHECK.md
REVISION_PRIORITY.md
```

See:

```text
scoring-system-v1.md
kill-criteria-v1.md
ai-smell-index-v1.md
post-score-report-template.md
card-score-table-template.md
kill-criteria-check-template.md
revision-priority-template.md
```

## v1.1 Decision Logging Layer

v1.1 makes agent judgment visible.

```text
Owner Input
-> Autonomous Agent Run
-> Output
-> AGENT_DECISION_REPORT.md
-> Owner Feedback
-> Harness Patch
-> Rerun
```

Core rules:

```text
No Decision Report, No Learning.
No Agent Reason, No Approval.
```

See:

```text
owner-input-mode.md
reference-gate.md
agent-decision-report-v1.md
harness-feedback-loop-v1.md
```

## v1.0 Operating Flow

v1.0 turns the harness from a post generator into a production control system.

```text
Run Brief
-> Topic Gate
-> Reference Gate
-> Material Gate
-> Card Arc
-> Card Copy
-> Caption Package
-> Music Cue
-> Quality Gate
-> Final Output Gate
-> Final Package
-> Memory Update
```

Core rules:

```text
No Topic Gate, No Run.
No Material Gate, No Copy.
No Approved Material, No Carousel.
No Final Output Gate, No Final Output.
```

See:

```text
topic-gate.md
material-gate.md
production-run-order-v1.md
final-output-definition-v1.md
agent-role-map-v1.md
```

## Core Documents

1. [Content Candidate](./content-candidate.md)
2. [Format Draft](./format-draft.md)
3. [Reels Script](./reels-script.md)
4. [Shorts Script](./shorts-script.md)
5. [Carousel Outline](./carousel-outline.md)
6. [Caption Package](./caption-package.md)
7. [Editorial Review](./editorial-review.md)
8. [Final Package](./final-package.md)
9. [Visual Reverse Engineering Rule](./visual-reverse-engineering.md)
10. [Prompt Structuring Rule](./prompt-structuring-rule.md)
11. [Professional Quality Layer v0.2](./professional-quality-layer-v0.2.md)
12. [Professional Development Loop v0.3](./professional-development-loop-v0.3.md)
13. [Creator Run Autonomy Checklist](./creator-run-autonomy-checklist.md)
14. [Topic Gate](./topic-gate.md)
15. [Reference Gate](./reference-gate.md)
16. [Material Gate](./material-gate.md)
17. [Production Run Order v1](./production-run-order-v1.md)
18. [Final Output Definition v1](./final-output-definition-v1.md)
19. [Agent Role Map v1](./agent-role-map-v1.md)
20. [Owner Input Mode v1.1](./owner-input-mode.md)
21. [Agent Decision Report v1.1](./agent-decision-report-v1.md)
22. [Harness Feedback Loop v1.1](./harness-feedback-loop-v1.md)

## Required v0.2 Output Files

각 실행 폴더는 아래 파일을 생성해야 한다.

```text
11_professional_review.md
12_rewrite_notes.md
13_approved_candidates.md
14_rejected_candidates.md
```

## Required v0.3 Output Files

v0.3 실행 폴더는 아래 파일을 추가로 생성해야 한다.

```text
15_development_room_brief.md
16_round_01_agent_debate.md
17_round_01_rewrite_orders.md
18_round_02_candidates.md
19_round_02_review.md
20_final_development_lock.md
21_memory_update.md
```

여러 라운드가 예상되면 `development-room/` 하위 폴더 구조를 사용해도 된다.

## Required v1.0 Output Files

Every production run should create or intentionally mark these files:

```text
00_run_brief.md
01_topic_gate.md
02_reference_gate.md
03_material_source_queue.md
04_material_candidate_audit.md
05_selected_material_map.md
06_rejected_materials.md
07_card_arc.md
08_card_copy.md
09_caption_package.md
10_music_cue.md
11_quality_gate.md
12_final_output_gate.md
13_final_package.md
AGENT_DECISION_REPORT.md
RUN_AGENT_DECISION_SUMMARY.md
14_memory_update.md
```

If a gate fails, the run stops there and records the failure reason.
Do not continue by filling weak material with generic copy or decorative design.

## Required Questions

모든 결과물은 아래 질문을 통과해야 한다.

```text
어떤 레퍼런스에서 출발했는가?
어떤 패턴을 가져왔는가?
계정 방향성과 맞는가?
자료가 충분히 강한가?
문장이 자료를 설명만 하고 있지 않은가?
플랫폼 문법에 맞는가?
AI 냄새가 나는가?
광고 냄새가 나는가?
게시 후보로 남길 이유가 있는가?
탈락한다면 왜 탈락하는가?
회의가 실제 재작성 명령으로 이어졌는가?
2차 후보가 1차 약점을 해결했는가?
최종 잠금 전 개선 근거가 있는가?
```

## Out of Scope

```text
자동 게시
자동 크롤링
Canva/Figma 자동 디자인
영상 자동 렌더링
플랫폼 API 연결
```
