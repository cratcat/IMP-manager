---
title: "27년 반도체 IMP 공정 AXCELIS 설비 운영 방안"
doc_type: dashboard_source
version: 0.1
repo: https://github.com/cratcat/IMP-manager.git
process: IMP (Ion Implantation)
vendor: AXCELIS
equipment_models: [Purion H2, Purion M2, Opima XEx]
period: { review: 2026, plan: 2027 }
last_updated: YYYY-MM-DD
owner: TBD
status_values: [planned, in_progress, done, pending, blocked]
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

---

## 6. 대시보드 구성 가이드 (agent용)

| 영역 | 위젯 | 데이터 출처 |
|---|---|---|
| 상단 KPI 카드 | BM율, 가동률, 27년 항목 진행률, Pending 이슈 건수 | 2.1, 3, 4장 |
| 필터 | 모델(H2/M2/XEx), 상태, 담당자, 분기 | 각 표의 `모델`, `status`, `owner`, `due` |
| 좌측 차트 | 26년 진행 타임라인 | 2.2 |
| 우측 차트 | Pending 이슈 우선순위 분포 | 3 |
| 중단 | 27년 섹션별 진행률 바 | 4장 `status` 집계 |
| 중단 | 파트 등급별 충족률 | 4.1.6 |
| 하단 | 전체 항목 상세 테이블 (정렬/검색) | 4장 전체 |

---

## 7. 변경 이력

| 날짜 | 버전 | 변경 내용 | 작성자 |
|---|---|---|---|
| YYYY-MM-DD | 0.1 | 초안 작성 (구조 및 27년 계획 항목 입력) | TBD |
