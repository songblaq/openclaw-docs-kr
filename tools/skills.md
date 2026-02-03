# Skills (스킬)

OpenClaw는 [AgentSkills](https://agentskills.io) 호환 skill folder (스킬 폴더)를 사용하여 에이전트에게 도구 사용법을 가르칩니다. 각 skill (스킬)은 YAML frontmatter (프론트매터)와 지침이 포함된 SKILL.md 파일이 있는 디렉토리입니다. OpenClaw는 번들 스킬과 선택적 로컬 오버라이드를 로드하고, 환경, 설정, 바이너리 존재 여부에 따라 로드 시점에 필터링합니다.

## Locations and precedence (위치 및 우선순위)

스킬은 세 곳에서 로드됩니다:

- **Bundled skills (번들 스킬):** 설치 시 포함됨 (npm package 또는 OpenClaw.app)
- **Managed/local skills (관리/로컬 스킬):** `~/.openclaw/skills`
- **Workspace skills (워크스페이스 스킬):** `<workspace>/skills`

스킬 이름이 충돌할 경우 우선순위:

```
<workspace>/skills (최상위) → ~/.openclaw/skills → bundled skills (최하위)
```

추가로 `~/.openclaw/openclaw.json`의 `skills.load.extraDirs`를 통해 추가 스킬 폴더(최하위 우선순위)를 설정할 수 있습니다.

멀티 에이전트 설정에서는 각 에이전트가 자체 워크스페이스를 가집니다. 이는 다음을 의미합니다:

- **에이전트별 스킬**은 해당 에이전트 전용으로 `<workspace>/skills`에 위치합니다.
- **공유 스킬**은 `~/.openclaw/skills` (managed/local)에 위치하며 동일 머신의 모든 에이전트에게 표시됩니다.
- 여러 에이전트가 사용하는 공통 스킬 팩을 원하면 `skills.load.extraDirs`(최하위 우선순위)를 통해 공유 폴더를 추가할 수도 있습니다.

동일한 스킬 이름이 여러 곳에 존재하면 일반적인 우선순위가 적용됩니다: workspace가 우선, 그 다음 managed/local, 마지막으로 bundled.

## Plugins + skills (플러그인 + 스킬)

플러그인은 `openclaw.plugin.json`에 skills 디렉토리를 나열하여 자체 스킬을 제공할 수 있습니다(플러그인 루트 기준 상대 경로). Plugin skills (플러그인 스킬)은 플러그인이 활성화될 때 로드되며 일반적인 스킬 우선순위 규칙에 참여합니다. 플러그인 설정 항목의 `metadata.openclaw.requires.config`를 통해 게이팅할 수 있습니다. 플러그인 검색/설정은 [Plugins](/plugin)를, 해당 스킬이 가르치는 도구 표면은 [Tools](/tools)를 참조하세요.

## ClawHub (install + sync)

ClawHub는 OpenClaw의 공개 skills registry (스킬 레지스트리)입니다. [https://clawhub.com](https://clawhub.com)에서 찾아보세요. 스킬을 검색, 설치, 업데이트, 백업하는 데 사용합니다.

전체 가이드: [ClawHub](/tools/clawhub)

일반적인 흐름:

- 워크스페이스에 스킬 설치:
  ```
  clawhub install <skill>
  ```

- 설치된 모든 스킬 업데이트:
  ```
  clawhub update --all
  ```

- Sync (스캔 + 업데이트 게시):
  ```
  clawhub sync --all
  ```

기본적으로 `clawhub`는 현재 작업 디렉토리의 `./skills`에 설치합니다(또는 설정된 OpenClaw 워크스페이스로 폴백). OpenClaw는 다음 세션에서 이를 `<workspace>/skills`로 인식합니다.

## Security notes (보안 참고사항)

- **서드파티 스킬은 신뢰할 수 없는 코드로 취급하세요.** 활성화하기 전에 읽어보세요.
- 신뢰할 수 없는 입력과 위험한 도구에는 **sandboxed run (샌드박스 실행)**을 선호하세요. [Sandboxing](/gateway/sandboxing) 참조.
- `skills.entries.*.env`와 `skills.entries.*.apiKey`는 해당 에이전트 턴 동안 호스트 프로세스에 시크릿을 주입합니다(샌드박스가 아님). 시크릿을 프롬프트와 로그에서 제외하세요.
- 더 넓은 위협 모델과 체크리스트는 [Security](/gateway/security)를 참조하세요.

## Format (AgentSkills + Pi-compatible) (형식)

SKILL.md는 최소한 다음을 포함해야 합니다:

```yaml
---
name: nano-banana-pro
description: Generate or edit images via Gemini 3 Pro Image
---
```

참고사항:

- AgentSkills 스펙을 레이아웃/의도에 따릅니다.
- 임베디드 에이전트가 사용하는 파서는 **단일 행 frontmatter 키만** 지원합니다.
- `metadata`는 단일 행 JSON 객체여야 합니다.
- 지침에서 스킬 폴더 경로를 참조하려면 `{baseDir}`를 사용하세요.

선택적 frontmatter 키:

| 키 | 설명 |
|---|---|
| `homepage` | macOS Skills UI에서 "Website"로 표시되는 URL (`metadata.openclaw.homepage`를 통해서도 지원) |
| `user-invocable` | `true\|false` (기본값: `true`). true일 때 스킬이 사용자 slash command (슬래시 명령)로 노출됨 |
| `disable-model-invocation` | `true\|false` (기본값: `false`). true일 때 스킬이 모델 프롬프트에서 제외됨 (사용자 호출은 여전히 가능) |
| `command-dispatch` | `tool` (선택). `tool`로 설정하면 slash command가 모델을 우회하고 도구로 직접 디스패치 |
| `command-tool` | `command-dispatch: tool` 설정 시 호출할 도구 이름 |
| `command-arg-mode` | `raw` (기본값). 도구 디스패치 시 원시 인수 문자열을 도구에 전달 (코어 파싱 없음). 도구는 다음 파라미터로 호출됨: `{ command: "<rawArgs>", commandName: "<name>", skillName: "<skill>" }` |

## Gating (load-time filters) (게이팅 - 로드 시점 필터)

OpenClaw는 metadata (단일 행 JSON)를 사용하여 로드 시점에 스킬을 필터링합니다:

```yaml
---
name: nano-banana-pro
description: Generate or edit images via Gemini 3 Pro Image
metadata:
  {
    "openclaw":
      {
        "requires": { "bins": ["uv"], "env": ["GEMINI_API_KEY"], "config": ["browser.enabled"] },
        "primaryEnv": "GEMINI_API_KEY",
      },
  }
---
```

`metadata.openclaw` 아래의 필드:

| 필드 | 설명 |
|---|---|
| `always: true` | 스킬을 항상 포함 (다른 게이트 건너뜀) |
| `emoji` | macOS Skills UI에서 사용하는 선택적 이모지 |
| `homepage` | macOS Skills UI에서 "Website"로 표시되는 선택적 URL |
| `os` | 선택적 플랫폼 목록 (`darwin`, `linux`, `win32`). 설정 시 해당 OS에서만 스킬이 적격 |
| `requires.bins` | 목록; 각각 PATH에 존재해야 함 |
| `requires.anyBins` | 목록; 최소 하나가 PATH에 존재해야 함 |
| `requires.env` | 목록; 환경 변수가 존재하거나 설정에서 제공되어야 함 |
| `requires.config` | `openclaw.json` 경로 목록; truthy여야 함 |
| `primaryEnv` | `skills.entries.<name>.apiKey`와 연결된 환경 변수 이름 |
| `install` | macOS Skills UI에서 사용하는 선택적 installer spec (설치 스펙) 배열 (brew/node/go/uv/download) |

### Sandboxing (샌드박싱) 참고:

- `requires.bins`는 스킬 로드 시점에 **호스트에서** 확인됩니다.
- 에이전트가 샌드박스되면 바이너리가 **컨테이너 내부에도** 존재해야 합니다. `agents.defaults.sandbox.docker.setupCommand`(또는 커스텀 이미지)를 통해 설치하세요.
- `setupCommand`는 컨테이너가 생성된 후 **한 번** 실행됩니다.
- 패키지 설치에는 네트워크 이그레스, 쓰기 가능한 루트 FS, 샌드박스의 root 사용자도 필요합니다.
- 예시: `summarize` 스킬(`skills/summarize/SKILL.md`)은 해당 컨테이너에서 실행하려면 샌드박스 컨테이너에 `summarize` CLI가 필요합니다.

### Installer 예시:

```yaml
---
name: gemini
description: Use Gemini CLI for coding assistance and Google search lookups.
metadata:
  {
    "openclaw":
      {
        "emoji": "♊️",
        "requires": { "bins": ["gemini"] },
        "install":
          [
            {
              "id": "brew",
              "kind": "brew",
              "formula": "gemini-cli",
              "bins": ["gemini"],
              "label": "Install Gemini CLI (brew)",
            },
          ],
      },
  }
---
```

참고사항:

- 여러 installer가 나열되면 게이트웨이가 **단일 선호 옵션**을 선택합니다 (가능하면 brew, 그렇지 않으면 node).
- 모든 installer가 `download`이면 OpenClaw는 사용 가능한 아티팩트를 볼 수 있도록 각 항목을 나열합니다.
- Installer spec에 `os: ["darwin"|"linux"|"win32"]`를 포함하여 플랫폼별로 옵션을 필터링할 수 있습니다.
- Node install은 `openclaw.json`의 `skills.install.nodeManager`를 따릅니다 (기본값: `npm`; 옵션: `npm`/`pnpm`/`yarn`/`bun`). 이는 스킬 설치에만 영향을 미칩니다; Gateway runtime은 여전히 Node여야 합니다 (WhatsApp/Telegram에는 Bun 권장하지 않음).
- Go install: `go`가 없고 `brew`가 가능하면 게이트웨이가 먼저 Homebrew를 통해 Go를 설치하고 가능하면 `GOBIN`을 Homebrew의 bin으로 설정합니다.
- Download install: `url` (필수), `archive` (`tar.gz` | `tar.bz2` | `zip`), `extract` (아카이브 감지 시 기본값: auto), `stripComponents`, `targetDir` (기본값: `~/.openclaw/tools/`).

`metadata.openclaw`가 없으면 스킬은 항상 적격입니다 (설정에서 비활성화되거나 번들 스킬의 경우 `skills.allowBundled`에 의해 차단되지 않는 한).

## Config overrides (설정 오버라이드) (~/.openclaw/openclaw.json)

번들/관리 스킬은 토글하고 env 값을 제공할 수 있습니다:

```json
{
  "skills": {
    "entries": {
      "nano-banana-pro": {
        "enabled": true,
        "apiKey": "GEMINI_KEY_HERE",
        "env": {
          "GEMINI_API_KEY": "GEMINI_KEY_HERE"
        },
        "config": {
          "endpoint": "https://example.invalid",
          "model": "nano-pro"
        }
      },
      "peekaboo": { "enabled": true },
      "sag": { "enabled": false }
    }
  }
}
```

참고: 스킬 이름에 하이픈이 포함되면 키를 따옴표로 묶으세요 (JSON5는 따옴표 키를 허용).

Config 키는 기본적으로 스킬 이름과 일치합니다. 스킬이 `metadata.openclaw.skillKey`를 정의하면 `skills.entries` 아래에서 해당 키를 사용하세요.

규칙:

| 키 | 설명 |
|---|---|
| `enabled: false` | 번들/설치된 스킬이라도 비활성화 |
| `env` | 변수가 프로세스에 아직 설정되지 않은 경우에만 주입 |
| `apiKey` | `metadata.openclaw.primaryEnv`를 선언하는 스킬을 위한 편의 기능 |
| `config` | 커스텀 스킬별 필드를 위한 선택적 백; 커스텀 키는 여기에 있어야 함 |
| `allowBundled` | 번들 스킬 전용 선택적 allowlist. 설정 시 목록의 번들 스킬만 적격 (managed/workspace 스킬은 영향 없음) |

## Environment injection (per agent run) (환경 주입 - 에이전트 실행별)

에이전트 실행이 시작되면 OpenClaw는:

1. 스킬 metadata를 읽습니다.
2. `skills.entries.<name>.env` 또는 `skills.entries.<name>.apiKey`를 `process.env`에 적용합니다.
3. 적격 스킬로 시스템 프롬프트를 빌드합니다.
4. 실행이 끝나면 원래 환경을 복원합니다.

이는 전역 쉘 환경이 아닌 **에이전트 실행에 한정**됩니다.

## Session snapshot (performance) (세션 스냅샷 - 성능)

OpenClaw는 세션이 시작될 때 적격 스킬을 스냅샷하고 동일 세션의 후속 턴에서 해당 목록을 재사용합니다. 스킬이나 설정 변경은 **다음 새 세션**에서 적용됩니다.

스킬은 skills watcher가 활성화되거나 새로운 적격 remote node가 나타날 때(아래 참조) 세션 중간에 새로고침될 수도 있습니다. 이를 hot reload (핫 리로드)로 생각하세요: 새로고침된 목록은 다음 에이전트 턴에서 인식됩니다.

## Remote macOS nodes (Linux gateway) (원격 macOS 노드)

Gateway가 Linux에서 실행 중이지만 `system.run`이 허용된 macOS 노드가 연결되어 있으면(Exec approvals security가 deny로 설정되지 않음), OpenClaw는 해당 노드에 필요한 바이너리가 있을 때 macOS 전용 스킬을 적격으로 처리할 수 있습니다. 에이전트는 nodes tool (일반적으로 `nodes.run`)을 통해 해당 스킬을 실행해야 합니다.

이는 노드가 명령 지원을 보고하고 `system.run`을 통한 bin probe에 의존합니다. macOS 노드가 나중에 오프라인이 되면 스킬은 여전히 표시됩니다; 노드가 다시 연결될 때까지 호출이 실패할 수 있습니다.

## Skills watcher (auto-refresh) (스킬 와처 - 자동 새로고침)

기본적으로 OpenClaw는 스킬 폴더를 감시하고 SKILL.md 파일이 변경되면 스킬 스냅샷을 범프합니다. `skills.load`에서 설정:

```json
{
  "skills": {
    "load": {
      "watch": true,
      "watchDebounceMs": 250
    }
  }
}
```

## Token impact (skills list) (토큰 영향)

스킬이 적격이면 OpenClaw는 시스템 프롬프트에 사용 가능한 스킬의 컴팩트 XML 목록을 주입합니다 (`pi-coding-agent`의 `formatSkillsForPrompt`를 통해). 비용은 결정적입니다:

- **기본 오버헤드** (≥1 스킬일 때만): 195 characters
- **스킬당**: 97 characters + XML-escaped `<name>`, `<description>`, `<location>` 값의 길이

공식 (characters):

```
total = 195 + Σ (97 + len(name_escaped) + len(description_escaped) + len(location_escaped))
```

참고사항:

- XML escaping은 `&`, `"`, `'`, `<`, `>`를 엔티티로 확장합니다 (`&amp;`, `&quot;` 등).
- 스킬 수를 적게 유지하고 설명을 짧게 유지하면 토큰 비용을 낮출 수 있습니다.

## Prompt injection (skill body) (프롬프트 인젝션 - 스킬 본문)

스킬 지침(SKILL.md의 본문)은 시스템 프롬프트에 직접 주입됩니다. 스킬 작성자와 검토자를 위한 위생 규칙:

- SKILL.md에서 시크릿을 하드코딩하지 마세요.
- 사용자 입력이 그대로 지침에 끼어들지 않도록 하세요.
- 커뮤니티 스킬(`~/.openclaw/skills`)을 활성화하기 전에 검토하세요.

## Design philosophy (설계 철학)

OpenClaw는 npm 패키지나 OpenClaw.app의 일부로 기본 bundled skills 세트를 제공합니다. `~/.openclaw/skills`는 로컬 오버라이드를 위해 존재합니다 (예: 번들 복사본을 변경하지 않고 스킬을 고정/패치). Workspace skills은 사용자 소유이며 이름 충돌 시 둘 다 오버라이드합니다.

## Config reference (설정 참조)

전체 설정 스키마는 [Skills config](/tools/skills-config)를 참조하세요.

## Looking for more skills? (더 많은 스킬을 찾고 계신가요?)

[https://clawhub.com](https://clawhub.com)을 둘러보세요.
