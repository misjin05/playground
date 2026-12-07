# T3 Code 주요 기능 정리

> **한 줄 요약**: T3 Code는 Theo(t3.gg)와 Ping.gg 팀(T3 Tools, Inc.)이 만든 **오픈소스 코딩 에이전트 컨트롤 플레인**임. 내 PC에 이미 설치·로그인된 Claude Code, Codex 같은 에이전트를 **하나의 빠른 GUI**로 묶어서 데스크톱·웹·모바일에서 같이 제어함.

![T3 Code 데스크톱 화면과 모바일 승인 화면](https://raw.githubusercontent.com/pingdotgg/t3code/main/.github/readme/hero.webp)

*출처: [pingdotgg/t3code README](https://github.com/pingdotgg/t3code). 데스크톱에서 Claude 스레드가 끝났고, 옆의 폰 앱에서 Codex 명령 실행을 승인하는 장면임.*

---

## 1. 개요

| 항목 | 내용 |
| :--- | :--- |
| 정식 명칭 | T3 Code |
| 개발 | T3 Tools, Inc. (Theo Browne / Ping.gg 팀) |
| 포지셔닝 | "The open-source control plane for coding agents" |
| 라이선스 | 소스코드 MIT (상표·로고·이름은 제외) |
| 지원 환경 | macOS, Windows, Linux 데스크톱 앱, 웹(app.t3.codes), iOS/Android 앱, CLI(`t3`) |
| 과금 | 없음. 토큰을 재판매하지 않고 사용자가 가진 에이전트 구독을 그대로 씀 |

### 만든 이유
- 에이전트 여러 개(Claude Code, Codex 등)를 터미널 여러 창에서 동시에 돌리면 **어떤 에이전트가 무슨 작업을 하는지, 어떤 파일을 고쳤는지** 한눈에 보기 어려움.
- Codex 데스크톱 앱, Conductor, Claude Desktop, Cursor Glass 같은 기존 도구를 참고했지만 **성능, 원격 지원, 개방성** 기준에서 만족스럽지 않아 직접 만들었다고 밝힘.

---

## 2. 주요 기능

### 2.1 내 구독 그대로 쓰기 (BYOS: Bring Your Own Subscription)
- T3 Code 자체는 AI 모델이나 토큰을 팔지 않음.
- 로컬에 설치·로그인된 에이전트 CLI를 **그대로 구동**함. 예: `claude auth login`, `codex login`.
- 중간 마진 없이 각 공급사의 구독·요금제를 그대로 씀.

### 2.2 여러 에이전트를 한곳에서
- **지원 에이전트**: Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, 그리고 **ACP(Agent Client Protocol)** 를 지원하는 모든 에이전트.
- 스레드 도중에 **모델 전환** 가능.
- 에이전트끼리 작업 넘기기(예: Claude가 Codex에게 태스크를 넘김).
- **MCP로 외부 에이전트 연결**: 바깥 에이전트가 T3 Code에 붙어서 작업할 수 있음.

### 2.3 데스크톱 · 웹 · 모바일 동기화
- 서버 **하나**에 모든 클라이언트가 붙고, 어느 기기에서 보든 **같은 스레드**가 보임.
- 책상에서 스레드를 시작하고, 이동 중에 폰으로 **다음 단계를 승인**하는 흐름이 핵심 사용 시나리오임.

### 2.4 원격 실행 (Remote Ready)
- 에이전트는 **아무 머신에서나** 돌릴 수 있음(집/사무실 PC, 서버 등).
- 연결 방식: **로컬 네트워크**, **Tailscale**, **T3 Connect**.
- `t3 service install`로 백그라운드 서비스로 상시 띄워 둘 수 있음.

### 2.5 Git 내장 (Worktree · Diff · PR)
- 스레드마다 **독립 Git worktree와 브랜치**를 할당할 수 있어서, 에이전트를 병렬로 돌려도 파일이 충돌하지 않음.
- 턴/브랜치 단위로 **Diff 리뷰**.
- **원클릭으로 커밋 → 푸시 → PR 생성**까지 진행(PR 제목 자동 생성).

### 2.6 권한 모드 (Permission Modes)
- 에이전트가 명령 실행이나 파일 수정을 하기 전에 **사용자 승인을 얼마나 받을지** 모드로 조절함.
- 모바일 승인 흐름과 묶여서 "에이전트는 자율적으로 일하되, 위험 동작은 사람이 승인"하는 운영이 가능함.

### 2.7 성능 최우선
- "성능도 기능"이라는 원칙을 내세움. 성능을 계측하고, **프레임 드롭 하나도 버그로 취급**한다고 밝힘.

### 2.8 오픈소스 · 포크 허용
- MIT 라이선스라서 마음에 안 들면 포크해서 직접 고쳐 쓸 수 있음.
- 단, 공개 포크에서는 **T3 Code 이름·로고·아이콘을 쓰면 안 되고**, 비공식 프로젝트임을 분명히 표시해야 함([TRADEMARK.md](https://github.com/pingdotgg/t3code/blob/main/TRADEMARK.md)).

---

## 3. 구성 개념도

```mermaid
flowchart LR
    subgraph Clients["클라이언트 (어디서든 같은 스레드)"]
        D["데스크톱 앱"]
        W["웹 app.t3.codes"]
        M["모바일 iOS / Android"]
    end

    subgraph Host["에이전트 실행 머신 (로컬 PC / 원격 서버)"]
        S["T3 Code 서버 (t3)"]
        G["Git Worktree / 브랜치 (스레드별)"]
        subgraph Agents["설치·로그인된 에이전트 CLI"]
            A1["Claude Code"]
            A2["Codex"]
            A3["OpenCode / Grok Build / Antigravity ..."]
            A4["ACP 호환 에이전트"]
        end
    end

    subgraph External["외부 시스템"]
        P["각 AI 공급사 (사용자 구독)"]
        GH["GitHub (Push / PR)"]
    end

    D -- "LAN / Tailscale / T3 Connect" --> S
    W --> S
    M -- "승인 / 모니터링" --> S
    S --> A1
    S --> A2
    S --> A3
    S --> A4
    S --> G
    A1 --> P
    A2 --> P
    G --> GH

    classDef base fill:#F1F5F9,stroke:#64748B,color:#1E293B
    classDef core fill:#1E3A5F,stroke:#1E3A5F,color:#FFFFFF
    class D,W,M,G,A1,A2,A3,A4,P,GH base
    class S core
```

---

## 4. 설치 및 시작

### 4.1 사전 조건
에이전트가 **최소 1개 이상 설치되고 로그인**되어 있어야 함.

```bash
claude auth login   # Claude Code
codex login         # Codex CLI
```

### 4.2 데스크톱 앱

| 플랫폼 | 명령 |
| :--- | :--- |
| macOS | `brew install --cask t3-code` |
| Windows | `winget install T3Tools.T3Code` 또는 `scoop install extras/t3code` |
| Arch Linux | `yay -S t3code-bin` |
| Nix | `nix profile add github:NixOS/nixpkgs/nixos-unstable#t3code` |
| Debian/Ubuntu | [Releases](https://github.com/pingdotgg/t3code/releases)에서 `.deb` 받기 |

### 4.3 CLI (`t3` 명령)

```powershell
# Windows PowerShell
irm https://t3.codes/install.ps1 | iex
```

```bash
# macOS / Linux
curl -fsSL https://t3.codes/install.sh | sh

# 설치 없이 한 번 써보기 (Node.js 필요)
npx t3@latest
```

- `t3` 또는 `t3 ./my-project`: 서버를 띄우고 웹 UI를 엶.
- `t3 service install`: 백그라운드 서비스로 등록.

---

## 5. 아키텍처 관점 메모 (9대 품질속성 매핑)

T3 Code가 내세우는 설계 가치를 ISO/IEC 25010:2023 품질속성에 대응시켜 보면 다음과 같음.

| 품질 특성 | T3 Code에서 드러나는 설계 결정 |
| :--- | :--- |
| Performance Efficiency | 성능 계측 상시화, 프레임 드롭을 버그로 취급 |
| Compatibility | ACP 표준과 MCP로 여러 벤더 에이전트를 공존·연동 |
| Interaction Capability | 단일 GUI, 데스크톱·웹·모바일에서 같은 스레드 |
| Reliability | 서버를 백그라운드 서비스로 상시 구동, 원격 머신에서 실행 |
| IT Security | 권한 모드와 사람 승인 단계, 토큰을 중계·재판매하지 않음 |
| Maintainability | 스레드별 Worktree로 변경 격리, Diff 리뷰 후 PR |
| Flexibility | 특정 벤더에 묶이지 않음(BYOS), 실행 머신 자유 선택, MIT 포크 허용 |
| Safety | 위험 동작 전 승인 게이트(Permission Modes) |

---

## 6. 참고 링크

| 구분 | 링크 |
| :--- | :--- |
| 공식 사이트 | https://t3.codes |
| 다운로드 | https://t3.codes/download |
| 웹 앱 | https://app.t3.codes |
| GitHub 저장소 | https://github.com/pingdotgg/t3code |
| 문서 목록 | https://github.com/pingdotgg/t3code/blob/main/docs/README.md |
| 설치·첫 실행 | https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md |
| 원격 접속 | https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md |
| 권한 모드 | https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md |
| 소스 컨트롤 | https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md |
| MCP로 외부 에이전트 연결 | https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md |
| ACP 에이전트 연동 | https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-acp.md |
| 아키텍처 개요 | https://github.com/pingdotgg/t3code/blob/main/docs/internals/01_architecture.md |
| FAQ | https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md |
| 상표 정책 | https://github.com/pingdotgg/t3code/blob/main/TRADEMARK.md |
| iOS 앱 | https://apps.apple.com/us/app/t3-code-remote-claude-more/id6787819824 |
| Android 앱 | https://play.google.com/store/apps/details?id=com.t3tools.t3code |
| Discord | https://discord.gg/jn4EGJjrvv |

> [!NOTE]
> 이 문서는 2026-12-07 기준 GitHub README를 바탕으로 정리함. 원문은 같은 폴더의 [_README_upstream.md](./_README_upstream.md)에 있음. Permission Modes와 내부 아키텍처의 세부 동작은 위 문서 링크에서 확인해야 함.
