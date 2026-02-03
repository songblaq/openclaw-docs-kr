# Discord (Bot API)

**상태:** DM 및 길드 텍스트 채널 준비 완료 (공식 Discord 봇 게이트웨이 사용)

---

## 빠른 설정 (초보자용)

1. Discord 봇을 생성하고 봇 토큰을 복사합니다.
2. Discord 앱 설정에서 **Message Content Intent**를 활성화합니다 (allowlist나 이름 조회를 사용하려면 **Server Members Intent**도 활성화).
3. OpenClaw에 토큰 설정:
   - 환경변수: `DISCORD_BOT_TOKEN=...`
   - 또는 설정: `channels.discord.token: "..."`
   - 둘 다 설정되면 config가 우선 (env는 default-account 전용 폴백)
4. 메시지 권한으로 봇을 서버에 초대합니다 (DM만 원하면 비공개 서버 생성).
5. Gateway를 시작합니다.
6. DM 접근은 기본적으로 페어링; 첫 연락 시 페어링 코드를 승인합니다.

**최소 설정:**
```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN"
    }
  }
}
```

---

## 목표

- Discord DM 또는 길드 채널을 통해 OpenClaw와 대화
- 직접 채팅은 에이전트의 main 세션으로 합쳐짐 (기본 `agent:main:main`)
- 길드 채널은 `agent::discord:channel:`로 격리됨 (표시 이름은 `discord:#` 사용)
- 그룹 DM은 기본적으로 무시됨; `channels.discord.dm.groupEnabled`로 활성화
- 라우팅은 결정론적: 응답은 항상 도착한 채널로 돌아감

---

## 작동 방식

1. Discord 애플리케이션 생성 → Bot, 필요한 intent 활성화 (DM + 길드 메시지 + 메시지 콘텐츠), 봇 토큰 획득
2. 봇을 서버에 초대 (메시지 읽기/보내기 권한 필요)
3. `channels.discord.token`으로 OpenClaw 설정 (또는 `DISCORD_BOT_TOKEN` 폴백)
4. Gateway 실행; 토큰이 있고 `channels.discord.enabled`가 false가 아니면 Discord 채널 자동 시작

---

## 자신만의 봇 만드는 방법

### 1) Discord 앱 + 봇 사용자 생성

- [Discord Developer Portal](https://discord.com/developers/applications) → Applications → New Application
- 앱 내에서: Bot → Add Bot
- **Bot Token** 복사 (이것이 `DISCORD_BOT_TOKEN`에 넣을 값)

### 2) OpenClaw가 필요로 하는 Gateway Intent 활성화

Discord는 "privileged intents"를 명시적으로 활성화하지 않으면 차단합니다.
Bot → Privileged Gateway Intents에서 활성화:

- ✅ **Message Content Intent** (필수 - 대부분의 길드에서 메시지 텍스트 읽기용; 없으면 "Used disallowed intents" 에러)
- ✅ **Server Members Intent** (권장 - 일부 멤버/사용자 조회 및 길드에서 allowlist 매칭용)
- Presence Intent는 보통 불필요

### 3) 초대 URL 생성 (OAuth2 URL Generator)

앱 내에서: OAuth2 → URL Generator

**Scopes:**
- ✅ bot
- ✅ applications.commands (네이티브 명령어에 필수)

**Bot Permissions (최소 기준선):**
- ✅ View Channels
- ✅ Send Messages
- ✅ Read Message History
- ✅ Embed Links
- ✅ Attach Files
- ✅ Add Reactions (선택적이지만 권장)
- ✅ Use External Emojis / Stickers (선택적)

> Administrator는 디버깅 중이고 봇을 완전히 신뢰하지 않는 한 피하세요.

생성된 URL을 복사하고, 열어서 서버를 선택하고 봇을 설치합니다.

### 4) ID 얻기 (길드/사용자/채널)

Discord는 모든 곳에서 숫자 ID를 사용; OpenClaw 설정은 ID를 선호합니다.

- Discord (데스크톱/웹) → User Settings → Advanced → **Developer Mode** 활성화
- 우클릭:
  - 서버 이름 → Copy Server ID (길드 ID)
  - 채널 (예: #help) → Copy Channel ID
  - 사용자 → Copy User ID

### 5) OpenClaw 설정

**토큰:**
환경변수로 설정 (서버에서 권장):
```bash
DISCORD_BOT_TOKEN=...
```

또는 config로:
```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN"
    }
  }
}
```

**Allowlist + 채널 라우팅 예시** (단일 서버, 나만 허용, #help만 허용):
```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "dm": { "enabled": false },
      "guilds": {
        "YOUR_GUILD_ID": {
          "users": ["YOUR_USER_ID"],
          "requireMention": true,
          "channels": {
            "help": { "allow": true, "requireMention": true }
          }
        }
      }
    }
  }
}
```

**참고:**
- `requireMention: true`는 멘션될 때만 봇이 응답 (공유 채널에 권장)
- `channels`가 있으면 나열되지 않은 채널은 기본적으로 거부
- `"*"` 채널 항목으로 모든 채널에 기본값 적용; 명시적 채널 항목이 와일드카드를 오버라이드
- 스레드는 부모 채널 설정 상속

---

## 문제 해결

- 먼저: `openclaw doctor`와 `openclaw channels status --probe` 실행
- **"Used disallowed intents"**: Developer Portal에서 Message Content Intent 활성화 후 Gateway 재시작
- **봇이 연결되지만 길드 채널에서 응답 없음**:
  - Message Content Intent 누락
  - 봇에 채널 권한 없음 (View/Send/Read History)
  - 설정에서 멘션 필요한데 멘션 안 함
  - 길드/채널 allowlist가 채널/사용자 거부

---

## 기능 & 제한

- DM 및 길드 텍스트 채널 (스레드는 별도 채널로 취급; 음성 미지원)
- 타이핑 표시기 best-effort 전송
- 메시지 청킹: `channels.discord.textChunkLimit` (기본 2000), 줄 수로 분할 (`maxLinesPerMessage`, 기본 17)
- 파일 업로드: `channels.discord.mediaMaxMb` (기본 8 MB)까지 지원
- 기본적으로 멘션 기반 길드 응답
- 응답 컨텍스트는 메시지가 다른 메시지를 참조할 때 주입

---

## 응답 스레딩

모델이 출력에 태그를 포함하여 스레드 응답 요청 가능:

- `[[reply_to_current]]` — 트리거 Discord 메시지에 응답
- `[[reply_to:<id>]]` — 컨텍스트/히스토리의 특정 메시지 ID에 응답

`channels.discord.replyToMode`로 제어:
- `off`: 태그 무시 (기본)
- `first`: 첫 번째 아웃바운드 청크/첨부만 응답
- `all`: 모든 아웃바운드 청크/첨부가 응답

---

## 도구 액션

에이전트가 `discord` 도구로 호출 가능한 액션:

- `react` / `reactions` (반응 추가 또는 목록)
- `sticker`, `poll`, `permissions`
- `readMessages`, `sendMessage`, `editMessage`, `deleteMessage`
- `thread-create`, `thread-list`, `thread-reply`
- `pin`, `unpin`, `list-pins`
- `search` (메시지 검색)
- `member-info`, `role-info`, `channel-info`
- `channel-create`, `channel-edit`, `channel-delete`
- `voice-status`, `event-list`, `event-create`

---

*번역: Blaq (2026-02-03)*
*원본: https://docs.openclaw.ai/channels/discord*
