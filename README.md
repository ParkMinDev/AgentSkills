# AI-AgentKit

개인 AI 코딩 에이전트(Codex·Claude Code)의 공통 작업 지침, 스킬, 플러그인을 관리하는 저장소입니다. 저장소의 파일을 원본으로 관리합니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `config/AGENTS.md` | Codex·Claude Code 공통 작업 지침 원본 |
| [hooks/](hooks/turn-complete-sound/README.md) | Codex·Claude Code의 응답 완료 알림음 훅 |
| `skills/` | 공용 스킬 (Codex는 복사 설치, Claude Code는 `agent-skills` 플러그인) |
| `plugins/claude/turn-meter/` | Claude Code 모드: 응답 밑에 턴별 토큰 사용량 표시 |
| `plugins/claude/change-report/` | Claude Code 모드: 응답 밑에 이번 턴의 추가·수정·삭제 파일 목록 표시 |
| `plugins/codex/turn-meter/` | Codex용 Windows 턴미터: 별도 창에 턴별 토큰과 캐시 적중률 표시 |
| `.claude-plugin/` | Claude Code 로컬 마켓플레이스 `ai-agentkit` (`agent-skills`, `turn-meter`, `change-report`) |

## Claude Code 설치 및 갱신

저장소 루트에서 실행합니다.

```powershell
claude plugin marketplace add .
claude plugin install agent-skills@ai-agentkit
claude plugin install turn-meter@ai-agentkit
claude plugin install change-report@ai-agentkit
```

기존 설치를 갱신할 때는 저장소에서 `git pull --ff-only` 후 `claude plugin update agent-skills@ai-agentkit --scope user`를 실행하고 Claude Code를 재시작합니다. 버전 0.5.0부터 `show-result`는 없어지고 계획 설명용 `show-plan`이 추가되었으며, `show-class-shape`는 `show-signature`로 이름이 바뀌었습니다. 버전 0.6.0부터 `workflow-game-design`은 `devdocs-workflow-sceneflow`로, `workflow-planning-execute`는 `devdocs-workflow-planning-execute`로, `save-code-flowchart`는 `devdocs-code-flowchart`로 이름이 바뀌었고, `organize-obsidian-assets`는 없어졌습니다. `devdocs-workflow-sceneflow`는 기획서 대신 화면 흐름도만 다룹니다. 화면 흐름도, 작업계획, 코드 순서도의 위치는 `organize-by-type`으로 정합니다. 세 파일 모두 이름에 `미완료`나 `완료`를 표시합니다. 기존 파일은 요청할 때만 옮깁니다. 공통 지침은 `~/.claude/CLAUDE.md`에 아래 한 줄을 두어 불러옵니다(경로는 PC에 맞게 수정).

```
@D:/WorkSpace/ParkMinDev/Solutions/AI-AgentKit/config/AGENTS.md
```

## 스킬 목록

| 스킬                                                                     | 용도                                                                                                                                                                                                                                                                                                                 |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [devdocs-workflow-sceneflow](skills/devdocs-workflow-sceneflow/SKILL.md) | 게임과 앱의 화면 흐름도를 Obsidian Canvas로 만들고 고칩니다. 카드 하나에 제목·설명·이미지를 넣고, 기능별로 대표 화면에서 상세 화면을 오른쪽으로 잇습니다. 설정처럼 어느 화면에서나 열 수 있는 화면은 시작·종료 노드가 있는 별도 파일로 만듭니다. 구현된 화면은 초록 카드에 실제 화면을, 미구현 화면은 주황 카드에 시안을 넣습니다. 구현 여부를 확인하지 못한 화면은 빨간 카드에 `확인 필요`로 표시합니다. 기존 흐름도의 모양은 요청할 때만 바꾸고, 사용자가 생략하라고 하지 않으면 Obsidian에서 화면을 확인합니다. 새 파일의 이름은 `화면흐름도_<상태>_<흐름 이름>.canvas`이고 위치는 `organize-by-type`으로 정하며, 모든 화면이 구현됐을 때만 `완료`로 씁니다. 캡슐·마름모 표시는 Advanced Canvas를 사용합니다. |
| [devdocs-workflow-planning-execute](skills/devdocs-workflow-planning-execute/SKILL.md) | 워크플로우: 계획 파일을 만들고 고치고(저장·문서·“작업계획에 반영”), 그 파일대로 실행하고, 완료되면 로드맵에 기록하고 파일 이름의 `미완료`를 `완료`로 바꿉니다. 새 작업계획의 이름은 `작업계획_<상태>_<작업명>.md`이고, 위치는 `organize-by-type`으로 정합니다. 로드맵은 작성일·최근 수정일 · ✍️ 사용자 메모 · 🚧 진행 중 · 📋 남은 계획 · 🏁 완료된 계획 · 📌 고정 방침 · 💻 에이전트 참고 영역, 작업계획은 작성일·최근 수정일 · ✍️ 사용자 메모 · 📝 계획(`show-plan`으로 작성) · 📌 고정 방침 · 💻 에이전트 메모 가능 영역으로 쓰고, 계획이 바뀌면 최신 계획으로 다시 씁니다. |
| [show-plan](skills/show-plan/SKILL.md) | 계획 설명: 계획을 세우거나 설명할 때 설명 스킬을 쓰라고 직접 요청하거나 다른 스킬이 쓰라고 하면, 파일구조·추가·삭제·수정·검증 순서로 나눠 설명합니다. 검증은 요청할 때만 넣습니다. |
| [show-signature](skills/show-signature/SKILL.md)                   | 결과물 표현: 시그니처를 요청하면 클래스·인터페이스·공개 API의 선언을 구현 없이 보여 줍니다. 기존 선언이 바뀌면 `show-diff`를 적용합니다.                                                                                                                                                                                                                                |
| [show-diff](skills/show-diff/SKILL.md)                                 | 결과물 표현 공통: 디프나 diff를 요청하거나 다른 스킬이 쓰라고 하면, 변경점은 `diff` 블록에 추가·수정·삭제로 나눠 표시하고 완성본은 `text` 블록으로 보여 줍니다. 수정은 이름만 바뀌면 `+ 이전 이름 → 새 이름 (수정)`, 내용이 바뀌면 `(수정: 어떻게 바뀌는지)`로 씁니다.                                                                                                                                              |
| [devdocs-code-flowchart](skills/devdocs-code-flowchart/SKILL.md)             | 코드의 실행 흐름을 그린 순서도 Canvas를 만들거나 복사·수정하거나 노드를 추가·삭제할 때 적용합니다(작업·검증 절차도와 화면 흐름도 제외). 정의와 순서도 예시를 기준으로 캔버스 상단의 정의, 함수 펼침·접힘, 병렬 영역, 변경 노드 광택, 메모리 피크 배지, 하단 삭제 영역과 요청한 시간/메모리 수치를 표시합니다.                                                                                                                                 |
| [organize-by-type](skills/organize-by-type/SKILL.md) | 파일 정리: 루트를 기준으로 파일 타입별로 나누고, 그 안을 용도별로 나눕니다. 타입별 정리를 요청하거나 유니티·옵시디언 파일의 위치를 정할 때 적용하며, 루트를 모르면 먼저 묻습니다. |
| [workflow-package-dev-push](skills/workflow-package-dev-push/SKILL.md) | PackageDev와 자체 패키지의 의존 버전, 변경 이력, 커밋·푸시 및 지정 프로젝트 적용을 처리합니다.                                                                                                                                                                                                                                                       |
| [show-text-tree](skills/show-text-tree/SKILL.md)                       | 결과물 표현: 트리를 요청하면 Unity 오브젝트·컴포넌트, 폴더·파일 및 일반 계층 정보를 텍스트 트리로 보여 줍니다. 변경을 표현할 때는 `show-diff`를 적용합니다.                                                                                                                                                                                                                                                         |
| [visualize-flow](skills/visualize-flow/SKILL.md) | 결과물 표현: `visualize`와 함께 [예시](skills/visualize-flow/assets/example.html)처럼 흐름도에서 경로를 선택하고 단계별 설명, 표, 트리 등을 탐색합니다. |
| [csharp-project-style](skills/csharp-project-style/SKILL.md)           | Unity 및 일반 C# 코드의 선언·멤버 순서·비동기·직렬화 필드 스타일을 적용합니다.                                                                                                                                                                                                                                                                  |
| [edit-libreoffice-document](skills/edit-libreoffice-document/SKILL.md) | LibreOffice가 여는 오피스 문서(스프레드시트·텍스트 문서·프레젠테이션·그림)를 UNO 연결(127.0.0.1:2002)로 읽고 고칩니다. 문서가 열려 있으면 닫지 않고 그 문서를 직접 고치고, 닫혀 있으면 숨김 상태로 열어 고친 뒤 닫습니다. |
| [view-model-composition](skills/view-model-composition/SKILL.md)       | 뷰·모델·러너·바인더를 요청한 조합으로 구성하고, 책임·수명 및 uGUI 계층을 정리합니다.                                                                                                                                                                                                                                                                |

## Codex 설치 및 갱신

Windows에서 턴별 토큰 사용량을 보려면 [Codex 턴미터 실행 안내](plugins/codex/turn-meter/README.md)를 참고하세요.

`csharp-project-style`은 Unity와 일반 C# 코드의 작성 스타일을 관리합니다. 정적 멤버는 최상단에 모으고, Unity 컴포넌트 필드는 Odin이 있으면 `Title`, 없으면 `Header`를 사용합니다.

이 저장소를 복제한 뒤 저장소 루트에서 PowerShell로 실행합니다.

Canvas의 이번 변경은 노드 자기 색의 광택으로, 메모리 피크는 개별 노드 오른쪽 위 빨간 배지로 구분하며 노드 글꼴만 1.7배로 키웁니다. 표시 방식은 [정의 예시](skills/devdocs-code-flowchart/assets/코드순서도_정의.canvas)와 [순서도 예시](skills/devdocs-code-flowchart/assets/코드순서도_미완료_RepairFile.RunAsync.canvas)에 담겨 있습니다. 재사용할 스타일은 [canvas-node-emphasis.css](skills/devdocs-code-flowchart/assets/canvas-node-emphasis.css)에 있으며, 허용된 보관소에 별도로 설치·활성화합니다. 스킬 복사만으로 Obsidian 설정이 변경되지는 않습니다.

그룹 제목을 키우고, 줌을 바꿔도 그룹 제목과 화살표 글자가 캔버스에서 차지하는 크기를 고정하려면 [canvas-labels.css](skills/devdocs-workflow-sceneflow/assets/canvas-labels.css)를 보관소의 `.obsidian/snippets/`에 복사하고, Obsidian 설정의 CSS 스니펫 목록에서 켭니다. 이 설정은 보관소의 모든 캔버스에 적용되며, 다른 보관소에는 자동으로 설치되지 않습니다.

```powershell
$skillRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $env:USERPROFILE '.codex/skills' }
Get-ChildItem -LiteralPath './skills' -Directory | ForEach-Object {
    $target = Join-Path $skillRoot $_.Name
    New-Item -ItemType Directory -Path $target -Force | Out-Null
    Get-ChildItem -LiteralPath $_.FullName -Force | Copy-Item -Destination $target -Recurse -Force
}
```

갱신할 때는 저장소에서 `git pull --ff-only` 후 같은 복사 명령을 실행합니다. 설치본을 직접 수정했다면 먼저 저장소에 반영하거나 백업하세요. 복사는 기존 파일을 덮어쓰지만 저장소에서 삭제된 파일까지 제거하지는 않으므로 삭제된 항목은 별도로 확인합니다.

`visualize-flow`가 `show-text-tree-flow`를 대체합니다. 별도로 `visualize` 스킬이 필요합니다. 갱신 후 이전 이름인 `show-flow`와 `show-text-tree-flow`의 로컬 사본은 제거합니다.

이전 버전에서 옮길 때는 새 `devdocs-workflow-sceneflow` 설치 후 스킬 폴더에서 기존 `show-game-flowchart`와 `workflow-game-design` 사본을 제거하고, 새 `devdocs-workflow-planning-execute` 설치 후 기존 `workflow-planning-execute` 사본을 제거합니다. `devdocs-code-flowchart`를 설치한 뒤에는 기존 `show-code-flowchart`와 `save-code-flowchart` 설치본을 제거합니다. `show-plan`, `show-signature`, `devdocs-workflow-planning-execute`를 설치한 뒤에는 기존 `show-result`와 `show-class-shape` 설치본을 제거합니다. 새 `devdocs-workflow-sceneflow`를 설치한 뒤에는 기존 `organize-obsidian-assets` 설치본도 제거합니다.

## Codex 공통 작업 지침 설치 및 갱신

[config/AGENTS.md](config/AGENTS.md)는 개인 Codex 공통 작업 지침의 저장소 원본입니다. 실제 적용 파일은 `$CODEX_HOME/AGENTS.md`이며, CODEX_HOME을 지정하지 않은 환경에서는 사용자 폴더의 `.codex/AGENTS.md`를 사용합니다. 저장소 루트에 두지 않아 AI-AgentKit 저장소 자체의 지침과 구분합니다.

저장소 루트에서 다음 PowerShell 명령을 실행하면 기존 적용 파일을 별도 이름으로 백업한 뒤 복사합니다. 기존 내용과 자동 병합하지 않으므로 개인 수정이 있다면 먼저 비교해 원본에 반영하세요.

```powershell
$codexConfigRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
New-Item -ItemType Directory -Path $codexConfigRoot -Force | Out-Null
$instructionsPath = Join-Path $codexConfigRoot 'AGENTS.md'
if (Test-Path -LiteralPath $instructionsPath) {
    $backupPath = Join-Path $codexConfigRoot ('AGENTS.md.' + [Guid]::NewGuid().ToString('N') + '.backup')
    Copy-Item -LiteralPath $instructionsPath -Destination $backupPath -ErrorAction Stop
}
Copy-Item -LiteralPath './config/AGENTS.md' -Destination $instructionsPath -Force -ErrorAction Stop
```

갱신 순서:

1. 저장소에서 `config/AGENTS.md`를 수정하거나 `git pull --ff-only`로 최신 내용을 받습니다. 로컬 변경이 있다면 먼저 보존·정리합니다.
2. 위 복사 명령으로 적용 파일을 갱신합니다. 적용본에서 먼저 수정했다면 차이를 검토한 뒤 저장소 원본에도 반영합니다.
3. 다른 PC에서는 문서에 기록된 Unity CLI 절대 경로를 실제 설치 위치에 맞춥니다. 현재 원본에는 작성자 PC의 경로가 포함되어 있습니다.

문서의 `skills/.../SKILL.md` 링크는 설치된 Codex 폴더를 기준으로 합니다. 이 저장소의 스킬은 위 설치 명령으로 함께 설치하고, `unity-cli`처럼 별도 출처의 스킬은 따로 준비하세요. 이 지침 복사 명령은 Unity CLI나 외부 스킬을 설치하지 않습니다.

## 사용

다음과 같이 요청하거나 `$스킬이름`을 명시합니다. 스킬 선택은 사용 중인 에이전트의 기능에 따릅니다.

| 요청 예시                                                                  | 스킬                                            |
| ---------------------------------------------------------------------- | --------------------------------------------- |
| “이번 작업계획을 저장해줘” / “정한 대로 작업계획에 반영해줘” / “작업계획대로 진행해” / “로드맵에 완료 반영해줘” | `devdocs-workflow-planning-execute`                   |
| “설명 스킬 써서 계획 알려줘” / “설명 스킬로 알려줘”(계획을 이야기할 때) | `show-plan` |
| “시그니처 스킬로 보여줘” / “시그니처 보여줘”                                      | `show-signature`                            |
| “diff 스킬 써줘” / “디프 보여줘”                    | `show-diff`                                   |
| “이 함수 순서도를 저장해줘” / “멀티 순서도를 Canvas로 저장해줘” / “기존 순서도를 복사해서 수정해줘”     | `devdocs-code-flowchart`                         |
| “측정 포함 순서도를 저장해줘” / “이전 측정값으로 순서도를 저장해줘”                               | `devdocs-code-flowchart`                         |
| “장면 순서도 만들어줘” / “화면 순서도에 이 시안 추가해줘” | `devdocs-workflow-sceneflow` |
| “타입별로 정리해줘” | `organize-by-type` |
| “Foundation 커밋·푸시하고 지정 프로젝트에 적용해줘”                                     | `workflow-package-dev-push`                   |
| “트리 스킬로 보여줘” / “텍스트 트리 스킬 써줘”                                | `show-text-tree`                              |
| “비주얼라이즈 플로우로 보여줘” / “비주얼라이즈로 흐름도 보여줘” | `visualize-flow` |
| “이 C# 코드를 프로젝트 스타일에 맞춰 작성해줘”                                           | `csharp-project-style`                        |
| “뷰 만들어줘” / “모델 만들어줘” / “뷰 모델 러너 구조로 만들어줘” / “뷰 모델 바인더 구조로 만들어줘”        | `view-model-composition`                      |

트리를 요청하면 클래스 구조도 `show-text-tree`로 표현합니다. Unity 오브젝트는 `Player [Transform, PlayerActor]`처럼 이름과 컴포넌트를 한 줄에 표시합니다. 배포 방법에 대한 질문이나 계획 요청만으로 커밋·푸시하지 않습니다.

개인 `AGENTS.md`에서 스킬 사용을 지정하려면 설치 위치를 기준으로 `skills/<스킬 이름>/SKILL.md`를 연결합니다. 공통 작업 지침은 `config/AGENTS.md`에서 관리합니다.

## 관리 원칙

- 각 스킬은 `skills/<스킬 이름>/SKILL.md`에 정의합니다.
- 스킬은 다른 스킬을 부품처럼 조합합니다. `show-` 스킬은 다른 스킬을 링크 없이 “가진 에이전트 스킬 중 show-diff”처럼 이름으로 지정하고, 나머지 스킬은 SKILL.md를 링크합니다. `devdocs-` 스킬이 파일 위치를 정할 때 쓰는 `organize-by-type`과 작업계획을 쓸 때 쓰는 `show-plan`도 이름으로 지정합니다. 연결은 위에서 아래로만 둡니다(`devdocs-workflow-planning-execute` → `show-plan` → `show-text-tree` → 공통 `show-diff`). `show-plan`은 `show-diff`도 직접 가리킵니다. `show-signature`와 `show-text-tree`는 달라지는 모양을 보여 줄 때 `show-diff`만 가리키고, `show-diff`는 다른 스킬을 가리키지 않습니다. 새 `show-` 스킬을 추가해도 `show-diff`는 고치지 않습니다. 같은 원칙은 한 스킬에만 두고 나머지는 그 스킬을 링크하거나 이름으로 지정합니다.
- 참고 문서는 해당 스킬의 `references/`에, 복사해서 사용하는 예시 캔버스와 첨부 자료는 `assets/`에 둡니다.
- 쓰지 않는 스킬은 지우지 않고 `skills-archive/<스킬 이름>/`으로 옮겨 보관합니다. 플러그인과 Codex 설치 명령은 `skills/`만 읽으므로 보관한 스킬은 불러오지 않으며, 다시 쓰려면 `skills/`로 되돌립니다. 이미 Codex에 설치된 사본은 따로 지웁니다.
- 스킬을 바꿔 커밋할 때는 `.claude-plugin/plugin.json`의 `version`도 올립니다. Claude Code는 설치할 때 받은 사본(`~/.claude/plugins/cache/`)을 쓰며, 버전이 같으면 업데이트에서 새로 받지 않습니다.
- Claude 전용 파일은 `.claude-plugin/`(매니페스트, 플러그인 아이콘 `agent-skills-icon.png`)에, Codex 전용 설정은 각 스킬의 `agents/openai.yaml`에, 이 설정에서 쓰는 아이콘은 `assets/icon.png`에 둡니다. Codex는 스킬 폴더 단위로 설치되므로 스킬마다 두 파일이 있어야 합니다. `openai.yaml`의 `display_name`만 영어(스킬 이름을 단어별 대문자로)로 쓰고, 짧은 설명과 기본 프롬프트는 한국어로 씁니다.
- 수정은 저장소 원본에서 하고 설치본에도 반영합니다.
- 비밀키·인증 토큰·개인 실행 로그는 커밋하지 않습니다.
- 다른 출처의 스킬은 라이선스와 배포 조건을 확인한 뒤 별도로 추가합니다.
