# Configuration (설정)

OpenClaw는 `~/.openclaw/openclaw.json`에서 선택적 JSON5 설정 파일을 읽는다 (주석 + 후행 쉼표 허용).
파일이 없으면 OpenClaw는 안전한 기본값을 사용한다 (내장 Pi agent + 발신자별 세션 + workspace `~/.openclaw/workspace`). 일반적으로 다음 경우에만 설정이 필요하다:

- 봇을 트리거할 수 있는 사용자 제한 (`channels.whatsapp.allowFrom`, `channels.telegram.allowFrom` 등)
- 그룹 허용 목록 + mention (언급) 동작 제어 (`channels.whatsapp.groups`, `channels.telegram.groups`, `channels.discord.guilds`, `agents.list[].groupChat`)
- 메시지 prefix (접두사) 커스터마이징 (`messages`)
- agent의 workspace 설정 (`agents.defaults.workspace` 또는 `agents.list[].workspace`)
- 내장 agent 기본값 조정 (`agents.defaults`) 및 session (세션) 동작 (`session`)
- agent별 identity (정체성) 설정 (`agents.list[].identity`)

설정이 처음이라면? 자세한 설명이 포함된 완전한 예제를 보려면 [Configuration Examples](/gateway/configuration-examples) 가이드를 확인하라!

## Strict config validation (엄격한 설정 검증)

OpenClaw는 schema (스키마)와 완전히 일치하는 설정만 허용한다.
알 수 없는 키, 잘못된 타입, 또는 유효하지 않은 값은 안전을 위해 Gateway 시작을 거부하게 만든다.
검증 실패 시:

- Gateway가 부팅되지 않는다.
- 진단 명령만 허용된다 (예: `openclaw doctor`, `openclaw logs`, `openclaw health`, `openclaw status`, `openclaw service`, `openclaw help`).
- 정확한 문제를 보려면 `openclaw doctor`를 실행하라.
- 마이그레이션/수리를 적용하려면 `openclaw doctor --fix` (또는 `--yes`)를 실행하라.

Doctor는 `--fix`/`--yes`를 명시적으로 선택하지 않으면 변경사항을 작성하지 않는다.

## Schema + UI hints (스키마 + UI 힌트)

Gateway는 UI 편집기를 위해 `config.schema`를 통해 설정의 JSON Schema 표현을 노출한다.
Control UI는 이 schema에서 폼을 렌더링하며, Raw JSON 편집기를 escape hatch (비상 탈출구)로 제공한다.
채널 플러그인과 확장 기능은 자체 설정에 대한 schema + UI 힌트를 등록할 수 있어,
채널 설정이 하드코딩된 폼 없이 앱 전체에서 schema 기반으로 유지된다.
힌트 (라벨, 그룹화, 민감한 필드)는 schema와 함께 제공되어 클라이언트가
설정 지식을 하드코딩하지 않고도 더 나은 폼을 렌더링할 수 있다.

## Apply + restart (RPC) (적용 + 재시작)

`config.apply`를 사용하여 전체 설정을 검증 + 작성하고 Gateway를 한 단계로 재시작한다.
restart sentinel을 작성하고 Gateway가 돌아온 후 마지막 활성 세션에 ping을 보낸다.

**주의:** `config.apply`는 전체 설정을 대체한다. 몇 개의 키만 변경하려면
`config.patch` 또는 `openclaw config set`을 사용하라. `~/.openclaw/openclaw.json`의 백업을 유지하라.

**파라미터:**
- `raw` (string) — 전체 설정을 위한 JSON5 payload
- `baseHash` (optional) — `config.get`의 config hash (설정이 이미 존재할 때 필수)
- `sessionKey` (optional) — wake-up ping을 위한 마지막 활성 세션 키
- `note` (optional) — restart sentinel에 포함할 메모
- `restartDelayMs` (optional) — 재시작 전 지연 (기본값 2000)

**예제 (gateway call 사용):**
```bash
openclaw gateway call config.get --params '{}'  # payload.hash 캡처
openclaw gateway call config.apply --params '{
  "raw": "{\\n agents: { defaults: { workspace: \\"~/.openclaw/workspace\\" } }\\n}\\n",
  "baseHash": "<hash-from-config.get>",
  "sessionKey": "agent:main:whatsapp:dm:+15555550123",
  "restartDelayMs": 1000
}'
```

## Partial updates (RPC) (부분 업데이트)

`config.patch`를 사용하여 관련 없는 키를 덮어쓰지 않고 기존 설정에 부분 업데이트를 병합한다. JSON merge patch semantics (의미론)를 적용한다:

- object는 재귀적으로 병합
- `null`은 키를 삭제
- array는 대체

`config.apply`와 마찬가지로, 설정을 검증하고 작성하고, restart sentinel을 저장하고,
Gateway 재시작을 예약한다 (`sessionKey`가 제공되면 선택적 wake 포함).

**파라미터:**
- `raw` (string) — 변경할 키만 포함하는 JSON5 payload
- `baseHash` (required) — `config.get`의 config hash
- `sessionKey` (optional) — wake-up ping을 위한 마지막 활성 세션 키
- `note` (optional) — restart sentinel에 포함할 메모
- `restartDelayMs` (optional) — 재시작 전 지연 (기본값 2000)

**예제:**
```bash
openclaw gateway call config.get --params '{}'  # payload.hash 캡처
openclaw gateway call config.patch --params '{
  "raw": "{\\n channels: { telegram: { groups: { \\"*\\": { requireMention: false } } } }\\n}\\n",
  "baseHash": "<hash-from-config.get>",
  "sessionKey": "agent:main:whatsapp:dm:+15555550123",
  "restartDelayMs": 1000
}'
```

## Minimal config (권장 시작점)

```json5
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

기본 이미지를 한 번 빌드하려면:
```bash
scripts/sandbox-setup.sh
```

## Self-chat mode (그룹 제어에 권장)

그룹에서 WhatsApp @-mention에 응답하지 않고 특정 텍스트 트리거에만 응답하려면:
```json5
{
  agents: {
    defaults: { workspace: "~/.openclaw/workspace" },
    list: [
      {
        id: "main",
        groupChat: { mentionPatterns: ["@openclaw", "reisponde"] },
      },
    ],
  },
  channels: {
    whatsapp: {
      // Allowlist는 DM 전용; 자신의 번호를 포함하면 self-chat mode가 활성화된다.
      allowFrom: ["+15555550123"],
      groups: { "*": { requireMention: true } },
    },
  },
}
```

## Config Includes ($include) (설정 포함)

`$include` directive (지시문)를 사용하여 설정을 여러 파일로 분할할 수 있다. 다음에 유용하다:

- 대규모 설정 정리 (예: 클라이언트별 agent 정의)
- 환경 간 공통 설정 공유
- 민감한 설정을 별도로 유지

### Basic usage (기본 사용법)

```json5
// ~/.openclaw/openclaw.json
{
  gateway: { port: 18789 },

  // 단일 파일 포함 (키의 값을 대체)
  agents: { $include: "./agents.json5" },

  // 여러 파일 포함 (순서대로 deep-merge)
  broadcast: {
    $include: ["./clients/mueller.json5", "./clients/schmidt.json5"],
  },
}

// ~/.openclaw/agents.json5
{
  defaults: { sandbox: { mode: "all", scope: "session" } },
  list: [{ id: "main", workspace: "~/.openclaw/workspace" }],
}
```

### Merge behavior (병합 동작)

- **단일 파일:** `$include`를 포함하는 object를 대체
- **파일 배열:** 순서대로 deep-merge (나중 파일이 이전 파일을 덮어씀)
- **sibling 키와 함께:** sibling 키는 include 후에 병합됨 (포함된 값을 덮어씀)
- **sibling 키 + array/primitive:** 지원되지 않음 (포함된 내용은 object여야 함)

```json5
// sibling 키가 포함된 값을 덮어씀
{
  $include: "./base.json5", // { a: 1, b: 2 }
  b: 99, // 결과: { a: 1, b: 99 }
}
```

### Nested includes (중첩 포함)

포함된 파일 자체에 `$include` directive가 포함될 수 있다 (최대 10 레벨 깊이):
```json5
// clients/mueller.json5
{
  agents: { $include: "./mueller/agents.json5" },
  broadcast: { $include: "./mueller/broadcast.json5" },
}
```

### Path resolution (경로 확인)

- **상대 경로:** 포함하는 파일 기준으로 확인
- **절대 경로:** 그대로 사용
- **상위 디렉토리:** `../` 참조가 예상대로 작동

```json5
{ "$include": "./sub/config.json5" }     // 상대
{ "$include": "/etc/openclaw/base.json5" } // 절대
{ "$include": "../shared/common.json5" }   // 상위 디렉토리
```

### Error handling (오류 처리)

- **파일 누락:** 확인된 경로와 함께 명확한 오류
- **파싱 오류:** 어떤 포함된 파일이 실패했는지 표시
- **순환 포함:** include chain과 함께 감지 및 보고

### Example: Multi-client legal setup (예제: 다중 클라이언트 법률 설정)

```json5
// ~/.openclaw/openclaw.json
{
  gateway: { port: 18789, auth: { token: "secret" } },

  // 공통 agent 기본값
  agents: {
    defaults: {
      sandbox: { mode: "all", scope: "session" },
    },
    // 모든 클라이언트에서 agent 목록 병합
    list: { $include: ["./clients/mueller/agents.json5", "./clients/schmidt/agents.json5"] },
  },

  // broadcast 설정 병합
  broadcast: {
    $include: ["./clients/mueller/broadcast.json5", "./clients/schmidt/broadcast.json5"],
  },

  channels: { whatsapp: { groupPolicy: "allowlist" } },
}

// ~/.openclaw/clients/mueller/agents.json5
[
  { id: "mueller-transcribe", workspace: "~/clients/mueller/transcribe" },
  { id: "mueller-docs", workspace: "~/clients/mueller/docs" },
]

// ~/.openclaw/clients/mueller/broadcast.json5
{
  "mueller@example.com": ["mueller-transcribe", "mueller-docs"],
}
```

## Common options (공통 옵션)

### Env vars + .env (환경 변수 + .env)

OpenClaw는 부모 프로세스 (shell, launchd/systemd, CI 등)에서 환경 변수를 읽는다.
추가로 다음을 로드한다:

- 현재 작업 디렉토리의 `.env` (있는 경우)
- `~/.openclaw/.env`의 전역 fallback `.env` (즉 `$OPENCLAW_STATE_DIR/.env`)

어느 `.env` 파일도 기존 환경 변수를 덮어쓰지 않는다.
설정에서 inline 환경 변수를 제공할 수도 있다. 프로세스 환경에 키가 없는 경우에만 적용된다 (동일한 비덮어쓰기 규칙):

```json5
{
  env: {
    OPENROUTER_API_KEY: "sk-or-...",
    vars: {
      GROQ_API_KEY: "gsk-...",
    },
  },
}
```

전체 우선순위와 소스는 [/environment](/environment)를 참조하라.

### env.shellEnv (optional) (선택적 shell 환경)

opt-in 편의 기능: 활성화되고 예상 키가 아직 설정되지 않은 경우, OpenClaw는 로그인 shell을 실행하고 누락된 예상 키만 가져온다 (절대 덮어쓰지 않음).
이것은 실질적으로 shell profile을 소싱한다.

```json5
{
  env: {
    shellEnv: {
      enabled: true,
      timeoutMs: 15000,
    },
  },
}
```

**환경 변수 동등:**
- `OPENCLAW_LOAD_SHELL_ENV=1`
- `OPENCLAW_SHELL_ENV_TIMEOUT_MS=15000`

### Env var substitution in config (설정에서 환경 변수 치환)

`${VAR_NAME}` 구문을 사용하여 모든 설정 문자열 값에서 환경 변수를 직접 참조할 수 있다. 변수는 검증 전 설정 로드 시 치환된다.

```json5
{
  models: {
    providers: {
      "vercel-gateway": {
        apiKey: "${VERCEL_GATEWAY_API_KEY}",
      },
    },
  },
  gateway: {
    auth: {
      token: "${OPENCLAW_GATEWAY_TOKEN}",
    },
  },
}
```

**규칙:**
- 대문자 환경 변수 이름만 일치: `[A-Z_][A-Z0-9_]*`
- 누락되거나 빈 환경 변수는 설정 로드 시 오류 발생
- `$${VAR}`로 escape하여 리터럴 `${VAR}` 출력
- `$include`와 함께 작동 (포함된 파일도 치환됨)

**Inline 치환:**
```json5
{
  models: {
    providers: {
      custom: {
        baseUrl: "${CUSTOM_API_BASE}/v1", // → "https://api.example.com/v1"
      },
    },
  },
}
```

### Auth storage (OAuth + API keys) (인증 저장소)

OpenClaw는 다음 위치에 agent별 auth profile (OAuth + API 키)을 저장한다:

- `<agentDir>/auth-profiles.json` (기본값: `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`)

참조: [/concepts/oauth](/concepts/oauth)

**레거시 OAuth 가져오기:**
- `~/.openclaw/credentials/oauth.json` (또는 `$OPENCLAW_STATE_DIR/credentials/oauth.json`)

내장 Pi agent는 다음 위치에 런타임 캐시를 유지한다:
- `<agentDir>/auth.json` (자동 관리됨; 수동 편집 금지)

**레거시 agent 디렉토리 (다중 agent 이전):**
- `~/.openclaw/agent/*` (`openclaw doctor`에 의해 `~/.openclaw/agents/<agentId>/agent/*`로 마이그레이션됨)

**Override:**
- OAuth 디렉토리 (레거시 가져오기 전용): `OPENCLAW_OAUTH_DIR`
- Agent 디렉토리 (기본 agent 루트 override): `OPENCLAW_AGENT_DIR` (권장), `PI_CODING_AGENT_DIR` (레거시)

처음 사용 시 OpenClaw는 `oauth.json` 항목을 `auth-profiles.json`으로 가져온다.

### auth (인증)

auth profile을 위한 선택적 메타데이터. 이것은 비밀을 저장하지 않는다; profile ID를 provider + mode (및 선택적 email)에 매핑하고 failover에 사용되는 provider 순환 순서를 정의한다.

```json5
{
  auth: {
    profiles: {
      "anthropic:me@example.com": { provider: "anthropic", mode: "oauth", email: "me@example.com" },
      "anthropic:work": { provider: "anthropic", mode: "api_key" },
    },
    order: {
      anthropic: ["anthropic:me@example.com", "anthropic:work"],
    },
  },
}
```

### agents.list[].identity (agent 정체성)

기본값과 UX에 사용되는 선택적 agent별 identity. macOS 온보딩 어시스턴트에 의해 작성된다.
설정되면 OpenClaw는 기본값을 유도한다 (명시적으로 설정하지 않은 경우에만):

- `messages.ackReaction`은 활성 agent의 `identity.emoji`에서 (👀로 fallback)
- `agents.list[].groupChat.mentionPatterns`은 agent의 `identity.name`/`identity.emoji`에서 (그래서 "@Samantha"가 Telegram/Slack/Discord/Google Chat/iMessage/WhatsApp 그룹에서 작동)
- `identity.avatar`는 workspace 상대 이미지 경로 또는 원격 URL/data URL을 허용한다. 로컬 파일은 agent workspace 내에 있어야 한다.

`identity.avatar` 허용 형식:
- Workspace 상대 경로 (agent workspace 내에 있어야 함)
- http(s) URL
- data: URI

```json5
{
  agents: {
    list: [
      {
        id: "main",
        identity: {
          name: "Samantha",
          theme: "helpful sloth",
          emoji: "🦥",
          avatar: "avatars/samantha.png",
        },
      },
    ],
  },
}
```

### wizard (마법사)

CLI 마법사 (onboard, configure, doctor)에 의해 작성된 메타데이터.

```json5
{
  wizard: {
    lastRunAt: "2026-01-01T00:00:00.000Z",
    lastRunVersion: "2026.1.4",
    lastRunCommit: "abc1234",
    lastRunCommand: "configure",
    lastRunMode: "local",
  },
}
```

### logging (로깅)

- 기본 로그 파일: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`
- 안정적인 경로를 원하면 `logging.file`을 `/tmp/openclaw/openclaw.log`로 설정하라.
- 콘솔 출력은 별도로 조정할 수 있다:
  - `logging.consoleLevel` (기본값 `info`, `--verbose`일 때 `debug`로 상향)
  - `logging.consoleStyle` (`pretty` | `compact` | `json`)
- 비밀 유출을 방지하기 위해 도구 요약을 수정할 수 있다:
  - `logging.redactSensitive` (`off` | `tools`, 기본값: `tools`)
  - `logging.redactPatterns` (정규식 문자열 배열; 기본값 override)

```json5
{
  logging: {
    level: "info",
    file: "/tmp/openclaw/openclaw.log",
    consoleLevel: "info",
    consoleStyle: "pretty",
    redactSensitive: "tools",
    redactPatterns: [
      // 예: 기본값을 자체 규칙으로 override.
      "\\bTOKEN\\b\\s*[=:]\\s*([\"']?)([^\\s\"']+)\\1",
      "/\\bsk-[A-Za-z0-9_-]{8,}\\b/gi",
    ],
  },
}
```

### channels.whatsapp.dmPolicy (WhatsApp DM 정책)

WhatsApp 직접 채팅 (DM)이 처리되는 방식을 제어한다:

- `"pairing"` (기본값): 알 수 없는 발신자에게 pairing code 제공; 소유자가 승인해야 함
- `"allowlist"`: `channels.whatsapp.allowFrom` (또는 페어링된 허용 저장소)의 발신자만 허용
- `"open"`: 모든 인바운드 DM 허용 (`channels.whatsapp.allowFrom`에 `"*"` 포함 필요)
- `"disabled"`: 모든 인바운드 DM 무시

Pairing code는 1시간 후 만료된다; 봇은 새 요청이 생성될 때만 pairing code를 보낸다. 보류 중인 DM pairing 요청은 기본적으로 채널당 3개로 제한된다.

**Pairing 승인:**
- `openclaw pairing list whatsapp`
- `openclaw pairing approve whatsapp <id>`

### channels.whatsapp.allowFrom (WhatsApp 허용 목록)

WhatsApp 자동 응답을 트리거할 수 있는 E.164 전화번호 허용 목록 (DM 전용).
비어 있고 `channels.whatsapp.dmPolicy="pairing"`이면 알 수 없는 발신자가 pairing code를 받는다.
그룹의 경우 `channels.whatsapp.groupPolicy` + `channels.whatsapp.groupAllowFrom`을 사용하라.

```json5
{
  channels: {
    whatsapp: {
      dmPolicy: "pairing", // pairing | allowlist | open | disabled
      allowFrom: ["+15555550123", "+447700900123"],
      textChunkLimit: 4000, // 선택적 아웃바운드 청크 크기 (문자)
      chunkMode: "length", // 선택적 청킹 모드 (length | newline)
      mediaMaxMb: 50, // 선택적 인바운드 미디어 제한 (MB)
    },
  },
}
```

### channels.whatsapp.sendReadReceipts (읽음 확인 전송)

인바운드 WhatsApp 메시지가 읽음으로 표시되는지 (파란색 체크) 제어한다. 기본값: `true`.
Self-chat mode는 활성화되어 있어도 항상 읽음 확인을 건너뛴다.
계정별 override: `channels.whatsapp.accounts.<id>.sendReadReceipts`.

```json5
{
  channels: {
    whatsapp: { sendReadReceipts: false },
  },
}
```

### channels.whatsapp.accounts (다중 계정)

하나의 gateway에서 여러 WhatsApp 계정 실행:

```json5
{
  channels: {
    whatsapp: {
      accounts: {
        default: {}, // 선택적; 기본 id를 안정적으로 유지
        personal: {},
        biz: {
          // 선택적 override. 기본값: ~/.openclaw/credentials/whatsapp/biz
          // authDir: "~/.openclaw/credentials/whatsapp/biz",
        },
      },
    },
  },
}
```

**참고:**
- 아웃바운드 명령은 `default` 계정이 있으면 기본값; 그렇지 않으면 첫 번째 구성된 account id (정렬됨).
- 레거시 단일 계정 Baileys auth 디렉토리는 `openclaw doctor`에 의해 `whatsapp/default`로 마이그레이션됨.

### channels.telegram.accounts / channels.discord.accounts / channels.googlechat.accounts / channels.slack.accounts / channels.mattermost.accounts / channels.signal.accounts / channels.imessage.accounts (다중 계정)

채널당 여러 계정 실행 (각 계정에는 자체 `accountId`와 선택적 `name`이 있음):

```json5
{
  channels: {
    telegram: {
      accounts: {
        default: {
          name: "Primary bot",
          botToken: "123456:ABC...",
        },
        alerts: {
          name: "Alerts bot",
          botToken: "987654:XYZ...",
        },
      },
    },
  },
}
```

**참고:**
- `accountId`가 생략되면 `default`가 사용됨 (CLI + 라우팅).
- 환경 토큰은 기본 계정에만 적용됨.
- 기본 채널 설정 (그룹 정책, mention 게이팅 등)은 계정별로 override되지 않는 한 모든 계정에 적용됨.
- `bindings[].match.accountId`를 사용하여 각 계정을 다른 `agents.defaults`로 라우팅하라.

### Group chat mention gating (그룹 채팅 mention 게이팅)

그룹 메시지는 기본적으로 mention이 필요하다 (메타데이터 mention 또는 정규식 패턴). WhatsApp, Telegram, Discord, Google Chat, iMessage 그룹 채팅에 적용된다.

**Mention 유형:**
- **메타데이터 mention:** 네이티브 플랫폼 @-mention (예: WhatsApp 탭-투-mention). WhatsApp self-chat mode에서는 무시됨 (`channels.whatsapp.allowFrom` 참조).
- **텍스트 패턴:** `agents.list[].groupChat.mentionPatterns`에 정의된 정규식 패턴. self-chat mode와 관계없이 항상 확인됨.
- **Mention 게이팅:** mention 감지가 가능한 경우에만 적용됨 (네이티브 mention 또는 최소 하나의 mentionPattern).

```json5
{
  messages: {
    groupChat: { historyLimit: 50 },
  },
  agents: {
    list: [{ id: "main", groupChat: { mentionPatterns: ["@openclaw", "openclaw"] } }],
  },
}
```

`messages.groupChat.historyLimit`은 그룹 기록 컨텍스트의 전역 기본값을 설정한다. 채널은 `channels.<channel>.historyLimit` (또는 다중 계정의 경우 `channels.<channel>.accounts.*.historyLimit`)로 override할 수 있다. 기록 래핑을 비활성화하려면 `0`으로 설정하라.

#### DM history limits (DM 기록 제한)

DM 대화는 agent가 관리하는 세션 기반 기록을 사용한다. DM 세션당 유지되는 사용자 턴 수를 제한할 수 있다:

```json5
{
  channels: {
    telegram: {
      dmHistoryLimit: 30, // DM 세션을 30개 사용자 턴으로 제한
      dms: {
        "123456789": { historyLimit: 50 }, // 사용자별 override (사용자 ID)
      },
    },
  },
}
```

**해결 순서:**
- DM별 override: `channels.<channel>.dms[userId].historyLimit`
- Provider 기본값: `channels.<channel>.dmHistoryLimit`
- 제한 없음 (모든 기록 유지)

**지원 provider:** telegram, whatsapp, discord, slack, signal, imessage, msteams.

**Agent별 override (설정 시 우선, `[]`도 포함):**

```json5
{
  agents: {
    list: [
      { id: "work", groupChat: { mentionPatterns: ["@workbot", "\\+15555550123"] } },
      { id: "personal", groupChat: { mentionPatterns: ["@homebot", "\\+15555550999"] } },
    ],
  },
}
```

Mention 게이팅 기본값은 채널별로 있다 (`channels.whatsapp.groups`, `channels.telegram.groups`, `channels.imessage.groups`, `channels.discord.guilds`). `*.groups`가 설정되면 그룹 허용 목록으로도 작동한다; 모든 그룹을 허용하려면 `"*"`를 포함하라.

특정 텍스트 트리거에만 응답하려면 (네이티브 @-mention 무시):

```json5
{
  channels: {
    whatsapp: {
      // 자신의 번호를 포함하여 self-chat mode 활성화 (네이티브 @-mention 무시).
      allowFrom: ["+15555550123"],
      groups: { "*": { requireMention: true } },
    },
  },
  agents: {
    list: [
      {
        id: "main",
        groupChat: {
          // 이 텍스트 패턴만 응답을 트리거
          mentionPatterns: ["reisponde", "@openclaw"],
        },
      },
    ],
  },
}
```

### Group policy (per channel) (채널별 그룹 정책)

`channels.*.groupPolicy`를 사용하여 그룹/룸 메시지가 전혀 허용되는지 제어한다:

```json5
{
  channels: {
    whatsapp: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15551234567"],
    },
    telegram: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["tg:123456789", "@alice"],
    },
    signal: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15551234567"],
    },
    imessage: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["chat_id:123"],
    },
    msteams: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["user@example.com"],
    },
    discord: {
      groupPolicy: "allowlist",
      guilds: {
        GUILD_ID: {
          channels: { help: { allow: true } },
        },
      },
    },
    slack: {
      groupPolicy: "allowlist",
      channels: { "#general": { allow: true } },
    },
  },
}
```

**참고:**
- `"open"`: 그룹이 허용 목록을 우회; mention 게이팅은 여전히 적용됨.
- `"disabled"`: 모든 그룹/룸 메시지 차단.
- `"allowlist"`: 구성된 허용 목록과 일치하는 그룹/룸만 허용.
- `channels.defaults.groupPolicy`는 provider의 `groupPolicy`가 설정되지 않은 경우 기본값을 설정.
- WhatsApp/Telegram/Signal/iMessage/Microsoft Teams는 `groupAllowFrom` 사용 (fallback: 명시적 `allowFrom`).
- Discord/Slack은 채널 허용 목록 사용 (`channels.discord.guilds.*.channels`, `channels.slack.channels`).
- 그룹 DM (Discord/Slack)은 여전히 `dm.groupEnabled` + `dm.groupChannels`로 제어됨.
- 기본값은 `groupPolicy: "allowlist"` (`channels.defaults.groupPolicy`로 override되지 않는 한); 허용 목록이 구성되지 않으면 그룹 메시지가 차단됨.

### Multi-agent routing (다중 agent 라우팅)

하나의 Gateway 내에서 여러 격리된 agent (별도의 workspace, agentDir, 세션) 실행.
인바운드 메시지는 `bindings`를 통해 agent로 라우팅된다.

**agents.list[]:** agent별 override.
- `id`: 안정적인 agent id (필수).
- `default`: 선택적; 여러 개가 설정되면 첫 번째가 이기고 경고가 로깅됨. 설정된 것이 없으면 목록의 첫 번째 항목이 기본 agent.
- `name`: agent의 표시 이름.
- `workspace`: 기본값 `~/.openclaw/workspace-<id>` (main의 경우 `agents.defaults.workspace`로 fallback).
- `agentDir`: 기본값 `~/.openclaw/agents/<agentId>/agent`.
- `model`: agent별 기본 모델, 해당 agent에 대해 `agents.defaults.model`을 override.
  - 문자열 형식: `"provider/model"`, `agents.defaults.model.primary`만 override
  - 객체 형식: `{ primary, fallbacks }` (fallbacks는 `agents.defaults.model.fallbacks`를 override; `[]`는 해당 agent에 대한 전역 fallbacks 비활성화)
- `identity`: agent별 name/theme/emoji (mention 패턴 + ack 반응에 사용).
- `groupChat`: agent별 mention 게이팅 (`mentionPatterns`).
- `sandbox`: agent별 sandbox 설정 (`agents.defaults.sandbox` override).
  - `mode`: `"off"` | `"non-main"` | `"all"`
  - `workspaceAccess`: `"none"` | `"ro"` | `"rw"`
  - `scope`: `"session"` | `"agent"` | `"shared"`
  - `workspaceRoot`: 커스텀 sandbox workspace 루트
  - `docker`: agent별 docker override (예: image, network, env, setupCommand, limits; `scope: "shared"`일 때 무시됨)
  - `browser`: agent별 sandboxed browser override (`scope: "shared"`일 때 무시됨)
  - `prune`: agent별 sandbox 정리 override (`scope: "shared"`일 때 무시됨)
- `subagents`: agent별 sub-agent 기본값.
  - `allowAgents`: 이 agent에서 sessions_spawn을 위한 agent id 허용 목록 (`["*"]` = 모두 허용; 기본값: 동일한 agent만)
- `tools`: agent별 도구 제한 (sandbox 도구 정책 전에 적용됨).
  - `profile`: 기본 도구 프로필 (allow/deny 전에 적용)
  - `allow`: 허용된 도구 이름 배열
  - `deny`: 거부된 도구 이름 배열 (deny가 우선)

**agents.defaults:** 공유 agent 기본값 (model, workspace, sandbox 등).

**bindings[]:** 인바운드 메시지를 `agentId`로 라우팅.
- `match.channel` (필수)
- `match.accountId` (선택적; `*` = 모든 계정; 생략 = 기본 계정)
- `match.peer` (선택적; `{ kind: dm|group|channel, id }`)
- `match.guildId` / `match.teamId` (선택적; 채널별)

**결정적 매치 순서:**
1. `match.peer`
2. `match.guildId`
3. `match.teamId`
4. `match.accountId` (정확, peer/guild/team 없음)
5. `match.accountId: "*"` (채널 전체, peer/guild/team 없음)
6. 기본 agent (`agents.list[].default`, 그렇지 않으면 첫 번째 목록 항목, 그렇지 않으면 `"main"`)

각 매치 tier 내에서 `bindings`의 첫 번째 일치 항목이 이긴다.

#### Per-agent access profiles (agent별 접근 프로필)

각 agent는 자체 sandbox + 도구 정책을 가질 수 있다. 하나의 gateway에서 접근 수준을 혼합하려면 이것을 사용하라:

- 전체 접근 (개인 agent)
- 읽기 전용 도구 + workspace
- 파일시스템 접근 없음 (메시징/세션 도구만)

우선순위와 추가 예제는 [Multi-Agent Sandbox & Tools](/multi-agent-sandbox-tools)를 참조하라.

**전체 접근 (sandbox 없음):**
```json5
{
  agents: {
    list: [
      {
        id: "personal",
        workspace: "~/.openclaw/workspace-personal",
        sandbox: { mode: "off" },
      },
    ],
  },
}
```

**읽기 전용 도구 + 읽기 전용 workspace:**
```json5
{
  agents: {
    list: [
      {
        id: "family",
        workspace: "~/.openclaw/workspace-family",
        sandbox: {
          mode: "all",
          scope: "agent",
          workspaceAccess: "ro",
        },
        tools: {
          allow: [
            "read",
            "sessions_list",
            "sessions_history",
            "sessions_send",
            "sessions_spawn",
            "session_status",
          ],
          deny: ["write", "edit", "apply_patch", "exec", "process", "browser"],
        },
      },
    ],
  },
}
```

**파일시스템 접근 없음 (메시징/세션 도구 활성화):**
```json5
{
  agents: {
    list: [
      {
        id: "public",
        workspace: "~/.openclaw/workspace-public",
        sandbox: {
          mode: "all",
          scope: "agent",
          workspaceAccess: "none",
        },
        tools: {
          allow: [
            "sessions_list",
            "sessions_history",
            "sessions_send",
            "sessions_spawn",
            "session_status",
            "whatsapp",
            "telegram",
            "slack",
            "discord",
            "gateway",
          ],
          deny: [
            "read",
            "write",
            "edit",
            "apply_patch",
            "exec",
            "process",
            "browser",
            "canvas",
            "nodes",
            "cron",
            "gateway",
            "image",
          ],
        },
      },
    ],
  },
}
```

**예제: 두 WhatsApp 계정 → 두 agent:**
```json5
{
  agents: {
    list: [
      { id: "home", default: true, workspace: "~/.openclaw/workspace-home" },
      { id: "work", workspace: "~/.openclaw/workspace-work" },
    ],
  },
  bindings: [
    { agentId: "home", match: { channel: "whatsapp", accountId: "personal" } },
    { agentId: "work", match: { channel: "whatsapp", accountId: "biz" } },
  ],
  channels: {
    whatsapp: {
      accounts: {
        personal: {},
        biz: {},
      },
    },
  },
}
```

### tools.agentToAgent (optional) (agent 간 메시징)

Agent 간 메시징은 opt-in이다:

```json5
{
  tools: {
    agentToAgent: {
      enabled: false,
      allow: ["home", "work"],
    },
  },
}
```

### messages.queue (메시지 큐)

agent 실행이 이미 활성화되어 있을 때 인바운드 메시지가 어떻게 동작하는지 제어한다.

```json5
{
  messages: {
    queue: {
      mode: "collect", // steer | followup | collect | steer-backlog (steer+backlog ok) | interrupt (queue=steer 레거시)
      debounceMs: 1000,
      cap: 20,
      drop: "summarize", // old | new | summarize
      byChannel: {
        whatsapp: "collect",
        telegram: "collect",
        discord: "collect",
        imessage: "collect",
        webchat: "collect",
      },
    },
  },
}
```

### messages.inbound (인바운드 메시지)

동일 발신자로부터의 빠른 인바운드 메시지를 debounce하여 여러 연속 메시지가 단일 agent 턴이 되도록 한다. Debouncing은 채널 + 대화별로 범위가 지정되며 응답 스레딩/ID에 가장 최근 메시지를 사용한다.

```json5
{
  messages: {
    inbound: {
      debounceMs: 2000, // 0은 비활성화
      byChannel: {
        whatsapp: 5000,
        slack: 1500,
        discord: 1500,
      },
    },
  },
}
```

**참고:**
- Debounce는 텍스트 전용 메시지를 배치; 미디어/첨부 파일은 즉시 플러시.
- 제어 명령 (예: `/queue`, `/new`)은 debouncing을 우회하여 독립적으로 유지.

### commands (채팅 명령 처리)

커넥터 전체에서 채팅 명령이 어떻게 활성화되는지 제어한다.

```json5
{
  commands: {
    native: "auto", // 지원될 때 네이티브 명령 등록 (auto)
    text: true, // 채팅 메시지에서 슬래시 명령 파싱
    bash: false, // ! 허용 (별칭: /bash) (호스트 전용; tools.elevated 허용 목록 필요)
    bashForegroundMs: 2000, // bash 포그라운드 윈도우 (0은 즉시 백그라운드)
    config: false, // /config 허용 (디스크에 쓰기)
    debug: false, // /debug 허용 (런타임 전용 override)
    restart: false, // /restart + gateway restart 도구 허용
    useAccessGroups: true, // 명령에 대한 access-group 허용 목록/정책 적용
  },
}
```

**참고:**
- 텍스트 명령은 독립 메시지로 전송해야 하며 선행 `/`를 사용해야 한다 (일반 텍스트 별칭 없음).
- `commands.text: false`는 명령을 위한 채팅 메시지 파싱을 비활성화.
- `commands.native: "auto"` (기본값)는 Discord/Telegram에서 네이티브 명령을 켜고 Slack은 끔; 지원되지 않는 채널은 텍스트 전용으로 유지.
- `commands.native: true|false`로 모두 강제하거나, `channels.discord.commands.native`, `channels.telegram.commands.native`, `channels.slack.commands.native` (bool 또는 `"auto"`)로 채널별 override. `false`는 시작 시 Discord/Telegram에서 이전에 등록된 명령을 지움; Slack 명령은 Slack 앱에서 관리됨.
- `channels.telegram.customCommands`는 추가 Telegram 봇 메뉴 항목을 추가. 이름은 정규화됨; 네이티브 명령과의 충돌은 무시됨.
- `commands.bash: true`는 `!`로 호스트 shell 명령을 실행할 수 있게 함 (`/bash`도 별칭으로 작동). `tools.elevated.enabled`가 필요하고 `tools.elevated.allowFrom`에서 발신자를 허용 목록에 추가해야 함.
- `commands.bashForegroundMs`는 bash가 백그라운드하기 전에 대기하는 시간을 제어. bash 작업이 실행 중일 때 새로운 `!` 요청은 거부됨 (한 번에 하나).
- `commands.config: true`는 `/config`를 활성화 (`openclaw.json` 읽기/쓰기).
- `channels.<channel>.configWrites`는 해당 채널에서 시작된 설정 변경을 게이트 (기본값: `true`). `/config set|unset` 및 provider별 자동 마이그레이션 (Telegram 슈퍼그룹 ID 변경, Slack 채널 ID 변경)에 적용.
- `commands.debug: true`는 `/debug`를 활성화 (런타임 전용 override).
- `commands.restart: true`는 `/restart` 및 gateway 도구 restart 액션을 활성화.
- `commands.useAccessGroups: false`는 명령이 access-group 허용 목록/정책을 우회하도록 허용.
- 슬래시 명령과 directive는 인증된 발신자에게만 적용됨. 인증은 채널 허용 목록/페어링 + `commands.useAccessGroups`에서 파생됨.

### web (WhatsApp web 채널 런타임)

WhatsApp은 gateway의 web 채널 (Baileys Web)을 통해 실행된다. 연결된 세션이 있으면 자동으로 시작된다.
기본적으로 끄려면 `web.enabled: false`로 설정하라.

```json5
{
  web: {
    enabled: true,
    heartbeatSeconds: 60,
    reconnect: {
      initialMs: 2000,
      maxMs: 120000,
      factor: 1.4,
      jitter: 0.2,
      maxAttempts: 0,
    },
  },
}
```

### channels.telegram (봇 전송)

OpenClaw는 `channels.telegram` 설정 섹션이 존재할 때만 Telegram을 시작한다. 봇 토큰은 `channels.telegram.botToken` (또는 `channels.telegram.tokenFile`)에서 확인되며, 기본 계정에 대해 `TELEGRAM_BOT_TOKEN`이 fallback으로 사용된다.
자동 시작을 비활성화하려면 `channels.telegram.enabled: false`로 설정하라.
다중 계정 지원은 `channels.telegram.accounts` 아래에 있다 (위의 다중 계정 섹션 참조). 환경 토큰은 기본 계정에만 적용된다.
Telegram 시작 설정 쓰기 (슈퍼그룹 ID 마이그레이션 및 `/config set|unset` 포함)를 차단하려면 `channels.telegram.configWrites: false`로 설정하라.

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "your-bot-token",
      dmPolicy: "pairing", // pairing | allowlist | open | disabled
      allowFrom: ["tg:123456789"], // 선택적; "open"은 ["*"] 필요
      groups: {
        "*": { requireMention: true },
        "-1001234567890": {
          allowFrom: ["@admin"],
          systemPrompt: "Keep answers brief.",
          topics: {
            "99": {
              requireMention: false,
              skills: ["search"],
              systemPrompt: "Stay on topic.",
            },
          },
        },
      },
      customCommands: [
        { command: "backup", description: "Git backup" },
        { command: "generate", description: "Create an image" },
      ],
      historyLimit: 50, // 컨텍스트로 마지막 N개 그룹 메시지 포함 (0은 비활성화)
      replyToMode: "first", // off | first | all
      linkPreview: true, // 아웃바운드 링크 미리보기 토글
      streamMode: "partial", // off | partial | block (드래프트 스트리밍; 블록 스트리밍과 별개)
      draftChunk: {
        // 선택적; streamMode=block일 때만
        minChars: 200,
        maxChars: 800,
        breakPreference: "paragraph", // paragraph | newline | sentence
      },
      actions: { reactions: true, sendMessage: true }, // 도구 액션 게이트 (false는 비활성화)
      reactionNotifications: "own", // off | own | all
      mediaMaxMb: 5,
      retry: {
        // 아웃바운드 재시도 정책
        attempts: 3,
        minDelayMs: 400,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
      network: {
        // 전송 override
        autoSelectFamily: false,
      },
      proxy: "socks5://localhost:9050",
      webhookUrl: "https://example.com/telegram-webhook", // webhookSecret 필요
      webhookSecret: "secret",
      webhookPath: "/telegram-webhook",
    },
  },
}
```

**드래프트 스트리밍 참고:**
- Telegram `sendMessageDraft` 사용 (드래프트 버블, 실제 메시지 아님).
- 비공개 채팅 토픽 필요 (DM의 `message_thread_id`; 봇에 토픽 활성화됨).
- `/reasoning stream`은 reasoning을 드래프트로 스트리밍한 다음 최종 답변을 전송.

재시도 정책 기본값과 동작은 [Retry policy](/concepts/retry)에 문서화됨.

### channels.discord (봇 전송)

봇 토큰과 선택적 게이팅을 설정하여 Discord 봇을 구성하라:
다중 계정 지원은 `channels.discord.accounts` 아래에 있다 (위의 다중 계정 섹션 참조). 환경 토큰은 기본 계정에만 적용된다.

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "your-bot-token",
      mediaMaxMb: 8, // 인바운드 미디어 크기 제한
      allowBots: false, // 봇 작성 메시지 허용
      actions: {
        // 도구 액션 게이트 (false는 비활성화)
        reactions: true,
        stickers: true,
        polls: true,
        permissions: true,
        messages: true,
        threads: true,
        pins: true,
        search: true,
        memberInfo: true,
        roleInfo: true,
        roles: false,
        channelInfo: true,
        voiceStatus: true,
        events: true,
        moderation: false,
      },
      replyToMode: "off", // off | first | all
      dm: {
        enabled: true, // false일 때 모든 DM 비활성화
        policy: "pairing", // pairing | allowlist | open | disabled
        allowFrom: ["1234567890", "steipete"], // 선택적 DM 허용 목록 ("open"은 ["*"] 필요)
        groupEnabled: false, // 그룹 DM 활성화
        groupChannels: ["openclaw-dm"], // 선택적 그룹 DM 허용 목록
      },
      guilds: {
        "123456789012345678": {
          // guild id (권장) 또는 slug
          slug: "friends-of-openclaw",
          requireMention: false, // guild별 기본값
          reactionNotifications: "own", // off | own | all | allowlist
          users: ["987654321098765432"], // 선택적 guild별 사용자 허용 목록
          channels: {
            general: { allow: true },
            help: {
              allow: true,
              requireMention: true,
              users: ["987654321098765432"],
              skills: ["docs"],
              systemPrompt: "Short answers only.",
            },
          },
        },
      },
      historyLimit: 20, // 컨텍스트로 마지막 N개 guild 메시지 포함
      textChunkLimit: 2000, // 선택적 아웃바운드 텍스트 청크 크기 (문자)
      chunkMode: "length", // 선택적 청킹 모드 (length | newline)
      maxLinesPerMessage: 17, // 메시지당 소프트 최대 줄 수 (Discord UI 클리핑)
      retry: {
        // 아웃바운드 재시도 정책
        attempts: 3,
        minDelayMs: 500,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
    },
  },
}
```

OpenClaw는 `channels.discord` 설정 섹션이 존재할 때만 Discord를 시작한다. 토큰은 `channels.discord.token`에서 확인되며, 기본 계정에 대해 `DISCORD_BOT_TOKEN`이 fallback으로 사용된다 (`channels.discord.enabled`가 `false`가 아닌 한). cron/CLI 명령의 전달 대상을 지정할 때 `user:<id>` (DM) 또는 `channel:<id>` (guild 채널)를 사용하라; 순수 숫자 ID는 모호하여 거부됨.

Guild slug는 소문자이며 공백은 `-`로 대체; 채널 키는 slugged 채널 이름 사용 (선행 `#` 없음). 이름 변경 모호성을 피하기 위해 guild id를 키로 선호하라.

봇 작성 메시지는 기본적으로 무시됨. `channels.discord.allowBots`로 활성화 (자체 메시지는 자기 응답 루프 방지를 위해 여전히 필터링됨).

**반응 알림 모드:**
- `off`: 반응 이벤트 없음.
- `own`: 봇 자체 메시지에 대한 반응 (기본값).
- `all`: 모든 메시지에 대한 모든 반응.
- `allowlist`: `guilds.<id>.users`의 모든 메시지에 대한 반응 (빈 목록은 비활성화).

아웃바운드 텍스트는 `channels.discord.textChunkLimit` (기본값 2000)으로 청킹된다. 길이 청킹 전에 빈 줄 (단락 경계)에서 분할하려면 `channels.discord.chunkMode="newline"`을 설정하라. Discord 클라이언트는 매우 긴 메시지를 클리핑할 수 있으므로, `channels.discord.maxLinesPerMessage` (기본값 17)는 2000자 미만이어도 긴 다중 줄 응답을 분할한다.

재시도 정책 기본값과 동작은 [Retry policy](/concepts/retry)에 문서화됨.

### channels.googlechat (Chat API webhook)

Google Chat은 앱 수준 인증 (서비스 계정)으로 HTTP webhook을 통해 실행된다.
다중 계정 지원은 `channels.googlechat.accounts` 아래에 있다 (위의 다중 계정 섹션 참조). 환경 변수는 기본 계정에만 적용된다.

```json5
{
  channels: {
    googlechat: {
      enabled: true,
      serviceAccountFile: "/path/to/service-account.json",
      audienceType: "app-url", // app-url | project-number
      audience: "https://gateway.example.com/googlechat",
      webhookPath: "/googlechat",
      botUser: "users/1234567890", // 선택적; mention 감지 개선
      dm: {
        enabled: true,
        policy: "pairing", // pairing | allowlist | open | disabled
        allowFrom: ["users/1234567890"], // 선택적; "open"은 ["*"] 필요
      },
      groupPolicy: "allowlist",
      groups: {
        "spaces/AAAA": { allow: true, requireMention: true },
      },
      actions: { reactions: true },
      typingIndicator: "message",
      mediaMaxMb: 20,
    },
  },
}
```

**참고:**
- 서비스 계정 JSON은 inline (`serviceAccount`) 또는 파일 기반 (`serviceAccountFile`)일 수 있음.
- 기본 계정에 대한 환경 fallback: `GOOGLE_CHAT_SERVICE_ACCOUNT` 또는 `GOOGLE_CHAT_SERVICE_ACCOUNT_FILE`.
- `audienceType` + `audience`는 Chat 앱의 webhook 인증 설정과 일치해야 함.
- 전달 대상 설정 시 `spaces/` 또는 `users/` 사용.

### channels.slack (socket mode)

Slack은 Socket Mode로 실행되며 봇 토큰과 앱 토큰이 모두 필요하다:

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "xoxb-...",
      appToken: "xapp-...",
      dm: {
        enabled: true,
        policy: "pairing", // pairing | allowlist | open | disabled
        allowFrom: ["U123", "U456", "*"], // 선택적; "open"은 ["*"] 필요
        groupEnabled: false,
        groupChannels: ["G123"],
      },
      channels: {
        C123: { allow: true, requireMention: true, allowBots: false },
        "#general": {
          allow: true,
          requireMention: true,
          allowBots: false,
          users: ["U123"],
          skills: ["docs"],
          systemPrompt: "Short answers only.",
        },
      },
      historyLimit: 50, // 컨텍스트로 마지막 N개 채널/그룹 메시지 포함 (0은 비활성화)
      allowBots: false,
      reactionNotifications: "own", // off | own | all | allowlist
      reactionAllowlist: ["U123"],
      replyToMode: "off", // off | first | all
      thread: {
        historyScope: "thread", // thread | channel
        inheritParent: false,
      },
      actions: {
        reactions: true,
        messages: true,
        pins: true,
        memberInfo: true,
        emojiList: true,
      },
      slashCommand: {
        enabled: true,
        name: "openclaw",
        sessionPrefix: "slack:slash",
        ephemeral: true,
      },
      textChunkLimit: 4000,
      chunkMode: "length",
      mediaMaxMb: 20,
    },
  },
}
```

다중 계정 지원은 `channels.slack.accounts` 아래에 있다 (위의 다중 계정 섹션 참조). 환경 토큰은 기본 계정에만 적용된다.

OpenClaw는 provider가 활성화되고 두 토큰이 설정되면 Slack을 시작한다 (설정 또는 `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN`을 통해). cron/CLI 명령의 전달 대상을 지정할 때 `user:<id>` (DM) 또는 `channel:<id>`를 사용하라.

Slack 시작 설정 쓰기 (채널 ID 마이그레이션 및 `/config set|unset` 포함)를 차단하려면 `channels.slack.configWrites: false`로 설정하라.

봇 작성 메시지는 기본적으로 무시됨. `channels.slack.allowBots` 또는 `channels.slack.channels.<id>.allowBots`로 활성화.

**반응 알림 모드:**
- `off`: 반응 이벤트 없음.
- `own`: 봇 자체 메시지에 대한 반응 (기본값).
- `all`: 모든 메시지에 대한 모든 반응.
- `allowlist`: `channels.slack.reactionAllowlist`의 모든 메시지에 대한 반응 (빈 목록은 비활성화).

**스레드 세션 격리:**
- `channels.slack.thread.historyScope`는 스레드 기록이 스레드별 (`thread`, 기본값) 또는 채널 전체 공유 (`channel`)인지 제어.
- `channels.slack.thread.inheritParent`는 새 스레드 세션이 부모 채널 transcript를 상속하는지 제어 (기본값: `false`).

**Slack 액션 그룹 (slack 도구 액션 게이트):**
| 액션 그룹 | 기본값 | 참고 |
|-----------|--------|------|
| reactions | 활성화됨 | React + 반응 목록 |
| messages | 활성화됨 | 읽기/전송/편집/삭제 |
| pins | 활성화됨 | Pin/unpin/목록 |
| memberInfo | 활성화됨 | 멤버 정보 |
| emojiList | 활성화됨 | 커스텀 이모지 목록 |

### channels.mattermost (봇 토큰)

Mattermost는 플러그인으로 제공되며 코어 설치에 번들되지 않는다.
먼저 설치하라: `openclaw plugins install @openclaw/mattermost` (또는 git checkout에서 `./extensions/mattermost`).

Mattermost는 봇 토큰과 서버의 base URL이 필요하다:

```json5
{
  channels: {
    mattermost: {
      enabled: true,
      botToken: "mm-token",
      baseUrl: "https://chat.example.com",
      dmPolicy: "pairing",
      chatmode: "oncall", // oncall | onmessage | onchar
      oncharPrefixes: [">", "!"],
      textChunkLimit: 4000,
      chunkMode: "length",
    },
  },
}
```

OpenClaw는 계정이 구성되고 (봇 토큰 + base URL) 활성화되면 Mattermost를 시작한다. 토큰 + base URL은 `channels.mattermost.botToken` + `channels.mattermost.baseUrl` 또는 기본 계정에 대해 `MATTERMOST_BOT_TOKEN` + `MATTERMOST_URL`에서 확인된다 (`channels.mattermost.enabled`가 `false`가 아닌 한).

**채팅 모드:**
- `oncall` (기본값): @mention될 때만 채널 메시지에 응답.
- `onmessage`: 모든 채널 메시지에 응답.
- `onchar`: 메시지가 트리거 prefix로 시작할 때 응답 (`channels.mattermost.oncharPrefixes`, 기본값 `[">", "!"]`).

**접근 제어:**
- 기본 DM: `channels.mattermost.dmPolicy="pairing"` (알 수 없는 발신자에게 pairing code 제공).
- 공개 DM: `channels.mattermost.dmPolicy="open"` + `channels.mattermost.allowFrom=["*"]`.
- 그룹: `channels.mattermost.groupPolicy="allowlist"` 기본값 (mention 게이팅됨). 발신자를 제한하려면 `channels.mattermost.groupAllowFrom` 사용.

다중 계정 지원은 `channels.mattermost.accounts` 아래에 있다 (위의 다중 계정 섹션 참조). 환경 변수는 기본 계정에만 적용된다.

전달 대상 지정 시 `channel:<id>` 또는 `user:<id>` (또는 `@username`) 사용; 순수 id는 채널 id로 취급됨.

### channels.signal (signal-cli)

Signal 반응은 시스템 이벤트를 발생시킬 수 있다 (공유 반응 도구):

```json5
{
  channels: {
    signal: {
      reactionNotifications: "own", // off | own | all | allowlist
      reactionAllowlist: ["+15551234567", "uuid:123e4567-e89b-12d3-a456-426614174000"],
      historyLimit: 50, // 컨텍스트로 마지막 N개 그룹 메시지 포함 (0은 비활성화)
    },
  },
}
```

**반응 알림 모드:**
- `off`: 반응 이벤트 없음.
- `own`: 봇 자체 메시지에 대한 반응 (기본값).
- `all`: 모든 메시지에 대한 모든 반응.
- `allowlist`: `channels.signal.reactionAllowlist`의 모든 메시지에 대한 반응 (빈 목록은 비활성화).

### channels.imessage (imsg CLI)

OpenClaw는 `imsg rpc` (stdio를 통한 JSON-RPC)를 생성한다. 데몬이나 포트가 필요 없다.

```json5
{
  channels: {
    imessage: {
      enabled: true,
      cliPath: "imsg",
      dbPath: "~/Library/Messages/chat.db",
      remoteHost: "user@gateway-host", // SSH wrapper 사용 시 원격 첨부 파일용 SCP
      dmPolicy: "pairing", // pairing | allowlist | open | disabled
      allowFrom: ["+15555550123", "user@example.com", "chat_id:123"],
      historyLimit: 50, // 컨텍스트로 마지막 N개 그룹 메시지 포함 (0은 비활성화)
      includeAttachments: false,
      mediaMaxMb: 16,
      service: "auto",
      region: "US",
    },
  },
}
```

다중 계정 지원은 `channels.imessage.accounts` 아래에 있다 (위의 다중 계정 섹션 참조).

**참고:**
- Messages DB에 대한 Full Disk Access 필요.
- 첫 번째 전송은 Messages 자동화 권한을 요청.
- `chat_id:` 대상 선호. 채팅을 나열하려면 `imsg chats --limit 20` 사용.
- `channels.imessage.cliPath`는 wrapper 스크립트를 가리킬 수 있음 (예: `imsg rpc`를 실행하는 다른 Mac으로 ssh); 비밀번호 프롬프트를 피하기 위해 SSH 키 사용.
- 원격 SSH wrapper의 경우, `includeAttachments`가 활성화되면 SCP를 통해 첨부 파일을 가져오기 위해 `channels.imessage.remoteHost` 설정.

**예제 wrapper:**
```bash
#!/usr/bin/env bash
exec ssh -T gateway-host imsg "$@"
```

### agents.defaults.workspace (agent 기본 workspace)

agent가 파일 작업에 사용하는 단일 전역 workspace 디렉토리를 설정한다.
기본값: `~/.openclaw/workspace`.

```json5
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
}
```

`agents.defaults.sandbox`가 활성화되면, non-main 세션은 `agents.defaults.sandbox.workspaceRoot` 아래의 자체 scope별 workspace로 override할 수 있다.

### agents.defaults.repoRoot (선택적 저장소 루트)

시스템 프롬프트의 Runtime 줄에 표시할 선택적 저장소 루트. 설정되지 않으면 OpenClaw는 workspace (및 현재 작업 디렉토리)에서 위쪽으로 이동하며 `.git` 디렉토리를 감지하려고 시도한다. 경로가 존재해야 사용됨.

```json5
{
  agents: { defaults: { repoRoot: "~/Projects/openclaw" } },
}
```

### agents.defaults.skipBootstrap (부트스트랩 건너뛰기)

workspace 부트스트랩 파일 (`AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `USER.md`, `BOOTSTRAP.md`)의 자동 생성을 비활성화한다.
workspace 파일이 repo에서 오는 사전 준비된 배포에 사용하라.

```json5
{
  agents: { defaults: { skipBootstrap: true } },
}
```

### agents.defaults.bootstrapMaxChars (부트스트랩 최대 문자)

truncation (잘림) 전에 시스템 프롬프트에 주입되는 각 workspace 부트스트랩 파일의 최대 문자. 기본값: 20000.
파일이 이 제한을 초과하면 OpenClaw는 경고를 로깅하고 마커와 함께 잘린 head/tail을 주입한다.

```json5
{
  agents: { defaults: { bootstrapMaxChars: 20000 } },
}
```

### agents.defaults.userTimezone (사용자 시간대)

시스템 프롬프트 컨텍스트를 위한 사용자의 시간대를 설정한다 (메시지 envelope의 타임스탬프용이 아님). 설정되지 않으면 OpenClaw는 런타임에 호스트 시간대를 사용한다.

```json5
{
  agents: { defaults: { userTimezone: "America/Chicago" } },
}
```

### agents.defaults.timeFormat (시간 형식)

시스템 프롬프트의 Current Date & Time 섹션에 표시되는 시간 형식을 제어한다.
기본값: `auto` (OS 기본 설정).

```json5
{
  agents: { defaults: { timeFormat: "auto" } }, // auto | 12 | 24
}
```

### messages (메시지)

인바운드/아웃바운드 prefix와 선택적 ack 반응을 제어한다.
큐잉, 세션, 스트리밍 컨텍스트는 [Messages](/concepts/messages)를 참조하라.

```json5
{
  messages: {
    responsePrefix: "🦞", // 또는 "auto"
    ackReaction: "👀",
    ackReactionScope: "group-mentions",
    removeAckAfterReply: false,
  },
}
```

`responsePrefix`는 이미 존재하지 않는 한 채널 전체의 모든 아웃바운드 응답 (도구 요약, 블록 스트리밍, 최종 응답)에 적용된다.
`messages.responsePrefix`가 설정되지 않으면 기본적으로 prefix가 적용되지 않는다. WhatsApp self-chat 응답은 예외: 설정되면 `[{identity.name}]`로 기본값, 그렇지 않으면 `[openclaw]`, 따라서 같은 전화 대화가 읽기 쉽게 유지된다.
라우팅된 agent에 대해 `[{identity.name}]`를 유도하려면 `"auto"`로 설정하라 (설정된 경우).

#### Template variables (템플릿 변수)

`responsePrefix` 문자열은 동적으로 해결되는 템플릿 변수를 포함할 수 있다:

| 변수 | 설명 | 예 |
|------|------|-----|
| `{model}` | 짧은 모델 이름 | claude-opus-4-5, gpt-4o |
| `{modelFull}` | 전체 모델 식별자 | anthropic/claude-opus-4-5 |
| `{provider}` | Provider 이름 | anthropic, openai |
| `{thinkingLevel}` | 현재 thinking 레벨 | high, low, off |
| `{identity.name}` | Agent identity 이름 | ("auto" 모드와 동일) |

변수는 대소문자 구분 없음 (`{MODEL}` = `{model}`). `{think}`는 `{thinkingLevel}`의 별칭.
해결되지 않은 변수는 리터럴 텍스트로 남음.

```json5
{
  messages: {
    responsePrefix: "[{model} | think:{thinkingLevel}]",
  },
}
```

**예제 출력:** `[claude-opus-4-5 | think:high] Here's my response...`

WhatsApp 인바운드 prefix는 `channels.whatsapp.messagePrefix`를 통해 구성됨 (deprecated: `messages.messagePrefix`). 기본값은 변경되지 않음: `channels.whatsapp.allowFrom`이 비어 있으면 `"[openclaw]"`, 그렇지 않으면 `""` (prefix 없음). `"[openclaw]"` 사용 시, 라우팅된 agent에 `identity.name`이 설정되어 있으면 OpenClaw가 대신 `[{identity.name}]`을 사용.

`ackReaction`은 반응을 지원하는 채널 (Slack/Discord/Telegram/Google Chat)에서 인바운드 메시지를 확인하기 위해 best-effort 이모지 반응을 보낸다. 설정되면 활성 agent의 `identity.emoji`로 기본값, 그렇지 않으면 "👀". 비활성화하려면 `""`로 설정.

`ackReactionScope`는 반응이 발생하는 시점을 제어:
- `group-mentions` (기본값): 그룹/룸이 mention을 요구하고 봇이 mention된 경우에만
- `group-all`: 모든 그룹/룸 메시지
- `direct`: 직접 메시지만
- `all`: 모든 메시지

`removeAckAfterReply`는 응답이 전송된 후 봇의 ack 반응을 제거한다 (Slack/Discord/Telegram/Google Chat만). 기본값: `false`.

#### messages.tts (텍스트 음성 변환)

아웃바운드 응답에 대한 text-to-speech를 활성화한다. 켜면 OpenClaw는 ElevenLabs 또는 OpenAI를 사용하여 오디오를 생성하고 응답에 첨부한다. Telegram은 Opus 음성 노트 사용; 다른 채널은 MP3 오디오 전송.

```json5
{
  messages: {
    tts: {
      auto: "always", // off | always | inbound | tagged
      mode: "final", // final | all (도구/블록 응답 포함)
      provider: "elevenlabs",
      summaryModel: "openai/gpt-4.1-mini",
      modelOverrides: {
        enabled: true,
      },
      maxTextLength: 4000,
      timeoutMs: 30000,
      prefsPath: "~/.openclaw/settings/tts.json",
      elevenlabs: {
        apiKey: "elevenlabs_api_key",
        baseUrl: "https://api.elevenlabs.io",
        voiceId: "voice_id",
        modelId: "eleven_multilingual_v2",
        seed: 42,
        applyTextNormalization: "auto",
        languageCode: "en",
        voiceSettings: {
          stability: 0.5,
          similarityBoost: 0.75,
          style: 0.0,
          useSpeakerBoost: true,
          speed: 1.0,
        },
      },
      openai: {
        apiKey: "openai_api_key",
        model: "gpt-4o-mini-tts",
        voice: "alloy",
      },
    },
  },
}
```

**참고:**
- `messages.tts.auto`는 auto-TTS 제어 (`off`, `always`, `inbound`, `tagged`).
- `/tts off|always|inbound|tagged`는 세션별 auto 모드 설정 (설정 override).
- `messages.tts.enabled`는 레거시; doctor가 `messages.tts.auto`로 마이그레이션.
- `prefsPath`는 로컬 override 저장 (provider/limit/summarize).
- `maxTextLength`는 TTS 입력의 하드 제한; 요약은 맞추기 위해 잘림.
- `summaryModel`은 auto-summary를 위해 `agents.defaults.model.primary`를 override.
  - `provider/model` 또는 `agents.defaults.models`의 별칭 허용.
- `modelOverrides`는 `[[tts:...]]` 태그 같은 모델 기반 override 활성화 (기본값 켜짐).
- `/tts limit`과 `/tts summary`는 사용자별 요약 설정 제어.
- `apiKey` 값은 `ELEVENLABS_API_KEY`/`XI_API_KEY` 및 `OPENAI_API_KEY`로 fallback.
- `elevenlabs.baseUrl`은 ElevenLabs API base URL override.
- `elevenlabs.voiceSettings`는 stability/similarityBoost/style (0..1), useSpeakerBoost, speed (0.5..2.0) 지원.

### talk (Talk 모드)

Talk 모드 기본값 (macOS/iOS/Android). Voice ID는 설정되지 않으면 `ELEVENLABS_VOICE_ID` 또는 `SAG_VOICE_ID`로 fallback.
`apiKey`는 설정되지 않으면 `ELEVENLABS_API_KEY` (또는 gateway의 shell profile)로 fallback.
`voiceAliases`는 Talk directive가 친숙한 이름을 사용할 수 있게 함 (예: `"voice":"Clawd"`).

```json5
{
  talk: {
    voiceId: "elevenlabs_voice_id",
    voiceAliases: {
      Clawd: "EXAVITQu4vr4xnSDxMaL",
      Roger: "CwhRBWXzGAHq8TQ4Fs17",
    },
    modelId: "eleven_v3",
    outputFormat: "mp3_44100_128",
    apiKey: "elevenlabs_api_key",
    interruptOnSpeech: true,
  },
}
```

### agents.defaults (agent 기본값)

내장 agent 런타임을 제어한다 (model/thinking/verbose/timeouts).
`agents.defaults.models`는 구성된 모델 카탈로그를 정의한다 (`/model`의 허용 목록으로도 작동).
`agents.defaults.model.primary`는 기본 모델을 설정; `agents.defaults.model.fallbacks`는 전역 failover.
`agents.defaults.imageModel`은 선택적이며 primary 모델에 이미지 입력이 없는 경우에만 사용됨.

각 `agents.defaults.models` 항목에 포함할 수 있는 것:
- `alias` (선택적 모델 단축키, 예: `/opus`).
- `params` (모델 요청에 전달되는 선택적 provider별 API params).

`params`는 스트리밍 실행 (내장 agent + compaction)에도 적용됨. 현재 지원 키: `temperature`, `maxTokens`. call-time 옵션과 병합됨; caller 제공 값이 이김. `temperature`는 고급 노브—모델의 기본값을 알고 변경이 필요하지 않으면 설정하지 않는 것이 좋음.

**예제:**
```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-5-20250929": {
          params: { temperature: 0.6 },
        },
        "openai/gpt-5.2": {
          params: { maxTokens: 8192 },
        },
      },
    },
  },
}
```

Z.AI GLM-4.x 모델은 다음 경우를 제외하고 자동으로 thinking 모드를 활성화:
- `--thinking off`를 설정하거나,
- `agents.defaults.models["zai/<model>"].params.thinking`을 직접 정의.

OpenClaw는 몇 가지 내장 별칭 단축키도 제공한다. 기본값은 모델이 이미 `agents.defaults.models`에 있는 경우에만 적용:

- `opus` -> `anthropic/claude-opus-4-5`
- `sonnet` -> `anthropic/claude-sonnet-4-5`
- `gpt` -> `openai/gpt-5.2`
- `gpt-mini` -> `openai/gpt-5-mini`
- `gemini` -> `google/gemini-3-pro-preview`
- `gemini-flash` -> `google/gemini-3-flash-preview`

동일한 별칭 이름을 (대소문자 구분 없이) 직접 구성하면 해당 값이 이김 (기본값은 절대 override하지 않음).
