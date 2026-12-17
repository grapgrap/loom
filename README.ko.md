# Loom

Loom은 Claude Code와 Codex에서 에이전트와 함께 소프트웨어를 설계하고 개발할 때 쓰는 플러그인입니다. 설계 결정과 그 이유를 코드와 테스트에 담아 다음 사람이 이전 대화를 읽지 않고도 무엇을 지키고 어디까지 바꿀지 판단하도록 돕습니다.

[English](README.md) | [한국어](README.ko.md)

## 설치하고 시작하기

사용하는 도구에 맞는 명령을 실행한 뒤 새 세션을 여세요.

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

Claude Code에서는 `/loom:work`, Codex에서는 `$loom:work`로 시작하세요. 원하는 결과를 설명하고 작업을 어디까지 맡길지 알려 주면 [work](skills/work/SKILL.md)가 필요한 스킬을 고릅니다.

## 어디까지 맡길 수 있나요?

| 맡긴 일                                      | Loom이 하는 일                                                                                         |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [현재 동작 설명](skills/understand/SKILL.md) | 실제 업무 흐름을 따라가며 각 단계에서 쓰는 용어의 뜻과 지켜야 할 약속을 설명합니다.                    |
| [원인 조사](skills/diagnose/SKILL.md)        | 해당 사건의 기록으로 어디까지 설명할 수 있고 무엇을 더 확인해야 하는지 밝힙니다.                       |
| [설계](skills/architect/SKILL.md)            | 같은 조건에서 선택에 따라 결과가 달라지는 지점을 보여주고, 합의한 동작과 책임을 모델로 확인합니다.     |
| [테스트 작성](skills/implement/SKILL.md)     | 제품 코드는 그대로 두고 테스트를 작성합니다. 실제 동작이 기대와 다르면 그 차이를 알립니다.             |
| [제품 변경](skills/implement/SKILL.md)       | 합의한 동작을 구현하고 변경한 부분과 영향을 받는 기존 경로를 검사합니다.                               |
| [검토](skills/review/SKILL.md)               | 코드와 테스트에서 읽은 의도를 합의와 대조합니다. 검토만 맡기면 발견한 문제와 근거를 설명하고 마칩니다. |
| [선행 사례 조사](skills/explorer/SKILL.md)   | 다른 곳에서 검증한 방법을 현재 제품에 적용할 조건과 비용을 비교합니다.                                 |
| [시각화](skills/visualize/SKILL.md)          | 그림이나 표, 직접 써 볼 수 있는 시제품으로 선택에 따라 무엇이 달라지는지 보여줍니다.                   |
| [글쓰기와 퇴고](skills/write/SKILL.md)       | 이전 논의를 모르는 독자도 판단할 수 있게 전제와 근거를 본문에 담고, 더 살펴볼 자료를 연결합니다.       |

## 코드와 테스트에 무엇을 남기나요?

- **코드**에서는 누가 무엇을 결정하고 다음 역할이 그 결과를 어떻게 쓰는지 보여줍니다. 같은 개념에는 같은 업무 용어를 씁니다. 인터페이스는 호출부부터 써 보며 설계합니다. 이름과 타입만으로 필요한 입력과 실패 조건, 성공한 뒤의 상태를 예상할 수 있게 합니다.
- **테스트**에는 사용자가 밝힌 목적을 남기고, 어떤 조건에서 어떤 결과를 기대하는지 보여줍니다. 약속을 어기면 검사가 실패하고 같은 약속을 다른 방식으로 지키면 통과하는지 확인합니다.
- **검토**할 때는 공개 인터페이스만 읽고 결과를 받은 뒤 무엇을 해도 될지 예상해 봅니다. 그 예상을 실제 동작과 대조합니다. 이미 내린 결정, 아직 사람에게 물어야 할 질문, 검사로 확인한 범위를 구별합니다.

<details>
<summary>요청에 따라 스킬이 어떻게 연결되나요?</summary>

```mermaid
flowchart TD
  W[work · 작업 범위와 완료 조건] --> U[understand · 현재 동작과 계약]
  U -->|발생한 문제| D[diagnose · 원인과 근거]
  U -->|새로운 선택| A[architect · 목적과 책임]
  D -->|기대 동작 미정| A
  U -->|기존 계약| I[implement · 제품 변경 또는 테스트 작성]
  D -->|수정 요청| I
  A -->|구현 요청| I
  W -->|검토 요청| R[review · 의도와 실제 동작 대조]
  I --> R
  R -->|맡긴 범위 안의 수정| I
  W -. 외부 근거가 필요할 때 .-> E[explorer · 선행 사례와 적용 조건]
  W -. 비교가 필요할 때 .-> V[visualize · 그림과 시제품]
  W -. 글로 전달할 때 .-> T[write · 작성과 퇴고]
```

</details>

## 다음 세션에서 어떻게 이어가나요?

설계 중에 하나씩 합의할 때마다 Loom은 그 결정을 [세션별 논의 폴더](skills/architect/SKILL.md#논의-폴더)의 임시 모델에 반영합니다. 아젠다(`agenda.md`)에는 미결 질문만 남깁니다. 논의를 잠시 멈추려면 세션을 닫으세요.

새 세션에서는 이전 논의를 자동으로 읽지 않습니다. 이어가려면 처음 저장할 때 안내받은 **폴더 경로** 또는 **세션 ID와 주제**를 지정하세요. 같은 컴퓨터에서 Claude Code와 Codex를 바꿔 써도 됩니다. 이후 변경은 새 세션의 사본에만 반영됩니다.

구현을 마치면 코드와 테스트에서 결정의 이유를 읽을 수 있는지, 그 결정을 어기면 검사가 실패하는지 확인합니다. 둘 다 확인한 부분의 임시 자료만 정리하고 미결 질문과 아직 필요한 모델은 보존합니다. 기록의 위치는 [논의 자료 찾기](skills/architect/references/design-artifacts.md)에서 확인하세요.

## 2.x에서 옮기는 경우

선행 사례를 찾는 `$loom:explore`의 새 이름은 `$loom:explorer`입니다. 동작 변경은 `$loom:work`에서 시작합니다. 결함 조사는 `$loom:diagnose`, 기존 계약에 따른 수정은 `$loom:implement`, 새 제품 결정은 `$loom:architect`가 맡습니다. 3.0부터 `$loom:verify`, `$loom:coordinate`, `$loom:orchestrate`는 독립 스킬로 제공하지 않습니다.
