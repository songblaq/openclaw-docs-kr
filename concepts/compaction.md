# Compaction (컴팩션)

## Context Window (컨텍스트 윈도우) & Compaction

모든 모델에는 context window (모델이 한 번에 볼 수 있는 최대 토큰 수)가 있습니다. 장시간 진행되는 채팅은 메시지와 tool 결과물이 축적되며, window가 한계에 가까워지면 OpenClaw가 오래된 기록을 compaction하여 한도 내에 유지합니다.

## Compaction이란

Compaction은 오래된 대화 내용을 간결한 summary entry (요약 항목)로 압축하고, 최근 메시지는 그대로 유지합니다. 요약은 session history에 저장되므로, 이후 요청은 다음을 사용합니다:

- Compaction summary (컴팩션 요약)
- Compaction 시점 이후의 최근 메시지들

Compaction은 session의 JSONL history에 영구 저장됩니다.

## Configuration (설정)

agents.defaults.compaction 설정에 대해서는 [Compaction config & modes](/concepts/compaction)를 참조하세요.

## Auto-compaction (자동 컴팩션) - 기본 활성화

Session이 모델의 context window 한계에 가까워지거나 초과하면, OpenClaw가 auto-compaction을 트리거하고 compaction된 context를 사용하여 원래 요청을 재시도할 수 있습니다.

다음과 같이 표시됩니다:
- verbose mode에서 🧹 Auto-compaction complete
- /status에서 🧹 Compactions: 표시

Compaction 전에, OpenClaw는 지속적인 노트를 디스크에 저장하기 위해 silent memory flush turn (조용한 메모리 플러시 턴)을 실행할 수 있습니다. 자세한 내용과 설정은 [Memory](/concepts/memory)를 참조하세요.

## Manual compaction (수동 컴팩션)

/compact 명령어를 사용하여 (선택적으로 지침과 함께) 강제로 compaction을 실행할 수 있습니다:

```
/compact Focus on decisions and open questions
```

## Context window source (컨텍스트 윈도우 출처)

Context window는 모델별로 다릅니다. OpenClaw는 설정된 provider catalog의 model definition을 사용하여 한도를 결정합니다.

## Compaction vs Pruning (컴팩션 vs 프루닝)

- **Compaction**: 요약하고 JSONL에 영구 저장
- **Session pruning**: 오래된 tool 결과만 트리밍, in-memory (메모리 내)에서, 요청별로 처리

Pruning에 대한 자세한 내용은 [Session Pruning](/concepts/session-pruning)을 참조하세요.

## Tips (팁)

- Session이 오래되었거나 context가 비대해진 느낌이 들면 /compact를 사용하세요.
- 대용량 tool output은 이미 truncate (잘림) 처리됩니다; pruning으로 tool 결과물 축적을 더 줄일 수 있습니다.
- 완전히 새로 시작하려면 /new 또는 /reset으로 새 session id를 시작하세요.
