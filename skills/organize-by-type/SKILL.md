---
name: organize-by-type
description: 사용자가 타입별로 정리를 요청하거나 (타입별로 정리해줘) 유니티나 옵시디언의 파일의 위치를 정할때나 다른 스킬이 organize-by-type을 쓰라고 할 때만 사용한다.
---
대상이 되는 파일들의 위치를 정하는 방법이다. 루트를 기준으로 파일의 타입별로 나누고 타입 폴더 내부에서는 용도별로 나눈다.
# 예시

루트: `Assets/MyTeam/CafeGame`

```text
CafeGame/
├─ Audios/
│  ├─ General/
│  │  └─ ButtonClick.wav
│  └─ Kitchen/
│     └─ CoffeeGrind.wav
├─ Prefabs/
│  ├─ General/
│  │  └─ LoadingPopup.prefab
│  └─ Kitchen/
│     └─ CoffeeMachine.prefab
├─ Scenes/
│  ├─ Kitchen.unity
│  └─ Lobby.unity
├─ Scripts/
│  ├─ General/
│  │  └─ Components/
│  │     └─ LoadingPopup.cs
│  └─ Kitchen/
│     ├─ Components/
│     │  └─ CoffeeMachine.cs
│     └─ Enums/
│        └─ CoffeeType.cs
└─ Textures/
   ├─ General/
   │  └─ CloseIcon.png
   ├─ Kitchen/
   │  └─ Recipe/
   │     └─ Americano.png
   └─ Lobby/
      └─ Background.png
```

# 규칙

- **루트**: 정해진 루트를 기준으로 정리한다. 루트를 모르거나 기억한 루트가 실제로 없으면 반드시 먼저 작업을 멈추고 사용자에게 묻는다. 사용자가 답한 루트를 프로젝트별로 기억한다.
- **대상**: 채팅에서 추론한다. 대상이 아닌 파일은 옮기지 않는다.