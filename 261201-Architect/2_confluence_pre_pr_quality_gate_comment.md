**[아이디어] PR 전 로컬 품질 게이트(Pre-PR Quality Gate) 강화**

AI 코딩 확산으로 PR 리뷰 병목이 심화되는 상황.
- **2026 Stack Overflow Developer Survey** (https://survey.stackoverflow.co/2026/ai): 48%(최다 응답)가 “직접 검증할 수 있을 때만 AI 신뢰” *(테스트 실행·Diff 확인 등 쉽게 검증 가능한 경우)*
- **Sonar 2027 State of Code Developer Survey** (https://www.sonarsource.com/the-state-of-code/developer-survey-report/): **76%**가 검증보다 빠르게 AI 코드를 생성하고 **53%**가 작성보다 리뷰에 더 많은 시간 소요 *(전년 48% → **39%**만 커밋 전 항상 검증, **77%**가 강력한 검증 도구로 신뢰 향상 응답)*

개별 Craft(`test`·`review`) 수동 호출의 번거로움을 줄이고자, 가장 자주 쓰는 **Coding 영역**에서 선택해 활용할 수 있도록 **로컬 품질 게이트(`/Craft:coding`, `/Craft:pre-pr`)** 와 **Loop Engineering**(품질 판정·Goal 달성 루프)을 통합한 코딩 방식 제안.  
기존 PR Description 생성 기능에 **① Goal 달성 요약 · ② 품질/테스트 검증 요약**을 연계하여, 작성자의 품질 확신과 리뷰어의 핵심 로직 집중(PR 병목 해소) 기대.

![PR 전 로컬 품질 게이트 Flow](./pre_pr_quality_gate_flow.png)
