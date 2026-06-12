<div align="center">

# 🧭 Incentive Design Distilled

**"보상을 거는 것과, 그 보상이 정확히 무엇을 움직이는지(대개 의도와 다른 것) 역설계하는 것은 다르다"**

<br/>

> *"KPI를 설정하는 것과, 그 지표가 어떻게 게이밍될지 먼저 시뮬레이션하고 게이밍 내성이 있는 구조를 설계하는 것은 다르다"*

측정하는 순간 지표가 망가지는 이유(Goodhart의 법칙),
성과급이 리스크를 전가하는 주인-대리인의 수학,
측정 가능한 것에만 노력이 쏠리는 멀티태스킹의 구조(Holmström),
정직이 최선이 되게 규칙을 짜는 역게임이론(메커니즘 디자인),
그리고 벌금이 죄책감을 가격으로 바꿔버리는 구축 효과까지 —
**메커니즘과 깨지는 경계까지** 해부해 게이밍 내성을 설계하는 손을 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-Layer_3-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Docs](https://img.shields.io/badge/문서-35개-C9A227?style=flat-square)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Chapters](https://img.shields.io/badge/Chapters-7개-B8860B?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

KPI 가이드는 넘쳐납니다. 하지만 대부분은 **"지표를 설정"** 하는 데서 멈춥니다.
대시보드는 늘어나는데, 예상 못 한 부작용은 매번 사람 탓으로 돌아갑니다.

이 레포는 지표 설정이 아니라 **게이밍 경로**와 **내성 설계**를 보상 구조와 한 몸으로 다룹니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "좋은 KPI를 설정하라" | 지표 = 목표의 *대리물*, 압력은 대리물과 목표의 *틈으로 샌다* — 코브라 효과부터 분식회계까지 같은 구조를 추적하고, 게이밍의 양 = 압력 강도 × 괴리 크기임을 보인다 |
| "성과급으로 동기를 높여라" | 강한 성과급이 *항상 답이 아닌* 이유 — 인센티브 강도 vs 리스크 전가의 트레이드오프, 측정 나쁜 복잡 업무일수록 *약한 인센티브*가 정답인 역설(Holmström) |
| "벌금으로 지각을 줄여라" | 벌금이 *죄책감을 가격으로 바꾼* 어린이집 실험 — 금전 인센티브가 도덕적 동기를 *밀어내는* 구축 효과, 한 번 밀리면 복구가 어려운 비가역성 |
| "규칙을 정하면 사람이 따른다" | `game-theory`의 *역방향* — 원하는 균형에서 거꾸로 규칙을 설계, *정직이 최선의 전략*이 되게 만드는 유인 합치성(2위 가격 경매의 일반화) |
| "완벽한 지표를 찾아라" | 완벽한 지표는 *없다* — 목표는 무결점이 아니라 게이밍 내성: 짝지표(guardrail)·다면 측정·재량·로테이션을 결합해 *깨지는 방식을 관리*한다 |
| "측정해서 평가하라" | 측정 강박의 사례사(*The Tyranny of Metrics*)를 운영 원칙으로 — 보상-지표 분리(OKR의 본질)를 Goodhart 방어 장치로 재독해 |
| KPI 베스트 프랙티스 목록 | 깊게 다룬 35개 문서 + Goodhart/멀티태스킹/리워드 역선택 시뮬레이션 + **KPI 실패 데이터베이스** + **종합 워크스루**(실패한 KPI 1개를 진단→재설계→이행까지) |

> **이 레포의 존재 이유**: 게이밍은 사람의 악의가 아니라 *구조의 산출물*이다. 진단의 화살표는 항상 사람이 아니라 *보수 구조*로 향한다. 이 레포는 지표를 걸기 전에 *"내가 게이머라면"* 사고 실험을 절차로 내장한다.

> **함께 보면 좋은 레포**: [game-theory-distilled](https://github.com/phronesis-lab) — 메커니즘 디자인은 게임이론의 역방향이라, 병행하면 Chapter 4가 깊어집니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Lens](https://img.shields.io/badge/🧭_Ch1-인센티브라는_렌즈-D4AF37?style=for-the-badge)](./incentive-as-lens/01-behavior-as-structure.md)
[![Goodhart](https://img.shields.io/badge/🧭_Ch2-Goodhart의_법칙-C9A227?style=for-the-badge)](./goodharts-law/01-goodhart-mechanism.md)
[![Principal-Agent](https://img.shields.io/badge/🧭_Ch3-주인_대리인_문제-B8860B?style=for-the-badge)](./principal-agent/01-problem-formulation.md)
[![Mechanism](https://img.shields.io/badge/🧭_Ch4-메커니즘_디자인-CD853F?style=for-the-badge)](./mechanism-design/01-reverse-game-theory.md)
[![Org](https://img.shields.io/badge/🧭_Ch5-조직의_인센티브-DAA520?style=for-the-badge)](./organizational-incentives/01-compensation-axes.md)
[![Market](https://img.shields.io/badge/🧭_Ch6-제품_시장의_인센티브-BDB76B?style=for-the-badge)](./product-market-incentives/01-referral-rewards.md)
[![Practice](https://img.shields.io/badge/🧭_Ch7-실전-8B7500?style=for-the-badge)](./incentive-in-practice/01-incentive-audit.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧭 Chapter 1: 인센티브라는 렌즈

> **핵심 질문:** 사람을 비난하기 전에, 그 사람이 *무엇으로 보상받는지* 먼저 물었는가?

<details>
<summary><b>행동은 구조의 함수, 3종 인센티브, 구축 효과, 렌즈의 한계까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 행동은 구조의 함수](./incentive-as-lens/01-behavior-as-structure.md) | 사람을 심문하기 전에 *보수 구조*를 심문한다 — "누가 무엇으로 보상받나" 지도 그리기(`mm` 인센티브 렌즈의 회수) |
| [02. 인센티브의 3종](./incentive-as-lens/02-three-types.md) | 금전·사회적·도덕적 — 각각의 작동 영역과 강도, 그리고 *합산되지 않는* 이유 |
| [03. 구축 효과](./incentive-as-lens/03-crowding-out.md) | 벌금이 죄책감을 *가격*으로 바꾼다(어린이집 실험) — 금전 보상이 내적 동기를 밀어내는 조건과 비가역성 |
| [04. 렌즈의 한계](./incentive-as-lens/04-limits-of-the-lens.md) | "인센티브를 보여달라"(Munger)가 *과잉 적용*되는 곳 — 정체성·습관·역량이 지배하는 영역 |

</details>

<br/>

### 🧭 Chapter 2: Goodhart의 법칙

> **핵심 질문:** 이 지표에 보상을 걸면, 그 지표는 어떤 경로로 망가지는가?

<details>
<summary><b>법칙의 메커니즘, 게이밍 유형학, 코브라 효과, KPI 실패 해부, 분식회계까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 법칙의 메커니즘](./goodharts-law/01-goodhart-mechanism.md) | 지표 = 목표의 대리물, 압력 = 틈으로 새는 물 — *괴리의 유도*, 게이밍의 양 = 압력 × 괴리 |
| [02. 게이밍의 유형학](./goodharts-law/02-gaming-typology.md) | 노력 왜곡(쉬운 것만)·수치 조작·대상 선별(크리밍) — *유형별 식별 신호* |
| [03. 코브라 효과](./goodharts-law/03-cobra-effect.md) | 인도 코브라·소련 못 공장·하노이 쥐 — 보상이 *공급을 창조하는* 역설의 구조 |
| [04. KPI 실패의 해부](./goodharts-law/04-kpi-failure-anatomy.md) | 콜센터 통화시간·검거율·병원 대기시간·테스트 커버리지 — 4사례의 *공통 패턴* 추출 |
| [05. 분식회계 = KPI 게이밍](./goodharts-law/05-accounting-as-gaming.md) | 이익 지표 압력이 회계 선택을 비트는 경로(**`fs` 약속의 회수**) — WorldCom을 인센티브로 다시 읽기 |

</details>

<br/>

### 🧭 Chapter 3: 주인-대리인 문제

> **핵심 질문:** 일을 위임할 때, 정보 비대칭과 이해 불일치는 어디로 새는가?

<details>
<summary><b>문제 정식화, 성과급의 수학, 멀티태스킹, 주식·옵션, 모니터링 vs 신뢰까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 문제의 정식화](./principal-agent/01-problem-formulation.md) | 정보 비대칭 + 이해 불일치(`micro` 직결) — 모든 *위임 관계의 공통 구조* |
| [02. 성과급의 수학](./principal-agent/02-pay-for-performance-math.md) | 인센티브 강도 vs *리스크 전가*의 트레이드오프 — 강한 성과급이 항상 답이 아닌 유도 |
| [03. 멀티태스킹 문제](./principal-agent/03-multitasking.md) | 측정 가능한 일에만 노력이 쏠린다(Holmström) — 측정 불가 업무가 중요할수록 *약한 인센티브가 정답*인 역설 |
| [04. 주식·옵션 보상](./principal-agent/04-equity-compensation.md) | 정렬의 의도와 실제 — 단기주의·지표 조작 유인, 경영진 보상의 실증 |
| [05. 모니터링 vs 신뢰](./principal-agent/05-monitoring-vs-trust.md) | 감시 비용과 신뢰 훼손 비용의 비교 — *어디까지 재고 어디부터 믿나* |

</details>

<br/>

### 🧭 Chapter 4: 메커니즘 디자인

> **핵심 질문:** 원하는 균형에서 거꾸로, 정직이 최선이 되는 규칙을 어떻게 짜는가?

<details>
<summary><b>역게임이론, 유인 합치성, 자기 선택 메뉴, 진실을 캐는 장치, 설계의 한계까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 역게임이론](./mechanism-design/01-reverse-game-theory.md) | 원하는 균형에서 거꾸로 규칙을 설계 — 게임을 바꾸는 *5손잡이의 체계화*(`gt` 직결) |
| [02. 유인 합치성](./mechanism-design/02-incentive-compatibility.md) | 정직이 *최선의 전략*이 되게 — 2위 가격 경매의 일반화(`gt` Vickrey 회수) |
| [03. 자기 선택 메뉴](./mechanism-design/03-self-selection-menus.md) | `pricing` 티어·보험 디덕터블·난이도 선택 — 메뉴가 *정보를 캐는* 구조(**`pricing` 약속의 이론적 완결**) |
| [04. 진실을 캐는 장치](./mechanism-design/04-truth-revealing.md) | 솔로몬의 재판·분할-선택(cake cutting)·예측 시장 — *거짓이 손해가 되는* 설계들 |
| [05. 설계의 한계](./mechanism-design/05-design-limits.md) | 불가능성 정리의 직관 — 모든 좋은 성질을 동시에 가질 수 없다, *완벽한 메커니즘 환상*의 해체 |

</details>

<br/>

### 🧭 Chapter 5: 조직의 인센티브

> **핵심 질문:** 개인·팀, 절대·상대, 단기·장기 — 보상 축마다 어떤 부작용이 따라오는가?

<details>
<summary><b>보상 설계의 축, 토너먼트, OKR vs KPI, 영업 커미션, 개발 조직, 비금전까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 보상 설계의 축](./organizational-incentives/01-compensation-axes.md) | 개인 vs 팀, 절대 vs 상대, 단기 vs 장기 — 축마다의 *구조적 부작용 매트릭스* |
| [02. 토너먼트로서의 승진](./organizational-incentives/02-tournament-theory.md) | 토너먼트 이론 — 큰 상금의 동기 효과와 *사보타주·정치*의 부작용 |
| [03. OKR vs KPI](./organizational-incentives/03-okr-vs-kpi.md) | 측정 철학의 차이 — 도전 목표를 보상과 *분리*하는 것이 Goodhart 방어 장치인 구조 |
| [04. 영업 커미션 설계](./organizational-incentives/04-sales-commission.md) | 할인 권한·기간 절벽·샌드배깅의 메커니즘과 방어(**`pricing` 할인 통제 약속의 회수**) |
| [05. 개발 조직의 인센티브](./organizational-incentives/05-engineering-incentives.md) | 라인 수·커밋 수·속도 지표의 게이밍 — 장애 책임제가 *은폐를 낳는* 구조와 블레임리스의 설계 근거 |
| [06. 비금전 설계](./organizational-incentives/06-non-monetary.md) | 인정·자율·성장·지위 — *구축 효과를 피하면서* 동기를 만드는 구조 |

</details>

<br/>

### 🧭 Chapter 6: 제품·시장의 인센티브

> **핵심 질문:** 보상이 진성 사용자가 아니라 체리피커와 사기꾼을 부를 때, 어떻게 설계로 막는가?

<details>
<summary><b>추천·리워드, 리뷰·평판, 커뮤니티·오픈소스, 플랫폼 정렬, 다크 인센티브까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 추천·리워드 설계](./product-market-incentives/01-referral-rewards.md) | 체리피커와 사기 유인 — 양면 보상·지연 지급·행동 조건의 방어(**`funnel` 약속의 회수**) |
| [02. 리뷰·평판 시스템](./product-market-incentives/02-review-reputation.md) | 조작 유인(가짜 리뷰·보복 평점)과 설계 대응 — 검증 구매·분포 공개·시간 가중 |
| [03. 커뮤니티와 오픈소스](./product-market-incentives/03-community-opensource.md) | 금전 없는 기여의 인센티브(평판·학습·소속) — *돈을 넣으면 망가지는 곳*(구축의 실전) |
| [04. 플랫폼의 인센티브 정렬](./product-market-incentives/04-platform-alignment.md) | 수수료 구조가 공급자 행동을 정한다 — 정률 vs 정액 vs 광고의 행동 효과 |
| [05. 다크 인센티브 식별](./product-market-incentives/05-dark-incentives.md) | 중독 설계·추천 알고리즘의 체류 극대화 — 사용자와 플랫폼의 *유인 충돌 지도*(방어용) |

</details>

<br/>

### 🧭 Chapter 7: 실전

> **핵심 질문:** 실패한 KPI 하나를 진단하고, 게이밍 내성 구조로 재설계하고, 이행까지 끌고 갈 수 있는가?

<details>
<summary><b>인센티브 감사, 게이밍 내성 설계, 변경의 이행, 거짓말하는 법, 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 인센티브 감사](./incentive-in-practice/01-incentive-audit.md) | 조직·제품의 유인 지도 그리기 — 명시 보상·암묵 보상·처벌의 *3층 점검* |
| [02. 게이밍 내성 설계](./incentive-in-practice/02-gaming-resistant-design.md) | 짝지표(guardrail)·다면 측정·재량 결합·로테이션 — *깨짐을 관리하는* 설계 패턴 |
| [03. 변경의 이행](./incentive-in-practice/03-transition-design.md) | 인센티브를 바꿀 때의 과도기 게이밍·기득권 저항 — *이행 설계의 절차* |
| [04. 인센티브로 거짓말하는 법](./incentive-in-practice/04-lying-with-incentives.md) | 지표 체리피킹·목표 후행 설정·분모 조작 — *방어용*(`stat` 직결) |
| [05. 종합](./incentive-in-practice/05-synthesis.md) | 실패한 KPI 1개를 진단(게이밍 경로)→재설계(내성 구조)→이행까지 *풀 워크스루* |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "다음 KPI를 걸기 전에 게이밍부터 시뮬레이션"하고 싶은 창업가·팀장 (2주)</b></summary>

<br/>

**Week 1 — 왜 측정이 망가지는가**
```
Ch1-01  행동은 구조의 함수      (사람이 아니라 구조를 심문)
Ch1-03  구축 효과              (돈을 넣으면 안 되는 곳)
Ch2-01  법칙의 메커니즘         (지표-목표 괴리)
Ch2-02  게이밍의 유형학         (어디로 새는가)
```

**Week 2 — 내성 있게 다시 짜기**
```
Ch3-03  멀티태스킹 문제         (약한 인센티브가 정답인 역설)
Ch5-03  OKR vs KPI            (보상-지표 분리)
Ch7-02  게이밍 내성 설계        (짝지표·재량·로테이션)
Ch7-05  종합                  (실패 KPI 1개 재설계 워크스루)
```

</details>

<details>
<summary><b>🔵 인센티브 설계를 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 인센티브라는 렌즈
Week 2  Chapter 2 전체 — Goodhart의 법칙
Week 3  Chapter 3 전체 — 주인-대리인 문제
Week 4  Chapter 4 전체 — 메커니즘 디자인
Week 5  Chapter 5 전체 — 조직의 인센티브
Week 6  Chapter 6 전체 — 제품·시장의 인센티브
Week 7  Chapter 7 전체 — 실전
```

</details>

<details>
<summary><b>🔴 "내 영업 커미션·추천 리워드가 왜 망가지나"를 풀려는 실무자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (자기 조직·제품의 지표 3개를 옆에 두고 진행)

Step 1  Ch2-01  법칙의 메커니즘 — 압력 × 괴리 = 게이밍의 양
Step 2  Ch2-02  게이밍의 유형학 — 왜곡/조작/선별 라벨링
Step 3  Ch5-04  영업 커미션 설계 — 할인·절벽·샌드배깅의 방어
Step 4  Ch6-01  추천·리워드 설계 — 체리피커 역선택 막기
Step 5  Ch3-02  성과급의 수학 — 강도와 리스크 전가의 균형
Step 6  Ch7-01  인센티브 감사 — 3층 유인 지도 그리기
Step 7  Ch7-05  종합 — 진단→재설계→이행 풀 워크스루

각 문서의 "📜 사례"와 "🔨 반례" 섹션에서 인센티브가 성공/실패한 실제 기록을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *측정·보상 구조의 결정* |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 보수 구조의 유도 + *게이밍 경로의 사전 시뮬레이션* |
| 📜 **사례** | KPI 실패의 실증 기록 (출처 명시) |
| 🔨 **반례** | *인센티브가 답이 아닌 곳* — 역량·정체성·구축 영역 (이 레포의 심장) |
| 🧬 **횡단 연결** | 다른 레이어에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule (설계 체크리스트) |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포에서 **⚙️ 메커니즘**은 "내가 게이머라면" 사고 실험을 *절차로 내장*하고, **🔨 반례**는 인센티브 만능론의 경계(구축·정체성·역량)를 모든 처방에 병기합니다. **🧭 판단 규칙**은 새 KPI 제안에 ①괴리 ②예상 게이밍 3경로 ③짝지표 ④폐기 조건을 요구하는 *설계 체크리스트* 형태입니다.

### 🔨 KPI 실패 데이터베이스 (맛보기)

각 챕터에서 *인센티브가 실제로 역효과를 낸* 공개 사례를 가져옵니다. 지표·의도·게이밍 경로·결과·출처를 표준 양식으로 기록합니다.

| 챕터 | 인센티브가 깨진 실제 사례 |
|------|--------------------------|
| 1. 인센티브라는 렌즈 | 이스라엘 어린이집 벌금(구축 효과) · 헌혈 금전 보상의 역효과 |
| 2. Goodhart의 법칙 | 인도 코브라 · 하노이 쥐꼬리 · 소련 못 공장 · 영국 NHS 대기시간 목표 |
| 3. 주인-대리인 | 웰스파고 교차판매 할당량 · 2008 모기지 중개 수수료 · 엔론 스톡옵션 |
| 4. 메커니즘 디자인 | 1차 가격 경매의 은폐 유인 · 비클리 경매 담합 · 어설픈 보조금 설계 |
| 5. 조직의 인센티브 | 세일즈 분기말 샌드배깅 · 라인 수 평가의 코드 비대 · 스택 랭킹(MS) |
| 6. 제품·시장 | 추천 리워드 어뷰징 · 가짜 리뷰 시장 · 소셜 체류시간 다크패턴 |
| 7. 실전 | WorldCom 매출 인식 · 폭스바겐 디젤게이트 · 잘못 이행된 OKR 전환 |

---

## 🔬 검증 프로토콜

> 게이밍 시뮬레이션 + KPI 실패 사례 데이터베이스 + 자기 조직·제품 감사. 핵심은 **"보수 구조를 코드로 재현하고, 게이밍 경로를 사전에 시뮬레이션한다"** 입니다.
>
> 각 문서의 코드는 `pip install numpy scipy matplotlib` 환경에서 문서 위에서부터 순서대로 실행됩니다(뒤 블록은 앞 블록의 변수를 이어 씁니다).

```python
# 환경: Python 3 + 사례 수집 + 자기 프로젝트 적용

# 1) Goodhart 시뮬레이션  ── 이 레포의 척추
#    에이전트가 진짜 산출(관측 불가)과 지표(관측 가능)에 노력 배분
#    → 지표 보상 강도를 올릴수록 진짜 산출이 줄어드는 역전 구간 재현
#    → 지표-목표 상관이 높을 때 / 낮을 때의 차이 측정

# 2) 멀티태스킹 모형 (Holmström 재현)
#    측정 가능 업무 A + 측정 불가 업무 B(상호 보완)
#    → A에만 성과급: B 붕괴 → 총가치 하락의 조건 도출
#    → "측정 나쁜 복잡 업무엔 약한 인센티브"가 정답인 구간 확인

# 3) KPI 실패 데이터베이스 (이 레포의 자산)
#    공개 사례 15건+: 지표·의도·게이밍 경로·결과·출처 표준 양식 수집
#    → 게이밍 유형(왜곡/조작/선별) 라벨링 → 패턴 빈도표

# 4) 추천 리워드 역선택 시뮬레이션
#    진성 사용자 vs 체리피커 혼합 모집단에 보상 설계 3종
#    (즉시 현금 / 지연 지급 / 행동 조건부) → 획득 질의 차이 측정

# 5) 토너먼트 부작용 시뮬레이션
#    상대평가 보상 + 사보타주 옵션이 있는 에이전트
#    → 상금 격차가 커질수록 협력 붕괴가 시작되는 임계 탐색

# 6) 자기 감사 (살아있는 검증)
#    내 프로젝트/조직의 지표 3개: "내가 게이머라면" 공격 시나리오 작성
#    → 짝지표 설계 → 실제 운영 후 게이밍 발생 여부 추적
```

---

## 🧠 핵심 분석 대상

```
Goodhart의 괴리 (압력은 틈으로 샌다 ── 이 레포의 척추):
  진짜 목표(관측 불가)  ←─ 괴리 ─→  대리 지표(관측 가능)
   "고객 만족"                        "통화 시간 단축"
        │                                  │
        └── 보상 압력이 걸리면 ──→ 지표만 최적화 (전화 끊기)
  → 압력 강도 × 괴리 크기 = 게이밍의 양
  → 처방 1: 괴리를 줄인다 (더 나은 지표)
  → 처방 2: 압력을 줄인다 (보상-지표 분리, OKR의 본질)
  → 처방 3: 틈을 감시한다 (짝지표·재량)

성과급의 트레이드오프 (강할수록 좋지 않다):
  인센티브 강도 ↑ → 동기 ↑, 그러나
   ① 리스크 전가 ↑ (운에 좌우되는 보상 → 위험 프리미엄 요구)
   ② 측정 가능 업무로 왜곡 ↑ (멀티태스킹)
   ③ 게이밍 유인 ↑
  → 최적 강도 = 측정 정확도와 업무 단순성의 함수
  → 측정 나쁜 복잡 업무(개발·연구)일수록 약한 인센티브 + 좋은 채용이 정답

구축 효과 (3종 인센티브는 합산되지 않는다):
  어린이집 지각 벌금 도입 → 지각 증가 (벌금 = 죄책감의 가격표)
  벌금 철회 → 지각률 안 돌아옴 (도덕적 인센티브는 한 번 밀려나면 복구 난망)
  → 금전 보상이 사회적·도덕적 동기를 대체하지 보완하지 않는 경우가 있다
  → 자원봉사·기여·헌혈·오픈소스에 돈을 넣기 전에 멈춰라

게이밍 내성의 기본형 (완벽한 지표는 없다):
  주지표: 속도 (배포 빈도)
  짝지표: 품질 (장애율) ← 주지표 게이밍이 새어 나올 자리를 지킨다
  + 재량: 정성 평가 결합 (지표가 못 보는 것의 보험)
  + 로테이션: 지표의 수명 관리 (게이밍이 학습되기 전에 갱신)
  → 설계 질문: "이 지표를 망가뜨리는 가장 쉬운 방법은?"을 먼저 적는다

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 지표에 보상을 걸기 전에 게이밍 경로를 먼저 설계 문서에 적는다
  Boundary  : 단순·단기·측정 정확 업무(단순 영업·생산량)에선 강한
              단일 지표 성과급이 실제로 잘 작동한다 — 복잡 업무의 규칙을
              과잉 일반화하지 않는다
  Rule      : 새 KPI 제안서에는 ①목표와 지표의 괴리 ②예상 게이밍 3경로
              ③짝지표 ④폐기 조건을 필수 항목으로 요구한다. 넷 중 하나라도
              비어 있으면 보상 연동 없이 관찰 지표로만 시작한다
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  game-theory-distilled        → 메커니즘 디자인 = 역게임이론
  microeconomics-distilled     → 주인-대리인·도덕적 해이의 뿌리

🤝 시너지
  statistics-literacy-distilled → 지표의 분모·정의 (게이밍은 통계 조작과 한 끗)
  cognitive-bias-distilled      → 인센티브 설계는 환경 설계의 조직 버전

🧬 수렴 (이 레포는 그 원료의 본진)
  incentives-everywhere         → L5 — 인센티브 렌즈의 수렴점
  financial-statements-distilled → 분식 = KPI 게이밍의 회계 버전 (약속 회수)
  law-for-founders-distilled    → 계약 = 인센티브의 법적 고정
```

---

## 🙏 Reference

- Steven Kerr, *"On the Folly of Rewarding A, While Hoping for B"* (1975) — 고전 중의 고전
- Holmström & Milgrom, *"Multitask Principal-Agent Analyses"* (1991) — 멀티태스킹 원전
- *The Tyranny of Metrics* — Jerry Muller (측정 강박의 사례사)
- Gneezy & Rustichini, *"A Fine Is a Price"* (2000) — 구축 효과 원전
- *Measure What Matters* — John Doerr (OKR을 Goodhart 방어 장치로 비판적 재독해)
- Tim Roughgarden 강의 노트 — 메커니즘 디자인 직관

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧭 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"KPI를 거는 것과, 그 지표가 어떻게 게이밍될지 먼저 설계하는 것은 다르다"**

</div>
