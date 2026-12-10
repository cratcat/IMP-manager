---
title: "27년 반도체 IMP 공정 AXCELIS 설비 운영 방안"
doc_type: dashboard_source
version: 0.2
repo: https://github.com/cratcat/IMP-manager.git
process: IMP (Ion Implantation)
vendor: AXCELIS
equipment_models: [Purion H2, Purion M2, Opima XEx]
period: { review: 2026, plan: 2027 }
last_updated: YYYY-MM-DD
owner: TBD
status_values: [planned, in_progress, done, pending, blocked]
priority_values: [P1, P2, P3]   # P1=최우선, P2=중요, P3=선택
---

# 27년 반도체 IMP 공정 AXCELIS 설비 운영 방안

> **이 문서의 용도**: 사내 AI agent가 정보를 수집해 대시보드로 제공하기 위한 **원천 데이터(Source of Truth)** 문서입니다.
> `[TBD]` 로 표시된 칸은 아직 입력되지 않은 값입니다. 수치·일정·담당자를 임의로 추정하지 말고, 확인된 값만 채우세요.

---

## 0. AI agent 작성·갱신 가이드

| 항목 | 규칙 |
|---|---|
| 항목 ID | `27-<섹션번호>-<순번>` 형식으로 고정 (예: `27-1-01`). 수정 시에도 ID 유지 |
| 상태값 | `planned` / `in_progress` / `done` / `pending` / `blocked` 중 하나 |
| 날짜 | `YYYY-MM-DD` (월 단위만 알면 `YYYY-MM`) |
| 우선순위 | `P1`(최우선) / `P2`(중요) / `P3`(선택). 4.3 이후 추가 항목에 적용, 4.1~4.2 기존 항목은 `TBD`(사용자 확정 후 입력) |
| 선후관계 | 선행 항목이 있으면 `depends_on` 열에 항목 ID 기재 |
| 모델 구분 | `H2` / `M2` / `XEx` / `ALL` 중 하나 이상 |
| 미확인 값 | 빈칸 대신 `TBD` 기재, 추정 금지 |
| 출처 | 수집한 데이터는 `source` 열에 시스템명·문서명 기재 (예: EARS, GEMS, 사내 메일) |
| 갱신 시 | 상단 `last_updated` 와 해당 표의 `updated` 열을 함께 갱신 |

---

## 1. 대상 설비 모델

| 모델 | 약어 | 보유 대수 | 주요 운영 현황 | 비고 |
|---|---|---|---|---|
| Purion H2 | H2 | TBD | TBD | |
| Purion M2 | M2 | TBD | TBD | |
| Opima XEx | XEx | TBD | TBD | |

---

## 2. 26년도 진행 사항 (요약)

> 대시보드 위젯: 완료율 KPI 카드, 월별 진행 타임라인, 모델별 필터

### 2.1 핵심 지표 (KPI)

| 지표 | 단위 | 26년 실적 | 목표 | 모델 | source | updated |
|---|---|---|---|---|---|---|
| BM율 | % | TBD | TBD | ALL | TBD | |
| 설비 가동률 | % | TBD | TBD | ALL | TBD | |
| Particle 관련 이슈 건수 | 건 | TBD | TBD | ALL | TBD | |
| PM 준수율 | % | TBD | TBD | ALL | TBD | |

### 2.2 주요 진행 항목

| ID | 항목 | 모델 | 상태 | 시작 | 완료 | 결과 요약 | source | updated |
|---|---|---|---|---|---|---|---|---|
| 26-01 | TBD | TBD | TBD | | | | | |
| 26-02 | TBD | TBD | TBD | | | | | |
| 26-03 | TBD | TBD | TBD | | | | | |

---

## 3. 26년도 Pending 이슈

> 대시보드 위젯: 이슈 건수(우선순위별 도넛), 이슈 테이블(정렬/필터), 경과일 표시

| ID | 이슈 | 모델 | 우선순위(H/M/L) | 영향 | 원인/현황 | 담당 | 등록일 | 목표 해소일 | 27년 연계 항목 ID | 상태 |
|---|---|---|---|---|---|---|---|---|---|---|
| P26-01 | TBD | TBD | TBD | TBD | TBD | TBD | | | | pending |
| P26-02 | TBD | TBD | TBD | TBD | TBD | TBD | | | | pending |

---

## 4. 27년도 진행 필요 아이템 및 계획

> 대시보드 위젯: 섹션별 진행률 바, 분기별 간트/타임라인, 담당자·상태 필터
> 아래 공통 컬럼: `status` · `owner` · `due` · `kpi` (목표 지표) · `note`

### 4.1 설비 Full Condition 확보를 위한 필요 사항

#### 4.1.1 P조건 Particle 제어

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-1-01 | Axcelis Full Service 활용 | TBD | planned | TBD | TBD | TBD | |
| 27-1-02 | `[작성 필요]` 추가 Particle 제어 방안 | TBD | planned | TBD | TBD | TBD | 원문에서 비어 있던 항목 |

#### 4.1.2 LP1, 2, 3, 4 Full 사용을 위한 필요 사항

**ATM Robot / InVac Robot(IVR) Spare 확보**

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-2-01 | ATM Robot Spare 확보 | TBD | planned | TBD | TBD | Spare 보유 수량 TBD | |
| 27-2-02 | IVR(InVac Robot) 3.5 Upgrade | TBD | planned | TBD | TBD | TBD | |
| 27-2-03 | IVR 3.1 / 3.0 호환 적극 활용 | TBD | planned | TBD | TBD | TBD | 호환 가능 범위·모델별 적용 여부 확인 필요 |

#### 4.1.3 BM율 저감을 위한 필요 사항

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-3-01 | BM 파트 Spare 확보 | TBD | planned | TBD | TBD | BM율 TBD% → TBD% | |

#### 4.1.4 SW Control

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-4-01 | SVID (Status Variable ID) 관리 | TBD | planned | TBD | TBD | TBD | |
| 27-4-02 | ECID (Equipment Constant ID) 관리 | TBD | planned | TBD | TBD | TBD | |
| 27-4-03 | ECM (EQP Config Manager) 활용 | TBD | planned | TBD | TBD | TBD | |

#### 4.1.5 PM 고도화

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-5-01 | PM 협력사 SOP 제·개정 및 파트 지원 | TBD | planned | TBD | TBD | TBD | 원문 문장이 "…통한"에서 끝남 → 기대 효과 `[작성 필요]` |
| 27-5-02 | PM 파트 GEMS 편의성 확보를 통한 엔지니어 공수 절감 | TBD | planned | TBD | TBD | 공수 TBD h/PM → TBD h/PM | |

#### 4.1.6 파트 관리

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-6-01 | 파트 등급 분류 및 기준 관리 전략 표준화 | ALL | planned | TBD | TBD | 등급별 분류 완료율 TBD% | 아래 등급표 기준 |

**파트 등급 기준 (표준안)**

| 등급 | 정의 | 관리 전략 |
|---|---|---|
| S | 미보유 시 설비 가동 불가 | 전략 재고 확보 |
| A | 고장 시 Capa 손실이 큼 | Safety Stock 강화 |
| B | 대체품 또는 수리 가능 | 수리·대체 체계 |
| C | 범용품, 조달 용이 | 최소 재고 및 JIT |

**파트 등급별 현황 (대시보드: 등급별 재고/충족률 막대 차트)**

| 등급 | 대상 품목 수 | 보유 충족률(%) | 부족 품목 수 | source | updated |
|---|---|---|---|---|---|
| S | TBD | TBD | TBD | | |
| A | TBD | TBD | TBD | | |
| B | TBD | TBD | TBD | | |
| C | TBD | TBD | TBD | | |

### 4.2 AI 활용

#### 4.2.1 루틴 업무 자동화

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-7-01 | EARS 활용 | ALL | planned | TBD | TBD | 자동화 업무 수 TBD건 | |
| 27-7-02 | RPA 활용 | ALL | planned | TBD | TBD | 절감 공수 TBD h/월 | |
| 27-7-03 | AI agent 활용 장려 | ALL | planned | TBD | TBD | 활용 인원/건수 TBD | |

#### 4.2.2 설비 이력 관리

| ID | 세부 항목 | 모델 | status | owner | due | kpi | note |
|---|---|---|---|---|---|---|---|
| 27-8-01 | Shift Handover 데이터 정형화 | ALL | planned | TBD | TBD | 정형 입력률 TBD% | |
| 27-8-02 | PM 데이터 정형화 | ALL | planned | TBD | TBD | 정형 입력률 TBD% | |
| 27-8-03 | BM 데이터 정형화 | ALL | planned | TBD | TBD | 정형 입력률 TBD% | |

### 4.3 추가 항목 — P1 (중요도 순)

> 순서가 곧 중요도 순위입니다. 1번이 정해져야 나머지 항목의 `kpi` 열 목표값이 의미를 가집니다.

| 순위 | 항목 | 우선 이유 |
|---|---|---|
| 1 | KPI 기준선 및 정의 | 모든 목표·달성률 계산의 전제 |
| 2 | Ion Source / Beamline 소모품 수명 관리 | BM·PM 주기에 직접 영향 |
| 3 | 호기 간·모델 간 Matching | 3개 모델 병행 운영 시 Capa 병목 요인 |
| 4 | SW 버전·Config 형상 관리 | SVID/ECID/ECM(4.1.4)과 연계, 복구 속도 향상 |
| 5 | 파트 Lifecycle(EOL) 관리 | IVR 호환(4.1.2)과 연계, 단종 리스크 대응 |

#### 4.3.1 KPI 기준선 및 정의 (순위 1)

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-9-01 | BM율, 가동률(Uptime), MTBF/MTTR, PM 소요시간, 비계획 다운타임의 산식·집계 기준 확정 | ALL | P1 | planned | TBD | TBD | | 정의 문서 확정 | 2.1 KPI 표와 연동 |
| 27-9-02 | 26년 실적 기준선(Baseline) 산출 및 2.1 표 반영 | ALL | P1 | planned | TBD | TBD | 27-9-01 | 모델별 기준값 TBD | |
| 27-9-03 | 27년 목표값 설정 및 4장 각 항목 `kpi` 열 연결 | ALL | P1 | planned | TBD | TBD | 27-9-02 | | |

#### 4.3.2 Ion Source / Beamline 소모품 수명 관리 (순위 2)

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-10-01 | Source 계열 소모품(Arc chamber, Cathode 등, 대상 품목 확정 필요) 교체 이력·사용 시간 데이터 수집 | ALL | P1 | planned | TBD | TBD | 27-8-02, 27-8-03 | 수집 대상 품목 TBD개 | PM/BM 정형화 데이터 활용 |
| 27-10-02 | 수명 데이터 기반 PM 주기 최적화 | ALL | P1 | planned | TBD | TBD | 27-10-01 | PM 주기 TBD → TBD | |
| 27-10-03 | 사전(예방) 교체 기준 수립 | ALL | P1 | planned | TBD | TBD | 27-10-01 | 소모품 기인 BM 건수 TBD% 저감 | |

#### 4.3.3 호기 간·모델 간 Matching (순위 3)

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-11-01 | Matching 관리 항목·허용 범위 정의 (Dose, 균일도, Beam 조건 등) | ALL | P1 | planned | TBD | TBD | | 관리 항목 TBD개 | |
| 27-11-02 | 모델 간(H2/M2/XEx), 동일 모델 호기 간 Matching 현황 점검 | ALL | P1 | planned | TBD | TBD | 27-11-01 | 허용 범위 내 호기 비율 TBD% | |
| 27-11-03 | Matching 이탈 시 대응 기준 수립 | ALL | P1 | planned | TBD | TBD | 27-11-01 | | |

#### 4.3.4 SW 버전·Config 형상 관리 (순위 4)

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-12-01 | 호기별 SW/Firmware 버전 Baseline 수립 | ALL | P1 | planned | TBD | TBD | | 호기 대비 현황 파악률 TBD% | |
| 27-12-02 | Config 백업 체계 구축 | ALL | P1 | planned | TBD | TBD | 27-4-03 | 백업 주기·보관 위치 TBD | ECM 연계 |
| 27-12-03 | Config Drift(호기 간 설정 값 불일치) 점검 주기 수립 | ALL | P1 | planned | TBD | TBD | 27-12-01 | | |

#### 4.3.5 파트 Lifecycle(EOL/Obsolescence) 관리 (순위 5)

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-13-01 | 모델별 EOL/단종 위험 파트 리스트 작성 | ALL | P1 | planned | TBD | TBD | 27-6-01 | 리스트 대상 TBD개 | |
| 27-13-02 | IVR 3.0/3.1/3.5 호환 정보를 호환 DB로 확장 | ALL | P1 | planned | TBD | TBD | 27-2-03 | | |
| 27-13-03 | 단종 파트 대체·확보 판단 기준 수립 | ALL | P1 | planned | TBD | TBD | 27-13-01 | | |

### 4.4 추가 항목 — P2 (중요도 순, 27-18-04만 P1)

#### 4.4.1 AI 활용 확장 및 데이터 접근 (4.2 보완)

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-18-04 | AI agent 데이터 수집을 위한 사내 데이터 접근 권한·보안 기준 정리 | ALL | P1 | planned | TBD | TBD | | | agent 수집 방식의 전제 조건이라 P1 |
| 27-18-03 | 과거 BM/PM 조치 이력 검색 지식베이스 구축 | ALL | P2 | planned | TBD | TBD | 27-8-02, 27-8-03 | | 신규 엔지니어 교육 활용 |
| 27-18-01 | 알람·로그 기반 BM 원인 자동 분류 | ALL | P2 | planned | TBD | TBD | 27-8-03 | 분류 자동화율 TBD% | |
| 27-18-02 | 이상 징후 예측 (소모품·Particle 등) | ALL | P2 | planned | TBD | TBD | 27-10-01, 27-18-01 | | |

#### 4.4.2 Axcelis 협업 체계

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-14-01 | Full Service 활용 범위·내용 정리 | ALL | P2 | planned | TBD | TBD | 27-1-01 | | |
| 27-14-02 | 정기 리뷰 및 이슈 에스컬레이션 경로 수립 | ALL | P2 | planned | TBD | TBD | | | |
| 27-14-03 | Axcelis 기술 공지(개선 사항·패치) 추적 체계 | ALL | P2 | planned | TBD | TBD | 27-12-01 | | |

#### 4.4.3 리스크 및 예산

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-19-01 | 단일 장애점(없으면 설비가 서는 부품·SW) 리스트 작성 | ALL | P2 | planned | TBD | TBD | 27-6-01 | | S등급 파트와 연계 |
| 27-19-02 | 27년 항목별 필요 예산 산정 | ALL | P2 | planned | TBD | TBD | 27-9-03 | 총 예산 TBD | |

#### 4.4.4 수리품 관리

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-16-01 | B등급 부품 수리 소요기간(TAT) 현황 파악 | ALL | P2 | planned | TBD | TBD | 27-6-01 | 평균 TAT TBD일 | |
| 27-16-02 | 수리 업체 이원화 검토 | ALL | P2 | planned | TBD | TBD | 27-16-01 | | |
| 27-16-03 | 수리품 Pool 운영 기준 수립 | ALL | P2 | planned | TBD | TBD | 27-16-01 | | |

#### 4.4.5 인력·교육

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-15-01 | 엔지니어 Skill Matrix 작성 (다기능화) | ALL | P2 | planned | TBD | TBD | | | |
| 27-15-02 | 협력사 PM 인력 교육·인증 | ALL | P2 | planned | TBD | TBD | 27-5-01 | | |
| 27-15-03 | Opima XEx 교육 | XEx | P2 | planned | TBD | TBD | | | |
| 27-15-04 | 야간·Shift 대응 매뉴얼 정비 | ALL | P2 | planned | TBD | TBD | 27-8-01 | | |

#### 4.4.6 안전·환경

| ID | 세부 항목 | 모델 | priority | status | owner | due | depends_on | kpi | note |
|---|---|---|---|---|---|---|---|---|---|
| 27-17-01 | 고전압·독성 가스·인터락 점검 항목을 PM SOP에 반영 | ALL | P2 | planned | TBD | TBD | 27-5-01 | | |

---

## 5. 27년도 분기별 로드맵

> 대시보드 위젯: 분기별 간트 차트. 위 4장의 `due` 값이 채워지면 agent가 자동 배치합니다.

| 항목 ID | 1Q | 2Q | 3Q | 4Q |
|---|---|---|---|---|
| 27-1-01 ~ 27-1-02 | TBD | TBD | TBD | TBD |
| 27-2-01 ~ 27-2-03 | TBD | TBD | TBD | TBD |
| 27-3-01 | TBD | TBD | TBD | TBD |
| 27-4-01 ~ 27-4-03 | TBD | TBD | TBD | TBD |
| 27-5-01 ~ 27-5-02 | TBD | TBD | TBD | TBD |
| 27-6-01 | TBD | TBD | TBD | TBD |
| 27-7-01 ~ 27-7-03 | TBD | TBD | TBD | TBD |
| 27-8-01 ~ 27-8-03 | TBD | TBD | TBD | TBD |
| 27-9-01 ~ 27-9-03 | TBD | TBD | TBD | TBD |
| 27-10-01 ~ 27-10-03 | TBD | TBD | TBD | TBD |
| 27-11-01 ~ 27-11-03 | TBD | TBD | TBD | TBD |
| 27-12-01 ~ 27-12-03 | TBD | TBD | TBD | TBD |
| 27-13-01 ~ 27-13-03 | TBD | TBD | TBD | TBD |
| 27-14 ~ 27-19 (P2 항목) | TBD | TBD | TBD | TBD |

---

## 6. 대시보드 구성 가이드 (agent용)

| 영역 | 위젯 | 데이터 출처 |
|---|---|---|
| 상단 KPI 카드 | BM율, 가동률, 27년 항목 진행률, Pending 이슈 건수 | 2.1, 3, 4장 |
| 필터 | 모델(H2/M2/XEx), 상태, 우선순위, 담당자, 분기 | 각 표의 `모델`, `status`, `owner`, `due` |
| 좌측 차트 | 26년 진행 타임라인 | 2.2 |
| 우측 차트 | Pending 이슈 우선순위 분포 | 3 |
| 중단 | 27년 섹션별 진행률 바 | 4장 `status` 집계 |
| 중단 | 파트 등급별 충족률 | 4.1.6 |
| 중단 | 우선순위(P1/P2)별 진행률, 선후관계(`depends_on`) 기준 블로킹 항목 표시 | 4.3~4.4 `priority`, `depends_on` |
| 하단 | 전체 항목 상세 테이블 (정렬/검색) | 4장 전체 |

---

## 7. 변경 이력

| 날짜 | 버전 | 변경 내용 | 작성자 |
|---|---|---|---|
| YYYY-MM-DD | 0.1 | 초안 작성 (구조 및 27년 계획 항목 입력) | TBD |
| YYYY-MM-DD | 0.2 | 추가 항목 4.3(P1, 중요도 순 5건)·4.4(P2) 반영, `priority`·`depends_on` 열 도입 | TBD |
