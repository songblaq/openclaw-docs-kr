# Multi-Agent Routing (다중 에이전트 라우팅)

**목표:** 여러 개의 격리된 agent (에이전트)들(각각 별도의 workspace (작업 공간) + agentDir (에이전트 디렉토리) + session (세션)을 가짐)과 여러 channel account (채널 계정)(예: 두 개의 WhatsApp)을 하나의 Gateway (게이트웨이)에서 운영. 인바운드 메시지는 binding (바인딩)을 통해 agent로 라우팅됩니다.

## "하나의 agent"란 무엇인가?

Agent는 다음을 가진 완전히 독립된 두뇌입니다:

- **Workspace (작업 공간)**: 파일, AGENTS.md/SOUL.md/USER.md, 로컬 노트, 페르소나 규칙
- **State directory (상태 디렉토리)** (agentDir): 인증 프로필, 모델 레지스트리, agent별 설정
- **Session store (세션 저장소)**: `~/.openclaw/agents/<agentId>/sessions` 아래에 채팅 기록 + 라우팅 상태

> **Auth profile (인증 프로필)은 agent별로 관리됩니다.** 각 agent는 다음 경로에서 읽습니다:
> `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`
>
> Main agent (메인 에이전트)의 credential (자격 증명)은 자동으로 공유되지 않습니다. 절대 agentDir을 agent 간에 재사용하지 마세요 (인증/세션 충돌 발생). 자격 증명을 공유하려면 `auth-profiles.json`을 다른 agent의 agentDir에 복사하세요.

> **Skill (스킬)은 agent별로 관리됩니다.** 각 workspace의 `skills/` 폴더를 통해 관리되며, 공유 skill은 `~/.openclaw/skills`에서 사용 가능합니다. [Skills: per-agent vs shared](/tools/skills#per-agent-vs-shared-skills) 참조.

Gateway는 하나의 agent(기본값) 또는 여러 agent를 나란히 호스팅할 수 있습니다.

> **Workspace 참고:** 각 agent의 workspace는 기본 cwd (현재 작업 디렉토리)이며, 하드 샌드박스가 아닙니다. 상대 경로는 workspace 내에서 해석되지만, 절대 경로는 sandboxing (샌드박싱)이 활성화되지 않으면 다른 호스트 위치에 접근할 수 있습니다. [Sandboxing](/gateway/sandboxing) 참조.

## Paths (경로 구조 빠른 맵)

| 구분 | 경로 |
|------|------|
| Config (설정) | `~/.openclaw/openclaw.json` (또는 `OPENCLAW_CONFIG_PATH`) |
| State dir (상태 디렉토리) | `~/.openclaw` (또는 `OPENCLAW_STATE_DIR`) |
| Workspace (작업 공간) | `~/.openclaw/workspace` (또는 `~/.openclaw/workspace-<profile>`) |
| Agent dir (에이전트 디렉토리) | `~/.openclaw/agents/<agentId>/agent` (또는 `agents.list[].agentDir`) |
| Sessions (세션) | `~/.openclaw/agents/<agentId>/sessions` |

### Single-agent mode (단일 에이전트 모드) - 기본값

아무 설정도 하지 않으면 OpenClaw는 단일 agent를 실행합니다:

- `agentId`는 기본적으로 `main`
- Session은 `agent:main:<peer>`로 키가 지정됨
- Workspace 기본값: `~/.openclaw/workspace` (또는 `OPENCLAW_PROFILE` 설정 시 `~/.openclaw/workspace-<profile>`)
- State 기본값: `~/.openclaw/agents/main/agent`

## Agent Helper (에이전트 도우미)

새로운 격리된 agent를 추가하려면 agent 마법사를 사용하세요:

```bash
openclaw agents add work
```

그런 다음 binding을 추가하거나 (마법사가 대신 해줌) 인바운드 메시지를 라우팅합니다.

다음으로 확인:

```bash
openclaw agents list --bindings
```

## Multiple Agents = Multiple People, Multiple Personalities (다중 에이전트 = 여러 사람, 여러 페르소나)

여러 agent를 사용하면 각 `agentId`는 완전히 격리된 페르소나가 됩니다:

- **다른 전화번호/계정** (channel별 `accountId`)
- **다른 성격** (agent별 workspace 파일: AGENTS.md, SOUL.md)
- **분리된 인증 + 세션** (명시적으로 활성화하지 않는 한 cross-talk 없음)

이를 통해 여러 사람이 하나의 Gateway 서버를 공유하면서 AI "두뇌"와 데이터를 격리된 상태로 유지할 수 있습니다.

## One WhatsApp Number, Multiple People (하나의 WhatsApp 번호로 여러 사람 DM 분리)

하나의 WhatsApp 계정을 유지하면서 서로 다른 WhatsApp DM을 서로 다른 agent로 라우팅할 수 있습니다. 발신자 E.164 형식(예: `+15551234567`)을 `peer.kind: "dm"`으로 매칭합니다. 답장은 여전히 동일한 WhatsApp 번호에서 발송됩니다 (agent별 발신자 ID 없음).

> **중요 사항:** direct chat (직접 채팅)은 agent의 main session key로 축소되므로, 진정한 격리를 위해서는 사람당 하나의 agent가 필요합니다.

**예시:**

```json5
{
  agents: {
    list: [
      { id: "alex", workspace: "~/.openclaw/workspace-alex" },
      { id: "mia", workspace: "~/.openclaw/workspace-mia" },
    ],
  },
  bindings: [
    { agentId: "alex", match: { channel: "whatsapp", peer: { kind: "dm", id: "+15551230001" } } },
    { agentId: "mia", match: { channel: "whatsapp", peer: { kind: "dm", id: "+15551230002" } } },
  ],
  channels: {
    whatsapp: {
      dmPolicy: "allowlist",
      allowFrom: ["+15551230001", "+15551230002"],
    },
  },
}
```

**참고:**

- DM 접근 제어는 WhatsApp 계정별 전역 설정입니다 (pairing/allowlist), agent별이 아닙니다.
- 공유 그룹의 경우, 그룹을 하나의 agent에 바인딩하거나 [Broadcast groups](/broadcast-groups)를 사용하세요.

## Routing Rules (라우팅 규칙 - 메시지가 agent를 선택하는 방법)

Binding은 결정적이며 **가장 구체적인 것이 우선**입니다:

1. `peer` 매칭 (정확한 DM/그룹/채널 ID)
2. `guildId` (Discord)
3. `teamId` (Slack)
4. 채널에 대한 `accountId` 매칭
5. 채널 수준 매칭 (`accountId: "*"`)
6. 기본 agent로 폴백 (`agents.list[].default`, 없으면 첫 번째 항목, 기본값: `main`)

## Multiple Accounts / Phone Numbers (여러 계정 / 전화번호)

여러 계정을 지원하는 채널(예: WhatsApp)은 `accountId`를 사용하여 각 로그인을 식별합니다. 각 `accountId`는 다른 agent로 라우팅될 수 있으므로, 하나의 서버가 세션을 혼합하지 않고 여러 전화번호를 호스팅할 수 있습니다.

## Concepts (핵심 개념)

| 용어 | 설명 |
|------|------|
| **agentId** | 하나의 "두뇌" (workspace, agent별 인증, agent별 session store) |
| **accountId** | 하나의 channel account instance (예: WhatsApp 계정 "personal" vs "biz") |
| **binding** | (channel, accountId, peer) 및 선택적으로 guild/team ID로 인바운드 메시지를 agentId로 라우팅 |
| **Direct chat** | `agent:<agentId>:<peer>`로 축소됨 (agent별 "main"; session.mainKey) |

## Example: Two WhatsApps → Two Agents (예시: 두 개의 WhatsApp → 두 개의 에이전트)

`~/.openclaw/openclaw.json` (JSON5):

```json5
{
  agents: {
    list: [
      {
        id: "home",
        default: true,
        name: "Home",
        workspace: "~/.openclaw/workspace-home",
        agentDir: "~/.openclaw/agents/home/agent",
      },
      {
        id: "work",
        name: "Work",
        workspace: "~/.openclaw/workspace-work",
        agentDir: "~/.openclaw/agents/work/agent",
      },
    ],
  },

  // 결정적 라우팅: 첫 번째 매칭이 우선 (가장 구체적인 것 먼저).
  bindings: [
    { agentId: "home", match: { channel: "whatsapp", accountId: "personal" } },
    { agentId: "work", match: { channel: "whatsapp", accountId: "biz" } },

    // 선택적 peer별 오버라이드 (예: 특정 그룹을 work agent로 보내기).
    {
      agentId: "work",
      match: {
        channel: "whatsapp",
        accountId: "personal",
        peer: { kind: "group", id: "120363012345678901@g.us" },
      },
    },
  ],

  // 기본적으로 비활성화: agent 간 메시징은 명시적으로 활성화 + allowlist 필요.
  tools: {
    agentToAgent: {
      enabled: false,
      allow: ["home", "work"],
    },
  },

  channels: {
    whatsapp: {
      accounts: {
        personal: {
          // 선택적 오버라이드. 기본값: ~/.openclaw/credentials/whatsapp/personal
          // authDir: "~/.openclaw/credentials/whatsapp/personal",
        },
        biz: {
          // 선택적 오버라이드. 기본값: ~/.openclaw/credentials/whatsapp/biz
          // authDir: "~/.openclaw/credentials/whatsapp/biz",
        },
      },
    },
  },
}
```

## Example: WhatsApp Daily Chat + Telegram Deep Work (예시: WhatsApp 일상 채팅 + Telegram 심층 작업)

채널별 분리: WhatsApp은 빠른 일상 agent로, Telegram은 Opus agent로 라우팅.

```json5
{
  agents: {
    list: [
      {
        id: "chat",
        name: "Everyday",
        workspace: "~/.openclaw/workspace-chat",
        model: "anthropic/claude-sonnet-4-5",
      },
      {
        id: "opus",
        name: "Deep Work",
        workspace: "~/.openclaw/workspace-opus",
        model: "anthropic/claude-opus-4-5",
      },
    ],
  },
  bindings: [
    { agentId: "chat", match: { channel: "whatsapp" } },
    { agentId: "opus", match: { channel: "telegram" } },
  ],
}
```

**참고:**

- 채널에 여러 계정이 있는 경우, binding에 `accountId`를 추가하세요 (예: `{ channel: "whatsapp", accountId: "personal" }`).
- 단일 DM/그룹을 Opus로 라우팅하면서 나머지는 chat에 유지하려면, 해당 peer에 대한 `match.peer` binding을 추가하세요; peer 매칭은 항상 채널 전체 규칙보다 우선합니다.

## Example: Same Channel, One Peer to Opus (예시: 같은 채널, 하나의 Peer만 Opus로)

WhatsApp을 빠른 agent에 유지하되, 하나의 DM만 Opus로 라우팅:

```json5
{
  agents: {
    list: [
      {
        id: "chat",
        name: "Everyday",
        workspace: "~/.openclaw/workspace-chat",
        model: "anthropic/claude-sonnet-4-5",
      },
      {
        id: "opus",
        name: "Deep Work",
        workspace: "~/.openclaw/workspace-opus",
        model: "anthropic/claude-opus-4-5",
      },
    ],
  },
  bindings: [
    { agentId: "opus", match: { channel: "whatsapp", peer: { kind: "dm", id: "+15551234567" } } },
    { agentId: "chat", match: { channel: "whatsapp" } },
  ],
}
```

> Peer binding은 항상 우선하므로, 채널 전체 규칙보다 위에 배치하세요.

## Family Agent Bound to a WhatsApp Group (WhatsApp 그룹에 바인딩된 가족 에이전트)

전용 가족 agent를 단일 WhatsApp 그룹에 바인딩하고, mention gating (멘션 게이팅)과 더 엄격한 tool policy (도구 정책) 적용:

```json5
{
  agents: {
    list: [
      {
        id: "family",
        name: "Family",
        workspace: "~/.openclaw/workspace-family",
        identity: { name: "Family Bot" },
        groupChat: {
          mentionPatterns: ["@family", "@familybot", "@Family Bot"],
        },
        sandbox: {
          mode: "all",
          scope: "agent",
        },
        tools: {
          allow: [
            "exec",
            "read",
            "sessions_list",
            "sessions_history",
            "sessions_send",
            "sessions_spawn",
            "session_status",
          ],
          deny: ["write", "edit", "apply_patch", "browser", "canvas", "nodes", "cron"],
        },
      },
    ],
  },
  bindings: [
    {
      agentId: "family",
      match: {
        channel: "whatsapp",
        peer: { kind: "group", id: "120363099999999999@g.us" },
      },
    },
  ],
}
```

**참고:**

- Tool allow/deny list (도구 허용/거부 목록)은 skill이 아닌 tool입니다. skill이 바이너리를 실행해야 하는 경우, `exec`가 허용되고 바이너리가 sandbox에 존재하는지 확인하세요.
- 더 엄격한 gating을 위해 `agents.list[].groupChat.mentionPatterns`를 설정하고 채널에 대한 그룹 allowlist를 활성화 상태로 유지하세요.

## Per-Agent Sandbox and Tool Configuration (에이전트별 샌드박스 및 도구 설정)

v2026.1.6부터 각 agent는 자체 sandbox (샌드박스)와 tool restriction (도구 제한)을 가질 수 있습니다:

```json5
{
  agents: {
    list: [
      {
        id: "personal",
        workspace: "~/.openclaw/workspace-personal",
        sandbox: {
          mode: "off", // 개인 agent에는 sandbox 없음
        },
        // 도구 제한 없음 - 모든 도구 사용 가능
      },
      {
        id: "family",
        workspace: "~/.openclaw/workspace-family",
        sandbox: {
          mode: "all", // 항상 샌드박스화
          scope: "agent", // agent당 하나의 컨테이너
          docker: {
            // 선택적 1회성 설정 (컨테이너 생성 후)
            setupCommand: "apt-get update && apt-get install -y git curl",
          },
        },
        tools: {
          allow: ["read"], // read 도구만 허용
          deny: ["exec", "write", "edit", "apply_patch"], // 나머지 거부
        },
      },
    ],
  },
}
```

> **참고:** `setupCommand`는 `sandbox.docker` 아래에 위치하며 컨테이너 생성 시 한 번 실행됩니다.
> 해석된 scope가 `"shared"`일 때 agent별 `sandbox.docker.*` 오버라이드는 무시됩니다.

**장점:**

- **Security isolation (보안 격리):** 신뢰할 수 없는 agent에 대해 도구 제한
- **Resource control (리소스 제어):** 특정 agent를 sandbox하면서 다른 agent는 호스트에서 실행
- **Flexible policies (유연한 정책):** agent별 다른 권한

> **참고:** `tools.elevated`는 전역이며 발신자 기반입니다; agent별로 구성할 수 없습니다.
> agent별 경계가 필요한 경우 `agents.list[].tools`를 사용하여 `exec`를 거부하세요.
> 그룹 타겟팅의 경우 `agents.list[].groupChat.mentionPatterns`를 사용하여 @멘션이 의도한 agent에 깔끔하게 매핑되도록 하세요.

자세한 예시는 [Multi-Agent Sandbox & Tools](/multi-agent-sandbox-tools)를 참조하세요.
