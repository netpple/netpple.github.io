---
title: 미국 사이버 비상사태 시리즈 (2026.12)
date: 2027-01-02 09:00:00 +09:00
description: 2026년 12월, 미국 5개 주가 연달아 사이버 비상사태를 선포했습니다. 실업보험 포털과 제3자 벤더를 겨냥한 공격, 선제적 셧다운, 비상권한, 그리고 아직 확인되지 않은 것들까지 총괄합니다.
rightpanel: true
tags:
- AI보안
- 사이버비상사태
- 미국
- 실업보험
- 제3자리스크
- 지능통제AIG
- 접근통제ACP
histories:
- date: 2027-01-02 09:00:00 +09:00
  description: 최초 게시
---

2026년 12월 11일, 메릴랜드 주지사 웨스 무어가 비상사태를 선포했습니다. 주정부 실업보험 포털 `BEACON`이 오프라인으로 내려간 지 사흘 만이었고, 같은 주 다른 지역의 실업보험 포털들도 동시에 멈추고 있었습니다. 그날을 시작으로 열흘 간격으로 미주리(12월 15일), 캔자스(12월 21일), 와이오밍(12월 28일), 버지니아(12월 31일)가 차례로 비상사태를 선포했습니다. 한 달 만에 다섯 개 주가 같은 이유로 예외적인 행정권한을 꺼낸 것입니다.

이 시리즈는 그 다섯 개 주의 기록을 총괄편과 5편의 개별 글이로 정리합니다. 각 글은 주 정부의 발표문, 행정명령 원문, 주 기관의 안내 페이지, 그리고 현지 보도를 교차 확인해 "확인된 사실"과 "보도된 내용", "아직 확인되지 않은 것"을 구분해 적었습니다. 사건의 선후는 가능한 한 시간 단위로 맞췄고, 수치는 출처가 밝힌 것만 실었습니다.

이 사건이 남긴 가장 중요한 교훈은 "AI가 해킹을 했다"는 구호가 아니라, 정부와 기업이 당연하게 여겨 온 **제3자 위탁 구조와 패치 속도**가 실제로는 버틸 수 있는 한계를 넘어섰다는 사실입니다. 동시에, 다섯 개 주의 사건을 두고 "동일한 범인의 소행"이라고 확인한 당국은 아직 없다는 점도 분명히 해 둡니다.

<!--more-->

## 이 시리즈를 읽는 방법

- **총괄편(이 글)** — 다섯 개 주를 관통하는 타임라인, 숫자, 공통 패턴, 그리고 확인되지 않은 것을 한 번에 정리합니다.
- **1탄~5탄** — 각 주의 사건을 개별 행정명령 원문과 시간선으로 풀어냅니다. 메릴랜드(12/11), 미주리(12/15), 캔자스(12/21), 와이오밍(12/28), 버지니아(12/31) 순서입니다.
- 각 글의 마지막에는 보안·인프라 팀이 바로 점검해 볼 수 있는 실무 체크리스트를 두었습니다.

## 한눈에 보는 12월 — 다섯 개 주 비교

| 주 | 선포일 | 근거 | 핵심 조치 | 침해·유출 확인 상태 | AI 확인 수준 |
| --- | --- | --- | --- | --- | --- |
| 메릴랜드 | 2026-12-11 | Executive Order `01.01.2026.23` | 비상관리국 조정·IT부 기술 주관, 주 방위군 소집 | 개인정보 유출 여부 조사 중(유출 확인 없음) | 주지사가 "AI-driven" 사건이라고 설명, 기술 근거는 비공개 |
| 미주리 | 2026-12-15 | Executive Order `26-23` | 사이버보안국 주도 평가·보호 조치, 2027-03-31까지 | **침해 확인 없음** — 선제적 비상사태. `UInteract`에 무단 접근 시도 등 이상 | 주지사실이 "AI-driven" 위협을 배경으로 명시 |
| 캔자스 | 2026-12-21 | 재난 비상 선언 + Executive Order `26-08` | 2주 청구 기한 면제, 소급 청구 허용 | **유출 확인** — AI 에이전트가 개인정보에 접근·취득 | 주 정부가 "AI 에이전트" 관여를 공식 확인 |
| 와이오밍 | 2026-12-28 | Executive Order `2026-13` | 국토안보부 조정·ETS 기술 주관, 주 방위군 5명 | **일부 개인정보 유출 확인** — 공무원·일반 시민 | ETS가 정교함·속도로 보아 "AI 지원"으로 평가 |
| 버지니아 | 2026-12-31 | Executive Order `27` | 45일, 최대 1,200만 달러, 주 방위군 현역 배치 | VDSS: SNAP EBT 카드 정보·일부 개인정보 접근 확인 / DWR: 외부 벤더 침해 | 주지사가 "AI 에이전트가 필수 서비스를 방해"한다고 표현, 도구 특정은 없음 |

## 타임라인 — 12월 4일부터 1월 2일까지

| 날짜 | 사건 |
| --- | --- |
| 12-04 | 복수의 주 실업보험 시스템을 겨냥한 공격 시작. AP에 익명으로 말한 영향권 관계자는 "최소 17개 주가 피해를 봤다"고 전했습니다. |
| 12-07 | 캔자스 노동부(KDOL) 사이버보안 팀이 제3자 벤더가 관리하는 실업보험 시스템에서 의심 활동을 식별하고 조사에 착수합니다. |
| 12-08 | 메릴랜드, 벤더 `Sagitec Solutions`가 이상(anomaly)을 포착해 `BEACON` 오프라인 전환. 캔자스, 대민 접근 차단. 와이오밍, 재정시스템 벤더 `CGI`가 데이터센터 의심 활동으로 시스템을 내립니다. |
| 12-09 | 와이오밍, `CrowdStrike`를 통해 주 서버를 겨냥한 "대량 익스플로잇 이벤트" 통보를 받습니다. |
| 12-11 | 메릴랜드, 첫 비상사태 선포(EO `01.01.2026.23`). 주 방위군 사이버 전문가 배치 시작. |
| 12-15 | 미주리, 비상사태 선포(EO `26-23`). 같은 날 캔자스, 공격이 "AI-enabled"임을 확인. |
| 12-18 | 메릴랜드, 기존 수급자의 주간 인증 대체 접수 개시. 신규 청구는 계속 막힘. |
| 12-19 | 캔자스, 기존 청구자용 주간 인증 대체 경로 개설. |
| 12-20 | 와이오밍, 웹서버·애플리케이션 취약점을 겨냥한 공격. |
| 12-21 | 캔자스, 재난 비상 선언 + EO `26-08`. AI 에이전트가 개인정보에 접근·취득했다고 확인. 지급 재개. |
| 12-24~25 | 버지니아, 사회복지부(VDSS)와 야생동물부(DWR)의 외부 벤더 `Brandt Information Services`를 겨냥한 공격. |
| 12-25 | 와이오밍, 새벽 2시경 추가 공격. 이후 유출된 개인정보는 주로 이 공격과 연관됐다고 발표. |
| 12-28 | 와이오밍, 비상사태 선포(EO `2026-13`). |
| 12-30 | 메릴랜드, 대체 절차로 9,000명 이상에게 약 700만 달러 지급. |
| 12-31 | 버지니아, 비상사태 선포(EO `27`, 45일·최대 1,200만 달러). |
| 01-01 | 버지니아 사회복지부, 대부분 시스템 복구. 1월 TANF 급여는 하루 지연, SNAP EBT 카드 정보 접근 확인. |
| 01-02 | 메릴랜드 `BEACON` 완전 복구 일정은 여전히 미정. 이 시리즈 게시. |

## 숫자로 보기

| 항목 | 수치 | 출처·기준일 |
| --- | --- | --- |
| 비상사태를 선포한 주 | 5개(메릴랜드·미주리·캔자스·와이오밍·버지니아) | 각 주 발표, 12-31 기준 |
| 피해가 보고된 주 실업보험 시스템 | 최소 17개(12-11) → 30개 이상(12-21, 캔자스 행정명령) → "거의 40개"(월스트리트저널) | 시점·집계 기준에 따라 다름 |
| 메릴랜드 직전 주 실업수당 수령자 | 약 16,000명. 약 90% 정상 지급, 약 1,600명 지연 | 주지사실·CBS, 12-11 |
| 메릴랜드 대체 절차 지급 | 9,000명 이상, 약 700만 달러 | 노동부, 12-30 |
| 캔자스 유출 가능 청구 기간 | 2018-07-01 ~ 2026-12-09 | KDOL, 12-21 |
| 캔자스 지급 재개 | 2,930명·2,577,396달러(약 5,000주 분) | Kansas City Star, 12-22 |
| 미주리 사이버보안국이 막는 공격 시도 | 월 200억 건(주 정부 발표) | EO `26-23` 원문 |
| 와이오밍이 확인한 12월 공격 | 4건(12-08, 12-09, 12-20, 12-25) | EO `2026-13`·주 ETS |
| 버지니아 비상사태 기간·예산 | 45일, 최대 1,200만 달러(군사부 200만 달러 포함) | EO `27` 원문 |
| 버지니아가 인용한 인시던트 대응 콜 증가율 | 2026-12-01 이후 3,000% | 주지사실 — 산정 업체·방법은 비공개 |

## 다섯 개 주는 무엇이 같고 무엇이 달랐나

**같은 점**은 뚜렷합니다.

1. **표적이 대민 복지·실업 시스템**이었습니다. 수당 지급, 자격 심사, 주간 인증처럼 멈추면 즉시 주민의 생활이 걸리는 업무입니다.
2. **제3자 벤더가 공격면에 있었습니다.** 메릴랜드는 `Sagitec Solutions`, 캔자스는 "제3자 벤더가 관리하는 UI 시스템", 와이오밍은 `CGI`, 버지니아는 `Brandt Information Services`가 이름에 올랐습니다.
3. **예방적 차단(precautionary shutdown)**이 표준 대응이 됐습니다. 침해가 확인되지 않은 시스템도 먼저 내리고 조사했습니다. 와이오밍 ETS는 "웹사이트가 오프라인이라고 해서 침해된 것은 아니다"라고 명시했습니다.
4. **비상권한의 내용이 비슷합니다.** 조정 기관 지정, 기술 주관 기관 지정, 주 방위군 사이버 인력 동원, 긴급 조달·규제 면제, 그리고(캔자스·버지니아) 기한 연장 또는 예산 승인입니다.
5. **연방 정부에 대한 압박**이 커졌습니다. 메릴랜드 주지사는 "의회와 백악관이 진지하게 다뤄야 한다"고 말했고, 미 노동부 감찰실은 형사 수사를 맡았습니다.

**다른 점**은 "침해가 실제로 확인됐는가"입니다. 미주리는 침해 없이 선제적으로 선포했고, 캔자스는 AI 에이전트의 개인정보 취득을 확인했으며, 와이오밍은 일부 유출을 확인했고, 버지니아는 SNAP EBT 카드 정보와 일부 개인정보 접근을 확인했습니다. 메릴랜드는 개인정보 유출 여부를 아직 결론 내리지 못했습니다.

## 왜 2026년 12월이었나 — 세 가지 배경

### 1) 에이전트형 공격 도구가 공격의 한계비용을 낮췄습니다

미국 언론은 2026년 7월 공개된 테스트 도구 `Artex`가 무기화되어, AI 모델과 결합할 경우 운영자 한 명이 수십 개 표적을 동시에 자동으로 공격할 수 있게 됐다고 전했습니다. 보안업체 CrowdStrike는 7월 이후 AI 지원 침입이 거의 100배 늘었다고 집계했습니다(Axios, 12-31). 미국 사이버보안 센터(CIS)의 TJ 세이어스는 이 흐름을 **"에이전트형 공격 프레임워크(agentic offensive frameworks)"**라고 부르며, "단일 취약점도, 단일 벤더도, 전형적인 공급망 침해도 아니다. 들어갈 수 있는 모든 방법으로 들어온다"고 설명했습니다(StateScoop, 12-22).

### 2) 패치에서 악용까지의 시간이 '일'에서 '시간'으로 줄었습니다

프랑스 사이버위기조정센터(C4)가 12월 21일 공개한 보고서에는 구체적인 숫자가 있습니다. 마이크로소프트 .NET `CVE-2026-142748`(일명 NemesIIS)의 패치가 12월 8일 19시에 나왔고, C4는 다음 날 오전 8시 30분부터 악용 시도를 관측했습니다. 13시간이 걸린 것입니다. 같은 취약점은 미국에서도 악용되어 이틀 만에 약 3,000개 조직이 피해를 봤고(Axios), 버지니아가 12월 15일 밝힌 "4개 기관·외부 벤더의 8개 시스템을 겨냥한 .NET 공격"도 같은 계열입니다. 유럽연합 사이버보안청(ENISA)과 EU CSIRT 네트워크, 유로폴은 12월 18일 공동성명에서 이 취약점을 명시하며 AI가 "조언자"에서 "운영자"로 넘어갔다고 경고했습니다.

### 3) 벤더 적체가 대응 역량을 갉아먹었습니다

메릴랜드 행정명령은 "AI 기반 사이버 사건이 전국적으로 확산되면서 사이버보안 벤더의 업무가 적체(backlog)됐고, 주가 필요한 규모로 계약 인력을 투입할 수 없게 됐다"고 적고 있습니다. 공격이 동시다발로 일어나면 외부 조사·복구 인력이 부족해지고, 그 사이 시스템은 계속 내려가 있어야 합니다.

## 정리 — 공통 패턴 다섯 가지

1. **대민 시스템이 먼저 멈춘다.** 실업수당·복지 급여·자격 심사는 멈추는 순간 시민의 현금 흐름이 끊깁니다.
2. **제3자 위탁이 단일 실패점이 된다.** 주 정부가 직접 개발하지 않은 시스템, 그 시스템을 운영하는 벤더가 공격의 입구가 됩니다.
3. **선제 차단이 기본값이 된다.** "침해 확인 후 대응"이 아니라 "의심되면 내리고 조사"가 표준이 됐습니다. 복구는 재구축과 자격증명 재설정을 포함해 길어집니다.
4. **비상사태는 '조정'과 '속도'의 이름으로 선언된다.** 조정 기관·기술 주관·방위군·조달 면제는 모두 의사결정 속도를 높이기 위한 장치입니다.
5. **복구는 생각보다 훨씬 길다.** 메릴랜드는 12월 8일 문을 닫은 뒤 12월 30일 보도 시점까지도 신규 실업 청구를 받지 못하고 있었습니다.

## 확인된 것, 보도된 것, 확인되지 않은 것

| 구분 | 내용 |
| --- | --- |
| **확인됨(공식 발표·원문)** | 다섯 개 주의 비상사태 선포 사실과 행정명령 번호·기간. 메릴랜드 `BEACON` 12-08 오프라인. 캔자스 AI 에이전트의 개인정보 접근·취득. 와이오밍 일부 개인정보 유출. 버지니아 VDSS의 SNAP EBT 카드 정보·일부 개인정보 접근. 각 주의 주 방위군 동원 조치. |
| **보도됨(언론 인용)** | "12월 4일 시작, 최소 17개 주"(AP에 익명 관계자). "거의 40개 주 실업보험 사무소"(월스트리트저널). 메릴랜드 경미한 지연 약 1,600명. 캔자스 지급 재개 규모. |
| **확인되지 않음** | **다섯 개 주의 공격이 동일한 행위자·동일한 도구에서 비롯됐다는 확인.** 공격 주체(국가·조직·개인) 지목. 메릴랜드의 개인정보 유출 여부. 캔자스의 정확한 피해자 수. 와이오밍의 피해자 수·유출 항목. 버지니아의 피해자 수·자금 탈취 여부. "AI가 관여했다"는 주장의 기술적 근거(메릴랜드·미주리·와이오밍은 정교함과 속도를 근거로 제시했지만, 어떤 AI 도구가 어떤 단계에서 쓰였는지는 공개하지 않았습니다). |

> 메릴랜드의 "AI-driven"과 캔자스의 "AI 에이전트"는 같은 수준의 증거가 아닙니다. 캔자스는 자기 시스템에서 확인한 사실로 발표했고, 나머지 주들은 정황과 속도를 근거로 평가했습니다. 이 차이를 섞어 쓰지 않는 것이 이 사건을 읽는 기본입니다.

## 보안·인프라 팀을 위한 실무 체크리스트

이 시리즈의 다섯 사례에서 뽑은 질문들입니다. 특정 제품이나 벤더를 전제하지 않았습니다.

1. **제3자 의존 지도를 그렸는가.** 핵심 업무 시스템마다 "누가 운영하고, 어디에 호스팅되며, 장애 시 대체 경로가 있는가"를 문서화합니다. 메릴랜드 사례처럼 벤더의 조사 인력 적체가 곧 복구 지연이 됩니다.
2. **한 번에 인터넷에서 격리할 수 있는가.** 시스템 단위 킬스위치(kill switch)와 격리 절차를 문서화하고, 실제로 해 보세요. 와이오밍은 격리·악성 트래픽 차단·자격증명 보호로 유출을 줄였다고 밝혔고, 프랑스 C4는 "지체 없이 모든 정보시스템을 인터넷에서 격리할 수 있어야 한다"를 첫 번째 권고로 두었습니다.
3. **패치 SLA가 '시간'인가.** 인터넷에 노출된 취약점은 패치 공개 후 시간 단위로 악용됩니다. 13시간 만에 악용 시도가 관측된 `CVE-2026-142748` 사례를 기준으로, 상시 노출 자산의 패치·완화 목표를 시간 단위로 정하고 야간·주말 대응 체계를 정해 둡니다.
4. **인터넷 노출을 최소화했는가.** VPN·필터링 뒤로 옮길 수 있는 관리자 인터페이스, 원격 접근, 데이터베이스, 레거시 시스템을 먼저 정리합니다.
5. **인증·권한·행동량을 제한했는가.** MFA를 기본으로 하고, 계정별 행동량(rate limit), 업무 시간·지역 제한, 비정상 행동 알림을 붙입니다. C4는 비밀번호 스프레이와 "몰아치다 멈추는(burst)" 패턴을 에이전트형 공격의 단서로 지목했습니다.
6. **대민 대체 채널을 미리 설계했는가.** 온라인 포털이 멈췄을 때 전화·대면·임시 웹폼으로 급여를 계속 지급할 수 있는가. 메릴랜드는 대체 인증 경로 개발에 10일 가까이 걸렸고, 신규 청구는 수 주간 열지 못했습니다.
7. **비상시 권한·예산·조달의 사전 승인이 있는가.** 조정 기관, 기술 주관, 계약 체결 권한, 예산 한도를 사전에 문서로 정해 둡니다. 다섯 개 주 모두 같은 요소를 행정명령으로 꺼내 들었습니다.
8. **AI 거버넌스 관점: 공격을 자동화하는 쪽과 같은 속도로 방어도 자동화되고 있는가.** ENISA는 "AI를 활용하는 방어 프레임워크"를 함께 쓰라고 권고합니다. 동시에 이번 사건은 자율 에이전트가 접근할 수 있는 시스템의 **식별·권한·행위 기록**이 곧 통제 수단임을 보여줍니다. 에이전트를 등록하고, 최소 권한을 주고, 이상 행위를 탐지하고, 즉시 회수할 수 있다는 가정 위에서만 자동 방어도 성립합니다.

## 시리즈 목차

{% assign us_series_docs = site.docs | where: 'label', '미국 사이버 비상사태 시리즈' | sort: 'toc' %}

<ol class="entry-card__list">
{% for series_entry in us_series_docs %}
  <li><a href="{{ series_entry.url | prepend: site.baseurl }}">{{ series_entry.title }}</a>{% if series_entry.date %} · {{ series_entry.date | date: "%Y.%m.%d" }}{% endif %}<br><small>{{ series_entry.description }}</small></li>
{% endfor %}
</ol>

## 원문·출처

**주 정부 발표·행정명령**

- [Governor Moore Declares State of Emergency to Protect Marylanders Against Recent AI-Driven Cyber Incidents](https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc) — Office of Governor Wes Moore, 2026-12-11
- [Executive Order 01.01.2026.23 — Declaration of a State of Emergency (전문)](https://governor.maryland.gov/media/1165) — State of Maryland, 2026-12-11
- [Executive Order 26-23 (전문)](https://www.sos.mo.gov/library/reference/orders/2026/eo23) — Office of the Governor of Missouri, 2026-12-15
- [Executive Order 26-08 (PDF)](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) — State of Kansas, 2026-12-21
- [Media Release: Governor Laura Kelly Issues Disaster Declaration, Executive Order in Response to Cyberattack](https://content.govdelivery.com/accounts/KSOG/bulletins/4373616) — Kansas Office of the Governor, 2026-12-21
- [Executive Order 2026-13 — 2026 Cyber Incident Update (주 ETS 안내 페이지)](https://ets.wyo.gov/cybersecurity/2026-cyber-incident-update) — Wyoming Department of Enterprise Technology Services, 2026-12-28~
- [Governor Spanberger Declares State of Emergency in Response to Escalating Cyber Threats Across Virginia](https://www.governor.virginia.gov/newsroom/news-releases/2026/december-releases/name-1131771-en.html) — Office of the Governor of Virginia, 2026-12-31
- [Executive Order 27 (PDF)](https://www.governor.virginia.gov/media/governorvirginiagov/governor-of-virginia/pdf/eo/eo-27-declaration-of-a-state-of-emergency-due-to-escalating-cyber-threats.pdf) — Commonwealth of Virginia, 2026-12-31
- [VDSS Cybersecurity Incident](https://www.dss.virginia.gov/security/) — Virginia Department of Social Services, 2027-01-01 갱신

**취재·분석**

- [Virginia becomes 5th state to declare cyber emergency in AI hacking wave](https://www.axios.com/2026/12/31/ai-hacking-cyber-emergency-states-virginia) — Axios, 2026-12-31
- [AI agents are accelerating cyberattacks against states. Can they keep up?](https://statescoop.com/ai-agents-are-accelerating-cyberattacks-against-states-can-they-keep-up/) — StateScoop, 2026-12-22
- [AI Cyber Attacks Prompt Kansas, Too, to Declare Emergency](https://www.govtech.com/security/ai-cyber-attacks-prompt-kansas-too-to-declare-emergency) — Government Technology, 2026-12-21
- [The governors of Missouri and Virginia announced actions Tuesday](https://apnews.com/article/cybersecurity-cyberattacks-unemployment-missouri-virginia-governor-1256c8fe80d13b0aa2ee2dee36e22d81) — AP, 2026-12-15
- [Maryland's unemployment system remains down 4 weeks after cyberattack](https://www.cbsnews.com/baltimore/news/maryland-unemployment-system-still-down-cyberattack/) — CBS Baltimore, 2026-12-30
- [In Maryland, Unemployment Filings Resume After Cyber Attack](https://www.govtech.com/security/in-maryland-unemployment-filings-resume-after-cyber-attack) — Government Technology / Baltimore Sun, 2026-12-18
- [Cyberspace attacks affect nearly 40 state unemployment offices](https://www.wsj.com/tech/cybersecurity/cyberattacks-affect-nearly-40-state-unemployment-offices-6566163f) — The Wall Street Journal (제목 기준), 2026-12
- [Joint statement on the increased level of cyber threat activities across the Union](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union) — ENISA, 2026-12-18
- [유럽 덮친 사이버 공격…이탈리아선 피해 10배 이상 급증](https://www.yna.co.kr/view/AKR20261231151200109) — 연합뉴스, 2026-12-31
- [점점 커지는 AI해킹 위협…미국 5개주서 비상사태 선포](https://www.yna.co.kr/view/AKR20270102003100071) — 연합뉴스, 2027-01-02 (MBC 2027-01-02 보도 포함)
