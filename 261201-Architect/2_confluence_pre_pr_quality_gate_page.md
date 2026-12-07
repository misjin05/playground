# [아이디어] PR 전 로컬 품질 게이트 (Pre-PR Quality Gate) 강화 방안

> **한 줄 요약**: AI 코딩 확산으로 급증한 GitHub PR 리뷰 병목 해소를 위해, 구현·테스트·자체 리뷰·Goal 검증을 통합한 내장 Craft(`/Craft:coding`, `/Craft:pre-pr`)를 제공하여 **PR 생성 전 로컬에서 1차 품질과 검증 근거 확보**

---

## 1. 추진 배경 (Why Now?)

- **코드 생산량 급증에 따른 PR 리뷰 병목**: AI 코딩 활용 확대로 코드 생산 속도가 리뷰 속도를 크게 상회하며, 개발의 핵심 병목이 *코드 작성*에서 **검증 및 코드 리뷰**로 이동
- **리뷰 병목 해소의 핵심은 “쉽게 검증할 수 있는 환경”**:
  - **2026 Stack Overflow Developer Survey** (https://survey.stackoverflow.co/2026/ai): AI 신뢰 조건 질문에 **개발자의 48%(최다 응답)가 “직접 검증할 수 있을 때만 신뢰(`When I can verify it`)”**한다고 응답 — 테스트 실행·Diff 확인 등 **결과를 쉽게 검증할 수 있는 경우**에만 AI 산출물을 신뢰
  - **Sonar 2027 State of Code Developer Survey** (https://www.sonarsource.com/the-state-of-code/developer-survey-report/):
    - **리뷰 병목 심화**: **53%**가 코드 작성보다 리뷰에 더 많은 시간 소요 *(AI 도입 전 18%)*, **76%**가 검증 속도보다 빠르게 AI 코드 생성
    - **검증 공백 및 해법**: 커밋 전 항상 검증하는 비율은 **39%**에 불과 *(전년 48% 대비 하락)*하나, **77%**가 강력한 검증 도구가 AI 코드 신뢰도를 높인다고 응답
- **코딩 흐름과의 연계 검토**: 현재 `test`·`review` 등 단위 Craft를 개별 제공 중이나, 별도로 호출해야 하는 번거로움이 존재. 개발자가 가장 자주 사용하는 **Coding 흐름**에서 품질·Goal 확인 루프를 함께 묶은 코딩 방식을 선택지로 제공하는 방안 검토

---

## 2. 목표 (Objective)

1. **개발자(코드 작성자) 관점**: 코드 리뷰(PR) 전, 별도 수동 절차 없이 **검증 결과를 직접 확인하며 결과물의 목표 달성도(Goal)와 품질을 사전 점검**함으로써 자신 있게 PR 생성
2. **개발자(코드 리뷰어) 관점**: 사전 점검과 검증 요약이 반영된 PR을 바탕으로 **핵심 비즈니스 로직과 설계 타당성 리뷰에 집중**함으로써 PR 리뷰 병목 해소
3. **Craft 활성화 관점**: 개발자가 가장 자주 수행하는 Coding 흐름에서 선택해 활용할 수 있도록 제공하여, AI와 함께 작성한 코드의 품질·목표 달성도까지 함께 챙겨 책임 있게 PR을 올리는 개발자 장인정신 구현 및 Craft 활용 확대

---

## 3. 제안 방안: Local Quality Gate (Built-in Craft)

<img src="./pre_pr_quality_gate_flow.png" alt="PR 전 로컬 품질 게이트 Flow" width="900" />

### 3.1 진입점 (2-Track)
- **`/Craft:coding` (코딩 에이전트 통합형)**: 코딩 에이전트 수행 과정에 작업 맥락 파악·구현·테스트·자체 리뷰·Goal 확인을 하나의 흐름으로 통합 제공
- **`/Craft:pre-pr` (PR 직전 Diff 점검형)**: 이미 작성한 코드(`git diff`)를 대상으로 `3. Review → 4. Verifier`만 즉시 수행

### 3.2 단계별 역할 및 권한 분리 (Step Pipeline)

| 단계 | 권한 | 핵심 역할 | 주요 산출물 / 동작 |
| :--- | :---: | :--- | :--- |
| **1. Analyzer** | `Read-Only` | 작업 맥락 파악 및 변경 영향 분석 | 구현 기준 및 **Goal 체크리스트** 확정 |
| **2. Coding** | `Write` | 기능 코드 구현 및 단위 검증 | 코드 작성, **테스트 작성·실행**, 리뷰 Finding 수정 |
| **3. Review** | `Read-Only` | 코드 품질·보안 리뷰 및 **품질 목표 충족 판정** | 이슈 심각도 분류 (`Critical/High` 발견 시 `2. Coding`으로 재수정 루프) |
| **4. Verifier** | `Read-Only` | **Goal 달성 여부 최종 확인** | 목표 달성 판정 (미달성 시 `2. Coding`으로 보완 루프) |

> **설계 포인트**: 쓰기 권한(`Write`)을 `2. Coding` 단계에만 엄격히 한정하고 분석·리뷰·검증 단계는 `Read-Only`로 분리하여 리뷰·검증의 객관성과 실행 안전성 확보

---

## 4. 루프 제어 및 완료 조건 (Exit Criteria)

목표(Goal) 달성을 안정적으로 확인하고 무한 루프 및 과도한 토큰 소모를 방지하기 위해, 명확한 피드백 루프와 통과·종료 기준 적용

1. **정상 통과 (Gate Pass)**
   - `2. Coding`: 작성된 단위 테스트 실행 통과
   - `3. Review`: `Critical / High` 등급 이슈 **0건** (품질 목표 충족, `Low/Minor`은 리포트만 기록)
   - `4. Verifier`: `1. Analyzer`에서 정의한 **Goal 체크리스트 100% 충족**
2. **안전 종료 및 판단 위임 (Max Retry 도달 시)**
   - `Review` 재수정 루프(최대 N회) 또는 `Verifier` 보완 루프(최대 M회) 상한 초과 시 자동 중단
   - 미해결 이슈 또는 미달성 Goal과 원인을 **실행 결과에 명시**하여 개발자(코드 작성자)에게 최종 판단 위임

---

## 5. GitHub PR 연계

- **기존 PR Description 생성 기능 연계**: Local Quality Gate 수행 결과(Goal 달성 여부, 자체 리뷰·테스트 결과)를 기반으로 PR Description 자동 생성 시 심플한 Markdown 요약으로 반영
- **포함 항목**: ① **Goal 달성 요약**, ② **품질·테스트 검증 요약** *(자체 리뷰 주요 조치 내역 및 테스트 통과 여부)*

---

## 6. 참고 벤치마크 비교: 제안 방안 vs T3 Code

- **참고 문서**: [T3Code_주요기능_정리.md](./reference/T3Code/T3Code_주요기능_정리.md)

| 구분 | T3 Code | 제안 방안 (Local Quality Gate) | 비고 (설계 참고 포인트) |
| :--- | :--- | :--- | :--- |
| **포지셔닝** | 외부 코딩 에이전트를 실행 엔진으로 연결해 묶어 다루는 **멀티 에이전트 관리·승인 GUI** | 사내 Coding Agent 안에서 품질·Goal 수렴 루프를 수행하는 **내장 실행 파이프라인(Craft)** | **멀티 에이전트 관리·승인 GUI** vs **내장 품질 게이트 파이프라인** *(상호 보완 관점)* |
| **로컬 → PR 흐름**<br>*(공통)* | 턴/브랜치 단위 Diff 리뷰 후 원클릭 Commit·Push·PR 생성 | Local Quality Gate 통과 후 PR 준비(PR Description 생성·Commit·Push) → GitHub PR | PR 전 로컬 완결 지향점은 동일 |
| **검증 주체·방식**<br>*(차별)* | **턴·브랜치 단위 Diff 뷰어 제공** *(실제 리뷰·검증 절차는 개별 에이전트/사용자 운용에 위임)* | **`Review`(품질 판정) + `Verifier`(Goal 확인) 자동 피드백 루프**와 명확한 **완료·종료 조건(Exit Criteria)** 내장 | 범용 Diff 뷰어 vs 표준화된 자동 수렴 게이트 |
| **PR 연계 내용**<br>*(차별)* | 원클릭 Commit·Push·PR 생성 및 **변경분(Diff) 기반 PR 제목·본문 자동 생성** *(스타일 설정 가능)* | 기존 PR Description 생성 기능에 **로컬 게이트 검증 결과(`① Goal 달성 요약 · ② 품질/테스트 검증 요약`)** 연계 | **Diff 중심 PR 본문 생성** vs **검증 근거(Goal·품질·테스트) 포함 요약** |
| **권한·안전 통제**<br>*(차별)* | **사람 승인 빈도 조절** (`Permission Modes` + 데스크톱/모바일 승인) | **단계별 권한 격리** (`Analyzer·Review·Verifier`는 `Read-Only`, `Coding`만 `Write`, 런타임 차단) | `2. Coding` 내부에 위험 동작(삭제·외부 명령·Push) 승인 모드 조합 검토 가능 |
| **장기 실행 안정성**<br>*(차별·참고)* | 백그라운드 서비스(`t3 service install`)로 상시 실행 유지 | 기존 **세션 산출물(`dashboard.md` 등) 기반 중단 Step 재개(Resume)** + 일시 오류 재시도 | 별도 데몬 대신 기존 3계층 세션 산출물 재활용이 구현·운영 면에서 유리 |
| **작업 공간 격리**<br>*(T3 참고)* | **스레드별 Git Worktree 격리**, ACP/MCP 이종 에이전트 연동 | 사내 단일 Coding Agent 내부 실행 중심 | 자동 수정·회귀 방지를 위해 **`2. Coding`의 Worktree 격리 실행** 참고 가치 있음 |
