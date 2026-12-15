# Loom

Loom은 사람과 에이전트가 제품의 동작을 함께 정하고, 그 약속을 코드와 테스트에 남기도록 돕는 소프트웨어 개발 플러그인입니다. 사용자는 자신이 아는 장면으로 설계를 고칩니다. 구현한 뒤에도 같은 말로 어느 역할이 판단했는지, 무엇이 일어나야 하는지, 어디서 확인할 수 있는지 찾아갈 수 있습니다.

[English](README.md) | [한국어](README.ko.md)

## 한 번의 요청이 어떻게 제품 동작으로 이어지는가

사용자는 `work`에 원하는 결과를 말합니다. 예를 들어 “취소했는데 왜 결과가 보였나요?”라고 물으면 해당 요청의 원인을 확인한 곳에서 끝납니다. “취소 확정 뒤에는 결과가 보이지 않게 해 주세요”라고 맡기면 같은 장면을 설계와 구현 검증에 씁니다.

```mermaid
flowchart TD
  W[work · 요청 범위와 완료 조건] --> U[understand · 현재 동작과 약속]
  U -->|발생한 문제| D[diagnose · 이번에 어긋난 지점]
  U -->|새로운 선택| A[architect · 결과를 비교하고 합의]
  D -->|기대 동작 미정| A
  U -->|기존 약속대로 수정| I[implement · 동작과 위반 검사]
  D -->|해결을 맡긴 결함| I
  A -->|구현 요청| I
  I --> R[review · 같은 장면으로 이관 확인]
  R -->|누락 또는 과잉 제약| I
  W -. 필요한 곳에서 .-> E[explorer · 외부 사례와 적용 조건]
  W -. 판단을 도울 때 .-> V[visualize · 비교와 체험]
  W -. 독자에게 전달할 때 .-> T[write · 독립 문서]
```

화살표는 다음 판단이 필요할 때의 경로입니다. 각 스킬은 근거를 요청한 작업으로 돌려줍니다. 사용자는 스킬을 고르거나 모델을 읽을 필요가 없습니다.

## 다음 세션에서 무엇을 이어받는가

논의를 그만두려면 세션을 그냥 닫으세요. 기록은 [세션별 논의 폴더](skills/architect/references/design-artifacts.md)에 남습니다. 새 세션에서 같은 주제를 꺼내도 Loom은 이전 기록을 읽지 않습니다.

이어서 작업하려면 처음 저장할 때 안내받은 경로를 지정하세요. 예를 들어 “`…/grapgrap-shop/세션A/cancel/` 폴더를 참조해서 취소 논의를 이어 줘”라고 요청하면 됩니다. 같은 컴퓨터에서 Claude Code와 Codex를 바꿔 써도 됩니다. 이후 변경은 새 세션의 사본에만 반영합니다.

취소 확정 뒤 늦게 온 결과를 숨기기로 했다면 에이전트는 그 규칙을 즉시 임시 모델에 반영합니다. 이미 보이던 결과도 숨길지 미정이라면 아젠다에는 그 질문만 남습니다.

구현 후에는 늦게 온 결과가 실제로 숨겨지는지, 다시 노출되면 어떤 검사가 실패하는지 확인합니다. 확인한 약속은 코드와 검사에서 이어받고, 해당 임시 자료를 정리합니다. 미결 질문은 남습니다.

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
