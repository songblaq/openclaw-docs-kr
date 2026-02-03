# Session Management (세션 관리)

OpenClaw는 agent (에이전트)당 하나의 direct-chat session (직접 대화 세션)을 primary (기본)로 취급합니다. Direct chat (직접 대화)은 `agent:<agentId>:<mainKey>` (기본값 `main`)로 통합되며, group/channel chat (그룹/채널 대화)은 각각 고유한 key를 가집니다. `session.mainKey` 설정이 적용됩니다.

`session.dmScope`를 사용하여 direct message (DM, 개인 메시지)가 그룹화되는 방식을 제어합니다:

- **main** (기본값): 모든 DM이 main session을 공유하여 연속성 유지
- **per-peer**: sender id (발신자 ID)별로 채널 간 격리
- **per-channel-peer**: channel + sender로 격리 (다중 사용자 inbox에 권장)
- **per-account-channel-peer**: account + channel + sender로 격리 (다중 계정 inbox에 권장)

`session.identityLinks`를 사용하여 provider-prefixed peer id (예: `telegram:123`)를 canonical identity (정규 ID)에 매핑하면, `per-peer`, `per-channel-peer`, `per-account-channel-peer` 사용 시 동일 인물이 채널 간에 DM session을 공유할 수 있습니다.

## Gateway is the source of truth (Gateway가 진실의 원천)

모든 session state (세션 상태)는 gateway ("master" OpenClaw)가 소유합니다. UI client (macOS 앱, WebChat 등)는 로컬 파일을 읽는 대신 gateway에 session list와 token count를 쿼리해야 합니다.

- remote mode (원격 모드)에서는 중요한 session store가 Mac이 아닌 원격 gateway host에 있습니다.
- UI에 표시되는 token count는 gateway store의 필드(`inputTokens`, `outputTokens`, `totalTokens`, `contextTokens`)에서 가져옵니다. Client는 JSONL transcript를 파싱하여 합계를 "수정"하지 않습니다.

## Where state lives (상태 저장 위치)

- **Gateway host에서:**
  - Store file: `~/.openclaw/agents/<agentId>/sessions/sessions.json` (agent별)
  - Transcripts: `~/.openclaw/agents/<agentId>/sessions/<sessionKey>.jsonl` (Telegram topic session은 `.../<groupId>-topic-<topicId>.jsonl` 사용)
  - Store는 `sessionKey -> { sessionId, updatedAt, ... }` 형태의 map입니다. 항목 삭제는 안전하며, 필요 시 재생성됩니다.
  - Group 항목에는 `displayName`, `channel`, `subject`, `room`, `space`가 포함되어 UI에서 session에 레이블을 지정합니다.
  - Session 항목에는 origin metadata (label + routing hints)가 포함되어 UI가 session의 출처를 설명할 수 있습니다.
  - OpenClaw는 레거시 Pi/Tau session 폴더를 읽지 않습니다.

## Session pruning (세션 가지치기)

OpenClaw는 기본적으로 LLM 호출 직전에 in-memory context (메모리 내 컨텍스트)에서 오래된 tool result를 trim (정리)합니다.
이는 JSONL history를 다시 쓰지 않습니다. [/concepts/session-pruning](/concepts/session-pruning) 참조.

## Pre-compaction memory flush (압축 전 메모리 플러시)

Session이 auto-compaction (자동 압축)에 가까워지면, OpenClaw는 모델에게 지속적인 노트를 디스크에 기록하도록 상기시키는 silent memory flush turn을 실행할 수 있습니다. 이는 workspace가 writable (쓰기 가능)할 때만 실행됩니다. [Memory](/concepts/memory) 및 [Compaction](/concepts/compaction) 참조.

## Mapping transports → session keys (전송 → 세션 키 매핑)

- **Direct chat**은 `session.dmScope`를 따릅니다 (기본값 `main`):
  - **main**: `agent:<agentId>:<mainKey>` (기기/채널 간 연속성)
    - 여러 전화번호와 채널이 동일한 agent main key에 매핑될 수 있으며, 하나의 대화로 전송됩니다.
  - **per-peer**: `agent:<agentId>:dm:<peerId>`
  - **per-channel-peer**: `agent:<agentId>:<channel>:dm:<peerId>`
  - **per-account-channel-peer**: `agent:<agentId>:<channel>:<accountId>:dm:<peerId>` (accountId 기본값은 `default`)
  - `session.identityLinks`가 provider-prefixed peer id (예: `telegram:123`)와 일치하면, canonical key가 `<peerId>`를 대체하여 동일 인물이 채널 간에 session을 공유합니다.

- **Group chat**은 상태를 격리합니다: `agent:<agentId>:<channel>:group:<groupId>` (rooms/channels는 `agent:<agentId>:<channel>:channel:<channelId>` 사용)
  - Telegram forum topic은 격리를 위해 group id에 `:topic:<topicId>`를 추가합니다.
  - 레거시 `group:` key는 마이그레이션을 위해 여전히 인식됩니다.
  - Inbound context는 여전히 `group:<id>`를 사용할 수 있으며, channel은 Provider에서 추론되어 정규 `agent:<agentId>:<channel>:group:<id>` 형식으로 정규화됩니다.

- **Other sources (기타 소스):**
  - Cron job: `cron:<cronId>`
  - Webhook: `hook:<hookId>` (hook에서 명시적으로 설정하지 않은 경우)
  - Node run: `node-<nodeId>`

## Lifecycle (생명주기)

- **Reset policy (리셋 정책)**: session은 만료될 때까지 재사용되며, 만료는 다음 inbound message에서 평가됩니다.
- **Daily reset**: gateway host 로컬 시간 기준 오전 4:00가 기본값입니다. Session의 마지막 업데이트가 가장 최근 daily reset 시간보다 이전이면 stale (오래됨)입니다.
- **Idle reset (선택)**: `idleMinutes`는 슬라이딩 idle window를 추가합니다. daily와 idle reset이 모두 설정된 경우, 먼저 만료되는 것이 새 session을 강제합니다.
- **Legacy idle-only**: `session.reset`/`resetByType` 설정 없이 `session.idleMinutes`만 설정하면, OpenClaw는 하위 호환성을 위해 idle-only 모드를 유지합니다.
- **Per-type override (타입별 재정의, 선택)**: `resetByType`으로 `dm`, `group`, `thread` session의 정책을 재정의할 수 있습니다 (thread = Slack/Discord thread, Telegram topic, connector가 제공하는 Matrix thread).
- **Per-channel override (채널별 재정의, 선택)**: `resetByChannel`은 채널의 reset policy를 재정의합니다 (해당 채널의 모든 session 타입에 적용되며 `reset`/`resetByType`보다 우선).
- **Reset trigger**: 정확한 `/new` 또는 `/reset` (및 `resetTriggers`의 추가 항목)은 새 session id를 시작하고 메시지의 나머지를 전달합니다. `/new`는 model alias, `provider/model`, 또는 provider name (퍼지 매치)을 받아 새 session model을 설정합니다. `/new` 또는 `/reset`만 단독으로 보내면, OpenClaw는 리셋 확인을 위한 짧은 "hello" greeting turn을 실행합니다.
- **Manual reset (수동 리셋)**: store에서 특정 key를 삭제하거나 JSONL transcript를 제거합니다. 다음 메시지에서 재생성됩니다.
- **Isolated cron job**은 항상 실행마다 새 sessionId를 생성합니다 (idle 재사용 없음).

## Send policy (전송 정책, 선택)

개별 id를 나열하지 않고 특정 session type에 대한 전송을 차단합니다.

```json
{
  "session": {
    "sendPolicy": {
      "rules": [
        { "action": "deny", "match": { "channel": "discord", "chatType": "group" } },
        { "action": "deny", "match": { "keyPrefix": "cron:" } }
      ],
      "default": "allow"
    }
  }
}
```

**Runtime override (owner 전용):**

- `/send on` → 이 session에 대해 allow
- `/send off` → 이 session에 대해 deny
- `/send inherit` → override를 지우고 config rule 사용

이들을 독립 메시지로 보내야 등록됩니다.

## Configuration (설정 예시)

```javascript
// ~/.openclaw/openclaw.json
{
  session: {
    scope: "per-sender",           // group key를 분리 유지
    dmScope: "main",               // DM 연속성 (공유 inbox에는 per-channel-peer/per-account-channel-peer 설정)
    identityLinks: {
      alice: ["telegram:123456789", "discord:987654321012345678"],
    },
    reset: {
      // 기본값: mode=daily, atHour=4 (gateway host 로컬 시간)
      // idleMinutes도 설정하면 먼저 만료되는 것이 적용
      mode: "daily",
      atHour: 4,
      idleMinutes: 120,
    },
    resetByType: {
      thread: { mode: "daily", atHour: 4 },
      dm: { mode: "idle", idleMinutes: 240 },
      group: { mode: "idle", idleMinutes: 120 },
    },
    resetByChannel: {
      discord: { mode: "idle", idleMinutes: 10080 },
    },
    resetTriggers: ["/new", "/reset"],
    store: "~/.openclaw/agents/{agentId}/sessions/sessions.json",
    mainKey: "main",
  },
}
```

## Inspecting (검사)

- `openclaw status` — store 경로와 최근 session 표시
- `openclaw sessions --json` — 모든 항목 덤프 (`--active <minutes>`로 필터)
- `openclaw gateway call sessions.list --params '{}'` — 실행 중인 gateway에서 session 조회 (원격 gateway 접근 시 `--url`/`--token` 사용)
- 채팅에서 `/status`를 독립 메시지로 전송하여 agent 연결 가능 여부, session context 사용량, 현재 thinking/verbose toggle, WhatsApp web 자격 증명 마지막 갱신 시점 확인 (재연결 필요 감지에 도움)
- `/context list` 또는 `/context detail`을 전송하여 system prompt와 주입된 workspace 파일 내용 확인 (가장 큰 context 기여자 포함)
- `/stop`을 독립 메시지로 전송하여 현재 실행 중단, 해당 session의 대기 중인 followup 지우기, 여기서 생성된 sub-agent run 중지 (응답에 중지된 수 포함)
- `/compact (선택적 지시사항)`를 독립 메시지로 전송하여 오래된 context를 요약하고 window 공간 확보. [/concepts/compaction](/concepts/compaction) 참조.
- JSONL transcript를 직접 열어 전체 turn 검토 가능

## Tips (팁)

- Primary key는 1:1 트래픽 전용으로 유지하고, group은 자체 key를 갖도록 합니다.
- 정리를 자동화할 때는 다른 곳의 context를 보존하기 위해 전체 store 대신 개별 key를 삭제합니다.

각 session 항목은 출처를 `origin`에 기록합니다 (best-effort):

- **label**: human label (conversation label + group subject/channel에서 해석)
- **provider**: 정규화된 channel id (extension 포함)
- **from/to**: inbound envelope의 원본 routing id
- **accountId**: provider account id (다중 계정 시)
- **threadId**: 채널이 지원하는 경우 thread/topic id

origin 필드는 direct message, channel, group에 대해 채워집니다. Connector가 전송 라우팅만 업데이트하는 경우 (예: DM main session을 fresh하게 유지), explainer metadata를 유지하기 위해 여전히 inbound context를 제공해야 합니다. Extension은 inbound context에 `ConversationLabel`, `GroupSubject`, `GroupChannel`, `GroupSpace`, `SenderName`을 보내고 `recordSessionMetaFromInbound`를 호출하거나 (또는 동일한 context를 `updateLastRoute`에 전달하여) 이를 수행할 수 있습니다.
