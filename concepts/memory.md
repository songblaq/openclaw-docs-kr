# Memory (메모리)

OpenClaw의 memory(메모리)는 agent workspace(에이전트 작업 공간) 내의 일반 Markdown 파일입니다. 파일이 진실의 원천(source of truth)이며, 모델은 디스크에 기록된 것만 "기억"합니다.

Memory search(메모리 검색) 도구는 활성화된 memory plugin(메모리 플러그인)이 제공합니다 (기본값: `memory-core`). `plugins.slots.memory = "none"`으로 memory plugin을 비활성화할 수 있습니다.

## Memory files (메모리 파일) - Markdown

기본 workspace 레이아웃은 두 개의 memory layer(메모리 계층)를 사용합니다:

- **memory/YYYY-MM-DD.md**
  - Daily log(일일 로그, append-only 방식)
  - 세션 시작 시 오늘 + 어제 파일을 읽음

- **MEMORY.md** (선택 사항)
  - Curated long-term memory(큐레이션된 장기 메모리)
  - main session(메인 세션), private session(비공개 세션)에서만 로드 (group context에서는 절대 로드하지 않음)

이 파일들은 workspace 아래에 위치합니다 (`agents.defaults.workspace`, 기본값 `~/clawd`). 전체 레이아웃은 [Agent workspace](/concepts/agent-workspace)를 참조하세요.

## 언제 memory에 기록해야 하는가

- 결정 사항, 선호도, 영구적인 사실은 `MEMORY.md`에 기록합니다.
- 일상적인 메모와 진행 중인 context(맥락)는 `memory/YYYY-MM-DD.md`에 기록합니다.
- 누군가 "이것을 기억해"라고 말하면, 기록하세요 (RAM에 보관하지 마세요).
- 이 영역은 아직 발전 중입니다. 모델에게 memory를 저장하라고 상기시키면 도움이 됩니다; 모델이 무엇을 해야 하는지 알고 있습니다.
- 무언가를 기억에 남기고 싶다면, 봇에게 memory에 기록하도록 요청하세요.

## Automatic memory flush (자동 메모리 플러시) - Pre-compaction ping

세션이 auto-compaction(자동 압축)에 가까워지면, OpenClaw는 context가 압축되기 전에 모델에게 durable memory(영구 메모리)를 기록하라고 상기시키는 silent agentic turn(무음 에이전트 턴)을 트리거합니다. 기본 prompt는 모델이 응답할 수 있다고 명시적으로 말하지만, 일반적으로 `NO_REPLY`가 올바른 응답이므로 사용자는 이 턴을 보지 못합니다.

이는 `agents.defaults.compaction.memoryFlush`로 제어됩니다:

```javascript
{
  agents: {
    defaults: {
      compaction: {
        reserveTokensFloor: 20000,
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 4000,
          systemPrompt: "Session nearing compaction. Store durable memories now.",
          prompt: "Write any lasting notes to memory/YYYY-MM-DD.md; reply with NO_REPLY if nothing to store.",
        },
      },
    },
  },
}
```

세부 사항:

- **Soft threshold**: 세션 token 추정치가 `contextWindow - reserveTokensFloor - softThresholdTokens`를 넘으면 flush가 트리거됩니다.
- **기본적으로 Silent**: prompt에 `NO_REPLY`가 포함되어 아무것도 전달되지 않습니다.
- **두 개의 prompt**: user prompt와 system prompt가 리마인더를 추가합니다.
- **compaction cycle당 한 번의 flush** (`sessions.json`에서 추적됨)
- **Workspace가 쓰기 가능해야 함**: 세션이 `workspaceAccess: "ro"` 또는 `"none"`으로 sandboxed 상태로 실행되면 flush가 건너뛰어집니다.

전체 compaction lifecycle(압축 라이프사이클)은 [Session management + compaction](/reference/session-management-compaction)을 참조하세요.

## Vector memory search (벡터 메모리 검색)

OpenClaw는 `MEMORY.md`와 `memory/*.md`에 대한 작은 vector index(벡터 인덱스)를 구축하여, 문구가 달라도 semantic query(의미론적 쿼리)로 관련 노트를 찾을 수 있습니다.

기본값:

- 기본적으로 활성화됨
- memory 파일 변경을 감시함 (debounced)
- 기본적으로 remote embeddings 사용. `memorySearch.provider`가 설정되지 않으면 OpenClaw가 자동 선택:
  - `memorySearch.local.modelPath`가 구성되어 있고 파일이 존재하면 `local`
  - OpenAI 키를 resolve할 수 있으면 `openai`
  - Gemini 키를 resolve할 수 있으면 `gemini`
  - 그렇지 않으면 구성될 때까지 memory search가 비활성화됨
- Local mode는 `node-llama-cpp`를 사용하며 `pnpm approve-builds`가 필요할 수 있음
- `sqlite-vec` (사용 가능한 경우)를 사용하여 SQLite 내 vector search를 가속화함

Remote embeddings는 embedding provider용 API 키가 필요합니다. OpenClaw는 auth profiles, `models.providers.*.apiKey`, 또는 환경 변수에서 키를 resolve합니다. Codex OAuth는 `chat/completions`만 커버하며 memory search용 embeddings를 충족하지 않습니다. Gemini의 경우 `GEMINI_API_KEY` 또는 `models.providers.google.apiKey`를 사용하세요. 커스텀 OpenAI 호환 endpoint를 사용할 때는 `memorySearch.remote.apiKey` (및 선택적 `memorySearch.remote.headers`)를 설정하세요.

### QMD backend (실험적 기능)

`memory.backend = "qmd"`를 설정하면 내장 SQLite indexer를 [QMD](https://github.com/tobi/qmd)로 교체합니다: BM25 + vectors + reranking을 결합하는 local-first search sidecar입니다. Markdown이 source of truth로 유지되며, OpenClaw는 retrieval을 위해 QMD에 shell out합니다.

**핵심 사항:**

**Prerequisites (사전 요구 사항):**

- 기본적으로 비활성화됨. config별로 opt-in (`memory.backend = "qmd"`)
- QMD CLI를 별도로 설치하고 (`bun install -g github.com/tobi/qmd` 또는 release 다운로드) `qmd` 바이너리가 gateway의 PATH에 있는지 확인
- QMD는 extension을 허용하는 SQLite 빌드가 필요함 (macOS에서 `brew install sqlite`)
- QMD는 Bun + `node-llama-cpp`를 통해 완전히 로컬로 실행되며 첫 사용 시 HuggingFace에서 GGUF 모델을 자동 다운로드함 (별도의 Ollama daemon 불필요)
- Gateway는 `XDG_CONFIG_HOME`과 `XDG_CACHE_HOME`을 설정하여 `~/.openclaw/agents/<agentId>/qmd/` 아래에 자체 포함된 XDG home에서 QMD를 실행함
- OS 지원: macOS와 Linux는 Bun + SQLite가 설치되면 바로 작동함. Windows는 WSL2를 통해 가장 잘 지원됨

**Sidecar 작동 방식:**

- Gateway는 `~/.openclaw/agents/<agentId>/qmd/` 아래에 자체 포함된 QMD home을 작성함 (config + cache + sqlite DB)
- Collection은 `memory.qmd.paths` (기본 workspace memory 파일 포함)에서 `index.yml`로 rewrite된 다음, 부팅 시와 구성 가능한 간격으로 `qmd update` + `qmd embed`가 실행됨 (`memory.qmd.update.interval`, 기본값 5분)
- 검색은 `qmd query --json`을 통해 실행됨. QMD가 실패하거나 바이너리가 없으면, OpenClaw는 자동으로 내장 SQLite manager로 fallback하여 memory 도구가 계속 작동함
- 첫 검색이 느릴 수 있음: QMD가 첫 `qmd query` 실행 시 로컬 GGUF 모델 (reranker/query expansion)을 다운로드할 수 있음

OpenClaw는 QMD 실행 시 `XDG_CONFIG_HOME`/`XDG_CACHE_HOME`을 자동으로 설정합니다.

수동으로 모델을 미리 다운로드하고 (OpenClaw가 사용하는 것과 동일한 인덱스를 warm up하려면) 에이전트의 XDG 디렉토리로 일회성 쿼리를 실행하세요.

OpenClaw의 QMD 상태는 state dir 아래에 있습니다 (기본값 `~/.openclaw`). OpenClaw가 사용하는 것과 동일한 XDG 변수를 export하여 `qmd`가 정확히 동일한 인덱스를 가리키도록 할 수 있습니다:

```bash
# OpenClaw가 사용하는 것과 동일한 state dir 선택
STATE_DIR="${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
if [ -d "$HOME/.moltbot" ] && [ ! -d "$HOME/.openclaw" ] \
   && [ -z "${OPENCLAW_STATE_DIR:-}" ]; then
  STATE_DIR="$HOME/.moltbot"
fi

export XDG_CONFIG_HOME="$STATE_DIR/agents/main/qmd/xdg-config"
export XDG_CACHE_HOME="$STATE_DIR/agents/main/qmd/xdg-cache"

# (선택 사항) 인덱스 새로고침 + embeddings 강제
qmd update
qmd embed

# Warm up / 첫 모델 다운로드 트리거
qmd query "test" -c memory-root --json >/dev/null 2>&1
```

**Config surface (`memory.qmd.*`):**

- `command` (기본값 `qmd`): executable 경로 재정의
- `includeDefaultMemory` (기본값 `true`): `MEMORY.md` + `memory/**/*.md` 자동 인덱싱
- `paths[]`: 추가 디렉토리/파일 추가 (path, 선택적 pattern, 선택적 stable name)
- `sessions`: session JSONL 인덱싱 opt-in (`enabled`, `retentionDays`, `exportDir`)
- `update`: 새로고침 주기 제어 (`interval`, `debounceMs`, `onBoot`, `embedInterval`)
- `limits`: recall payload 제한 (`maxResults`, `maxSnippetChars`, `maxInjectedChars`, `timeoutMs`)
- `scope`: [session.sendPolicy](/reference/configuration#session-sendpolicy)와 동일한 스키마. 기본값은 DM 전용 (모두 deny, direct chat 허용); group/channel에서 QMD 결과를 표시하려면 완화하세요.
- workspace 외부에서 소싱된 snippet은 `memory_search` 결과에서 `qmd/<collection>/<file>`로 표시됨; `memory_get`은 해당 prefix를 이해하고 구성된 QMD collection root에서 읽음
- `memory.qmd.sessions.enabled = true`이면, OpenClaw는 sanitized session transcripts (User/Assistant 턴)를 `~/.openclaw/agents/<agentId>/qmd/sessions/` 아래의 전용 QMD collection으로 export하여, 내장 SQLite 인덱스를 건드리지 않고도 `memory_search`가 최근 대화를 recall할 수 있음
- `memory.citations`가 `auto/on`이면 `memory_search` snippet에 `Source:` footer가 포함됨; 경로 메타데이터를 내부에 유지하려면 `memory.citations = "off"`로 설정 (agent는 여전히 `memory_get`용 경로를 받지만, snippet 텍스트에서 footer가 생략되고 system prompt가 agent에게 인용하지 말라고 경고함)

**예시:**

```javascript
memory: {
  backend: "qmd",
  citations: "auto",
  qmd: {
    includeDefaultMemory: true,
    update: { interval: "5m", debounceMs: 15000 },
    limits: { maxResults: 6, timeoutMs: 4000 },
    scope: {
      default: "deny",
      rules: [{ action: "allow", match: { chatType: "direct" } }]
    },
    paths: [
      { name: "docs", path: "~/notes", pattern: "**/*.md" }
    ]
  }
}
```

**Citations & fallback:**

- `memory.citations`는 backend와 관계없이 적용됨 (`auto/on/off`)
- QMD가 실행되면, 어떤 엔진이 결과를 제공했는지 진단에 표시되도록 `status().backend = "qmd"`를 태그함. QMD subprocess가 종료되거나 JSON 출력을 파싱할 수 없으면, search manager가 경고를 기록하고 QMD가 복구될 때까지 내장 provider (기존 Markdown embeddings)를 반환함

### Additional memory paths (추가 메모리 경로)

기본 workspace 레이아웃 외부의 Markdown 파일을 인덱싱하려면 명시적 경로를 추가하세요:

```javascript
agents: {
  defaults: {
    memorySearch: {
      extraPaths: ["../team-docs", "/srv/shared-notes/overview.md"]
    }
  }
}
```

참고:

- 경로는 absolute 또는 workspace-relative 모두 가능
- 디렉토리는 `.md` 파일에 대해 재귀적으로 스캔됨
- Markdown 파일만 인덱싱됨
- Symlink는 무시됨 (파일 또는 디렉토리)

### Gemini embeddings (네이티브)

Gemini embeddings API를 직접 사용하려면 provider를 `gemini`로 설정하세요:

```javascript
agents: {
  defaults: {
    memorySearch: {
      provider: "gemini",
      model: "gemini-embedding-001",
      remote: {
        apiKey: "YOUR_GEMINI_API_KEY"
      }
    }
  }
}
```

참고:

- `remote.baseUrl`은 선택 사항 (기본값은 Gemini API base URL)
- `remote.headers`로 필요 시 추가 헤더를 추가할 수 있음
- 기본 모델: `gemini-embedding-001`

커스텀 OpenAI 호환 endpoint (OpenRouter, vLLM, 또는 proxy)를 사용하려면 OpenAI provider로 remote 구성을 사용할 수 있습니다:

```javascript
agents: {
  defaults: {
    memorySearch: {
      provider: "openai",
      model: "text-embedding-3-small",
      remote: {
        baseUrl: "https://api.example.com/v1/",
        apiKey: "YOUR_OPENAI_COMPAT_API_KEY",
        headers: { "X-Custom-Header": "value" }
      }
    }
  }
}
```

API 키를 설정하고 싶지 않다면, `memorySearch.provider = "local"`을 사용하거나 `memorySearch.fallback = "none"`을 설정하세요.

**Fallbacks:**

- `memorySearch.fallback`은 `openai`, `gemini`, `local`, 또는 `none`이 될 수 있음
- fallback provider는 primary embedding provider가 실패할 때만 사용됨

**Batch indexing (OpenAI + Gemini):**

- OpenAI와 Gemini embeddings에 기본적으로 활성화됨. 비활성화하려면 `agents.defaults.memorySearch.remote.batch.enabled = false` 설정
- 기본 동작은 batch 완료를 대기함; 필요 시 `remote.batch.wait`, `remote.batch.pollIntervalMs`, `remote.batch.timeoutMinutes` 조정
- `remote.batch.concurrency`로 병렬로 제출하는 batch job 수 제어 (기본값: 2)
- Batch mode는 `memorySearch.provider = "openai"` 또는 `"gemini"`일 때 적용되며 해당 API 키를 사용
- Gemini batch job은 async embeddings batch endpoint를 사용하며 Gemini Batch API 가용성이 필요함

**OpenAI batch가 빠르고 저렴한 이유:**

- 대규모 backfill의 경우, OpenAI는 일반적으로 지원하는 옵션 중 가장 빠름. 단일 batch job에 많은 embedding 요청을 제출하고 OpenAI가 비동기로 처리하도록 할 수 있기 때문
- OpenAI는 Batch API 워크로드에 대해 할인된 가격을 제공하므로, 대규모 인덱싱 작업은 일반적으로 동기 요청보다 저렴함
- 자세한 내용은 OpenAI Batch API 문서와 가격 참조:
  - [https://platform.openai.com/docs/api-reference/batch](https://platform.openai.com/docs/api-reference/batch)
  - [https://platform.openai.com/pricing](https://platform.openai.com/pricing)

**Config 예시:**

```javascript
agents: {
  defaults: {
    memorySearch: {
      provider: "openai",
      model: "text-embedding-3-small",
      fallback: "openai",
      remote: {
        batch: { enabled: true, concurrency: 2 }
      },
      sync: { watch: true }
    }
  }
}
```

**Tools:**

- `memory_search` — 파일 + line range가 포함된 snippet 반환
- `memory_get` — 경로로 memory 파일 내용 읽기

**Local mode:**

- `agents.defaults.memorySearch.provider = "local"` 설정
- `agents.defaults.memorySearch.local.modelPath` 제공 (GGUF 또는 `hf:` URI)
- 선택 사항: remote fallback을 피하려면 `agents.defaults.memorySearch.fallback = "none"` 설정

### Memory tools 작동 방식

- **memory_search**: `MEMORY.md` + `memory/**/*.md`의 Markdown chunk (~400 token 대상, 80-token overlap)를 의미론적으로 검색함. snippet 텍스트 (~700 chars 제한), 파일 경로, line range, score, provider/model, local → remote embeddings fallback 여부를 반환함. 전체 파일 payload는 반환하지 않음
- **memory_get**: 특정 memory Markdown 파일을 읽음 (workspace-relative), 선택적으로 시작 line과 N lines 수를 지정. `MEMORY.md` / `memory/` 외부 경로는 거부됨
- 두 도구 모두 agent에 대해 `memorySearch.enabled`가 true로 resolve될 때만 활성화됨

### 무엇이 인덱싱되는가 (그리고 언제)

- **파일 유형**: Markdown만 (`MEMORY.md`, `memory/**/*.md`)
- **Index storage**: agent별 SQLite at `~/.openclaw/memory/<agentId>.sqlite` (`agents.defaults.memorySearch.store.path`로 구성 가능, `{agentId}` 토큰 지원)
- **Freshness**: `MEMORY.md` + `memory/`에 대한 watcher가 인덱스를 dirty로 표시 (debounce 1.5초). Sync는 세션 시작 시, 검색 시, 또는 간격으로 스케줄되며 비동기로 실행됨. Session transcripts는 delta threshold를 사용하여 background sync를 트리거함
- **Reindex triggers**: 인덱스는 embedding provider/model + endpoint fingerprint + chunking params를 저장함. 이 중 하나라도 변경되면 OpenClaw가 자동으로 전체 store를 리셋하고 재인덱싱함

### Hybrid search (하이브리드 검색) - BM25 + vector

활성화되면, OpenClaw가 결합:

- **Vector similarity** (의미론적 매치, 문구가 달라도 됨)
- **BM25 keyword relevance** (ID, env vars, 코드 심볼 같은 정확한 토큰)

플랫폼에서 full-text search를 사용할 수 없으면, OpenClaw는 vector-only search로 fallback합니다.

#### 왜 hybrid인가?

Vector search는 "같은 의미"를 찾는 데 뛰어남:

- "Mac Studio gateway host" vs "the machine running the gateway"
- "debounce file updates" vs "avoid indexing on every write"

하지만 정확하고 신호가 높은 토큰에는 약할 수 있음:

- ID (`a828e60`, `b3b9895a`…)
- 코드 심볼 (`memorySearch.query.hybrid`)
- 오류 문자열 (`"sqlite-vec unavailable"`)

BM25 (full-text)는 반대: 정확한 토큰에 강하고, paraphrase에 약함.

Hybrid search는 실용적인 중간 지점: 두 retrieval signal을 모두 사용하여 "자연어" 쿼리와 "건초더미에서 바늘 찾기" 쿼리 모두에서 좋은 결과를 얻음.

#### 결과 병합 방식 (현재 설계)

구현 스케치:

- 양쪽에서 candidate pool을 검색:
  - Vector: cosine similarity 기준 상위 `maxResults * candidateMultiplier`
  - BM25: FTS5 BM25 rank 기준 상위 `maxResults * candidateMultiplier` (낮을수록 좋음)

- BM25 rank를 0..1 정도의 score로 변환:
  - `textScore = 1 / (1 + max(0, bm25Rank))`

- chunk id별로 candidate를 union하고 weighted score 계산:
  - `finalScore = vectorWeight * vectorScore + textWeight * textScore`

참고:

- `vectorWeight + textWeight`는 config resolution에서 1.0으로 정규화되어 weight가 백분율로 작동함
- embeddings를 사용할 수 없거나 (또는 provider가 zero-vector를 반환하면), BM25를 계속 실행하고 keyword match를 반환함
- FTS5를 생성할 수 없으면, vector-only search를 유지함 (hard failure 없음)

이것은 "IR 이론상 완벽"하지 않지만, 단순하고 빠르며 실제 노트에서 recall/precision을 개선하는 경향이 있음.

나중에 더 고급화하려면, 일반적인 다음 단계는 Reciprocal Rank Fusion (RRF) 또는 mixing 전 score normalization (min/max 또는 z-score)임.

**Config:**

```javascript
agents: {
  defaults: {
    memorySearch: {
      query: {
        hybrid: {
          enabled: true,
          vectorWeight: 0.7,
          textWeight: 0.3,
          candidateMultiplier: 4
        }
      }
    }
  }
}
```

### Embedding cache

OpenClaw는 chunk embeddings를 SQLite에 캐시하여 재인덱싱과 빈번한 업데이트 (특히 session transcripts)가 변경되지 않은 텍스트를 다시 embed하지 않도록 할 수 있습니다.

**Config:**

```javascript
agents: {
  defaults: {
    memorySearch: {
      cache: {
        enabled: true,
        maxEntries: 50000
      }
    }
  }
}
```

### Session memory search (실험적 기능)

선택적으로 session transcripts를 인덱싱하고 `memory_search`를 통해 표시할 수 있습니다.
이것은 experimental flag 뒤에 gated되어 있습니다.

```javascript
agents: {
  defaults: {
    memorySearch: {
      experimental: { sessionMemory: true },
      sources: ["memory", "sessions"]
    }
  }
}
```

참고:

- Session indexing은 opt-in (기본적으로 off)
- Session 업데이트는 debounce되며 delta threshold를 넘으면 비동기로 인덱싱됨 (best-effort)
- `memory_search`는 인덱싱을 block하지 않음; background sync가 완료될 때까지 결과가 약간 stale할 수 있음
- 결과는 여전히 snippet만 포함; `memory_get`은 memory 파일로 제한됨
- Session indexing은 agent별로 격리됨 (해당 agent의 session log만 인덱싱됨)
- Session log는 디스크에 있음 (`~/.openclaw/agents/<agentId>/sessions/*.jsonl`). 파일시스템 액세스 권한이 있는 모든 process/user가 읽을 수 있으므로, 디스크 액세스를 trust boundary로 취급하세요. 더 엄격한 격리가 필요하면, agent를 별도의 OS user 또는 host에서 실행하세요.

**Delta thresholds (기본값 표시):**

```javascript
agents: {
  defaults: {
    memorySearch: {
      sync: {
        sessions: {
          deltaBytes: 100000, // ~100 KB
          deltaMessages: 50   // JSONL lines
        }
      }
    }
  }
}
```

### SQLite vector acceleration (sqlite-vec)

`sqlite-vec` extension이 사용 가능하면, OpenClaw는 embeddings를 SQLite virtual table (`vec0`)에 저장하고 데이터베이스에서 vector distance 쿼리를 수행합니다. 이렇게 하면 모든 embedding을 JS에 로드하지 않고도 검색이 빠르게 유지됩니다.

**Configuration (선택 사항):**

```javascript
agents: {
  defaults: {
    memorySearch: {
      store: {
        vector: {
          enabled: true,
          extensionPath: "/path/to/sqlite-vec"
        }
      }
    }
  }
}
```

참고:

- `enabled`는 기본값이 `true`; 비활성화하면 검색이 저장된 embeddings에 대한 in-process cosine similarity로 fallback함
- `sqlite-vec` extension이 없거나 로드에 실패하면, OpenClaw가 오류를 기록하고 JS fallback으로 계속함 (vector table 없음)
- `extensionPath`는 번들된 `sqlite-vec` 경로를 재정의함 (커스텀 빌드나 비표준 설치 위치에 유용)

### Local embedding auto-download (로컬 임베딩 자동 다운로드)

- 기본 로컬 embedding 모델: `hf:ggml-org/embeddinggemma-300M-GGUF/embeddinggemma-300M-Q8_0.gguf` (~0.6 GB)
- `memorySearch.provider = "local"`일 때, `node-llama-cpp`가 `modelPath`를 resolve함; GGUF가 없으면 캐시로 자동 다운로드 (또는 설정된 경우 `local.modelCacheDir`)한 다음 로드함. 다운로드는 재시도 시 재개됨
- Native build 요구 사항: `pnpm approve-builds` 실행, `node-llama-cpp` 선택, 그 다음 `pnpm rebuild node-llama-cpp`
- Fallback: 로컬 설정이 실패하고 `memorySearch.fallback = "openai"`이면, 자동으로 remote embeddings로 전환 (재정의하지 않으면 `openai/text-embedding-3-small`)하고 이유를 기록함

### Custom OpenAI-compatible endpoint 예시

```javascript
agents: {
  defaults: {
    memorySearch: {
      provider: "openai",
      model: "text-embedding-3-small",
      remote: {
        baseUrl: "https://api.example.com/v1/",
        apiKey: "YOUR_REMOTE_API_KEY",
        headers: {
          "X-Organization": "org-id",
          "X-Project": "project-id"
        }
      }
    }
  }
}
```

참고:

- `remote.*`가 `models.providers.openai.*`보다 우선함
- `remote.headers`가 OpenAI headers와 병합됨; key 충돌 시 `remote`가 우선. OpenAI 기본값을 사용하려면 `remote.headers`를 생략
