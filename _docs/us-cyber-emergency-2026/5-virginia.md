---
title: "5탄. 버지니아 — 45일 비상사태와 1,200만 달러 (2026.12.31)"
version: v1.0
description: "버지니아는 다섯 번째로 비상사태를 선포하며 45일의 기간과 최대 1,200만 달러를 승인했습니다. 크리스마스 이브·당일 공격이 사회복지부(CommonHelp)와 야생동물부 외부 벤더를 겨냥했습니다."
date: 2026-12-31 18:00:00 +09:00
layout: page
toc: 5
categories: security
label: 미국 사이버 비상사태 시리즈
comments: true
rightpanel: true
badges:
- type: info
  tag: 사례분석
tags:
- 사이버비상사태
- 버지니아
- CommonHelp
- SNAP
- TANF
- 절차면제
histories:
- date: 2027-01-02 09:50:00 +09:00
  description: 최초 게시
---

2026년 12월 31일 목요일, 버지니아 주지사 애비게일 스팬버거(Abigail Spanberger)는 **Executive Order 27**로 비상사태를 선포했습니다. 45일간 유효하고, 최대 **1,200만 달러(약 160억 원)**의 긴급 예산과 주 방위군 현역 배치를 승인했습니다. 메릴랜드·미주리·캔자스·와이오밍에 이어 다섯 번째입니다. 이 글은 크리스마스 이브와 크리스마스 당일의 공격, 사회복지부(VDSS)와 야생동물부(DWR) 외부 벤더의 피해, 그리고 1월 1일 VDSS의 확인 내용까지 정리합니다.

<!--more-->

## 한눈에 보기

- **무엇을** — 12월 24~25일 사이 두 기관이 공격받았습니다. ① 사회복지부(VDSS)의 다수 시스템·애플리케이션(대표민원 포털 **CommonHelp**, **Virginia Case Management System**), ② 야생동물부(DWR)의 `Go Outdoors Virginia` 웹사이트를 호스팅하는 외부 벤더 **Brandt Information Services**.
- **무엇을 했나** — EO `27`(12월 31일 발효, 45일). 최대 **1,200만 달러**(군사부 200만 달러 포함) 승인, 부처·기관의 비상 계약 체결 규정 면제, 주 방위군의 **State Active Duty** 활성화, 모든 사고를 **Cyber Center**로 통합 보고. 45일간의 시한이 있는 선언입니다(수정·철회가 없으면 2027년 2월 중순까지).
- **피해 확인** — 2027년 1월 1일 VDSS: 공격이 **SNAP EBT 카드 정보와 일부 버지니아 주민의 개인정보에 접근**했다고 확인. 1월 TANF 급여는 하루 지연(1월 2일 지급 예정), SNAP 급여는 정상 지급. 대부분 시스템 복구, 일부는 단계적으로 복구 중.
- **숫자** — 주지사실은 12월 1일 이후 "전 세계 인시던트 대응 제공업체의 대응 콜이 **3,000% 증가**"했다고 인용했지만, **업체명과 산정 방법은 공개하지 않았습니다.**
- **아직 모르는 것** — 공격 주체, 자금 탈취 여부, 정확한 피해자 수, 복구 완료 시점.

## 시간선 — 12월 10일부터 1월 2일까지

| 날짜 | 내용 | 출처 |
| --- | --- | --- |
| 12-10 | 주지사, AI 규제 법안 패키지 발표(비상사태 시 연산력 제한·하루 최대 100만 달러 과징금 — 입법 필요). | Virginia Mercury |
| 12-15 | Commonwealth Readiness Complex 출범. 같은 날 공개된 기존 사고 2건: 실업보험 시스템 겨냥(침해 없음), 4개 기관·외부 벤더의 8개 시스템을 겨냥한 `.NET` 공격. | Virginia Mercury, EO `27` |
| 12-24~25 | VDSS·DWR 외부 벤더 공격(EO `27`에 기록). | EO `27` |
| 12-30 | 페어팩스 카운티, VDSS 사건 통지 수령. 일부 EBT 카드 PIN 차단·재설정 필요, TANF 1월 지급 하루 지연 안내. | Fairfax County |
| 12-31 | 스팬버거 주지사, EO `27` 서명. VDSS, 공격으로 CommonHelp·Virginia Case Management System 등 영향, SNAP EBT 카드 정보·일부 개인정보 접근 확인. TANF 1월 지급 하루 지연. | 주지사실, VDSS, WSET |
| 12-31 | WRIC: CommonHelp는 다시 접속 가능. TANF는 2027-01-02 지급 예정, SNAP은 정상 지급 예정. | WRIC |
| 01-01 | VDSS 안내 갱신(15:50): 대부분 시스템 복구·사용 가능, 일부는 단계적으로 복구. SNAP 참여자에게 이메일·우편으로 통지 시작. | VDSS |
| 01-02 | 이 글 게시. TANF 1월분 지급 예정일. | — |

## Executive Order 27 — 45일간 무엇을 허용했나

### 배경 논거

EO `27`은 서두에서 미국 전역의 상황을 적습니다. 실업수당, 사법 절차, 금융정보, 공공유틸리티, 응급의료, 법집행을 지지하는 정부 시스템이 모두 공격받았고, 다음과 같은 문장이 이어집니다.

> "이 공격들은 놀라운 속도로 증가했다. 실제로 **전 세계 인시던트 대응 제공업체들은 2026년 12월 1일 이후 인시던트 대응 콜이 3,000% 증가한 것을 목격했다.**"

그리고 버지니아에서 이미 있었던 일을 적습니다. 12월 15일 Commonwealth Readiness Complex를 세우고 주 방위군 사이버 팀을 동원한 것은 "실업 시스템에 대한 광범위한 공격과 4개 기관·외부 벤더의 8개 시스템을 겨냥한 `.NET` 공격" 때문이었습니다. 그 뒤에도 위협이 커져 이번에는 비상사태가 필요했다고 설명합니다.

> "현재 사이버보안 환경은 필수 정부 서비스의 연속성에 대한 가속화되고 시스템적인 위협을 보여 주며, 인공지능은 전통적인 사이버보안의 예상을 넘어 공격의 속도, 규모, 최적화를 실질적으로 높이고 있다."

### 12월 24~25일의 두 사건

| 기관 | 영향 | 대응 |
| --- | --- | --- |
| 버지니아 사회복지부(VDSS) | 다수 시스템·애플리케이션 영향. **CommonHelp**, **Virginia Case Management System** 포함 | 피해 범위가 밝혀지는 대로 영향을 받은 주민에게 연락해 지원 |
| 버지니아 야생동물부(DWR) | `Go Outdoors Virginia` 웹사이트를 호스팅하는 외부 벤더 **Brandt Information Services**가 공격받음 | 벤더가 세부 내용을 제공하는 대로 영향을 받은 주민에게 연락 |

### 명령 조항 다섯 가지

| # | 내용 |
| --- | --- |
| 1 | 주 기관은 버지니아 비상운영계획(COVEOP)을 시행한다. **주 기관과 관련된 모든 사이버 사건·위협(진행 중인 것 포함)은 Cyber Center에 보고**하고, Cyber Center가 적절한 대응을 결정한다. |
| 2 | Virginia Emergency Support Team의 활성화를 유지한다. 필요하면 EMAC(비상관리 원조 협정)를 발동한다. |
| 3 | 행정부 기관장은 내각 장관의 동의를 받아, 규정·절차·수수료와 무관하게 **사이버보안·인시던트 대응·방어 및 IT 계약**을 체결할 수 있다. 면제 내용은 기관 웹사이트에 게시한다. |
| 4 | 주·지방 정부 임무와 대응·복구 작업을 위해 **최대 12,000,000달러**의 sum sufficient 기금을 승인한다. 이 중 **2,000,000달러는 군사부(Department of Military Affairs)**에 배정한다. |
| 5 | **버지니아 주 방위군을 State Active Duty로 활성화**한다. |

효력은 2026년 12월 31일부터이며, 별도의 행정명령으로 수정·철회되지 않으면 **45일간**(2027년 2월 중순까지) 유효합니다.

### 주지사의 성명

> "버지니아 주민은 매일 정부 시스템에 의존해 필수 서비스, 공공 안전, 중요한 정보를 얻는다. 우리 연방(Commonwealth)을 향한 사이버 위협은 빈도와 정교함 모두에서 커지고 있으며, 우리는 긴급하게 대응하고 있다. 이 선언으로 버지니아는 자원을 신속히 배치하고, 정부 전 계층이 협력하며, **필수 서비스를 방해하려는 악의적 행위자와 AI 에이전트**에 맞서 방어를 강화할 수 있다."

### 이미 준비해 둔 것들

EO `27`과 주지사실 발표문은 이번 선언이 갑작스러운 것만은 아니라는 점을 보여 줍니다.

- **2026년 10월, Executive Directive 6**: 사이버 공격 예방·대응과 핵심 인프라 회복탄력성을 위한 연방 전체 계획 수립 지시.
- **올해 초, Executive Order 19**: **Commonwealth Readiness Complex** 창설의 근거. 이 허브는 12월 15일 문을 열었고, 정부·대학·민간의 전문성을 모으는 **Cyber Center**를 포함합니다.
- **12월 초**: 주 방위군 사이버 팀의 전문가 그룹을 지방 정부·핵심 인프라 지원을 위해 초기 동원.
- **12월 10일**: AI 규제 법안 패키지 — 비상사태 선포 시 위험한 AI 모델의 연산력을 제한하고, 위반 기업에 하루 최대 100만 달러의 과징금을 부과할 수 있는 권한. 아직 입법 전이며, 2027년 1월 의회가 개회하면 논의될 예정입니다.

## 사회복지부(VDSS) — 무엇이 확인됐나

### 1월 1일 VDSS 안내

VDSS의 사이버 사건 안내 페이지(1월 1일 15:50 갱신)는 이렇게 적고 있습니다.

> "버지니아 사회복지부(VDSS)는 다수의 VDSS 시스템과 애플리케이션에 영향을 준 사이버 공격에 대응하고 있다. 현재 **대부분의 VDSS 시스템이 복구되어 사용 가능**하다. 다만 일부 시스템은 안전하고 보안적인 상태를 확인한 뒤 단계적으로 복구하고 있다."

> "이 사건으로 **1월 TANF 급여 지급이 하루 지연**된다. 지급을 안전하게 복구하는 것이 최우선 과제다. 이 사이버 공격은 또한 **SNAP EBT 카드 정보와 일부 버지니아 주민의 개인정보에 접근**했다."

> "VDSS는 공격에서 어떤 기록이 접근됐을 수 있는지 확인하는 작업을 시작했고, 영향을 받은 SNAP 참여자에게 이메일과 우편으로 다음 조치를 안내하고 있다."

VDSS는 "EBT 카드 번호나 PIN을 요구하는 전화·문자·이메일에는 응하지 말라"고 강조하며, EBT 고객센터(1-866-281-2448, 24시간)와 공식 커넥트EBT 앱을 안내했습니다.

### 지역·카운티 안내에 나타난 구체적 조치

- **WRIC(12월 31일)**: TANF 급여(상대 유지비 포함)는 2027년 **1월 2일** 지급 예정. SNAP을 포함한 다른 급여는 지연이 예상되지 않음. CommonHelp는 보도 시점에 다시 접속 가능.
- **페어팩스 카운티(12월 30일 통지)**: 일부 EBT 카드의 **PIN이 차단**되어 재설정이 필요. TANF는 ACH·Way2Go 지급이 1월에 하루 지연.
- **오렌지 카운티(12월 31일)**: 영향을 받은 EBT 카드는 **PIN을 재설정하고 카드를 재발급**받아야 함. CommonHelp는 운영 중.
- **로어노크시(12월 31일)**: TANF가 하루 지연되며, 일부 SNAP EBT 카드가 영향을 받음.

즉 이번 공격은 **"포털이 멈췄다"를 넘어 "급여 카드 정보가 접근됐고, 그 카드의 PIN을 막고 재발급하는 조치"**까지 이어졌습니다. 침해의 확인과 예방 조치가 동시에 진행된 사례입니다.

## "3,000%" — 숫자를 읽는 법

버지니아 주지사실과 EO `27`은 "전 세계 인시던트 대응 제공업체들이 12월 1일 이후 대응 콜이 3,000% 증가했다"고 인용합니다. 이 숫자는 강력하지만, **산정 업체와 방법이 공개되지 않았습니다.**

- Virginia Mercury는 "스팬버거 행정부는 3,000% 증가를 인용했지만, **그 사건들 가운데 정부 기관이나 버지니아 소재 조직과 관련된 것이 얼마나 되는지는 밝히지 않았다**"고 짚었습니다.
- Axios는 같은 숫자를 "12월 1일 이후 전 세계 인시던트 대응 콜이 30배 넘게 증가"라고 표현하며, "정부 기관들이 급여·실업·복지 시스템을 온라인으로 유지하느라 분주하다"는 맥락에서 소개했습니다.

이 글은 "버지니아가 그렇게 인용했다"는 사실까지만 확인하고, 숫자의 정확성은 별도 검증이 필요하다고 표시합니다.

## 공격 주체와 AI 도구에 대해

- **공격 주체**: 주 정부는 누가 배후인지 공개하지 않았습니다. NBC·UPI·FOX5도 "당국은 침해 배후로 의심되는 세력을 밝히지 않았고, 자금이 탈취됐는지, 몇 명의 개인정보가 접근됐는지 확인하지 않았다"고 전했습니다.
- **AI 도구**: Axios는 "당국은 모든 침해가 단일 해킹 도구와 연결됐다고 밝히지 않았다"고 썼습니다. `Artex`(2026년 7월 공개돼 무기화된 테스트 도구)가 설명의 한 축으로 등장하지만, **버지니아 사건이 `Artex`와 연결됐다는 공식 확인은 없습니다.**
- **12월 15일의 `.NET` 공격**: EO `27`이 언급한 "4개 기관·외부 벤더의 8개 시스템을 겨냥한 .NET 공격"은 이번 12월 24~25일 사건과 별개로 12월 중순에 이미 주지사실이 공개한 사건입니다. 같은 계열 취약점(`CVE-2026-142748`, NemesIIS)이 미국과 유럽에서 동시에 악용되고 있었습니다.
- **실업보험 시스템**: EO `27`은 12월 15일 "실업 시스템에 대한 광범위한 공격"을 언급하고, Virginia Mercury는 12월 15일 "실업보험 시스템을 겨냥한 사건 1건은 **침해로 이어지지 않았다**"고 전했습니다.

## 확인된 것과 확인되지 않은 것

| 구분 | 내용 |
| --- | --- |
| **확인됨** | EO `27` 서명(12월 31일), 45일 기간, 최대 1,200만 달러(군사부 200만 달러 포함), 주 방위군 State Active Duty, 조달 규정 면제, Cyber Center 통합 보고. 12월 24~25일 VDSS(CommonHelp, Virginia Case Management System 등)와 DWR 외부 벤더 `Brandt Information Services` 영향. SNAP EBT 카드 정보·일부 개인정보 접근 확인(VDSS 1월 1일). 1월 TANF 하루 지연, SNAP 정상 지급 예정. CommonHelp 복구. 다섯 번째 비상사태 선포 주. |
| **보도됨** | 일부 EBT 카드 PIN 차단·재발급. 12월 15일 공개된 실업보험 시스템 겨냥 시도(침해 없음)와 8개 시스템 `.NET` 공격. |
| **확인되지 않음** | 공격 주체. 자금 탈취 여부. 정확한 피해자 수와 유출 항목. 복구 완료 시점. "3,000%"의 산정 업체·방법. 특정 AI 도구(`Artex` 등)와의 연결. |

## 실무 체크리스트 — 버지니아 사례에서

1. **급여 카드·계좌 정보가 새는 경우의 대응을 미리 정하라.** EBT 카드 정보가 접근됐을 때 PIN 차단·재설정·재발급, 사기 거래 모니터링, 수급자 통지까지 하나의 플레이북으로 묶어 둡니다.
2. **복지·급여 시스템의 의존 관계를 그려라.** CommonHelp, 사례관리 시스템, EBT 발급 시스템, 외부 벤더(`Brandt Information Services` 같은)가 어떻게 연결되는지 파악해 두면, 한 시스템의 장애가 어디까지 번지는지 즉시 알 수 있습니다.
3. **"45일" 같은 시한부 비상권한을 설계하라.** 기간, 예산 한도, 조달 면제, 게시 의무를 문서로 정해 두면 신속하게 꺼내고 투명하게 운영할 수 있습니다.
4. **사고 보고를 한 창구로 통합하라.** EO `27`은 모든 주 기관 사이버 사건을 Cyber Center로 보고하게 했습니다. 사고가 여러 기관에 걸칠 때 조율 비용을 크게 줄여 줍니다.
5. **국가 단위 지표를 인용할 때 방법을 확인하라.** "3,000% 증가" 같은 수치는 강력하지만 산정 주체가 없으면 정책·예산의 근거로 약해질 수 있습니다. 가능하면 원 데이터와 정의를 함께 인용합니다.
6. **AI 거버넌스 관점: 비상시 AI 모델 자체를 제한하는 법적 도구가 논의되고 있다.** 버지니아는 비상사태 시 위험한 AI 모델의 연산력을 제한하는 법안을 준비 중입니다. 조직의 AI 거버넌스에도 "비상 시 모델·에이전트를 중지·제한하는 킬스위치"를 정책으로 넣어 둘 필요가 있습니다.

## 원문·출처

- [Governor Spanberger Declares State of Emergency in Response to Escalating Cyber Threats Across Virginia](https://www.governor.virginia.gov/newsroom/news-releases/2026/december-releases/name-1131771-en.html) — Office of the Governor of Virginia, 2026-12-31
- [Executive Order 27 — Declaration of a State of Emergency Due to Escalating Cyber Threats (PDF)](https://www.governor.virginia.gov/media/governorvirginiagov/governor-of-virginia/pdf/eo/eo-27-declaration-of-a-state-of-emergency-due-to-escalating-cyber-threats.pdf) — Commonwealth of Virginia, 2026-12-31
- [VDSS Cybersecurity Incident](https://www.dss.virginia.gov/security/) — Virginia Department of Social Services, 2027-01-01 갱신
- [Virginia becomes 5th state to declare cyber emergency in AI hacking wave](https://www.axios.com/2026/12/31/ai-hacking-cyber-emergency-states-virginia) — Axios, 2026-12-31
- [Virginia declares state of emergency over escalating cyberattacks](https://www.fox5dc.com/news/virginia-declares-state-of-emergency-escalating-cyberattacks) — FOX 5 DC, 2026-12-31
- [Spanberger declares emergency after cyberattacks affect 2 state agencies over Christmas](https://virginiamercury.com/2026/12/31/spanberger-cites-cyberattacks-at-2-more-state-agencies-declares-emergency-over-escalating-digital-threats-in-virginia/) — Virginia Mercury, 2026-12-31
- [Virginia governor declares state of emergency after cyberattacks](https://www.upi.com/Top_News/US/2026/12/31/virginia-cyber-security-state-of-emergency/6691798743637/) — UPI, 2026-12-31
- [Virginia governor declares state of emergency over 'escalating cyber threats'](https://www.nbcnews.com/news/us-news/virginia-governor-declares-state-emergency-escalating-cyber-threats-rcna617261) — NBC News, 2026-12-31
- [Virginia declares state of emergency, deploys National Guard over cyberattacks](https://www.washingtonpost.com/dc-md-va/2026/12/31/virginia-declares-state-emergency-deploys-national-guard-over-cyberattacks/) — The Washington Post, 2026-12-31
- [VDSS says cyberattack hit multiple systems, TANF benefits delayed](https://wset.com/news/local/vdss-says-cyberattack-hit-multiple-state-systems-tanf-benefits-delayed) — WSET, 2026-12-31
- [Virginia DSS hit by cyberattack, some state aid will be delayed in January](https://www.wric.com/news/virginia-news/virginia-dss-cyberattack-some-state-aid-delays/) — WRIC, 2026-12-31
- [TANF benefits delayed following cyberattack on Virginia Department of Social Services](https://www.wsls.com/news/local/2026/12/31/tanf-benefits-delayed-following-cyberattack-on-virginia-department-of-social-services/) — WSLS, 2026-12-31
- [VDSS Incident Awareness](https://content.govdelivery.com/accounts/VAFAIRFAXCOUNTY/bulletins/438332a) — Fairfax County, 2026-12-31
- [Important Community Update from Orange County Department of Social Services](https://www.orangecountyva.gov/m/NewsFlash/Home/Detail/2170) — Orange County, VA, 2026-12-31
- [점점 커지는 AI해킹 위협…미국 5개주서 비상사태 선포](https://www.yna.co.kr/view/AKR20270102003100071) — 연합뉴스, 2027-01-02
- MBC 「AI해킹 위협에 버지니아주도 비상사태 선포…미국 주서 5번째」(장재용, 2027-01-02) — MBC, 2027-01-02 (검색 결과 인용, 개별 기사 URL은 확인하지 않았습니다)
