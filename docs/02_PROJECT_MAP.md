# 02 Project Map

이 문서는 프로젝트 폴더가 각각 무엇을 의미하는지 설명한다.

## 도메인 분리 원칙

```text
Company OS = 도메인 비종속
Creator OS = 도메인 특화
```

예:

```text
creator-001은 음악 크리에이터다.
하지만 회사 전체는 음악 회사가 아니다.
```

새 크리에이터 후보는 오너가 도메인을 제한하지 않는 한 음악에 갇히면 안 된다.

## 가장 큰 구조

```text
회사 원칙
-> 크리에이터 생성
-> 크리에이터별 운영 규칙
-> 게시물 제작 실행
-> 회사 검수
-> 기억 저장
```

## 사람이 보는 폴더

### `company-os/`

회사 헌법이다.

여기에는 특정 게시물 포맷보다 더 높은 원칙이 들어간다.

예:

```text
레퍼런스 없이 시작하지 않는다.
자료 없이 게시물을 만들지 않는다.
출처는 내부에 남기고 공개물에는 드러내지 않는다.
```

### `creator-factory/`

새 크리에이터를 만들지 판단하는 공장이다.

예:

```text
이 크리에이터를 만들 이유가 있는가?
레퍼런스 시장이 있는가?
반복 운영이 가능한가?
전용 Creator OS를 만들 수 있는가?
오너가 도메인을 제한하지 않았다면 여러 도메인에서 후보를 뽑았는가?
```

### `creators/`

실제로 운영할 AI 크리에이터들이 들어 있는 곳이다.

각 크리에이터는 하나의 작은 회사처럼 본다.

예:

```text
creators/creator-001-album-archive-instagram/
```

이 안에서 중요한 곳:

```text
creator-os/ = 이 크리에이터의 정체성, 취향, 포맷 규칙
agent-team/ = 이 크리에이터 전용 에이전트 팀
final-outputs/ = 실제 업로드 후보
runs-index.md = 관련 실행 기록 링크
```

### `production-harness/`

게시물을 만들 때 통과해야 하는 제작 절차다.

예:

```text
Topic Gate
Reference Gate
Material Gate
Caption Package
Music Cue
Quality Gate
Final Output Gate
```

### `company-review-layer/`

회사 최종 검수층이다.

콘텐츠를 직접 만들지 않고, 아래를 확인한다.

```text
Creator OS와 맞는가?
자료가 충분한가?
AI 냄새가 나는가?
판단 로그가 있는가?
메모리에 반영했는가?
```

### `runs/`

모든 실험과 실행 기록이 들어 있다.

중요:

```text
runs/는 최종본 폴더가 아니다.
runs/는 작업 과정과 판단 로그다.
```

### `vaults/99-shared-memory/`

회사 단위 기억 저장소다.

성공/실패/승인/탈락 기준을 저장한다.

예:

```text
이런 사진은 승인.
이런 디자인은 탈락.
이런 캡션은 약함.
이런 게이트는 다음에도 유지.
```

### `second brain/`

프로젝트 바깥으로도 가져갈 수 있는 지식 저장소다.

Obsidian이나 장기 기억처럼 쓰기 위한 공간이다.

### `env/`

로컬 실행이나 로그인 관련 설정이 들어갈 수 있는 민감한 폴더다.

```text
공유 금지.
캡처 금지.
문서화 대상으로 보지 않는다.
```

## 오너가 자주 볼 필요 없는 폴더

아래 폴더들은 내부 시스템 부품에 가깝다.

```text
account-strategy/
creator-lab/
evaluation-system/
learning-loop/
pattern-intelligence/
platform-playbooks/
run-system/
system-check/
```

필요할 때만 본다.

## 최종본과 실험본 구분

최종본:

```text
creators/{creator-id}/final-outputs/
```

실험본:

```text
runs/
```

회사 기억:

```text
vaults/99-shared-memory/
```
