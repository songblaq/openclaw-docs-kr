# Cron Jobs (크론 작업)

## Cron jobs (Gateway scheduler, 게이트웨이 스케줄러)

Cron vs Heartbeat? [Cron vs Heartbeat](/automation/cron-vs-heartbeat) 문서에서 각각 언제 사용해야 하는지 안내를 확인하세요.

Cron은 Gateway의 내장 스케줄러입니다. 작업(job)을 영구 저장하고, 적절한 시간에 에이전트를 깨우며, 선택적으로 출력을 채팅으로 전달할 수 있습니다. "매일 아침 이것을 실행해줘" 또는 "20분 후에 에이전트를 깨워줘"와 같은 기능이 필요하다면, cron이 그 메커니즘입니다.

## TL;DR (요약)

- Cron은 Gateway 내부에서 실행됩니다 (모델 내부가 아님).

- 작업은 `~/.openclaw/cron/` 아래에 영구 저장되므로 재시작해도 스케줄이 유지됩니다.

- 두 가지 실행 스타일:

  - **Main session (메인 세션)**: system event(시스템 이벤트)를 큐에 넣고, 다음 heartbeat(하트비트)에서 실행.

  - **Isolated (격리)**: `cron:` 세션에서 전용 에이전트 턴을 실행하고, 선택적으로 출력을 전달.

- Wakeup(깨우기)은 일급 기능: 작업은 "지금 깨워" vs "다음 heartbeat"를 요청할 수 있습니다.

## Quick start (빠른 시작)

일회성 리마인더를 생성하고, 존재 여부를 확인하고, 즉시 실행:

```bash
openclaw cron add \
  --name "Reminder" \
  --at "2026-02-01T16:00:00Z" \
  --session main \
  --system-event "Reminder: check the cron docs draft" \
  --wake now \
  --delete-after-run

openclaw cron list
openclaw cron run <job-id> --force
openclaw cron runs --id <job-id>
```

반복 격리 작업을 delivery(전달)와 함께 스케줄:

```bash
openclaw cron add \
  --name "Morning brief" \
  --cron "0 7 * * *" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Summarize overnight updates." \
  --deliver \
  --channel slack \
  --to "channel:C1234567890"
```

## Tool-call equivalents (도구 호출 동등 명령)

정식 JSON 형식과 예제는 [JSON schema for tool calls](#json-schema-for-tool-calls-도구-호출을-위한-json-스키마)를 참조하세요.

## Where cron jobs are stored (cron 작업 저장 위치)

Cron 작업은 기본적으로 Gateway 호스트의 `~/.openclaw/cron/jobs.json`에 영구 저장됩니다. Gateway는 파일을 메모리에 로드하고 변경 시 다시 기록하므로, 수동 편집은 Gateway가 중지된 경우에만 안전합니다. 변경은 `openclaw cron add/edit` 또는 cron tool call API를 사용하는 것을 권장합니다.

## Beginner-friendly overview (초보자 친화적 개요)

Cron 작업을 **언제 실행 + 무엇을 할지**로 생각하세요.

### 스케줄 선택

- **One-shot reminder (일회성 리마인더)** → `schedule.kind = "at"` (CLI: `--at`)
- **Repeating job (반복 작업)** → `schedule.kind = "every"` 또는 `schedule.kind = "cron"`
- ISO 타임스탬프에 타임존이 생략되면 UTC로 처리됩니다.

### 실행 위치 선택

- `sessionTarget: "main"` → 메인 컨텍스트로 다음 heartbeat에서 실행.
- `sessionTarget: "isolated"` → `cron:` 세션에서 전용 에이전트 턴 실행.

### Payload (페이로드) 선택

- Main session → `payload.kind = "systemEvent"`
- Isolated session → `payload.kind = "agentTurn"`

선택사항: `deleteAfterRun: true`는 성공적인 일회성 작업을 저장소에서 제거합니다.

## Concepts (개념)

### Jobs (작업)

Cron job은 다음을 포함하는 저장된 레코드입니다:

- **schedule (스케줄)**: 언제 실행해야 하는지
- **payload (페이로드)**: 무엇을 해야 하는지
- **optional delivery (선택적 전달)**: 출력을 어디로 보낼지
- **optional agent binding (선택적 에이전트 바인딩)** (`agentId`): 특정 에이전트로 작업 실행; 없거나 알 수 없으면 gateway가 기본 에이전트로 폴백

작업은 안정적인 `jobId`로 식별됩니다 (CLI/Gateway API에서 사용). 에이전트 tool call에서 `jobId`가 정식이며, 레거시 `id`도 호환성을 위해 허용됩니다. 작업은 `deleteAfterRun: true`를 통해 성공적인 일회성 실행 후 자동 삭제될 수 있습니다.

### Schedules (스케줄)

Cron은 세 가지 스케줄 종류를 지원합니다:

- **at**: 일회성 타임스탬프 (에포크 이후 ms). Gateway는 ISO 8601을 받아 UTC로 변환합니다.
- **every**: 고정 간격 (ms).
- **cron**: 선택적 IANA 타임존이 있는 5-field cron expression (크론 표현식).

Cron expression은 `croner`를 사용합니다. 타임존이 생략되면 Gateway 호스트의 로컬 타임존이 사용됩니다.

### Main vs isolated execution (메인 vs 격리 실행)

#### Main session jobs (system events) - 메인 세션 작업

Main 작업은 system event를 큐에 넣고 선택적으로 heartbeat runner를 깨웁니다. `payload.kind = "systemEvent"`를 사용해야 합니다.

- `wakeMode: "next-heartbeat"` (기본값): 이벤트가 다음 예정된 heartbeat을 기다림.
- `wakeMode: "now"`: 이벤트가 즉시 heartbeat 실행을 트리거.

일반적인 heartbeat prompt + main-session 컨텍스트를 원할 때 가장 적합합니다. [Heartbeat](/gateway/heartbeat) 참조.

#### Isolated jobs (dedicated cron sessions) - 격리 작업 (전용 cron 세션)

Isolated 작업은 `cron:<jobId>` 세션에서 전용 에이전트 턴을 실행합니다.

주요 동작:
- Prompt(프롬프트)에 추적을 위해 `[cron: <name>]` 접두사가 붙음.
- 각 실행은 새로운 session id로 시작 (이전 대화 이월 없음).
- 메인 세션에 요약이 게시됨 (접두사 `Cron`, 설정 가능).
- `wakeMode: "now"`는 요약 게시 후 즉시 heartbeat을 트리거.
- `payload.deliver: true`면 출력이 채널로 전달됨; 그렇지 않으면 내부에 유지.

메인 채팅 기록을 스팸하지 않아야 하는 시끄럽고 빈번하거나 "백그라운드 잡일" 작업에 isolated 작업을 사용하세요.

### Payload shapes (페이로드 형태) - 무엇이 실행되는지

두 가지 payload kind가 지원됩니다:

- **systemEvent**: main-session 전용, heartbeat prompt를 통해 라우팅.
- **agentTurn**: isolated-session 전용, 전용 에이전트 턴 실행.

**일반적인 agentTurn 필드:**

- `message`: 필수 텍스트 프롬프트.
- `model` / `thinking`: 선택적 오버라이드 (아래 참조).
- `timeoutSeconds`: 선택적 타임아웃 오버라이드.
- `deliver`: `true`면 채널 타겟으로 출력 전송.
- `channel`: `last` 또는 특정 채널.
- `to`: 채널별 타겟 (전화/채팅/채널 id).
- `bestEffortDeliver`: 전달 실패 시 작업 실패 방지.

**Isolation options (격리 옵션)** (session=isolated 전용):

- `postToMainPrefix` (CLI: `--post-prefix`): 메인의 system event 접두사.
- `postToMainMode`: `summary` (기본값) 또는 `full`.
- `postToMainMaxChars`: `postToMainMode=full`일 때 최대 문자 수 (기본값 8000).

### Model and thinking overrides (모델 및 thinking 오버라이드)

Isolated 작업 (`agentTurn`)은 모델과 thinking 레벨을 오버라이드할 수 있습니다:

- `model`: Provider/model 문자열 (예: `anthropic/claude-sonnet-4-20250514`) 또는 alias(별칭) (예: `opus`)
- `thinking`: Thinking 레벨 (`off`, `minimal`, `low`, `medium`, `high`, `xhigh`; GPT-5.2 + Codex 모델 전용)

> **참고:** main-session 작업에도 `model`을 설정할 수 있지만, 공유 메인 세션 모델을 변경합니다. 예상치 못한 컨텍스트 전환을 피하기 위해 isolated 작업에서만 model 오버라이드를 권장합니다.

**해결 우선순위:**
1. Job payload 오버라이드 (최우선)
2. Hook별 기본값 (예: `hooks.gmail.model`)
3. Agent config 기본값

### Delivery (전달) - channel + target

Isolated 작업은 출력을 채널로 전달할 수 있습니다. job payload는 다음을 지정할 수 있습니다:

- `channel`: `whatsapp` / `telegram` / `discord` / `slack` / `mattermost` (plugin) / `signal` / `imessage` / `last`
- `to`: 채널별 수신자 타겟

`channel` 또는 `to`가 생략되면, cron은 메인 세션의 "last route" (에이전트가 마지막으로 응답한 곳)로 폴백할 수 있습니다.

**Delivery 참고사항:**

- `to`가 설정되면, `deliver`가 생략되어도 cron이 에이전트의 최종 출력을 자동 전달합니다.
- 명시적 `to` 없이 last-route 전달을 원하면 `deliver: true`를 사용하세요.
- `to`가 있어도 출력을 내부에 유지하려면 `deliver: false`를 사용하세요.

**타겟 형식 알림:**

- Slack/Discord/Mattermost (plugin) 타겟은 모호함을 피하기 위해 명시적 접두사를 사용해야 합니다 (예: `channel:`, `user:`).
- Telegram topic은 `:topic:` 형식을 사용해야 합니다 (아래 참조).

#### Telegram delivery targets (topics / forum threads) - 텔레그램 전달 타겟

Telegram은 `message_thread_id`를 통해 forum topic을 지원합니다. Cron delivery의 경우, `to` 필드에 topic/thread를 인코딩할 수 있습니다:

- `-1001234567890` (chat id만)
- `-1001234567890:topic:123` (권장: 명시적 topic 마커)
- `-1001234567890:123` (약식: 숫자 접미사)

접두사가 있는 타겟 (`telegram:...` / `telegram:group:...`)도 허용됩니다:

- `telegram:group:-1001234567890:topic:123`

## JSON schema for tool calls (도구 호출을 위한 JSON 스키마)

Gateway `cron.*` 도구를 직접 호출할 때 이 형식을 사용하세요 (에이전트 tool call 또는 RPC). CLI 플래그는 `20m`과 같은 사람이 읽기 쉬운 duration을 허용하지만, tool call은 `atMs`와 `everyMs`에 에포크 밀리초를 사용합니다 (ISO 타임스탬프는 at 시간에 허용됨).

### cron.add params (cron.add 매개변수)

**One-shot, main session job (system event) - 일회성 메인 세션 작업:**

```json
{
  "name": "Reminder",
  "schedule": { "kind": "at", "atMs": 1738262400000 },
  "sessionTarget": "main",
  "wakeMode": "now",
  "payload": { "kind": "systemEvent", "text": "Reminder text" },
  "deleteAfterRun": true
}
```

**Recurring, isolated job with delivery - 전달이 있는 반복 격리 작업:**

```json
{
  "name": "Morning brief",
  "schedule": { "kind": "cron", "expr": "0 7 * * *", "tz": "America/Los_Angeles" },
  "sessionTarget": "isolated",
  "wakeMode": "next-heartbeat",
  "payload": {
    "kind": "agentTurn",
    "message": "Summarize overnight updates.",
    "deliver": true,
    "channel": "slack",
    "to": "channel:C1234567890",
    "bestEffortDeliver": true
  },
  "isolation": { "postToMainPrefix": "Cron", "postToMainMode": "summary" }
}
```

**참고:**

- `schedule.kind`: `at` (`atMs`), `every` (`everyMs`), 또는 `cron` (`expr`, 선택적 `tz`).
- `atMs`와 `everyMs`는 에포크 밀리초입니다.
- `sessionTarget`은 `"main"` 또는 `"isolated"`여야 하며 `payload.kind`와 일치해야 합니다.
- 선택적 필드: `agentId`, `description`, `enabled`, `deleteAfterRun`, `isolation`.
- `wakeMode`는 생략 시 `"next-heartbeat"`가 기본값입니다.

### cron.update params (cron.update 매개변수)

```json
{
  "jobId": "job-123",
  "patch": {
    "enabled": false,
    "schedule": { "kind": "every", "everyMs": 3600000 }
  }
}
```

**참고:**

- `jobId`가 정식이며; `id`는 호환성을 위해 허용됩니다.
- 에이전트 바인딩을 지우려면 patch에서 `agentId: null`을 사용하세요.

### cron.run and cron.remove params (cron.run 및 cron.remove 매개변수)

```json
{ "jobId": "job-123", "mode": "force" }
```

```json
{ "jobId": "job-123" }
```

## Storage & history (저장소 및 기록)

- **Job store (작업 저장소)**: `~/.openclaw/cron/jobs.json` (Gateway 관리 JSON).
- **Run history (실행 기록)**: `~/.openclaw/cron/runs/<jobId>.jsonl` (JSONL, 자동 정리).
- **저장소 경로 오버라이드**: config의 `cron.store`.

## Configuration (설정)

```javascript
{
  cron: {
    enabled: true,           // 기본값 true
    store: "~/.openclaw/cron/jobs.json",
    maxConcurrentRuns: 1,    // 기본값 1
  },
}
```

**Cron 완전 비활성화:**

- `cron.enabled: false` (config)
- `OPENCLAW_SKIP_CRON=1` (환경변수)

## CLI quickstart (CLI 빠른 시작)

**일회성 리마인더 (UTC ISO, 성공 후 자동 삭제):**

```bash
openclaw cron add \
  --name "Send reminder" \
  --at "2026-01-12T18:00:00Z" \
  --session main \
  --system-event "Reminder: submit expense report." \
  --wake now \
  --delete-after-run
```

**일회성 리마인더 (main session, 즉시 깨우기):**

```bash
openclaw cron add \
  --name "Calendar check" \
  --at "20m" \
  --session main \
  --system-event "Next heartbeat: check calendar." \
  --wake now
```

**반복 격리 작업 (WhatsApp으로 전달):**

```bash
openclaw cron add \
  --name "Morning status" \
  --cron "0 7 * * *" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Summarize inbox + calendar for today." \
  --deliver \
  --channel whatsapp \
  --to "+15551234567"
```

**반복 격리 작업 (Telegram topic으로 전달):**

```bash
openclaw cron add \
  --name "Nightly summary (topic)" \
  --cron "0 22 * * *" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Summarize today; send to the nightly topic." \
  --deliver \
  --channel telegram \
  --to "-1001234567890:topic:123"
```

**model 및 thinking 오버라이드가 있는 격리 작업:**

```bash
openclaw cron add \
  --name "Deep analysis" \
  --cron "0 6 * * 1" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Weekly deep analysis of project progress." \
  --model "opus" \
  --thinking high \
  --deliver \
  --channel whatsapp \
  --to "+15551234567"
```

**Agent selection (에이전트 선택) - 멀티 에이전트 설정:**

```bash
# "ops" 에이전트에 작업 고정 (해당 에이전트가 없으면 기본값으로 폴백)
openclaw cron add --name "Ops sweep" --cron "0 6 * * *" --session isolated --message "Check ops queue" --agent ops

# 기존 작업의 에이전트 전환 또는 지우기
openclaw cron edit <jobId> --agent ops
openclaw cron edit <jobId> --clear-agent
```

**수동 실행 (디버그):**

```bash
openclaw cron run <jobId> --force
```

**기존 작업 편집 (필드 패치):**

```bash
openclaw cron edit <jobId> \
  --message "Updated prompt" \
  --model "opus" \
  --thinking low
```

**실행 기록:**

```bash
openclaw cron runs --id <jobId> --limit 50
```

**작업 생성 없이 즉시 system event:**

```bash
openclaw system event --mode now --text "Next heartbeat: check battery."
```

## Gateway API surface (Gateway API 인터페이스)

- `cron.list`, `cron.status`, `cron.add`, `cron.update`, `cron.remove`
- `cron.run` (force 또는 due), `cron.runs`

작업 없이 즉시 system event를 보내려면 [openclaw system event](/cli/system)를 사용하세요.

## Troubleshooting (문제 해결)

### "Nothing runs" (아무것도 실행되지 않음)

- cron이 활성화되었는지 확인: `cron.enabled`와 `OPENCLAW_SKIP_CRON`.
- Gateway가 계속 실행 중인지 확인 (cron은 Gateway 프로세스 내부에서 실행됨).
- cron 스케줄의 경우: 타임존 (`--tz`) vs 호스트 타임존 확인.

### Telegram delivers to the wrong place (텔레그램이 잘못된 곳으로 전달)

- Forum topic의 경우, `-100…:topic:<id>` 형식을 사용하여 명시적이고 모호하지 않게 하세요.
- 로그나 저장된 "last route" 타겟에서 `telegram:...` 접두사가 보이면 정상입니다; cron delivery는 이를 허용하고 topic ID를 올바르게 파싱합니다.
