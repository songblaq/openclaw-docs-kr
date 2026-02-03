# OpenClaw 한글 문서

> "EXFOLIATE! EXFOLIATE!" — 아마도 우주 랍스터

**Any OS + WhatsApp/Telegram/Discord/iMessage 게이트웨이 for AI 에이전트 (Pi).**

플러그인으로 Mattermost 등 추가 가능.
메시지를 보내면 에이전트가 응답 — 주머니 속에서.

[GitHub](https://github.com/openclaw/openclaw) ·
[릴리스](https://github.com/openclaw/openclaw/releases) ·
[문서](/) ·
[OpenClaw 어시스턴트 설정](/start/openclaw)

OpenClaw는 WhatsApp (WhatsApp Web / Baileys), Telegram (Bot API / grammY), Discord (Bot API / channels.discord.js), iMessage (imsg CLI)를 [Pi](https://github.com/badlogic/pi-mono) 같은 코딩 에이전트와 연결합니다. 플러그인으로 Mattermost (Bot API + WebSocket) 등을 추가할 수 있습니다.
OpenClaw는 OpenClaw 어시스턴트도 구동합니다.

---

## 여기서 시작

- 처음 설치: [시작하기](/start/getting-started)
- 가이드 설정 (권장): [마법사](/start/wizard) (`openclaw onboard`)
- 대시보드 열기 (로컬 Gateway): [http://127.0.0.1:18789/](http://127.0.0.1:18789/)

Gateway가 같은 컴퓨터에서 실행 중이면 브라우저 Control UI가 바로 열립니다.
실패하면 먼저 Gateway를 시작하세요: `openclaw gateway`

---

## 대시보드 (브라우저 Control UI)

대시보드는 채팅, 설정, 노드, 세션 등을 위한 브라우저 Control UI입니다.
- 로컬 기본: [http://127.0.0.1:18789/](http://127.0.0.1:18789/)
- 원격 접속: [웹 서피스](/web) 및 [Tailscale](/gateway/tailscale)

---

## 작동 방식

```
WhatsApp / Telegram / Discord / iMessage (+ 플러그인)
      │
      ▼
┌───────────────────────────┐
│         Gateway           │  ws://127.0.0.1:18789 (loopback 전용)
│    (단일 소스)            │
│                           │  http://<gateway-host>:18793
│                           │  /__openclaw__/canvas/ (Canvas 호스트)
└───────────┬───────────────┘
            │
            ├─ Pi 에이전트 (RPC)
            ├─ CLI (openclaw …)
            ├─ Chat UI (SwiftUI)
            ├─ macOS 앱 (OpenClaw.app)
            ├─ iOS 노드 (Gateway WS + 페어링)
            └─ Android 노드 (Gateway WS + 페어링)
```

대부분의 작업은 Gateway (`openclaw gateway`)를 통해 흐릅니다. Gateway는 채널 연결과 WebSocket 제어 평면을 소유하는 단일 장기 실행 프로세스입니다.

---

## 네트워크 모델

- **호스트당 하나의 Gateway (권장)**: WhatsApp Web 세션을 소유할 수 있는 유일한 프로세스입니다. 구조 봇이나 엄격한 격리가 필요하면 분리된 프로필과 포트로 여러 게이트웨이를 실행하세요. [다중 게이트웨이](/gateway/multiple-gateways) 참조.

- **Loopback 우선**: Gateway WS 기본값은 `ws://127.0.0.1:18789`입니다.
  - 마법사는 이제 기본적으로 gateway 토큰을 생성합니다 (loopback에서도).

- **Tailnet 접속**: `openclaw gateway --bind tailnet --token ...` 실행 (비-loopback 바인드에는 토큰 필수).

- **노드**: Gateway WebSocket에 연결 (LAN/tailnet/SSH 필요에 따라). 레거시 TCP 브리지는 더 이상 사용되지 않음/제거됨.

- **Canvas 호스트**: `canvasHost.port` (기본 18793)의 HTTP 파일 서버, `/__openclaw__/canvas/`를 노드 WebView에 제공. [Gateway 설정](/gateway/configuration) 참조.

- **원격 사용**: SSH 터널 또는 tailnet/VPN. [원격 접속](/gateway/remote) 및 [디스커버리](/gateway/discovery) 참조.

---

## 기능 (고수준)

| 기능 | 설명 |
|------|------|
| 📱 **WhatsApp 통합** | WhatsApp Web 프로토콜용 Baileys 사용 |
| ✈️ **Telegram 봇** | grammY를 통한 DM + 그룹 |
| 🎮 **Discord 봇** | channels.discord.js를 통한 DM + 길드 채널 |
| 🧩 **Mattermost 봇 (플러그인)** | Bot 토큰 + WebSocket 이벤트 |
| 💬 **iMessage** | 로컬 imsg CLI 통합 (macOS) |
| 🤖 **에이전트 브리지** | 도구 스트리밍이 있는 Pi (RPC 모드) |
| ⏱️ **스트리밍 + 청킹** | 블록 스트리밍 + Telegram 초안 스트리밍 |
| 🧠 **멀티 에이전트 라우팅** | 제공자 계정/피어를 격리된 에이전트로 라우팅 |
| 🔐 **구독 인증** | OAuth를 통한 Anthropic (Claude Pro/Max) + OpenAI |
| 💬 **세션** | 직접 채팅은 공유 main으로 합쳐짐 (기본); 그룹은 격리됨 |
| 👥 **그룹 채팅 지원** | 기본적으로 멘션 기반; 소유자가 `/activation always|mention` 토글 가능 |
| 📎 **미디어 지원** | 이미지, 오디오, 문서 송수신 |
| 🎤 **음성 메모** | 선택적 전사 훅 |
| 🖥️ **WebChat + macOS 앱** | 로컬 UI + 작업 및 음성 깨우기용 메뉴바 컴패니언 |
| 📱 **iOS 노드** | 노드로 페어링하고 Canvas 서피스 노출 |
| 📱 **Android 노드** | 노드로 페어링하고 Canvas + Chat + Camera 노출 |

> 참고: 레거시 Claude/Codex/Gemini/Opencode 경로는 제거됨; Pi가 유일한 코딩 에이전트 경로입니다.

---

## 빠른 시작

**런타임 요구사항**: Node ≥ 22

```bash
# 권장: 전역 설치 (npm/pnpm)
npm install -g openclaw@latest
# 또는: pnpm add -g openclaw@latest

# 온보딩 + 서비스 설치 (launchd/systemd 사용자 서비스)
openclaw onboard --install-daemon

# WhatsApp Web 페어링 (QR 표시)
openclaw channels login

# 온보딩 후 Gateway는 서비스를 통해 실행됨; 수동 실행도 가능:
openclaw gateway --port 18789
```

**소스에서 (개발용)**:
```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm ui:build  # 첫 실행 시 UI 의존성 자동 설치
pnpm build
openclaw onboard --install-daemon
```

**다중 인스턴스 빠른 시작 (선택)**:
```bash
OPENCLAW_CONFIG_PATH=~/.openclaw/a.json \
OPENCLAW_STATE_DIR=~/.openclaw-a \
openclaw gateway --port 19001
```

**테스트 메시지 보내기** (실행 중인 Gateway 필요):
```bash
openclaw message send --target +15555550123 --message "Hello from OpenClaw"
```

---

## 설정 (선택)

설정은 `~/.openclaw/openclaw.json`에 있습니다.

- 아무것도 하지 않으면 OpenClaw는 번들된 Pi 바이너리를 RPC 모드로 발신자별 세션과 함께 사용합니다.
- 잠그고 싶다면 `channels.whatsapp.allowFrom`과 (그룹용) 멘션 규칙으로 시작하세요.

**예시**:
```json
{
  "channels": {
    "whatsapp": {
      "allowFrom": ["+15555550123"],
      "groups": { "*": { "requireMention": true } }
    }
  },
  "messages": { "groupChat": { "mentionPatterns": ["@openclaw"] } }
}
```

---

## 문서 목록

### 시작
- [문서 허브 (모든 페이지 링크)](/start/hubs)
- [도움말](/help) ← 일반적인 수정 + 문제 해결
- [설정](/gateway/configuration)
- [설정 예시](/gateway/configuration-examples)

### 도구
- [슬래시 명령어](/tools/slash-commands)
- [스킬](/tools/skills)
- [스킬 설정](/tools/skills-config)

### 개념
- [멀티 에이전트 라우팅](/concepts/multi-agent)
- [세션](/concepts/session)
- [그룹](/concepts/groups)
- [스트리밍](/concepts/streaming)

### 운영
- [업데이트 / 롤백](/install/updating)
- [페어링 (DM + 노드)](/start/pairing)
- [Gateway 런북](/gateway)
- [노드 (iOS/Android)](/nodes)
- [원격 접속](/gateway/remote)
- [디스커버리 + 전송](/gateway/discovery)

### 채널
- [Telegram](/channels/telegram)
- [Discord](/channels/discord)
- [Mattermost (플러그인)](/channels/mattermost)
- [iMessage](/channels/imessage)

### 자동화
- [크론 작업](/automation/cron-jobs)
- [웹훅](/automation/webhook)
- [Gmail 훅 (Pub/Sub)](/automation/gmail-pubsub)

### 플랫폼
- [macOS 앱](/platforms/macos)
- [iOS 앱](/platforms/ios)
- [Android 앱](/platforms/android)
- [Windows (WSL2)](/platforms/windows)
- [Linux 앱](/platforms/linux)

### 보안 & 운영
- [보안](/gateway/security)
- [문제 해결](/gateway/troubleshooting)

---

## 이름의 유래

OpenClaw = CLAW + TARDIS — 모든 우주 랍스터에게는 시공간 기계가 필요하니까.

> "우리는 모두 자신만의 프롬프트를 가지고 놀고 있을 뿐이다." — 아마도 토큰에 취한 AI

---

## 크레딧

- **Peter Steinberger** ([@steipete](https://x.com/steipete)) — 창시자, 랍스터 속삭이는 자
- **Mario Zechner** ([@badlogicc](https://x.com/badlogicgames)) — Pi 창시자, 보안 펜테스터
- **Clawd** — 더 나은 이름을 요구한 우주 랍스터

---

## 라이선스

MIT — 바다의 랍스터처럼 자유롭게 🦞

---

*번역: Blaq (2026-02-03)*
*원본: https://docs.openclaw.ai/*
