# 전통적 SW 아키텍처 스타일, 디자인 패턴 및 전술 폴더 파일별 핵심 요약 레퍼런스

> 본 문서는 `reference/전통적SW_ArchitectureStyle_DesignPattern_Tactic/` 폴더 내에 위치한 3개 문서의 원본 목차와 핵심 내용을 문서별로 충실하게 정리한 요약 레퍼런스입니다.

---

## 1. [문서 1] (이론) SW Architecture 설계.pdf 요약

> **문서 분량**: 총 634페이지의 소프트웨어 아키텍처 종합 이론 교재  
> **핵심 주제**: 아키텍처 기본 개념 $\rightarrow$ 아키텍처 스타일 $\rightarrow$ 아키텍처 문서화(View Model) $\rightarrow$ 품질 속성 전술(Tactics) $\rightarrow$ 아키텍처 설계 프로세스

### 1.1 Architecture Fundamentals (아키텍처 기초 및 구조)
- **소프트웨어 아키텍처의 정의**: 소프트웨어 시스템의 구조(Structure)로서, 소프트웨어 요소(Elements), 요소들 간의 관계(Relations), 그리고 둘 모두의 속성(Properties)으로 구성됨.
- **아키텍처의 3대 구조 범주 (Structures)**:
  1. **Module Structures**: 시스템을 구현 코드 단위(패키지, 클래스, 레이어)로 분할한 정적 구조.
  2. **Component-and-Connector (C&C) Structures**: 시스템 실행 시(Runtime) 동작하는 컴포넌트와 그들 간의 통신/상호작용 커넥터 구조.
  3. **Allocation Structures**: 소프트웨어 요소가 하드웨어, 네트워크, 파일시스템, 개발 팀 등 비소프트웨어 환경에 매핑되는 물리적/조직적 구조.

---

### 1.2 Architecture Styles (아키텍처 스타일 분류 및 상세)
아키텍처 스타일은 패밀리 시스템의 구조적 패턴을 정의하는 어휘(Elements)와 제약조건(Constraints)의 집합입니다.

#### ① Data Flow Architecture (데이터 흐름 아키텍처)
- **Batch Sequential Style**: 각 단계가 전체 데이터셋을 일괄 처리한 후 다음 단계로 넘기는 구조. 단계 간 종속성이 크고 인터랙티브 처리에 부적합.
- **Pipe-and-Filter Style**:
  - **구성 요소**: Filter(독립적 데이터 변환기), Pipe(단방향 데이터 전송 통로).
  - **특징**: 필터 간의 완전한 독립성 및 결합도 분리, 필터 교체 및 재조합 용이(Modifiability), 점진적 스트림 처리 및 병렬성(Concurrency).

#### ② Data-Centered Architecture (데이터 중심 아키텍처)
- **Repository Style**: 모든 클라이언트 컴포넌트가 중앙 집중식 데이터베이스/저장소를 공유하며 직접 접근. 데이터 공유 효율성은 높으나 저장소 스키마 변경 시 전체 파급.
- **Blackboard Style (칠판 스타일)**:
  - **구성 요소**: Blackboard(공유 작업 데이터 공간), Knowledge Sources(독립적 전문 분석 모듈), Controller(트리거 및 실행 순서 제어기).
  - **특징**: 결정론적 해법이 없는 복잡한 문제(음성 인식, 신호 분석, 복합 AI 추론)를 다수의 지식 소스가 점진적·협력적으로 해결.

#### ③ Hierarchical Architecture (계층형 아키텍처)
- **Main-Subroutine Style**: 메인 프로그램이 서브루틴을 순차/조건부로 호출하는 전통적 절차적 구조.
- **Master-Slave Style**: Master가 작업을 분할하여 복수의 Slave에게 분배하고 결과를 취합. 병렬 처리(Performance)와 복제를 통한 결함 감내(Fault Tolerance) 지원.
- **Layered Architecture Style (계층화 스타일)**:
  - 시스템을 수직 계층으로 분할하여 상위 계층이 하위 계층 서비스를 호출.
  - Strict Layering(인접 계층만 호출) vs Relaxed Layering(건너뛰기 허용).
  - 관심사 분리(Separation of Concerns), 높은 변경용이성(Modifiability) 제공.

#### ④ Interaction-Oriented Architecture (인터랙션 지향 아키텍처)
- **Model-View-Controller (MVC) Style**:
  - **Model**: 비즈니스 데이터 및 핵심 규칙.
  - **View**: 사용자 인터페이스 화면 표현.
  - **Controller**: 사용자 입력을 받아 모델을 갱신하고 적절한 뷰를 선택.
  - 장점: 동일 모델에 대한 다중 뷰 지원 및 UI와 비즈니스 로직의 독립적 변경.
- **Presentation-Abstraction-Control (PAC) Style**: 시스템을 계층적 트리 구조의 자율적 PAC 에이전트로 분할하여 복잡한 다중 에이전트 대화형 UI 지원.

#### ⑤ Distributed Architecture (분산 아키텍처)
- **Client-Server Style**: 명확한 역할 분담(서비스 요청자 vs 제공자), 서버 집중식 데이터 관리.
- **Multi-Tiers Style (3-Tier)**: 논리 계층을 물리적으로 클라이언트 단말, 애플리케이션 서버, 데이터베이스 서버로 분리 배포하여 확장성 및 보안 경계 확보.
- **Broker Style (브로커 스타일)**:
  - 분산 환경에서 클라이언트와 원격 서버 간의 상호작용을 중개자(Broker)가 전담.
  - 서비스 등록(Registry), 위치 투명성(Location Transparency), 메시지 마샬링 처리.
  - 장점: 서버의 동적 추가/교체 용이, 이기종 플랫폼 연동(Interoperability).

---

### 1.3 Documenting Architecture (아키텍처 문서화: SEI View Model)
- **Module Views**: 코드 단위 구조 문서화 (Decomposition Style, Uses Style, Layered Style).
- **C&C Views (Component & Connector)**: 런타임 엔터티 및 통신 채널 문서화 (Pipe-and-Filter, Shared Data, Client-Server, Publish-Subscribe 등).
- **Allocation Views**: 소프트웨어의 물리적 환경 매핑 문서화 (Deployment View, Implementation View, Work Assignment View).

---

### 1.4 Architectural Tactics (ISO/IEC 25010:2023 9대 품질 속성 및 메트릭 통합 전술)
아키텍처 전술은 시스템의 특정 품질 속성(QA)을 직접 제어하고 만족시키기 위해 아키텍트가 적용하는 기본 메커니즘입니다. 아래는 원본 교재의 SEI 7대 전술을 **ISO/IEC 25000 (SQuaRE) 2023 개정 체계**와 정량 지표(**ISO/IEC 25023** 및 실무 SRE/코드품질 메트릭)에 맞춰 통합·재구성한 내용입니다.

> **참조 표준 체계 (ISO/IEC 25000 SQuaRE 2023 개정)**
> - **ISO/IEC 25010:2023 (Product Quality Model)**: 제품 품질을 **9대 특성 · 40개 부특성**으로 재편 (`Safety` 신설, `Usability` $\rightarrow$ `Interaction Capability`, `Portability` $\rightarrow$ `Flexibility`, `Maturity` $\rightarrow$ `Faultlessness`, `Security`에 `Resistance` 추가, `Flexibility`에 `Scalability` 추가).
> - **ISO/IEC 25019:2023 (Quality-in-Use Model)**: 기존 25010:2011에 함께 있던 사용 품질 모델이 독립 표준으로 분리 (*Beneficialness*, *Freedom from Risk*, *Acceptability*).
> - **ISO/IEC 25023 (및 2502n 시리즈)**: 25010 제품 품질 특성을 정량 평가하기 위한 측정 메트릭(Quality Measures) 및 산식 정의 표준 (실무에서는 SRE·DevOps·정적분석 지표와 병행 활용).

#### [QA 1] Functional Suitability (기능 적합성)
- **부특성**: Functional Completeness(완전성), Functional Correctness(정확성), Functional Appropriateness(적절성)
- **핵심 전술**:
  - *Bounded Context Separation*: 도메인 주도 설계(DDD) 기반 경계 컨텍스트 분리로 기능 책임 명확화.
  - *Contract Testing & Spec Verification*: API/이벤트 스키마 계약 기반 검증 및 명세 일치성 테스트.
- **대표 메트릭 (ISO/IEC 25023 & 실무 지표)**:
  - **Functional Coverage / Completeness Rate**: 명세된 요구사항(Goal) 대비 구현·검증 완료 비율 (`구현된 기능 수 / 전체 명세 기능 수`).
  - **Functional Correctness / Defect Density**: 단위·통합 테스트 통과율, KLOC(또는 기능점수)당 기능 결함 밀도.

#### [QA 2] Performance Efficiency (성능 효율성)
- **부특성**: Time Behaviour(시간 반응성), Capacity(수용력), Resource Utilisation(자원 효율성)
- **자원 수요 제어 (Control Resource Demand)**:
  - *Manage Sampling Rate*: 센서나 이벤트 유입 주기를 조절하여 부하 제어.
  - *Limit Event Response*: 이벤트 디바운싱(Debounce) 및 스로틀링(Throttle).
  - *Prioritize Events*: 중요도 기반 우선순위 큐(Priority Queue) 적용.
  - *Reduce Overhead*: 직렬화 최소화, 중개 계층 제거, 불필요한 로깅 축소.
  - *Bound Execution Times*: 실행 시간 상한선(Timeout) 강제.
- **자원 관리 (Manage Resources)**:
  - *Increase Resources*: CPU, GPU, 메모리 하드웨어 스케일업.
  - *Introduce Concurrency*: 스레드 풀, 병렬 처리를 통한 다중 코어 활용.
  - *Maintain Multiple Copies (Caching)*: 자주 조회되는 연산 결과를 인메모리에 캐싱.
  - *Bound Queue Sizes*: 큐 크기 제한을 통한 메모리 고갈 방지 및 배압(Backpressure) 제어.
  - *Schedule Resources*: FIFO, Round Robin, EDF 등 최적 스케줄링 기법 적용.
- **대표 메트릭 (ISO/IEC 25023 & 실무 지표)**:
  - **Time Behaviour**: 평균/백분위 응답 시간 (**p50 / p95 / p99 Latency**), 처리량 (**Throughput, RPS / TPS**).
  - **Resource Utilisation & Capacity**: CPU·메모리·I/O 점유율, 캐시 적중률(**Cache Hit Ratio**), 최대 동시 접속/큐 적체 한계.

#### [QA 3] Compatibility (호환성)
- **부특성**: Co-existence(공존성), Interoperability(상호운용성)
- **상호운용성 — 위치 식별 (Interoperability: Locate)**: *Discover Service (서비스 디스커버리)*.
- **상호운용성 — 인터페이스 관리 (Interoperability: Manage Interfaces)**:
  - *Orchestrate*: 워크플로우 엔진이 복수 시스템의 호출 순서 지휘.
  - *Mediate*: 프로토콜 및 데이터 포맷 중재 변환.
  - *Adapt (Adapter Pattern)*: 비표준 인터페이스를 표준 인터페이스로 적응.
- **공존성 (Co-existence)**:
  - *Resource Isolation*: 공유 환경에서 Namespace, Container, Cgroup을 통한 자원 격리 및 포트·의존성 충돌 방지.
- **대표 메트릭 (ISO/IEC 25023 & 실무 지표)**:
  - **Data Format / Protocol Exchangeability**: 외부 연계 인터페이스 계약(Contract/Schema) 테스트 통과율, 데이터 교환 성공률.
  - **Co-existence Impact**: 동일 환경 타 워크로드 공존 시 성능 저하율(Latency/Throughput Degradation %) 및 충돌 건수.

#### [QA 4] Interaction Capability (상호작용 능력, 구 Usability)
- **부특성**: Recognisability of Suitability, Learnability, Usability, Protection against User Errors, User Engagement *(신설/대체)*, Inclusivity *(2023 신설)*, User Support, Self-descriptiveness *(2023 신설)*
- **사용자 주도 지원 (Support User Initiative)**: *Cancel (진행 작업 취소)*, *Undo (작업 되돌리기)*, *Pause / Resume (일시 정지 및 재개)*, *Aggregate (다중 데이터 취합 표시)*.
- **시스템 주도 지원 (Support System Initiative)**: 사용자 행동 패턴 모델링, 사전 안내 및 자동완성.
- **2023 개편 보완 (오류 방지·포용성·자기설명성)**:
  - *User Error Protection*: 입력 검증, 확인 다이얼로그, 파괴적 작업 2단계 확인.
  - *Inclusivity*: 다국어(i18n) 및 웹 접근성(WCAG) 지원.
  - *Self-descriptiveness & User Assistance*: 인라인 툴팁, 컨텍스트 도움말, 온보딩 가이드.
- **대표 메트릭 (ISO/IEC 25023 / 25019 연계 지표)**:
  - **Effectiveness / Error Protection**: 과업 완수율(**Task Completion Rate**), 사용자 입력 오류율 및 복구 성공률.
  - **Efficiency & Inclusivity**: 과업 수행 시간(Time-on-Task), WCAG 접근성 준수율(자동/수동 감사 통과율), SUS(System Usability Scale) 점수.

#### [QA 5] Reliability (신뢰성)
- **부특성**: Faultlessness *(구 Maturity 대체)*, Availability(가용성), Fault Tolerance(결함 허용), Recoverability(복구성)
- **결함 감지 (Fault Detection)**:
  - *Ping / Echo*: 주기적 질의를 통해 상대 노드의 정상 동작 및 지연 감시.
  - *Heartbeat*: 피감시 노드가 주기적으로 능동적 생존 신호(비트) 전송.
  - *Exception Detection*: 타임아웃, 널 포인터, 시스템 예외 트랩.
- **결함 복구: 준비 및 수리 (Preparation and Repair)**:
  - *Active Redundancy (Hot Spare)*: 복제본이 동일 요청을 동시에 병렬 처리하여 무중단 절체.
  - *Passive Redundancy (Warm Spare)*: 대기 노드가 주기적으로 상태만 동기화하다가 장애 시 승격.
  - *Cold Spare*: 장애 발생 시 백업 인스턴스 기동 및 복구.
  - *Graceful Degradation*: 비핵심 기능을 일시 차단하고 핵심 기능만 유지.
- **결함 복구: 재도입 (Reintroduction)**:
  - *Shadow Mode*: 복구된 노드를 실제 트래픽에 노출하기 전 섀도우 검증.
  - *State Resynchronization*: 주 노드로부터 최신 상태 및 트랜잭션 로그 동기화.
  - *Rollback*: 이전의 안정적인 체크포인트 상태로 복원.
- **결함 방지 (Fault Prevention — Faultlessness)**:
  - *Removal from Service*: 오류 빈도가 높아진 노드를 선제 격리.
  - *Transactions*: ACID 보장을 통한 상태 불일치 방지.
  - *Process Monitor*: 크래시된 프로세스의 자동 재시작 감시.
- **대표 메트릭 (ISO/IEC 25023 & SRE 골든 시그널)**:
  - **Availability**: 가동률 (`Uptime / (Uptime + Downtime)`, 예: 99.95%), Error Budget 소진율.
  - **Faultlessness & Recoverability**: **MTBF** (평균 무고장 시간), **MTTR** (평균 복구 시간), **RTO / RPO** (복구 목표 시간/시점), 장애/오류율(Error Rate %).

#### [QA 6] IT Security (보안성)
- **부특성**: Confidentiality(기밀성), Integrity(무결성), Non-repudiation(부인 방지), Accountability(책임 추적성), Authenticity(진본성), **Resistance *(2023 신설: 공격 저항성)***
- **공격 감지 (Detect Attacks)**: *Detect Intrusion (침입 탐지)*, *Verify Message Integrity (무결성 검증 - 해시/서명)*, *Detect Service Denial (DoS 감지)*.
- **공격 저항 (Resist Attacks / Resistance)**: *Authenticate Actors (인증)*, *Authorize Actors (인가/권한 제어)*, *Encrypt Data (암호화)*, *Limit Exposure (공개 인터페이스/포트 최소화)*.
- **공격 대응 (React to Attacks)**: *Revoke Access (접근 즉각 무효화)*, *Lockout (계정 임시 잠금)*.
- **공격 복구 및 부인 방지 (Recover & Non-repudiation)**: *Audit Trail (감사 추적 로그)*, *Restore from Backup*, 전자서명·타임스탬프·불변(Append-only) 로그.
- **대표 메트릭 (ISO/IEC 25023 & 보안 실무 지표)**:
  - **Confidentiality & Integrity**: 민감 데이터 암호화 적용률, 비인가 접근 차단율, 무결성 검증 통과율.
  - **Resistance & Vulnerability**: 심각도별(Critical/High) 보안 취약점 잔존 건수(SAST/DAST/SCA), **MTTD** (탐지 평균 시간) 및 취약점 패치 리드타임(MTTR).

#### [QA 7] Maintainability (유지보수성)
- **부특성**: Modularity(모듈성), Reusability(재사용성), Analysability(분석성), Modifiability(변경용이성), Testability(시험성)
- **변경용이성 — 모듈 크기 축소 & 응집도 향상 (Modifiability: Size & Cohesion)**:
  - *Split Module*: 단일 책임 원칙에 따라 분할.
  - *Increase Semantic Coherence*: 관련된 책임만 결집.
- **변경용이성 — 결합도 감소 (Modifiability: Reduce Coupling)**:
  - *Encapsulate*: 세부 구현을 인터페이스 뒤로 은닉.
  - *Use an Intermediary*: 중개자(Broker, Event Bus, Gateway)를 배치하여 직접 의존 제거.
  - *Restrict Dependencies*: 아키텍처 계층 규칙 준수 (상위 $\rightarrow$ 하위 단방향 참조).
  - *Abstract Common Services*: 로깅, 보안 등 공통 기능을 별도 서비스로 추상화.
- **변경용이성 — 바인딩 시점 지연 (Modifiability: Defer Binding Time)**:
  - *Runtime Configuration*: 설정 파일(Config)을 통한 런타임 파라미터 제어.
  - *Plugin / Dynamic Load*: 빌드 없이 런타임에 동적으로 모듈/플러그인 바인딩.
- **시험성 — 상태 제어 및 관찰 (Testability: Control & Observe)**:
  - *Specialized Interfaces*: 내부 상태를 직접 조회하고 테스트 입력을 주입하는 전용 인터페이스.
  - *Record / Playback*: 실제 운영 트래픽을 기록하여 테스트 환경에서 동일 재현.
  - *Abstract Data Sources*: 외부 시스템 및 DB를 Mock/Stub으로 교체 가능케 추상화.
  - *Sandbox*: 실제 환경 격리 가상 테스트 공간.
- **시험성 — 복잡도 제한 (Testability: Limit Complexity)**:
  - *Limit Structural Complexity*: 순환 참조 제거, 결합도 최소화.
  - *Limit Non-determinism*: 난수 시드 고정, 시간 모의(Mocking)를 통한 결정론적 테스트 보장.
- **분석성 (Analysability)**:
  - *Observability*: 분산 추적(Distributed Tracing), 구조화 로깅(Correlation ID), 헬스/메트릭 엔드포인트.
- **대표 메트릭 (ISO/IEC 25023 & DORA/정적분석 지표)**:
  - **Modularity & Modifiability**: 순환 복잡도(**Cyclomatic Complexity**), 모듈 간 결합도(**CBO / Fan-in·Fan-out**), 변경 실패율(**Change Failure Rate**), 변경 리드타임(**Lead Time for Changes**).
  - **Testability & Analysability**: 테스트 커버리지(**Line / Branch / Mutation Coverage**), 로그/트레이싱 커버리지, 정적분석 기술부채 비율(Technical Debt Ratio).

#### [QA 8] Flexibility (유연성, 구 Portability)
- **부특성**: Adaptability(적응성), **Scalability *(2023 신설: 확장성)***, Installability(설치성), Interchangeability *(구 Replaceability: 대체성)*
- **확장성 (Scalability — 2023 신설)**:
  - *Stateless & Scale-Out*: 무상태(Stateless) 서비스 설계 및 수평 확장, 데이터 샤딩/파티셔닝, 비동기 큐 기반 부하 분산.
- **적응성 및 설치성 (Adaptability & Installability)**:
  - *Externalized Config & IaC*: 환경별 설정 외부화(12-Factor Config), 컨테이너화(Docker/K8s) 및 인프라 추상화.
- **대체성 (Interchangeability / Replaceability)**:
  - *Port & Adapter (Hexagonal)*: 표준 프로토콜·인터페이스 준수로 모듈·벤더 무중단 교체 (※ `2.3절 Bridge 패턴`과 연계).
- **대표 메트릭 (ISO/IEC 25023 & 클라우드 네이티브 지표)**:
  - **Scalability**: 수평 확장 효율(**Scale-out Elasticity**, 부하 증가 대비 오토스케일링 소요 시간 및 선형 처리량 증가율).
  - **Installability & Adaptability**: 신규 환경 배포·설치 성공률 및 소요 시간, 환경 종속 하드코딩 비율(0건 지향).

#### [QA 9] Safety (안전성 — 2023 신규 주특성)
- **부특성**: Operational Constraints(운용 제약), Risk Identification(위험 식별), Fail-Safe(안전 상태 전환), Hazard Warning(위험 경고), Safe Integration(안전 통합)
- **안전 상태 전환 (Fail-Safe / Safe State)**: 치명적 결함이나 이상 감지 시 시스템을 안전한 기본 상태(정지, 차단, 수동 전환)로 즉시 전환.
- **운용 제약 (Operational Constraint & Guardrails)**: 물리적·논리적 한계치 초과를 사전에 차단하는 안전 인터락(Interlock) 및 서킷 브레이커.
- **위험 식별 및 경고 (Risk Identification & Hazard Warning)**: 이상 징후 조기 탐지, 실시간 경보(Alerting) 및 위험 수준 시각화.
- **안전 통합 (Safe Integration)**: 외부 시스템/하드웨어 연동 시 격리(Bulkhead) 및 타임아웃·폴백으로 연쇄 위험 전파 차단.
- **대표 메트릭 (ISO/IEC 25010:2023 & 안전성 지표)**:
  - **Fail-Safe & Operational Constraints**: 안전 상태 전환 성공률 및 전환 지연 시간, 가드레일/상한선(Max Retry·Rate Limit 등) 작동 준수율.
  - **Risk & Hazard**: 위험 오탐/미탐률(False Positive / Negative Rate), 치명적 사고·피해 발생 건수(Zero-Incident).

---

### 1.5 Architecture Evaluation & Quality Metrics (아키텍처 평가 프레임워크 및 핵심 메트릭)

아키텍처 전술(Tactics)이 *설계 수단*이라면, 아키텍처 평가와 메트릭은 **"이 아키텍처가 비즈니스 목표와 품질 속성을 실제로 만족하는가?"**를 검증하는 *판단 기준*입니다. 평가 체계는 **① 시나리오 기반 트레이드오프 분석**, **② 표준 품질 모델 기반 정량 메트릭**, **③ 구조·진화성 자동 검증(Fitness Functions)**의 3축으로 구성됩니다.

#### ① 시나리오 기반 아키텍처 평가 (ATAM & Quality Attribute Scenario)
- **Quality Attribute Scenario 6요소**: `Source` $\rightarrow$ `Stimulus(자극)` $\rightarrow$ `Artifact` $\rightarrow$ `Environment` $\rightarrow$ `Response` $\rightarrow$ **`Response Measure(정량 측정 기준)`** (예: *"피크 트래픽 시나리오에서 95% 요청이 200ms 이내 응답"*).
- **ATAM (Architecture Tradeoff Analysis Method) 핵심 산출물**:
  - **Sensitivity Point (민감점)**: 특정 품질 속성 값에 결정적 영향을 미치는 아키텍처 파라미터/결정 (예: 암호화 강도 $\rightarrow$ 보안성·지연시간).
  - **Trade-off Point (상충점)**: 한 품질 속성을 높이면 다른 품질 속성이 하락하는 지점 (예: 다계층 추상화 $\rightarrow$ 변경용이성$\uparrow$ vs 성능$\downarrow$).
  - **Risk / Non-Risk**: 품질 목표 달성을 위협하는 미해결 설계 결정 식별.

#### ② 아키텍처 구조·의존성 정량 메트릭 (Modularity & Coupling)
모듈 간 결합도와 응집도, 계층·경계 준수 여부를 코드/패키지 수준에서 정량화하여 아키텍처 침식(Architecture Erosion)을 조기에 탐지합니다.

| 메트릭 | 산식 / 정의 | 해석 및 아키텍처 건전성 기준 |
| :--- | :--- | :--- |
| **구심 결합도 ($C_a$)** | 해당 모듈에 의존하는 외부 모듈 수 (Fan-in) | 높을수록 변경 시 파급력이 큰 핵심/안정 모듈 |
| **원심 결합도 ($C_e$)** | 해당 모듈이 의존하는 외부 모듈 수 (Fan-out) | 높을수록 외부 변경에 취약 |
| **불안정성 ($I$)** | $I = \frac{C_e}{C_a + C_e}$ ($0 \le I \le 1$) | `0`에 가까울수록 안정(의존받기만 함), `1`에 가까울수록 불안정. **SDP(안정된 의존성 원칙)**: 의존 방향은 $I$가 큰 쪽 $\rightarrow$ 작은 쪽으로만 허용 |
| **추상성 ($A$)** | $A = \frac{\text{추상 클래스·인터페이스 수}}{\text{전체 클래스 수}}$ ($0 \le A \le 1$) | `0`은 완전 구체, `1`은 완전 추상. 핵심/안정 모듈일수록 $A$가 높아야 유연성 확보(SAP) |
| **주 계열 거리 ($D$)** | $D = \|A + I - 1\|$ ($0 \le D \le 1$) | `0`에 가까울수록 이상적 균형. $(0,0)$ 부근은 *고통의 구역(변경 불가)*, $(1,1)$ 부근은 *무용의 구역(사용 안 됨)* |
| **순환 의존성 (Cycles)** | 모듈/패키지 간 순환 참조 그래프 수 | **0건** 유지 (순환 발생 시 독립 배포·테스트·변경 불가) |
| **경계/계층 위반율** | `Layered` / `Bounded Context` 규칙 위반 참조 건수 | ArchUnit, DepCruise 등 정적 분석으로 **0건** 강제 |

#### ③ 진화적 아키텍처 검증 & 딜리버리 메트릭 (Fitness Functions, SRE & DORA)
- **Architecture Fitness Functions**: 아키텍처 불변량(의존성 방향, API 하위 호환성, p95 응답시간, 번들 크기, 보안 취약점 등)을 CI/CD 및 **Pre-PR Quality Gate**에서 자동 검증하는 실행 가능한 테스트.
- **DORA 4대 엔지니어링 메트릭** *(아키텍처의 변경용이성·신뢰성 간접 증명)*:
  - **Deployment Frequency** (배포 빈도) & **Lead Time for Changes** (변경 리드타임) $\rightarrow$ *Modifiability / Modularity*
  - **Change Failure Rate** (변경 실패율) & **Time to Restore Service (MTTR)** $\rightarrow$ *Reliability / Testability*
- **ISO/IEC 25019:2023 (Quality-in-Use) 관점 메트릭**:
  - **Beneficialness**: 사용자/리뷰어 과업 완수율, 검증 소요 시간 단축률
  - **Freedom from Risk**: 운영 장애·보안 사고·비즈니스 손실 발생률
  - **Acceptability**: 사용자 만족도(SUS/NPS) 및 도구 채택률

#### ④ ISO/IEC 25010:2023 · 25023 기반 9대 품질 속성 평가 매트릭스 (요약)
| 품질 특성 (2023) | 핵심 평가 질문 | 대표 정량 메트릭 (ISO/IEC 25023 & 실무) |
| :--- | :--- | :--- |
| **1. Functional Suitability (기능 적합성)** | 요구 기능/Goal을 빠짐없이 정확히 수행하는가? | 기능 완전성 비율, 계약 테스트 통과율, 기능 결함 밀도 |
| **2. Performance Efficiency (성능 효율성)** | 제한된 자원으로 목표 시간/처리량을 만족하는가? | p95/p99 Latency, Throughput(RPS), CPU/Mem 점유율, Cache Hit Ratio |
| **3. Compatibility (호환성)** | 타 시스템과 충돌 없이 공존·연동하는가? | 인터페이스 계약 통과율, 공존 시 성능 저하율(%) |
| **4. Interaction Capability (상호작용 능력)** | 사용자가 오류 없이 직관적·포용적으로 쓰는가? | Task Completion Rate, 오류율, WCAG 준수율, SUS |
| **5. Reliability (신뢰성)** | 장애 상황에서도 서비스를 지속·복구하는가? | Availability(%), MTBF, MTTR, RTO/RPO, Error Budget 소진율 |
| **6. IT Security (보안성)** | 공격에 저항하고 기밀·무결·추적성을 지키는가? | Critical/High 취약점 수(0건), 암호화 적용률, MTTD/패치 MTTR |
| **7. Maintainability (유지보수성)** | 변경 파급을 줄이고 분석·테스트가 쉬운가? | $I$/$D$ 지표, 순환 참조(0건), 순환 복잡도, Diff 테스트 커버리지, DORA |
| **8. Flexibility (유연성)** | 부하 증감과 환경·벤더 변화에 유연한가? | Scale-out 탄력성(확장 소요 시간), 환경 설정 외부화율 |
| **9. Safety (안전성)** | 한계 초과·위험 상황에서 안전 상태로 전환되는가? | Fail-Safe 전환 성공률·지연, 가드레일(상한/차단) 준수율, Zero-Incident |

---

## 2. [문서 2] AA-DP-5-PatternSummary.docx 요약

> **주제**: GoF 23 디자인 패턴을 "앞으로 일어날 시스템 변화에 어떻게 유연하게 대처할 것인가?"라는 **6대 변경 드라이버(Change Drivers)** 관점으로 체계화한 핵심 요약본

### 2.1 19.1 Designing for Change (변화에 적응하기 쉬운 디자인: 행위/상태 변화 캡슐화)
- **핵심 문제**: 비즈니스 동작 방식이나 정책이 자주 변경될 때, 이를 조건문(if-else)으로 클래스 내부에 하드코딩하면 클래스 전체가 비대해지고 코드 수정의 파급력이 커짐.
- **해결 패턴**:
  - **Strategy (전략 패턴)**: 자주 변할 수 있는 행위(예: 비행 동작 `fly behavior`, 결제 수단)를 별도의 인터페이스로 캡슐화하고 객체 합성을 통해 위임(Delegation). 알고리즘 변종이 나타나더라도 클라이언트 클래스에 미치는 영향 격리.
  - **State (상태 패턴)**: 객체의 내부 상태 변화에 따라 행동이 달라질 때, 상태 자체를 객체화하여 상태 전이 로직을 캡슐화.

### 2.2 19.2 특정 Class 명시해서 객체 생성 안하게 (Object Creation Decoupling)
- **핵심 문제**: 클라이언트 코드 내에서 `new ConcreteClass()`를 직접 호출하면 특정 구체 클래스에 강력하게 결합되어 구현체 교체나 확장이 불가능해짐.
- **해결 패턴**:
  - **Abstract Factory (추상 팩토리 패턴)**: 클라이언트가 `AbstractProductA`, `AbstractProductB`, `AbstractFactory` 인터페이스 수준에서만 프로그래밍하도록 하여, 구체적인 팩토리와 제품군 생성을 완벽히 은닉.
  - **Factory Method (팩토리 메서드 패턴)**: 상속 구조를 활용하여 객체 생성 인터페이스는 상위 프레임워크 클래스에 두고, 구체적인 생성 인스턴스는 하위 클래스가 오버라이딩하여 결정.
  - **Builder (빌더 패턴)**: 복잡한 복합 객체의 생성 알고리즘(파트 생성 및 조립)을 `Director`와 `Builder`로 분리.
  - **Prototype (프로토타입 패턴)**: 복잡한 생성 과정 대신 기존 원본 객체의 복제(Clone)를 통해 새 객체 생성.

### 2.3 19.3 Platform Dependency 없도록 (플랫폼/인프라 의존성 격리)
- **핵심 문제**: OS, UI 위젯, 특정 하드웨어 등 플랫폼 종속적인 코드가 비즈니스 로직과 결합되면 다른 플랫폼으로 이식할 때 시스템 전체를 다시 작성해야 함.
- **해결 패턴**:
  - **Bridge (가교 패턴)**: **기능의 추상화 계층(Abstraction Hierarchy)**과 **플랫폼별 구현 계층(Implementation Hierarchy)**을 두 개의 독립된 클래스 계층으로 분리하여, 서로 독립적으로 진화·확장할 수 있도록 브릿지(위임) 연결.

### 2.4 19.4 Algorithm Dependency 없도록 (알고리즘 변화 격리)
- **핵심 문제**: 전체 작업 흐름의 골격은 일정한데 특정 계산 알고리즘이나 세부 단계만 변경될 때 클라이언트가 영향을 받지 않아야 함.
- **해결 패턴**:
  - **Template Method (템플릿 메서드 패턴)**: 상위 클래스에서 알고리즘의 골격(전체 뼈대 흐름)을 정의하고, 변경이 필요한 특정 스텝만 하위 클래스가 구현(상속 기반).
  - **Strategy (전략 패턴)**: 알고리즘 전체를 독립된 클래스로 캡슐화하여 런타임에 동적으로 갈아 끼움(위임 기반).

### 2.5 19.5 Subclassing만으로 클래스 수 폭발 없도록 (상속의 한계 극복)
- **핵심 문제**: 다양한 부가 기능(스크롤바, 테두리, 암호화, 압축 등)의 조합을 서브클래싱(상속)으로만 구현하면 조합 수만큼 클래스가 기하급수적으로 폭발($2^N$)함.
- **해결 패턴**:
  - **Decorator (데코레이터 패턴)**: 기본 객체와 동일한 인터페이스를 유지하면서 객체를 감싸는(Wrapping) 방식으로 런타임에 유연하게 책임을 동적으로 덧붙임.
  - **Composite (복합체 패턴)**: 단일 객체(Leaf)와 복합 객체(Composite)를 동일한 인터페이스로 처리하여 트리 구조를 단순화.

### 2.6 19.6 기존 클래스 변경 없이 새로운 기능 추가 / 인터페이스 조정
- **핵심 문제**: 기존 레거시나 서드파티 라이브러리 소스코드를 직접 수정할 수 없거나 수정하고 싶지 않은 상황에서 인터페이스를 맞추거나 새 기능을 부여해야 함.
- **해결 패턴**:
  - **Adapter (적응자 패턴)**: 기존 클래스의 인터페이스를 클라이언트가 기대하는 규격으로 변환하여 호환되지 않는 인터페이스 간의 협업 지원.
  - **Facade (퍼사드 패턴)**: 복잡한 다수의 서브시스템 클래스들에 대해 단순하고 통합된 고수준 진입점(창구) 인터페이스 제공.
  - **Proxy (프록시 패턴)**: 대상 객체로의 접근을 제어하거나 지연 로딩(Lazy Initialization), 보안 검사, 로깅을 대행하는 대리자 객체 제공.
  - **Visitor (방문자 패턴)**: 클래스 구조를 변경하지 않고도 데이터 요소들에 적용할 새로운 연산(기능)을 외부 방문자 객체에 캡슐화.

---

## 3. [문서 3] E3_1_1 Architecture Style별 특징 정리.pptx 요약

> **파일 상태 및 내용 안내**: 해당 파일은 원본이 HTML 형식으로 저장되어 있으나, 강의 커리큘럼상 **Architecture Style별 카테고리와 특성을 1장으로 요약·대조하는 매트릭스 자료**입니다. 위 PDF 교재의 스타일 체계와 완벽히 대응됩니다.

### 3.1 Architecture Style 카테고리별 핵심 비교표
| 카테고리 | 대표 스타일 | 주요 구성 컴포넌트 | 주요 커넥터 (연결자) | 핵심 장점 | 핵심 단점 및 트레이드오프 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Data Flow** | **Pipe-and-Filter** | Filter (데이터 변환기) | Pipe (데이터 스트림) | 모듈 독립성, 재조합 용이, 병렬 처리 | 인터랙티브 UI 부적합, 직렬화 오버헤드 |
| **Data-Centered** | **Blackboard** | Blackboard, Knowledge Sources | 제어 통지, 공유 읽기/쓰기 | 복잡·비결정론적 문제 해결, 지식 확장성 | 칠판 스키마 변경 시 전체 파급, 동기화 병목 |
| | **Repository** | 중앙 DB, 접근 클라이언트 | SQL, Direct Access | 데이터 공유 효율성, 무결성 제어 | 중앙 저장소 단일 장애점(SPOF), 병목 |
| **Hierarchical** | **Layered** | Layers (계층별 모듈) | 계층 간 함수 호출 | 관심사 분리, 결합도 감소, 유지보수 | 다계층 통과 오버헤드로 인한 성능 저하 |
| | **Master-Slave** | Master, Slaves | 작업 분배 및 결과 취합 | 병렬 처리(성능), 결함 내성 | Master 단일 장애점, 통신 오버헤드 |
| **Distributed** | **Broker** | Client, Server, Broker, Proxy | RPC, 네트워크 메시징 | 분산 투명성, 컴포넌트 동적 교체 | 브로커 병목 및 경유 지연 시간 |
| | **Client-Server** | Client, Server | 네트워크 프로토콜 (HTTP 등) | 중앙 집중식 관리 및 보안 | 서버 부하 집중, 단일 장애점 |
| **Interaction** | **MVC** | Model, View, Controller | 이벤트 알림, 메서드 호출 | UI와 비즈니스 로직 분리, 다중 뷰 지원 | 단순 애플리케이션에는 과도한 복잡성 |
