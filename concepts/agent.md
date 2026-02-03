# Agent Runtime (에이전트 런타임)

OpenClaw는 pi-mono에서 파생된 단일 임베디드 에이전트 런타임을 실행합니다.

## Workspace (작업공간) - 필수

OpenClaw는 단일 에이전트 workspace 디렉토리(`agents.defaults.workspace`)를 에이전트의 유일한 작업 디렉토리(cwd)로 사용하여 도구와 컨텍스트를 제공합니다.

**권장:** `openclaw setup`을 사용하여 `~/.openclaw/openclaw.json`이 없는 경우 생성하고 workspace 파일들을 초기화하세요.

전체 workspace 레이아웃 및 백업 가이드: [Agent workspace](/concepts/agent-workspace)

`agents.defaults.sandbox`가 활성화된 경우, main이 아닌 session들은 `agents.defaults.sandbox.workspaceRoot` 아래에 세션별 workspace를 사용할 수 있습니다 ([Gateway configuration](/gateway/configuration) 참조).

## Bootstrap 파일 (주입됨)

`agents.defaults.workspace` 내부에서 OpenClaw는 다음과 같은 사용자 편집 가능한 파일들을 기대합니다:

- **AGENTS.md** — 운영 지침 + "메모리"
- **SOUL.md** — 페르소나, 경계, 톤
- **TOOLS.md** — 사용자가 관리하는 도구 노트 (예: imsg, sag, conventions)
- **BOOTSTRAP.md** — 최초 실행 시 일회성 리추얼 (완료 후 삭제됨)
- **IDENTITY.md** — 에이전트 이름/분위기/이모지
- **USER.md** — 사용자 프로필 + 선호하는 호칭

새 session의 첫 번째 턴에서 OpenClaw는 이 파일들의 내용을 에이전트 context에 직접 주입합니다.

빈 파일은 건너뜁니다. 큰 파일은 prompt를 가볍게 유지하기 위해 마커와 함께 잘리고 truncate됩니다 (전체 내용은 파일을 읽으세요).

파일이 없으면 OpenClaw는 단일 "missing file" 마커 라인을 주입합니다 (`openclaw setup`이 안전한 기본 템플릿을 생성합니다).

`BOOTSTRAP.md`는 완전히 새로운 workspace (다른 bootstrap 파일이 없는 경우)에서만 생성됩니다. 리추얼 완료 후 삭제하면 이후 재시작 시 다시 생성되지 않습니다.

bootstrap 파일 생성을 완전히 비활성화하려면 (미리 준비된 workspace의 경우) 다음을 설정하세요:
```json
{ "agent": { "skipBootstrap": true } }
```

## Built-in 도구

핵심 도구들 (read/exec/edit/write 및 관련 시스템 도구)은 tool policy에 따라 항상 사용 가능합니다.

`apply_patch`는 선택적이며 `tools.exec.applyPatch`에 의해 게이트됩니다.

`TOOLS.md`는 어떤 도구가 존재하는지 제어하지 않습니다; 도구들이 어떻게 사용되길 원하는지에 대한 가이드입니다.

## Skills (스킬)

OpenClaw는 세 위치에서 skill을 로드합니다 (이름 충돌 시 workspace가 우선):

- **Bundled** (설치와 함께 제공됨)
- **Managed/local:** `~/.openclaw/skills`
- **Workspace:** `/skills`

Skill은 config/env에 의해 게이트될 수 있습니다 ([Gateway configuration](/gateway/configuration)의 skills 참조).

## pi-mono 통합

OpenClaw는 pi-mono 코드베이스의 일부 (models/tools)를 재사용하지만, session 관리, discovery, 도구 연결은 OpenClaw가 소유합니다.

- Pi-coding 에이전트 런타임 없음
- `~/.pi/agent` 또는 `/.pi` 설정은 참조되지 않음

## Sessions (세션)

Session transcript(대화 기록)는 다음 위치에 JSONL로 저장됩니다:

```
~/.openclaw/agents/<agent>/sessions/<session-id>.jsonl
```

Session ID는 안정적이며 OpenClaw가 선택합니다.

레거시 Pi/Tau session 폴더는 읽지 않습니다.

## Steering while streaming (스트리밍 중 조정)

queue mode가 `steer`일 때, 인바운드 메시지는 현재 실행 중에 주입됩니다.

각 tool call 후 queue가 확인됩니다; 대기 중인 메시지가 있으면 현재 assistant 메시지의 나머지 tool call들이 건너뛰어지고 ("Skipped due to queued user message." 에러 tool result), 대기 중인 user 메시지가 다음 assistant 응답 전에 주입됩니다.

queue mode가 `followup` 또는 `collect`일 때, 인바운드 메시지는 현재 턴이 끝날 때까지 보류된 후, 대기된 payload로 새 에이전트 턴이 시작됩니다. mode + debounce/cap 동작은 [Queue](/concepts/queue)를 참조하세요.

Block streaming은 완료된 assistant block을 완료되는 즉시 전송합니다; 기본적으로 비활성화입니다 (`agents.defaults.blockStreamingDefault: "off"`).

경계는 `agents.defaults.blockStreamingBreak`으로 조정합니다 (`text_end` vs `message_end`; 기본값은 `text_end`).

`agents.defaults.blockStreamingChunk`로 soft block chunking을 제어합니다 (기본값 800–1200자; 문단 구분 우선, 그다음 줄바꿈; 문장은 마지막).

`agents.defaults.blockStreamingCoalesce`로 스트리밍된 chunk를 병합하여 한 줄씩 스팸되는 것을 줄입니다 (전송 전 idle 기반 병합).

Telegram이 아닌 채널은 block reply를 활성화하려면 명시적으로 `*.blockStreaming: true`가 필요합니다.

Verbose tool summary는 tool 시작 시 발생합니다 (debounce 없음); Control UI는 가능한 경우 agent event를 통해 tool output을 스트리밍합니다.

자세한 내용: [Streaming + chunking](/concepts/streaming)

## Model refs

config의 Model ref (`agents.defaults.model` 및 `agents.defaults.models` 등)는 첫 번째 `/`를 기준으로 분할하여 파싱됩니다.

- model 구성 시 `provider/model`을 사용하세요.
- model ID 자체에 `/`가 포함된 경우 (OpenRouter 스타일), provider prefix를 포함하세요 (예: `openrouter/moonshotai/kimi-k2`).
- provider를 생략하면 OpenClaw는 입력을 alias 또는 기본 provider의 model로 처리합니다 (model ID에 `/`가 없는 경우에만 작동).

## Configuration (최소 설정)

최소한 다음을 설정하세요:

- `agents.defaults.workspace`
- `channels.whatsapp.allowFrom` (강력 권장)

다음: [Group Chats](/concepts/group-messages) 🦞
