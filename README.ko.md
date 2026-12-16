# Loom

Loom은 Claude Code와 Codex에서 사람과 에이전트가 함께 소프트웨어를 설계하고 개발하는 플러그인입니다. 다음 변경을 맡은 사람이 이전 대화를 읽지 않아도 코드와 테스트에서 무엇을 왜 결정했는지, 어디까지 바꿀 수 있는지 알 수 있도록 돕습니다.

[English](README.md) | [한국어](README.ko.md)

## 코드와 테스트에 무엇을 남기나요?

사용자는 익숙한 업무 흐름에서 지키려는 목적을 설명합니다. Loom은 같은 조건에서 선택에 따라 결과가 달라지는 지점을 보여줍니다. 합의한 결정은 개발자가 다음에 그 판단을 해야 할 곳에 남깁니다.

- **코드**에서 어느 역할이 무엇을 결정하고 다음 역할이 그 결과를 어떻게 쓰는지 읽을 수 있게 합니다. 같은 개념에는 같은 용어를 쓰고, 인터페이스에서 입력과 결과, 실패와 상태 변화를 예상할 수 있게 합니다.
- **테스트**에서 어떤 목적을 위해 어떤 조건에서 무엇을 기대하는지 보여줍니다. 그 약속을 어기면 검사가 실패하고, 약속을 지키는 다른 구현은 허용하는지 확인합니다.
- **검토**할 때는 코드와 테스트만으로 파악한 의도를 합의와 대조합니다. 이미 결정한 기준과 여전히 사람에게 물어야 할 부분, 실제로 검증한 범위를 구분합니다.

## 필요한 작업을 어떻게 맡기나요?

`work`에 원하는 결과를 말하면 필요한 스킬을 연결합니다. 원인을 물으면 해당 사건에 대해 확인한 근거와 한계를 설명합니다. 테스트만 맡기면 제품 코드를 그대로 두고 테스트에서 드러난 차이를 알립니다. 구현까지 맡기면 달라진 동작과 영향을 받는 기존 경로를 확인합니다.

```mermaid
flowchart TD
  W[work · 요청 범위와 완료 조건] --> U[understand · 현재 동작과 계약]
  U -->|발생한 문제| D[diagnose · 원인과 근거]
  U -->|새로운 선택| A[architect · 목적과 책임]
  D -->|기대 동작 미정| A
  U -->|기존 계약| I[implement · 제품 변경 또는 테스트 작성]
  D -->|수정 요청| I
  A -->|구현 요청| I
  I --> R[review · 의도와 검사 대조]
  R -->|누락 또는 과도한 제약| I
  W -. 근거가 필요할 때 .-> E[explorer · 외부 사례와 적용 조건]
  W -. 판단을 도울 때 .-> V[visualize · 비교와 체험]
  W -. 독자에게 전달할 때 .-> T[write · 독립적으로 읽을 글]
```

설계안을 설명하거나 글을 다듬을 때도 같은 용어와 판단 기준을 씁니다. 독자가 결론을 이해하는 데 필요한 전제와 근거는 본문에 두고, 더 살펴볼 자료를 연결합니다.

## 다음 세션에서 무엇을 이어받나요?

설계 논의 중에는 합의가 이뤄질 때마다 [세션별 논의 폴더](skills/architect/SKILL.md#논의-폴더)에 임시 모델을 갱신합니다. 아젠다에는 미결 질문만 남깁니다. 논의를 멈출 때는 세션을 닫으면 됩니다.

새 세션에서는 이전 논의를 자동으로 읽지 않습니다. 이어가려면 처음 저장할 때 안내받은 폴더 경로 또는 세션 ID와 주제를 지정하세요. 같은 컴퓨터에서 Claude Code와 Codex를 바꿔 써도 됩니다. 이후 변경은 새 세션의 사본에만 반영합니다.

구현 후에는 설계 결정을 코드와 검사에서 확인할 수 있는 부분의 임시 자료만 정리합니다. 남은 질문과 아직 필요한 모델은 보존합니다. 기록의 위치가 궁금하면 [논의 자료 찾기](skills/architect/references/design-artifacts.md)를 참고하세요.

[work](skills/work/SKILL.md) · [understand](skills/understand/SKILL.md) · [diagnose](skills/diagnose/SKILL.md) · [architect](skills/architect/SKILL.md) · [implement](skills/implement/SKILL.md) · [review](skills/review/SKILL.md) · [explorer](skills/explorer/SKILL.md) · [visualize](skills/visualize/SKILL.md) · [write](skills/write/SKILL.md)

## 설치하고 시작하기

**Claude Code**

```bash
claude plugin marketplace add grapgrap/loom
claude plugin install loom@loom-marketplace
```

**Codex**

```bash
codex plugin marketplace add grapgrap/loom
codex plugin add loom@loom-marketplace
```

새 세션을 열고 Claude Code에서는 `/loom:work`, Codex에서는 `$loom:work`와 함께 하려는 일을 적습니다.

### 2.x에서 옮기는 경우

외부 사례를 찾는 `$loom:explore`의 새 이름은 `$loom:explorer`입니다. 동작 변경은 `$loom:work`에서 시작합니다. 결함 조사는 `$loom:diagnose`, 기존 계약에 따른 수정은 `$loom:implement`, 새 제품 결정은 `$loom:architect`가 맡습니다. 3.0에서 독립 스킬 `$loom:verify`, `$loom:coordinate`, `$loom:orchestrate`가 제거되었습니다.
