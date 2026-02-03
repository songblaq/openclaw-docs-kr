# Streaming and Chunking (스트리밍과 청킹)

OpenClaw에는 두 가지 별도의 "streaming(스트리밍)" 레이어가 있습니다:

- **Block streaming (블록 스트리밍)** (channels): 어시스턴트가 작성하는 동안 완성된 블록을 방출합니다. 이는 일반 채널 메시지입니다 (token delta가 아님).

- **Token-ish streaming (토큰 유사 스트리밍)** (Telegram 전용): 생성 중에 부분 텍스트로 draft bubble(임시 말풍선)을 업데이트하고, 최종 메시지는 끝에 전송됩니다.

현재 외부 채널 메시지에 대한 실제 token streaming은 없습니다. Telegram draft streaming이 유일한 부분 스트림 표면입니다.

## Block streaming (채널 메시지)

Block streaming은 어시스턴트 출력이 사용 가능해지면 대략적인 청크 단위로 전송합니다.

```
Model output (모델 출력)
 └─ text_delta/events
     ├─ (blockStreamingBreak=text_end)
     │   └─ chunker가 버퍼가 커지면 블록 방출
     └─ (blockStreamingBreak=message_end)
         └─ chunker가 message_end에서 flush
         └─ channel send (블록 응답)
```

**Legend (범례):**

- **text_delta/events**: 모델 스트림 이벤트 (non-streaming 모델의 경우 sparse할 수 있음).
- **chunker**: min/max 경계 + break preference를 적용하는 EmbeddedBlockChunker.
- **channel send**: 실제 아웃바운드 메시지 (블록 응답).

### Controls (제어 옵션)

- `agents.defaults.blockStreamingDefault`: "on"/"off" (기본값 off).
- **Channel overrides (채널 오버라이드)**: `*.blockStreaming` (및 계정별 변형)으로 채널별 "on"/"off" 강제.
- `agents.defaults.blockStreamingBreak`: "text_end" 또는 "message_end".
- `agents.defaults.blockStreamingChunk`: `{ minChars, maxChars, breakPreference? }`.
- `agents.defaults.blockStreamingCoalesce`: `{ minChars?, maxChars?, idleMs? }` (전송 전 스트리밍된 블록 병합).
- **Channel hard cap (채널 하드 캡)**: `*.textChunkLimit` (예: `channels.whatsapp.textChunkLimit`).
- **Channel chunk mode (채널 청크 모드)**: `*.chunkMode` (length가 기본값, newline은 길이 청킹 전에 빈 줄(단락 경계)에서 분할).
- **Discord soft cap**: `channels.discord.maxLinesPerMessage` (기본값 17) UI 클리핑을 피하기 위해 긴 응답을 분할.

### Boundary semantics (경계 의미론)

- **text_end**: chunker가 방출하는 즉시 블록 스트리밍; 각 text_end에서 flush.
- **message_end**: 어시스턴트 메시지가 끝날 때까지 기다린 후 버퍼링된 출력을 flush.

message_end도 버퍼링된 텍스트가 maxChars를 초과하면 chunker를 사용하므로, 끝에 여러 청크를 방출할 수 있습니다.

## Chunking algorithm (청킹 알고리즘) (low/high bounds)

Block chunking은 EmbeddedBlockChunker로 구현됩니다:

- **Low bound (하한)**: 강제되지 않는 한 buffer >= minChars가 될 때까지 방출하지 않음.
- **High bound (상한)**: maxChars 이전에 분할 선호; 강제되면 maxChars에서 분할.
- **Break preference (분할 우선순위)**: paragraph(단락) → newline(줄바꿈) → sentence(문장) → whitespace(공백) → hard break(강제 분할).
- **Code fences (코드 펜스)**: 펜스 내부에서는 절대 분할하지 않음; maxChars에서 강제될 때 Markdown 유효성을 유지하기 위해 펜스를 닫고 다시 엶.

maxChars는 채널 textChunkLimit에 고정되므로, 채널별 캡을 초과할 수 없습니다.

## Coalescing (스트리밍된 블록 병합)

Block streaming이 활성화되면, OpenClaw는 연속된 블록 청크를 전송 전에 병합할 수 있습니다. 이를 통해 progressive output(점진적 출력)을 제공하면서도 "single-line spam(한 줄 스팸)"을 줄입니다.

- Coalescing(병합)은 flush 전에 idle gaps(유휴 간격) (idleMs)을 기다립니다.
- 버퍼는 maxChars로 제한되며 초과하면 flush됩니다.
- minChars는 충분한 텍스트가 쌓일 때까지 작은 조각이 전송되는 것을 방지합니다 (최종 flush는 항상 남은 텍스트를 전송).
- Joiner는 `blockStreamingChunk.breakPreference`에서 파생됩니다 (paragraph → `\n\n`, newline → `\n`, sentence → space).
- `*.blockStreamingCoalesce`를 통해 채널 오버라이드를 사용할 수 있습니다 (계정별 설정 포함).
- Signal/Slack/Discord의 기본 coalesce minChars는 오버라이드되지 않는 한 1500으로 상향됩니다.

## Human-like pacing between blocks (블록 간 인간적인 페이싱)

Block streaming이 활성화되면, 블록 응답 사이에 (첫 번째 블록 이후) 무작위 일시 정지를 추가할 수 있습니다. 이를 통해 다중 버블 응답이 더 자연스럽게 느껴집니다.

- **Config**: `agents.defaults.humanDelay` (`agents.list[].humanDelay`로 에이전트별 오버라이드).
- **Modes**: off (기본값), natural (800–2500ms), custom (minMs/maxMs).
- 블록 응답에만 적용되며, 최종 응답이나 tool summary에는 적용되지 않습니다.

## "Stream chunks or everything" (청크 스트리밍 또는 전체 스트리밍)

이는 다음과 같이 매핑됩니다:

- **Stream chunks (청크 스트리밍)**: `blockStreamingDefault: "on"` + `blockStreamingBreak: "text_end"` (진행하면서 방출). Non-Telegram 채널은 `*.blockStreaming: true`도 필요.
- **Stream everything at end (끝에서 전체 스트리밍)**: `blockStreamingBreak: "message_end"` (한 번 flush, 매우 길면 여러 청크 가능).
- **No block streaming (블록 스트리밍 없음)**: `blockStreamingDefault: "off"` (최종 응답만).

**Channel note (채널 참고):** Non-Telegram 채널의 경우, `*.blockStreaming`이 명시적으로 true로 설정되지 않으면 block streaming이 꺼집니다. Telegram은 블록 응답 없이 draft를 스트리밍할 수 있습니다 (`channels.telegram.streamMode`).

**Config location reminder (설정 위치 참고):** `blockStreaming*` 기본값은 루트 설정이 아닌 `agents.defaults` 아래에 있습니다.

## Telegram draft streaming (token-ish)

Telegram은 draft streaming이 있는 유일한 채널입니다:

- topics가 있는 개인 채팅에서 Bot API `sendMessageDraft` 사용.
- `channels.telegram.streamMode`: "partial" | "block" | "off".

**streamMode 옵션:**
- **partial**: 최신 스트림 텍스트로 draft 업데이트.
- **block**: 청크된 블록으로 draft 업데이트 (동일한 chunker 규칙).
- **off**: draft streaming 없음.

**추가 정보:**
- Draft chunk config (`streamMode: "block"`용): `channels.telegram.draftChunk` (기본값: minChars: 200, maxChars: 800).
- Draft streaming은 block streaming과 별개입니다; 블록 응답은 기본적으로 꺼져 있으며 non-Telegram 채널에서 `*.blockStreaming: true`로만 활성화됩니다.
- 최종 응답은 여전히 일반 메시지입니다.
- `/reasoning` 스트림은 reasoning을 draft bubble에 작성합니다 (Telegram 전용).

draft streaming이 활성화되면, OpenClaw는 해당 응답에 대해 block streaming을 비활성화하여 이중 스트리밍을 방지합니다.

```
Telegram (private + topics)
 └─ sendMessageDraft (draft bubble)
     ├─ streamMode=partial → 최신 텍스트 업데이트
     └─ streamMode=block → chunker가 draft 업데이트
     └─ final reply → 일반 메시지
```

**Legend (범례):**
- **sendMessageDraft**: Telegram draft bubble (실제 메시지가 아님).
- **final reply**: 일반 Telegram 메시지 전송.
