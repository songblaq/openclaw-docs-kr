# Telegram (Bot API)

**상태:** grammY를 통한 봇 DM + 그룹용 프로덕션 준비 완료. 기본은 Long-polling; 웹훅은 선택사항.

---

## 빠른 설정 (초보자용)

1. [@BotFather](https://t.me/BotFather)로 봇 생성. 핸들이 정확히 @BotFather인지 확인 후 토큰 복사.
2. 토큰 설정:
   - 환경변수: `TELEGRAM_BOT_TOKEN=...`
   - 또는 config: `channels.telegram.botToken: "..."`
   - 둘 다 설정되면 config가 우선
3. Gateway 시작.
4. DM 접근은 기본적으로 페어링; 첫 연락 시 페어링 코드 승인.

**최소 설정:**
```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "123:abc",
      "dmPolicy": "pairing"
    }
  }
}
```

---

## 특징

- Gateway가 소유하는 Telegram Bot API 채널
- 결정론적 라우팅: 응답은 항상 Telegram으로 돌아감; 모델이 채널을 선택하지 않음
- DM은 에이전트의 main 세션 공유; 그룹은 격리됨 (`agent::telegram:group:`)

---

## 설정 (빠른 경로)

### 1) 봇 토큰 생성 (BotFather)

- Telegram을 열고 [@BotFather](https://t.me/BotFather)와 채팅
- `/newbot` 실행 후 프롬프트 따르기 (이름 + `bot`으로 끝나는 사용자명)
- 토큰 복사하고 안전하게 보관

**선택적 BotFather 설정:**
- `/setjoingroups` — 그룹에 봇 추가 허용/거부
- `/setprivacy` — 봇이 모든 그룹 메시지를 볼지 제어

### 2) 토큰 설정 (env 또는 config)

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "123:abc",
      "dmPolicy": "pairing",
      "groups": { "*": { "requireMention": true } }
    }
  }
}
```

---

## 토큰 + 프라이버시 + 권한 (Telegram 측)

### 그룹 메시지 가시성 (Privacy Mode)

Telegram 봇은 기본적으로 Privacy Mode로, 받을 수 있는 그룹 메시지가 제한됩니다.
봇이 모든 그룹 메시지를 봐야 한다면 두 가지 옵션:

1. `/setprivacy`로 privacy mode 비활성화
2. 봇을 그룹 관리자로 추가 (관리자 봇은 모든 메시지 수신)

> 참고: Privacy mode를 토글하면 Telegram은 각 그룹에서 봇을 제거하고 다시 추가해야 변경이 적용됩니다.

---

## 작동 방식 (동작)

- 인바운드 메시지는 응답 컨텍스트와 미디어 플레이스홀더와 함께 공유 채널 봉투로 정규화됨
- 그룹 응답은 기본적으로 멘션 필요 (네이티브 @멘션 또는 `agents.list[].groupChat.mentionPatterns`)
- 응답은 항상 같은 Telegram 채팅으로 라우팅
- Long-polling은 채팅별 시퀀싱으로 grammY 러너 사용

---

## 초안 스트리밍 (Draft Streaming)

OpenClaw는 `sendMessageDraft`를 사용하여 Telegram DM에서 부분 응답을 스트리밍할 수 있습니다.

**요구사항:**
- @BotFather에서 봇의 Threaded Mode 활성화 (포럼 토픽 모드)
- 비공개 채팅 스레드만 해당
- `channels.telegram.streamMode`가 "off"로 설정되지 않음 (기본: "partial")

> 초안 스트리밍은 DM 전용; Telegram은 그룹이나 채널에서 지원하지 않습니다.

---

## 포맷팅 (Telegram HTML)

- 아웃바운드 Telegram 텍스트는 `parse_mode: "HTML"` 사용 (Telegram 지원 태그 서브셋)
- Markdown 입력은 Telegram 안전 HTML로 렌더링 (bold/italic/strike/code/links)
- 모델의 원시 HTML은 Telegram 파싱 에러 방지를 위해 이스케이프
- Telegram이 HTML 페이로드를 거부하면 같은 메시지를 일반 텍스트로 재시도

---

## 명령어 (네이티브 + 커스텀)

OpenClaw는 시작 시 Telegram 봇 메뉴에 네이티브 명령어 (`/status`, `/reset`, `/model` 등) 등록.

**커스텀 명령어 추가:**
```json
{
  "channels": {
    "telegram": {
      "customCommands": [
        { "command": "backup", "description": "Git 백업" },
        { "command": "generate", "description": "이미지 생성" }
      ]
    }
  }
}
```

---

## 제한

- 아웃바운드 텍스트는 `channels.telegram.textChunkLimit` (기본 4000)으로 청킹
- 미디어 다운로드/업로드는 `channels.telegram.mediaMaxMb` (기본 5)로 제한
- 그룹 히스토리 컨텍스트: `channels.telegram.historyLimit` 사용 (기본 50)

---

## 그룹 활성화 모드

기본적으로 봇은 그룹에서 멘션에만 응답 (@botname 또는 mentionPatterns의 패턴).

### config로 설정 (권장)

```json
{
  "channels": {
    "telegram": {
      "groups": {
        "-1001234567890": { "requireMention": false }  // 이 그룹에서 항상 응답
      }
    }
  }
}
```

**모든 그룹에서 항상 응답:**
```json
{
  "channels": {
    "telegram": {
      "groups": {
        "*": { "requireMention": false }
      }
    }
  }
}
```

### 그룹 채팅 ID 얻기

그룹의 아무 메시지나 Telegram의 @userinfobot 또는 @getidsbot에 전달하면 채팅 ID 확인 가능 (음수, 예: -1001234567890).

---

## 접근 제어 (DM + 그룹)

### DM 접근

- **기본:** `channels.telegram.dmPolicy = "pairing"`. 알 수 없는 발신자는 페어링 코드 수신; 승인될 때까지 메시지 무시 (코드는 1시간 후 만료).
- **승인 방법:**
  ```bash
  openclaw pairing list telegram
  openclaw pairing approve telegram <코드>
  ```

### 그룹 접근

두 가지 독립적인 제어:

1. **허용되는 그룹** (`channels.telegram.groups`를 통한 그룹 allowlist):
   - groups 설정 없음 = 모든 그룹 허용
   - groups 설정 있음 = 나열된 그룹 또는 "*"만 허용

2. **허용되는 발신자** (`channels.telegram.groupPolicy`를 통한 발신자 필터링):
   - `"open"` = 허용된 그룹의 모든 발신자가 메시지 가능
   - `"allowlist"` = `groupAllowFrom`의 발신자만 메시지 가능
   - `"disabled"` = 그룹 메시지 전혀 수락 안 함

---

## Long-polling vs 웹훅

- **기본:** Long-polling (공개 URL 불필요)
- **웹훅 모드:** `channels.telegram.webhookUrl`과 `channels.telegram.webhookSecret` 설정

---

## 응답 스레딩

Telegram은 태그를 통한 선택적 스레드 응답 지원:

- `[[reply_to_current]]` — 트리거 메시지에 응답
- `[[reply_to:<id>]]` — 특정 메시지 ID에 응답

`channels.telegram.replyToMode`로 제어: `first` (기본), `all`, `off`

---

## 오디오 메시지 (음성 vs 파일)

Telegram은 음성 메모 (둥근 버블)와 오디오 파일 (메타데이터 카드)를 구분합니다.
OpenClaw는 하위 호환성을 위해 기본적으로 오디오 파일 사용.

**음성 메모 버블 강제:** 응답에 이 태그 포함:
```
[[audio_as_voice]]
```

---

## 스티커

OpenClaw는 지능형 캐싱으로 Telegram 스티커 수신 및 전송을 지원합니다.

### 스티커 수신

사용자가 스티커를 보내면 OpenClaw는 스티커 타입에 따라 처리:
- **정적 스티커 (WEBP):** 다운로드하고 비전으로 처리
- **애니메이션 스티커 (TGS):** 건너뜀 (Lottie 포맷 미지원)
- **비디오 스티커 (WEBM):** 건너뜀 (비디오 포맷 미지원)

### 스티커 캐시

스티커는 AI 비전 기능으로 처리되어 설명이 생성됩니다.
같은 스티커가 자주 전송되므로 OpenClaw는 이 설명을 캐시하여 중복 API 호출을 방지합니다.

**캐시 위치:** `~/.openclaw/telegram/sticker-cache.json`

**이점:**
- 같은 스티커에 대한 반복 비전 호출 방지로 API 비용 절감
- 캐시된 스티커에 대한 빠른 응답 시간

---

## 스트리밍 (초안)

Telegram은 에이전트가 응답을 생성하는 동안 초안 버블을 스트리밍할 수 있습니다.
OpenClaw는 Bot API `sendMessageDraft`를 사용하고 최종 응답을 일반 메시지로 전송합니다.

**요구사항 (Telegram Bot API 9.3+):**
- 토픽이 활성화된 비공개 채팅 (봇의 포럼 토픽 모드)
- 인바운드 메시지에 `message_thread_id` 포함 필요

**설정:**
- `channels.telegram.streamMode`: `"off"` | `"partial"` | `"block"` (기본: partial)

---

## 재시도 정책

아웃바운드 Telegram API 호출은 일시적인 네트워크/429 에러 시 지수 백오프와 지터로 재시도합니다.
`channels.telegram.retry`로 설정.

---

*번역: Blaq (2026-02-03)*
*원본: https://docs.openclaw.ai/channels/telegram*
