---
title: "1탄. 메릴랜드 — 첫 비상사태와 BEACON 중단 (2026.12.11)"
version: v1.0
description: "2026년 12월 8일 실업보험 포털 BEACON이 멈추고, 사흘 뒤 메릴랜드는 미국에서 처음으로 주 차원의 사이버 비상사태를 선언했습니다. 행정명령 01.01.2026.23과 이어진 3주의 기록입니다."
date: 2026-12-11 18:00:00 +09:00
layout: page
toc: 1
categories: security
label: 미국 사이버 비상사태 시리즈
comments: true
rightpanel: true
badges:
- type: info
  tag: 사례분석
tags:
- 사이버비상사태
- 메릴랜드
- BEACON
- 실업보험
- 제3자리스크
histories:
- date: 2027-01-02 09:10:00 +09:00
  description: 최초 게시
---

2026년 12월 11일 금요일, 메릴랜드 주지사 웨스 무어(Wes Moore)는 주 비상사태를 선언했습니다. 그가 내건 이유는 "최근의 인공지능(AI) 기반 사이버보안 사건들의 물결"이었습니다. 직접적인 계기는 사흘 전 주정부 실업보험 포털 `BEACON`이 오프라인으로 내려간 일이었습니다. 이 글은 12월 4일 공격이 시작됐다고 보도된 시점부터 1월 2일까지, 메릴랜드에서 확인된 사실과 아직 확인되지 않은 것을 정리합니다.

<!--more-->

## 한눈에 보기

- **무엇이** — 메릴랜드 실업보험 포털 `BEACON`이 2026년 12월 8일(화) 오프라인으로 전환됐습니다. 벤더 `Sagitec Solutions`가 시스템에서 이상(anomalies)을 포착한 뒤였습니다.
- **언제** — 12월 11일(금) 웨스 무어 주지사가 **Executive Order 01.01.2026.23**으로 비상사태를 선언했습니다. 미국 주 차원의 첫 사이버 비상사태 선언으로 보도됐습니다.
- **무엇을 했나** — 비상관리국(MDEM)이 조정을 맡고 정보기술부(DoIT)가 기술 대응의 주관 기관이 됐습니다. 주 방위군이 State service로 소집됐고, 다른 주 기관들은 비상대비계획을 발동할 수 있게 됐습니다.
- **주민에게 미친 영향** — 직전 주 실업수당 수령자는 약 16,000명. 이 가운데 약 90%는 예정대로 지급됐고, 약 10%(약 1,600명)가 지연될 수 있었습니다.
- **한 달 뒤** — 12월 18일 기존 수급자의 주간 인증을 받는 대체 경로가 열렸고, 12월 30일까지 대체 절차로 9,000명 이상에게 약 700만 달러가 지급됐습니다. 그러나 **신규 실업 청구는 12월 30일 기준으로도 받지 못했고, `BEACON`의 완전 복구 일정은 공표되지 않았습니다.**

## 시간선: 12월 4일부터 1월 2일까지

| 날짜 | 내용 | 출처 |
| --- | --- | --- |
| 12-04 | 복수의 주 실업보험 시스템을 겨냥한 공격이 시작됐다고 AP에 익명으로 말한 주 관계자가 전했습니다. 최소 17개 주가 영향을 받았습니다. | WYPR·CBS·AP 인용 보도 |
| 12-08(화) | `BEACON` 오프라인. 벤더 `Sagitec Solutions`가 시스템 이상을 포착한 뒤 주가 시스템을 내렸습니다. | WYPR, 노동부 FAQ |
| 12-11(금) | 무어 주지사, 비상사태 선언(EO `01.01.2026.23`). 주 방위군 첫 인원이 금요일 도착, 사이버 전문가는 월요일 아침 추가 도착 예정. | 주지사실, CBS Baltimore |
| 12-11(금) | 주지사 기자회견: "최근 몇 달간 메릴랜드에서 보고된 사건이 60% 넘게 늘었고, 전국적으로는 6개월간 사이버 공격 비율이 두 배가 됐다." | WYPR |
| 12-12(토) | 별도의 건강보험 마켓플레이스 보안 사건이 보도됨(메릴랜드 실업보험과 별개). | TIME |
| 12-16(수) | 주 공공사업위원회(Board of Public Works), 노동부 실업보험 부서에 27개 직위(약 280만 달러, 연방 기금) 승인. | Baltimore Sun·GovTech |
| 12-18(금) | 기존 승인 수급자를 위한 주간 인증 접수 개시(웹 `unemployment.maryland.gov`, 전화, 대면). 신규 청구는 불가. | 노동부·GovTech |
| 12-23(수)경 | 대체 절차로 7,000명 이상에게 지급(Baltimore Sun). | Baltimore Sun |
| 12-24(목) | 12월 5일·12일·19일 주 종료분 인증 접수. 연말 연휴 동안 전화·대면 지원 중단 안내. | Baltimore Sun |
| 12-26(토) | 노동부 FAQ 갱신: `BEACON` 여전히 오프라인, 복구 일정 없음. 12월 26일 주 종료분까지 인증 접수. | 노동부 FAQ |
| 12-30(수) | `BEACON` 4주째 오프라인. 신규 청구 불가. 대체 절차 누적 9,000명 이상·약 700만 달러 지급. | CBS Baltimore |
| 01-02(토) | 완전 복구 일정 미공표. 이 글 게시. | — |

## 12월 8일 — BEACON이 멈춘 날

`BEACON`은 메릴랜드 노동부가 실업보험 청구 접수, 주간 인증(계속 수급 자격 확인), 지급을 처리하는 핵심 포털입니다. 12월 11일 주지사실 발표문은 "메릴랜드 실업보험 시스템에 영향을 준 AI 기반 사이버보안 사건에 대응해, 메릴랜드 주민의 데이터와 시스템을 보호하기 위해 `BEACON`이 일시적으로 오프라인 상태"라고 적었습니다.

중요한 점은 **누가 먼저 멈췄는가**입니다. 주 정부가 침해를 확인하고 내린 것이 아니라, 시스템을 운영하는 벤더 `Sagitec Solutions`가 시스템에서 이상 징후를 포착했고, 그 뒤 주가 시스템을 오프라인으로 전환했습니다(WYPR). 정부가 직접 개발·운영하지 않는 시스템에서, 탐지의 첫 신호가 벤더에게서 왔다는 사실은 이 사건 전체를 관통하는 구조입니다.

12월 11일 기자회견에서 노동부 장관 포샤 우(Portia Wu)는 공격의 성격, 영향을 받은 사람의 수, 개인정보가 유출됐는지 여부가 모두 조사 중이라고 말했습니다. 주지사실 발표문도 "아직 복구 예상 시점은 없다"고 밝혔습니다.

## 12월 11일 — 비상사태 선언, 행정명령 01.01.2026.23

### 행정명령이 한 일

메릴랜드 공보에 실린 행정명령 `01.01.2026.23`은 세 가지를 핵심으로 합니다.

1. **조정과 기술 주관을 지정했습니다.** 메릴랜드 비상관리국(MDEM)이 현재와 향후 위협에 대한 주 정부 대응을 조정하고, 정보기술부(DoIT)가 기술 대응의 주관 기관이 됩니다.
2. **다른 기관의 비상계획 발동을 허용했습니다.** 모든 관계 기관이 비상대비계획을 발동하고 가용한 자원을 동원·배치·조정할 수 있습니다.
3. **주 방위군을 소집했습니다.** 메릴랜드 방위군을 State service로 불러 사이버보안 지원을 위한 인력·장비·시설·자원을 State Active Duty로 배치할 수 있게 했습니다.

행정명령 전문은 배경도 적고 있습니다. "최근 며칠·몇 주 사이 메릴랜드주는 다른 주 정부와 세계의 수많은 공공·민간 조직과 함께 AI가 주도하는 사이버보안 사건의 압도적인 물결에 직면했다." 그리고 이 문장이 특히 눈에 띕니다.

> "최근 전국적인 AI 기반 사이버보안 사건의 광범위한 확산은 사이버보안 벤더들에게 엄청난 부담과 업무 적체(backlog)를 만들었고, 그 결과 주는 현재와 향후 위협에 맞서 싸우기 위해 필요한 규모로 계약업체의 서비스를 배치할 수 없게 됐다."

즉 메릴랜드는 "우리만의 문제가 아니라 조사·대응 인력 시장 전체가 막혀 있다"는 점을 비상사태의 근거로 명시했습니다. 같은 발표문에서도 "벤더 적체가 필요한 규모의 제3자 기술 지원을 받지 못하게 막고 있다"고 다시 강조합니다.

### 주지사의 발언

무어 주지사는 발표문에서 이렇게 말했습니다.

> "전국의 주들이 메릴랜드처럼 조직적인 AI 기반 사이버보안 사건에 직면한 가운데, 우리는 단호한 전 정부 차원의 조치를 취하고 있다. 이 행정명령은 규정을 빠르게 조정하고, 주 자원을 동원하고, 기관 비상대비계획을 발동할 권한을 준다."

기자회견에서는 더 직접적인 표현이 나왔습니다(WYPR, CBS Baltimore).

> "이 사건들은 이제 일상이 되고 있다. 최근 몇 달간 메릴랜드에서 보고된 사건이 60% 넘게 늘었고, 실상 우리만 그런 것이 아니다. 전국적으로 사이버 공격 비율은 지난 6개월간 두 배가 됐다."

> "우리는 의회와 백악관에 이것을 진지하게 다뤄달라고 요구한다. 메릴랜드 안에서 비상사태를 동원해야 하는 지금, 워싱턴 D.C.도 이 싸움에 뛰어들어야 한다."

> "어제의 플레이북으로 내일의 위협과 싸울 수는 없다. 연방 규제, 더 빠르고 과감한 행동, 공공과 민간의 협력이 필요하다."

> "모든 메릴랜드 주민은 받을 자격이 있는 돈을 한 푼도 빠짐없이 받을 것이다. 다만 솔직히 말해야 한다. 이 순간, 이 사건은 더 이상 예외(anomaly)가 아니다."

주 방위군에 대해서는 제인 버크헤드(Janeen Birckhead) 소장이 "메릴랜드 방위군 사이버 전사들이 전 주 차원의 다부처 대응에 전문성과 경험을 보태고 있다"고 말했습니다. 정보기술부 장관 케이티 새비지(Katie Savage)는 "주 방위군과의 협력이 메릴랜드를 보호하고 봉사할 역량을 결정적으로 넓혀 준다"고 했습니다.

### 비상사태가 다루지 않은 것

행정명령은 **개인정보 유출 여부나 피해 규모를 확인하지 않았습니다.** 12월 11일 시점에 노동부 장관은 "공격의 성격, 몇 명이 영향을 받았는지, 개인 데이터가 침해됐는지 모두 조사 중"이라고 말했습니다. 이후 공개된 노동부 FAQ에도 개인정보 유출에 관한 결론은 나오지 않았습니다.

## "90%는 제때" — 숫자가 말하는 것

12월 11일 주지사실 발표와 기자회견에서 나온 숫자는 다음과 같습니다.

| 항목 | 수치 |
| --- | --- |
| 직전 주 실업수당 수령자 | 약 16,000명 |
| 폐쇄 전에 주간 인증을 마친 비율 | 약 90% |
| 예정대로 지급된 인원 | 약 14,400명 |
| 지연될 수 있는 인원 | 약 10%, 약 1,600명 |

노동부 장관은 "약 16,000명의 청구자가 요구 자료를 제출했고, 90%가 이번 주 수당을 받게 된다"고 설명했습니다. 나머지 10%를 위해서는 별도의 검증 절차를 준비했습니다. 주지사는 "모든 메릴랜드 주민은 받을 돈을 모두 받게 될 것"이라고 했지만, 실제로 이 약속을 지키는 데는 몇 주가 걸렸습니다.

신규 청구자는 상황이 더 나빴습니다. **실업 상태가 되어 처음으로 청구하려는 사람은 12월 8일부터 12월 30일까지 온라인으로 신청할 수 없었습니다.** 노동부는 "신규 청구를 위한 대체 절차는 사기 방지 조치와 주·연방 요건 때문에 기술적으로 더 복잡하다"고 설명했습니다.

## 복구: 12월 18일 대체 경로, 그리고 남은 3주

12월 18일, 주지사와 노동부는 기존에 승인을 받은 수급자가 주간 인증을 제출할 세 가지 경로를 열었습니다.

- **온라인** — `unemployment.maryland.gov` (평일 07:00~19:00)
- **전화** — 667-207-6520 (평일 08:00~16:00, 연말 일부 기간 연장)
- **대면** — 볼티모어 100 S. Charles St.(08:30~15:30), 라르고·이스트포인트·휘턴의 American Job Centers

처음에는 12월 19일 주 종료분만 접수했다가, 12월 24일에는 12월 5일·12일·19일 주 종료분까지, 12월 26일 FAQ에서는 12월 26일 주 종료분까지 범위를 넓혔습니다. 대면·전화 지원은 12월 24~25일과 1월 1일에 중단됐고, 온라인 폼도 12월 25일에는 열리지 않았습니다.

지급 규모는 이렇게 늘었습니다.

| 날짜 | 대체 절차 지급 |
| --- | --- |
| 12월 23일 무렵 | 7,000명 이상 |
| 12월 30일 | 9,000명 이상, 약 700만 달러 |

그러나 12월 30일 CBS Baltimore 보도 시점에도 노동부 대변인 그랜트 드뷔스트(Grant DeVuyst)는 "`BEACON`의 완전한 대민 접근을 복구할 일정은 아직 없다. 시스템이 안전하고 신뢰할 수 있는 상태가 된 뒤에야 다시 올리겠다"고 말했습니다. 요약하면 **3주가 지나도 핵심 시스템은 돌아오지 않았고, 신규 청구는 문이 닫혀 있었습니다.**

## 이 사건을 어떻게 볼 것인가

### 1) "AI 기반"이라는 표현의 무게

메릴랜드 주지사는 사건을 "AI-driven"이라고 규정했습니다. 그러나 12월 12일 보도들은 메릴랜드와 미 노동부 모두 AI 관여를 뒷받침하는 기술적 증거를 공개하지 않았다고 지적했습니다. 지역 언론과 전문가들은 "의심되는(suspected)" AI 공격이라는 표현을 쓰면서도, AI가 어떤 단계에서 어떤 도구로 쓰였는지는 알려지지 않았다고 전했습니다. 이 글은 "메릴랜드가 AI 기반 사건이라고 규정했다"는 사실까지만 확인합니다.

메릴랜드 대학교 볼티모어 캠퍼스(UMBC) 사이버보안센터의 릭 포르노(Rick Forno) 박사는 CBS Baltimore에 "이 공격들은 생존자와 사망자 모두의 개인정보를 수집하려는 것으로 보인다"며 "그 정보로 부정 실업 청구를 하려는 것"이라고 해석했습니다. 같은 보도에서 AP에 익명으로 말한 관계자는 사망자 명의 청구가 급증했고 청구자의 이메일·은행 정보 변경이 비정상적으로 많았다고 전했습니다.

### 2) 공격이 시작된 시점

WYPR은 "의심되는 AI 기반 공격은 지난 금요일(12월 4일) 시작돼 최소 17개 주에 정도를 달리해 영향을 미쳤다"고 보도했습니다. CBS Baltimore도 "AI 기반 사이버 공격이 지난 한 주 동안 최소 17개 주의 실업 시스템을 겨냥해 다른 주들도 온라인 포털을 임시로 닫았다"고 전했습니다. 이후 집계는 30개 주 이상(캔자스 행정명령, 12월 21일), "거의 40개 주"(월스트리트저널)로 늘어납니다. 숫자가 커지는 것은 집계 시점과 기준이 다르기 때문으로, "정확히 몇 개 주"를 단일 숫자로 말하기는 어렵습니다.

### 3) 비상사태 이전부터 있던 구조적 문제

메릴랜드는 이번 사건 이전부터 실업수당 적시 지급에 어려움을 겪고 있었습니다. Baltimore Sun이 연방 데이터를 인용해 보도한 내용에 따르면, 11월 초기 실업수당의 약 4분의 1이 연방 정부의 21일 기준을 넘겨 지급됐고, 메릴랜드는 2020년 4월 이후 한 달도 이 기준을 충족하지 못했습니다. 12월 16일에는 주 공공사업위원회가 실업보험 부서에 27개 직위를 승인했습니다. 사건 자체는 사이버 공격이지만, 대응 속도를 늦춘 배경에는 인력과 처리 용량의 문제가 함께 있었습니다.

지역 매체 Fox45는 12월 24일 보도에서 2022년 감사가 해당 기관의 사이버보안 문제 4건과 잠재적 중복 지급 4,330만 달러를 지적했고, 2026년 감사에서는 8억 700만 달러의 과지급과 4억 9,300만 달러의 잠재 부정 수급이 확인됐다고 전했습니다. 이는 감사·지역 언론의 지적이며, 이번 침해의 원인을 법적으로 확정한 것은 아닙니다.

## 확인된 것과 확인되지 않은 것

| 구분 | 내용 |
| --- | --- |
| **확인됨** | `BEACON` 12월 8일 오프라인 전환(벤더 `Sagitec Solutions`의 이상 포착 후). 12월 11일 비상사태 선언과 EO `01.01.2026.23`의 내용. 비상관리국·정보기술부 역할, 주 방위군 소집. 직전 주 수령자 약 16,000명 중 약 90% 정상 지급. 12월 18일 대체 인증 경로 개시. 12월 30일까지 9,000명 이상·약 700만 달러 지급. 12월 30일 기준 신규 청구 불가·복구 일정 미공표. |
| **보도됨** | 공격 시작 12월 4일, 최소 17개 주 피해(AP 관계자 인용). 메릴랜드 보고 사건 60% 이상 증가, 전국 공격 비율 6개월간 두 배(주지사 발언). 벤더 업무 적체. |
| **확인되지 않음** | 개인정보 유출 여부와 규모. 공격 주체. AI 관여의 기술적 근거와 사용된 도구. `BEACON` 완전 복구 시점. |

## 실무 체크리스트 — 메릴랜드 사례에서

1. **벤더의 사고 대응 용량을 계약에 넣었는가.** 행정명령이 직접 언급한 "벤더 적체"는 계약 조항의 문제입니다. 사고 시 몇 시간 안에 조사 인력이 투입되는지, 동시 다발 사고 때 우선순위는 어떻게 정하는지, 대체 인력·대체 벤더는 있는지 계약서에 적어 두세요.
2. **대체 채널이 '읽기'가 아니라 '지급'까지 가능한가.** 메릴랜드는 기존 수급자의 주간 인증은 10일 만에 대체 경로로 받았지만, 신규 청구는 사기 방지 요건 때문에 수 주간 막혔습니다. 대체 절차를 설계할 때 신규 신청·자격 심사·지급까지 포함해 미리 모의훈련을 해 두어야 합니다.
3. **탐지 신호가 벤더에서 오는 구조라면, 그 신호를 받을 창구와 권한이 있는가.** 벤더가 이상을 포착했을 때 주 정부가 즉시 시스템을 내릴 수 있는 권한과 연락 체계를 문서화합니다.
4. **핵심 시스템의 복구 목표 시간(RTO)을 공개·검증하라.** 메릴랜드의 `BEACON`은 3주 넘게 오프라인이었습니다. "24시간 내 복구" 같은 목표를 세웠다면 백업·재구축·자격증명 재설정까지 포함해 실제로 해 보세요.
5. **비상사태를 꺼내기 전에 할 수 있는 것을 정리해 두라.** 조정 기관, 기술 주관, 조달 면제, 예산 한도, 방위군·외부 지원 요청 절차를 사전에 매뉴얼로 만들어 두면 선언 이후의 며칠을 아낄 수 있습니다.
6. **상태 페이지와 공개 FAQ를 운영하라.** 메릴랜드 노동부는 FAQ를 계속 갱신하며 "무엇이 되고 무엇이 안 되는지"를 공개했습니다. 사고 중 신뢰는 속도보다 정확한 공개에서 나옵니다.

## 원문·출처

- [Governor Moore Declares State of Emergency to Protect Marylanders Against Recent AI-Driven Cyber Incidents](https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc) — Office of Governor Wes Moore, 2026-12-11
- [Executive Order 01.01.2026.23 — Declaration of a State of Emergency (전문)](https://governor.maryland.gov/media/1165) — State of Maryland, 2026-12-11
- [Maryland Gov. Wes Moore declares state of emergency amid nationwide cyberattacks](https://www.wypr.org/wypr-news/2026-12-11/maryland-gov-wes-moore-declares-state-of-emergency-amid-nationwide-cyberattacks) — WYPR, 2026-12-11
- [Maryland declares state of emergency after cybersecurity incident targets unemployment system](https://www.cbsnews.com/baltimore/news/governor-wes-moore-marylands-response-unemployment-system-cyberattack/) — CBS Baltimore, 2026-12-11
- [Maryland issues state of emergency for unemployment cyberattack](https://www.wbaltv.com/article/maryland-unemployment-portal-cyberattack-governor-responds/74675403) — WBAL-TV, 2026-12-11
- [BEACON Cybersecurity Incident: Frequently Asked Questions](https://labor.maryland.gov/unemployment-insurance/beacon-cybersecurity-faqs.shtml) — Maryland Department of Labor, 2026-12-26 갱신
- [In Maryland, Unemployment Filings Resume After Cyber Attack](https://www.govtech.com/security/in-maryland-unemployment-filings-resume-after-cyber-attack) — Government Technology / Baltimore Sun, 2026-12-18
- [Maryland unemployment outage enters third week with new claims still blocked](https://www.spokesman.com/stories/2026/dec/25/maryland-unemployment-outage-enters-third-week-wit/) — Baltimore Sun / The Spokesman-Review, 2026-12-25
- [Maryland's unemployment system remains down 4 weeks after cyberattack](https://www.cbsnews.com/baltimore/news/maryland-unemployment-system-still-down-cyberattack/) — CBS Baltimore, 2026-12-30
- [UPDATE: Maryland Unemployment System Remains Offline Going Into 2027; New Claims Still Unavailable](https://smnewsnet.com/archives/568763/update-maryland-unemployment-system-remains-offline-going-into-2027-new-claims-still-unavailable/) — Southern Maryland News Net, 2026-12-30
- [Auditors sounded alarm years before attack on Maryland's Beacon unemployment portal](https://foxbaltimore.com/news/local/auditors-sounded-alarm-years-before-attack-on-marylands-beacon-unemployment-portal) — Fox45 News, 2026-12-24
- [Maryland's Cyber Emergency Highlights a Growing Threat to Government Systems](https://time.com/article/2026/12/12/maryland-s-cyber-emergency-highlights-a-growing-threat-to-government-systems/) — TIME, 2026-12-12
- [AI hacking stepped out of the lab this week. What we know so far](https://dailyai.com/2026/12/ai-hacking-stepped-out-of-the-lab-this-week-what-we-know-so-far/) — DailyAI, 2026-12-12
