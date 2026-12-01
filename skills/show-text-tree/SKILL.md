---
name: show-text-tree
description: 사용자가 트리를 요청하거나(트리 스킬로 보여줘, 텍스트 트리 스킬 써줘) 다른 스킬이 show-text-tree를 쓰라고 할 때만 사용한다.
---
이 스킬은 대상의 구조를 text 블록 안에 Text Tree 형태로 표현하는 방법론이다. 자세한 사항은 아래를 따른다.

# 예시

## 폴더와 파일

```text
Project/
├─ Runtime/
│  ├─ PlayerActor.cs
│  └─ PlayerMovement.cs
├─ Settings/
│  └─ Input/
│     └─ PlayerControls.inputactions
├─ Shared/
└─ …
```

## Unity GameObject와 Component

```text
Player [Transform, PlayerActor]
├─ Visual [Transform, Animator]
│  └─ Body [Transform, SkinnedMeshRenderer]
├─ HUD [RectTransform, Canvas, CanvasScaler]
│  └─ HpBar (비활성) [RectTransform, Image, Missing Script]
└─ CameraTarget [Transform]
```

# 규칙
- **구조**: 확인한 이름, 순서, 계층대로 쓰고, 자식이 하나여도 한 단계씩 펼친다. 같은 항목이 여러 개면 모두 쓰거나 개수를 적는다.
- **생략**: 일부만 보여 줄 때는 생략한 범위를 `…`로 표시한다.
- **변경**: 텍스트 트리에 변경을 표현할 때는 반드시 가진 에이전트 스킬 중 show-diff를 텍스트 트리에 적용한다.
