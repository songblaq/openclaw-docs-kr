# Exec Tool (실행 도구)

워크스페이스에서 shell command (셸 명령어)를 실행합니다. process (프로세스 관리 도구)를 통해 foreground (전경) + background (백그라운드) 실행을 지원합니다.

process가 비활성화된 경우, exec은 동기적으로 실행되며 yieldMs/background 옵션을 무시합니다.

Background session (백그라운드 세션)은 agent (에이전트) 별로 범위가 지정됩니다; process는 동일한 agent의 세션만 볼 수 있습니다.

## Parameters (매개변수)

- **command** (필수): 실행할 명령어

- **workdir**: 작업 디렉토리 (기본값: 현재 디렉토리)

- **env**: key/value (키/값) 환경변수 오버라이드

- **yieldMs** (기본값 10000): 지정된 시간(밀리초) 후 자동으로 background로 전환

- **background** (bool): 즉시 background로 실행

- **timeout** (초 단위, 기본값 1800): 만료 시 프로세스 종료

- **pty** (bool): 사용 가능할 때 pseudo-terminal (가상 터미널)에서 실행 (TTY 전용 CLI, coding agent, terminal UI용)

- **host** (sandbox | gateway | node): 실행 위치
  - sandbox: 컨테이너 내부
  - gateway: 게이트웨이 호스트
  - node: 연결된 노드

- **security** (deny | allowlist | full): 보안 정책 모드
  - deny: 거부
  - allowlist: 허용 목록 기반
  - full: 전체 허용

- **ask** (off | on-miss | always): gateway/node 실행 시 승인 프롬프트 설정
  - off: 승인 요청 없음
  - on-miss: allowlist에 없을 때만 요청
  - always: 항상 요청

- **node** (string): host=node일 때 사용할 node id 또는 이름

- **elevated** (bool): elevated mode (관리자 권한 모드) 요청 (gateway host용); security=full은 elevated가 full로 해석될 때만 강제됨

### Notes (참고사항)

- host 기본값은 sandbox입니다.

- sandboxing이 비활성화되면 elevated는 무시됩니다 (exec이 이미 host에서 직접 실행됨).

- gateway/node 승인은 `~/.openclaw/exec-approvals.json`으로 제어됩니다.

- node는 paired node (연결된 노드 - companion app 또는 headless node host)가 필요합니다.

- 여러 node가 사용 가능한 경우, `exec.node` 또는 `tools.exec.node`를 설정하여 선택하세요.

- Windows가 아닌 host에서 exec은 SHELL 환경변수를 사용합니다; SHELL이 fish인 경우, fish 비호환 스크립트를 피하기 위해 PATH에서 bash (또는 sh)를 우선 사용하고, 둘 다 없으면 SHELL로 fallback합니다.

- Host execution (gateway/node)은 binary hijacking (바이너리 탈취) 또는 injected code (주입된 코드)를 방지하기 위해 env.PATH와 loader override (LD_*/DYLD_*)를 거부합니다.

- **중요**: sandboxing은 기본적으로 비활성화되어 있습니다. sandboxing이 꺼져 있으면 host=sandbox는 gateway host에서 직접 실행되며 (컨테이너 없음) 승인이 필요하지 않습니다. 승인을 요구하려면 host=gateway로 실행하고 exec approvals를 구성하세요 (또는 sandboxing을 활성화하세요).

## Config (설정)

- **tools.exec.notifyOnExit** (기본값: true): true일 때, background exec session이 종료되면 system event를 큐에 넣고 heartbeat를 요청합니다.

- **tools.exec.approvalRunningNoticeMs** (기본값: 10000): approval-gated exec (승인 필요 실행)이 이 시간(밀리초)보다 오래 실행되면 단일 "running" 알림을 발생시킵니다 (0은 비활성화).

- **tools.exec.host** (기본값: sandbox)

- **tools.exec.security** (기본값: sandbox는 deny, gateway + node는 미설정 시 allowlist)

- **tools.exec.ask** (기본값: on-miss)

- **tools.exec.node** (기본값: 미설정)

- **tools.exec.pathPrepend**: exec 실행 시 PATH 앞에 추가할 디렉토리 목록

- **tools.exec.safeBins**: explicit allowlist entry (명시적 허용 목록 항목) 없이 실행할 수 있는 stdin-only safe binary 목록

### 예시

```json
{
  "tools": {
    "exec": {
      "pathPrepend": ["~/bin", "/opt/oss/bin"]
    }
  }
}
```

### PATH handling (PATH 처리)

- **host=gateway**: login-shell PATH를 exec 환경에 병합합니다. host execution에서는 env.PATH override가 거부됩니다. daemon 자체는 여전히 최소 PATH로 실행됩니다:
  - macOS: `/opt/homebrew/bin`, `/usr/local/bin`, `/usr/bin`, `/bin`
  - Linux: `/usr/local/bin`, `/usr/bin`, `/bin`

- **host=sandbox**: 컨테이너 내부에서 `sh -lc` (login shell)를 실행하므로 `/etc/profile`이 PATH를 재설정할 수 있습니다. OpenClaw는 profile sourcing 후 internal env var (shell interpolation 없음)를 통해 env.PATH를 앞에 추가합니다; tools.exec.pathPrepend도 여기에 적용됩니다.

- **host=node**: 전달한 non-blocked env override만 node로 전송됩니다. host execution에서는 env.PATH override가 거부됩니다. Headless node host는 node host PATH를 prepend (앞에 추가)할 때만 PATH를 수락합니다 (대체 불가). macOS node는 PATH override를 완전히 무시합니다.

#### Per-agent node binding (에이전트별 노드 바인딩)

config의 agent list index를 사용하세요:

```bash
openclaw config get agents.list
openclaw config set agents.list[0].tools.exec.node "node-id-or-name"
```

Control UI: Nodes 탭에 동일한 설정을 위한 작은 "Exec node binding" 패널이 있습니다.

## Session overrides (/exec 명령어)

`/exec`를 사용하여 host, security, ask, node의 per-session default (세션별 기본값)를 설정합니다.

인수 없이 `/exec`를 보내면 현재 값을 표시합니다.

### 예시

```
/exec host=gateway security=allowlist ask=on-miss node=mac-1
```

`/exec`는 authorized sender (인증된 발신자 - channel allowlist/pairing 및 commands.useAccessGroups)에게만 적용됩니다. session state만 업데이트하고 config를 쓰지 않습니다. exec을 완전히 비활성화하려면 tool policy로 거부하세요 (`tools.deny: ["exec"]` 또는 per-agent). security=full 및 ask=off를 명시적으로 설정하지 않는 한 host approval은 여전히 적용됩니다.

## Exec approvals (실행 승인 - companion app / node host)

Sandboxed agent는 exec이 gateway 또는 node host에서 실행되기 전에 per-request approval (요청별 승인)을 요구할 수 있습니다.

policy, allowlist, UI flow에 대해서는 [Exec approvals](/tools/exec-approvals)를 참조하세요.

approval이 필요한 경우, exec tool은 `status: "approval-pending"`과 approval id를 즉시 반환합니다. 승인되면 (또는 거부/시간 초과되면) Gateway가 system event (Exec finished / Exec denied)를 발생시킵니다. 명령이 `tools.exec.approvalRunningNoticeMs`보다 오래 실행되면 단일 "Exec running" 알림이 발생합니다.

## Allowlist + safe bins (허용 목록 + 안전 바이너리)

Allowlist enforcement (허용 목록 적용)는 resolved binary path (해석된 바이너리 경로)만 매칭합니다 (basename 매칭 없음).

security=allowlist일 때, shell command는 모든 pipeline segment (파이프라인 세그먼트)가 allowlist에 있거나 safe bin인 경우에만 auto-allow됩니다.

Chaining (`;`, `&&`, `||`)과 redirection (리다이렉션)은 allowlist 모드에서 거부됩니다.

## Examples (예시)

### Foreground (전경 실행)

```json
{ "tool": "exec", "command": "ls -la" }
```

### Background + poll (백그라운드 + 폴링)

```json
{"tool": "exec", "command": "npm run build", "yieldMs": 1000}
{"tool": "process", "action": "poll", "sessionId": "<id>"}
```

### Send keys (키 전송 - tmux 스타일)

```json
{"tool": "process", "action": "send-keys", "sessionId": "<id>", "keys": ["Enter"]}
{"tool": "process", "action": "send-keys", "sessionId": "<id>", "keys": ["C-c"]}
{"tool": "process", "action": "send-keys", "sessionId": "<id>", "keys": ["Up", "Up", "Enter"]}
```

### Submit (제출 - CR만 전송)

```json
{ "tool": "process", "action": "submit", "sessionId": "<id>" }
```

### Paste (붙여넣기 - 기본적으로 bracketed)

```json
{ "tool": "process", "action": "paste", "sessionId": "<id>", "text": "line1\nline2\n" }
```

## apply_patch (실험적 기능)

apply_patch는 structured multi-file edit (구조화된 다중 파일 편집)을 위한 exec의 subtool (하위 도구)입니다.

### 명시적으로 활성화하기

```json
{
  "tools": {
    "exec": {
      "applyPatch": { "enabled": true, "allowModels": ["gpt-5.2"] }
    }
  }
}
```

### Notes (참고사항)

- OpenAI/OpenAI Codex model에서만 사용 가능합니다.

- Tool policy가 여전히 적용됩니다; `allow: ["exec"]`는 암묵적으로 apply_patch를 허용합니다.

- Config는 `tools.exec.applyPatch` 아래에 있습니다.
