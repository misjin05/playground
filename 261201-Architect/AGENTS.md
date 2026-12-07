# Workspace Rules (`261201-Architect`)

이 파일은 `261201-Architect` 워크스페이스에서 항상 적용되는 기본 규칙과 품질속성 작성 기준을 정의함.

---

## 1. 품질속성(Quality Attribute) 표준 기준

아키텍처 품질속성 도출, 아키텍처 드라이버 선정, 품질시나리오(QAS) 및 정량 메트릭 작성 시 아래 기준 문서를 우선 참조하고, **ISO/IEC 25010:2023 · 25023 기반 9대 품질 속성** 명칭과 평가 기준에 맞춤.

- **기준 문서**: `reference/전통적SW_ArchitectureStyle_DesignPattern_Tactic/Traditional_SW_Architecture_Style_Pattern_Tactic.md` (L247–L258)

### ISO/IEC 25010:2023 · 25023 기반 9대 품질 속성 평가 매트릭스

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

## 2. 도식 및 시각 자료 스타일

- 화려한 원색·다색 배색 지양.
- 보고서·Confluence 공유에 적합한 **무채색 슬레이트 + 단일 포인트(딥 네이비)** 톤으로 차분하고 일관되게 작성.
- 시스템 경계(예: 로컬 클라이언트 vs 외부 시스템)와 액터 역할을 명확히 구분.
