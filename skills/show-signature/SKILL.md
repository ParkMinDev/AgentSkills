---
name: show-signature
description: 사용자가 시그니처를 요청하거나(시그니처 스킬로 보여줘, 시그니처 보여줘) 다른 스킬이 show-signature를 쓰라고 할 때만 사용한다.
---
이 스킬은 대상의 선언을 구현 없이 해당 언어의 코드 블록으로 표현하는 방법론이다. 자세한 사항은 아래를 따른다.

# 예시

```csharp
public sealed class SaveStore {
    public IReadOnlyList<SaveBackupInfo> GetBackups(int slotId);
    public Task RestoreBackupAsync(
        int slotId,
        string backupId,
        IProgress<int>? progress = null,
        CancellationToken cancellationToken = default
    );
}

public sealed class SaveBackupInfo {
    public string Id { get; }
    public DateTimeOffset CreatedUtc { get; }
}
```

# 규칙
- **변경**: 기존 타입의 선언이 바뀌는 걸 표현할 때는 반드시 가진 에이전트 스킬 중 show-diff를 선언에 적용하고, 표시 범위도 show-diff를 따른다.
- **범위**: 외부에서 쓰는 멤버(`public`, `protected` 등)를 모두 쓴다. 비공개 멤버는 요청할 때만 모두 포함한다.
- **표기**: 기존 선언은 코드에서 확인해 수식어, 상속, 기본값, nullable까지 그대로 쓰고 주석은 생략한다.
