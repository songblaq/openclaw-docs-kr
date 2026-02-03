# Sub-Agents (서브 에이전트)

Sub-agents (서브 에이전트)는 기존 agent run (에이전트 실행)에서 생성되어 백그라운드에서 실행되는 agent runs입니다. 이들은 자체 session (세션, `agent:<agentId>:subagent:<uuid>`)에서 실행되며, 완료 시 결과를 요청자의 chat channel (채팅 채널)에 다시 알려줍니다.

## Slash command (슬래시 명령어)

`/subagents`를 사용하여 현재 session의 sub-agent runs를 검사하거나 제어할 수 있습니다:

- `/subagents list` - 목록 보기
- `/subagents stop` - 중지
- `/subagents log [limit] [tools]` - 로그 확인
- `/subagents info` - 정보 보기
- `/subagents send` - 메시지 전송

`/subagents info`는 run metadata (실행 메타데이터: 상태, 타임스탬프, session id, transcript 경로, cleanup 설정)를 표시합니다.

## 주요 목적

- main run (메인 실행)을 차단하지 않고 "리서치 / 장시간 작업 / 느린 도구" 작업을 **병렬화**
- sub-agents를 기본적으로 **격리** (session 분리 + 선택적 샌드박싱)
- 오용하기 어렵게 tool surface (도구 표면) 유지: sub-agents는 기본적으로 session tools를 받지 않음
- 중첩 fan-out (팬아웃) 방지: sub-agents는 sub-agents를 생성할 수 없음

> **비용 참고:** 각 sub-agent는 자체 context와 token 사용량을 가집니다. 무겁거나 반복적인 작업의 경우, sub-agents에는 저렴한 model을 설정하고 main agent는 고품질 model을 유지하세요. `agents.defaults.subagents.model` 또는 per-agent overrides를 통해 설정할 수 있습니다.

## Tool (도구)

`sessions_spawn`을 사용합니다:

- sub-agent run을 시작합니다 (`deliver: false`, global lane: `subagent`)
- 그 다음 announce step (알림 단계)을 실행하고 announce reply를 요청자의 chat channel에 게시합니다
- **Default model:** `agents.defaults.subagents.model` (또는 per-agent `agents.list[].subagents.model`)을 설정하지 않으면 호출자를 상속합니다; 명시적인 `sessions_spawn.model`이 여전히 우선합니다
- **Default thinking:** `agents.defaults.subagents.thinking` (또는 per-agent `agents.list[].subagents.thinking`)을 설정하지 않으면 호출자를 상속합니다; 명시적인 `sessions_spawn.thinking`이 여전히 우선합니다

### Tool params (도구 매개변수)

| 매개변수 | 필수 | 설명 |
|---------|------|------|
| `task` | 필수 | 수행할 작업 |
| `label` | 선택 | 라벨 |
| `agentId` | 선택 | 허용된 경우 다른 agent id로 생성 |
| `model` | 선택 | sub-agent model 재정의; 유효하지 않은 값은 무시되고 기본 model로 실행되며 tool result에 경고 표시 |
| `thinking` | 선택 | sub-agent run의 thinking level 재정의 |
| `runTimeoutSeconds` | 선택 | 기본값 0; 설정 시 N초 후 sub-agent run 중단 |
| `cleanup` | 선택 | `delete` 또는 `keep`, 기본값 `keep` |

### Allowlist (허용 목록)

- `agents.list[].subagents.allowAgents`: `agentId`를 통해 대상으로 지정할 수 있는 agent ids 목록 (모든 것을 허용하려면 `["*"]`). 기본값: 요청자 agent만

### Discovery (검색)

- `agents_list`를 사용하여 현재 `sessions_spawn`에 허용된 agent ids를 확인할 수 있습니다.

### Auto-archive (자동 아카이브)

- Sub-agent sessions는 `agents.defaults.subagents.archiveAfterMinutes` (기본값: 60) 후 자동으로 아카이브됩니다
- Archive는 `sessions.delete`를 사용하고 transcript를 `*.deleted`로 이름 변경합니다 (동일 폴더)
- `cleanup: "delete"`는 announce 직후 즉시 아카이브합니다 (이름 변경을 통해 transcript는 여전히 유지)
- Auto-archive는 best-effort (최선의 노력)입니다; gateway가 재시작되면 대기 중인 타이머가 손실됩니다
- `runTimeoutSeconds`는 자동으로 아카이브하지 않습니다; run만 중지합니다. session은 auto-archive까지 유지됩니다

## Authentication (인증)

Sub-agent auth (인증)는 session type이 아닌 agent id로 해결됩니다:

- Sub-agent session key는 `agent:<agentId>:subagent:<uuid>`입니다
- Auth store는 해당 agent의 `agentDir`에서 로드됩니다
- Main agent의 auth profiles는 fallback (대체)으로 병합됩니다; 충돌 시 agent profiles가 main profiles를 재정의합니다

> **참고:** 병합은 additive (추가적)이므로 main profiles는 항상 fallbacks로 사용 가능합니다. agent별 완전히 격리된 auth는 아직 지원되지 않습니다.

## Announce (알림)

Sub-agents는 announce step을 통해 결과를 보고합니다:

- Announce step은 sub-agent session 내부에서 실행됩니다 (요청자 session이 아님)
- Sub-agent가 정확히 `ANNOUNCE_SKIP`으로 응답하면 아무것도 게시되지 않습니다
- 그렇지 않으면 announce reply가 follow-up agent call (`deliver=true`)을 통해 요청자의 chat channel에 게시됩니다
- Announce replies는 가능한 경우 thread/topic routing을 유지합니다 (Slack threads, Telegram topics, Matrix threads)
- Announce messages는 안정적인 template으로 정규화됩니다:

### Announce Template 구성요소

| 필드 | 설명 |
|------|------|
| **Status** | run outcome에서 파생됨 (success, error, timeout, 또는 unknown) |
| **Result** | announce step의 요약 내용 (없으면 `(not available)`) |
| **Notes** | 오류 세부 정보 및 기타 유용한 컨텍스트 |

> Status는 model output에서 추론되지 않습니다; runtime outcome signals에서 옵니다.

### Announce Payloads (알림 페이로드)

Announce payloads는 끝에 stats line (통계 줄)을 포함합니다 (래핑된 경우에도):

- Runtime (예: `runtime 5m12s`)
- Token usage (input/output/total)
- Model pricing이 설정된 경우 예상 비용 (`models.providers.*.models[].cost`)
- `sessionKey`, `sessionId`, transcript path (main agent가 `sessions_history`를 통해 기록을 가져오거나 디스크의 파일을 검사할 수 있도록)

## Tool Policy (도구 정책) - sub-agent tools

기본적으로 sub-agents는 session tools를 **제외한** 모든 도구를 받습니다:

- `sessions_list`
- `sessions_history`
- `sessions_send`
- `sessions_spawn`

### Config를 통한 재정의

```javascript
{
  agents: {
    defaults: {
      subagents: {
        maxConcurrent: 1,
      },
    },
  },
  tools: {
    subagents: {
      tools: {
        // deny가 우선
        deny: ["gateway", "cron"],
        // allow가 설정되면 allow-only가 됨 (deny가 여전히 우선)
        // allow: ["read", "exec", "process"]
      },
    },
  },
}
```

## Concurrency (동시성)

Sub-agents는 전용 in-process queue lane을 사용합니다:

- **Lane name:** `subagent`
- **Concurrency:** `agents.defaults.subagents.maxConcurrent` (기본값 8)

## Stopping (중지)

- 요청자 채팅에서 `/stop`을 전송하면 요청자 session이 중단되고 해당 session에서 생성된 모든 활성 sub-agent runs가 중지됩니다.

## Limitations (제한 사항)

- Sub-agent announce는 **best-effort**입니다. Gateway가 재시작되면 대기 중인 "announce back" 작업이 손실됩니다
- Sub-agents는 여전히 동일한 gateway process resources를 공유합니다; `maxConcurrent`를 안전 밸브로 취급하세요
- `sessions_spawn`은 항상 **non-blocking**입니다: `{ status: "accepted", runId, childSessionKey }`를 즉시 반환합니다
- Sub-agent context는 `AGENTS.md` + `TOOLS.md`만 주입합니다 (`SOUL.md`, `IDENTITY.md`, `USER.md`, `HEARTBEAT.md`, `BOOTSTRAP.md`는 포함하지 않음)
