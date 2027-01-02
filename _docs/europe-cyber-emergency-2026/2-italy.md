---
title: "2탄. 이탈리아 — 확인 피해 1,422건, 10배가 넘는 급증 (2026.12.24~30)"
version: v1.0
description: "이탈리아 정부는 10월 1일부터 12월 28일까지 확인된 피해 사고가 1,422건으로 전년 137건의 10배가 넘는다고 발표했습니다. 크리스마스 연휴에는 223개 은행의 IT 컨소시엄 CSE가 멈췄습니다."
date: 2026-12-30 09:00:00 +09:00
layout: page
toc: 2
categories: security
label: 유럽 사이버 비상사태 시리즈
comments: true
rightpanel: true
badges:
- type: info
  tag: 사례분석
tags:
- 사이버비상사태
- 이탈리아
- CSE
- Garante
- 에이전트형AI
- 은행
histories:
- date: 2027-01-02 10:20:00 +09:00
  description: 최초 게시
---

2026년 12월 30일, 이탈리아 로마의 팔라초 키지에서 긴급 회의가 열렸습니다. 참석자는 국가사이버보안청(ACN), 정보보안부(DIS), 정보기관 수장들. 회의 후 정부가 내놓은 숫자는 충격적입니다. **10월 1일부터 12월 28일까지 확인된 피해 사고 1,422건.** 지난해 같은 기간 137건의 10배가 넘습니다. 취약점 악용 비중은 7.1%에서 60.6%로 뛰었습니다.

<!--more-->

## 한눈에 보기

- **숫자** — 2026-10-01~12-28 확인 피해 사고 **1,422건** (2025년 같은 기간 137건). 12-23~28만 **101건** (전년 같은 기간 6건). 취약점 악용 비중 **7.1% → 60.6%**.
- **개인정보보호청(Garante)** — 11월 1일 이후 **2,500건 이상**의 침해 신고. 2025년 한 해 신고 건수를 넘어섰고, 대변인은 로이터에 "비상사태"라고 말했습니다.
- **CSE** — 223개 은행의 IT 시스템을 운영하는 컨소시엄이 크리스마스 연휴 사이버 공격을 받아 **약 500만 고객**의 온라인 뱅킹이 막혔습니다. CEO는 "AI를 통해 싱가포르와 극동 소재 사이트에서" 공격이 왔다고 언론에 말했지만, CSE는 공식 성명을 내지 않았습니다.
- **정부 대응** — 12월 30일 팔라초 키지 회의(알프레도 만토바노 주재). ACN·정보기관 간 상설 **war-room** 가동. 최대 경계, 신속한 업데이트, 비상계획 점검 촉구.
- **중앙은행** — 감독 대상 기관에 12월 31일까지 공식 사이버 방어 강화 계획을 제출하도록 요구.
- **민간** — 결제업체 `Nexi`가 12월 10일 탐지한 접근을 12월 21일 공개. 12월 15일에는 랜섬웨어 그룹 `Emperador`가 명품 4사(Gucci·Prada·Loro Piana·Brunello Cucinelli)를 겨냥한 주장을 올렸습니다.

## 시간선 — 12월 10일부터 1월 4일까지

| 날짜 | 내용 | 출처 |
| --- | --- | --- |
| 12-10 | 결제업체 `Nexi`, 접근 탐지(12-21 공개). | 보도 집계 |
| 12-15 | 랜섬웨어 그룹 `Emperador`, 유출 사이트에 Gucci·Prada Group·Loro Piana·Brunello Cucinelli 게시. 몸값 총 155만 달러 요구. Brunello Cucinelli, 투자자관계 사이트 서버에서 침해 흔적 발견. | cybersecurity360, CNA |
| 12-16 | Loro Piana·Brunello Cucinelli, 조사 착수·영업 무영향 발표. | CNA |
| 12-24경 | `CSE`, 크리스마스 연휴 사이버 공격으로 온라인·모바일 뱅킹 차단. | The Record, Repubblica |
| 12-28 | 정부 통계 집계 종료일(10-01~12-28). | 팔라초 키지 |
| 12-30 | **팔라초 키지 긴급 회의**. 1,422건·101건·60.6% 발표. 상설 war-room. | governo.it |
| 12-30 | La Repubblica: CSE, 온라인 서비스 중단을 **1월 4일**까지 이어갈 계획. | La Repubblica |
| 12-31 | Brunello Cucinelli, 데이터 탈취·몸값 요구를 공식 확인(현지 보도). | 한겨레·연합뉴스 |
| 01-04 | CSE 서비스 재개 예정일. | La Repubblica |

## 12월 30일 팔라초 키지 — 정부가 발표한 숫자

회의는 공화국 안보 위임 권한을 가진 알프레도 만토바노(Alfredo Mantovano) 부총리가 주재했고, ACN·DIS·정보기관 수장들이 참석했습니다. 정부 홈페이지에 실린 회의 결과는 다음과 같습니다.

> "데이터는 뚜렷한 악화를 보여 준다. 2026년 10월 1일부터 12월 28일 사이 이탈리아에서 **영향이 확인된 사고 1,422건**이 확인됐다. 2025년 같은 기간에는 137건이었다."
>
> "특히 12월 23일부터 28일 사이 **영향이 확인된 공격 101건**이 기록됐다. 지난해 같은 기간에는 6건이었다."
>
> "**취약점 악용이 가장 흔한 공격 방식**이다. 7.1%에서 60.6%로 늘었다. 이러한 진화에는 인공지능, 특히 **'에이전트형(agentica)' AI**의 활용이 기여한다. 에이전트형 AI는 취약점을 **몇 초 만에**, 인간의 개입에 필요한 시간보다 훨씬 짧은 시간에 찾아낸다."

정부는 표적이 **은행·보험, 에너지·통신, 금융 부문 IT 서비스 제공업체**라고 명시하고 "공격 수와 피해 규모의 빠르고 지속적인 증가, 시스템적 피해 가능성은 모든 보호 조치를 최대한의 긴급성으로 강화·공고히 할 것을 요구한다"고 썼습니다. 또한 "이 현상은 이제 모든 서방 국가, 특히 디지털화가 앞선 국가들에 같은 심각도로 영향을 주고 있다"고 평가했습니다.

ACN과 정보기관은 상설 **war-room**(다른 기관들과 연결된 상시 대응 거점)을 운영하며 정부에 상황을 계속 보고하고 있습니다. 정부와 ACN은 다음을 촉구했습니다.

1. 연휴 기간에도 **최대 수준의 경계**를 유지하라.
2. 기기·사이트·IT 인프라의 **신속한 업데이트**를 보장하라.
3. **비상계획의 작동 여부를 확인**하라.
4. 컴퓨터·스마트폰·태블릿 같은 개인 기기도 포함하라 — 악성코드는 운영체제 업데이트 부족을 노린다.

## Garante — "비상사태"

이탈리아 개인정보보호청(Garante)은 11월 1일 이후 **2,500건 이상**의 데이터 침해 신고를 받았습니다. 이는 2025년 한 해 동안 받은 신고 건수를 넘어서는 숫자입니다. DIRE 통신이 보도한 이 내용에 대해 가란테 대변인은 로이터에 상황이 **"비상사태(an emergency)"**라고 말했습니다.

같은 보도에서 가란테는 공격의 표적이 은행·보험업계와 에너지·통신 등에 집중됐다고 설명했습니다. 신고 건수는 사건 수와 같지 않을 수 있으나, 신고가 몰린다는 사실 자체가 조직들의 대응 부담을 보여 줍니다.

## CSE — 223개 은행, 약 500만 고객

`CSE`는 볼로냐 근처 산 라차로 디 사베나에 있는 IT 컨소시엄으로, **223개 은행**의 IT 시스템을 운영하며 약 **500만 온라인 고객**을 연결합니다. Banca Generali, Cassa di Ravenna 등이 고객에 포함된다고 보도됐습니다.

- 크리스마스 연휴 기간에 공격을 받아 온라인·모바일 뱅킹 서비스가 차단됐고, The Record는 "약 500만 고객이 여러 온라인 뱅킹 서비스에 접속하지 못했으며, 이탈리아 주요 기관들의 고객도 포함됐다"고 썼습니다.
- CSE CEO **비토리오 롬바르디(Vittorio Lombardi)**는 일간지 `Quotidiano Nazionale`과의 인터뷰에서 공격이 "AI를 통해, 싱가포르와 극동에 있는 사이트에서 왔다"며 "고객 데이터나 자금이 도난당한 것은 없다"고 주장했습니다. 다만 **CSE는 공식 성명을 내지 않았습니다.**
- La Repubblica는 12월 30일 CSE가 온라인 서비스 중단을 **1월 4일까지** 이어갈 계획이라고 보도했습니다.

CSE CEO의 "AI" 주장은 인터뷰 발언이라는 점, 그리고 "싱가포르·극동"이라는 언급도 같은 인터뷰에서 나온 것이라는 점을 구분해 읽어야 합니다.

## 이탈리아 중앙은행과 민간의 사건들

### Bank of Italy

이탈리아 중앙은행은 감독 대상 금융기관에 **12월 31일까지 공식 사이버 방어 강화 계획을 제출**하도록 요구했습니다(The Record).

### Nexi — 결제회사

결제 서비스 업체 `Nexi`는 12월 10일 접근을 탐지하고 12월 21일 공지했습니다. 현지 집계에 따르면 노출된 것은 **약 42,000건의 거래에 연결된 카드 데이터**이고, 제한적인 경우 **CVV**도 포함됐습니다. 영향받은 카드·사람의 정확한 수는 공개되지 않았습니다.

### 명품 4사 — 공격자 주장과 기업 확인 사이

12월 15일 새벽, 랜섬웨어 그룹 `Emperador`는 유출 사이트에 이탈리아 명품 4사(Gucci, Prada Group, Loro Piana, Brunello Cucinelli)를 올리고 몸값으로 총 **155만 달러**를 요구했습니다(Gucci 60만, Prada 35만, Loro Piana 30만, Cucinelli 30만 달러).

| 브랜드 | 공격자 주장 | 몸값 | 당시 기업 확인 |
| --- | --- | --- | --- |
| Gucci | 웹 플랫폼에서 내보낸 표 10개 — 계정 32,583개(비밀번호 값 포함 25,324개), 기업 이메일 2,016개(1,819개는 gucci.com), 카드 메타데이터 6,952건, 주문 4,952건, 주소 28,049건. 공격자 스스로 "UAT(테스트) 빌드로 보인다"고 인정 | 60만 달러 | 확인 없음 |
| Prada Group | 이벤트 참가자 22,081명(이름·이메일·휴대폰·회사·국가·RSVP·체크인 상태), 매장 디렉터리 619곳(매장 이메일·전화·매니저·재고 담당 사서함 438개) | 35만 달러 | 확인 없음 |
| Loro Piana | 외부 대행사가 만든 디지털 자산 관리(DAM) 플랫폼의 스태프 계정 5,899개(스테이징·프로덕션 서버, 비밀번호 해시) | 30만 달러 | "기밀·민감 정보 침해 증거 없음" (12-16) |
| Brunello Cucinelli | 커리어 포털의 지원자 83,927건(2016~2022, 이름·생년월일·출생지 코드·성별·이메일 등), 배송·소매 주문·투자자 알림 기록 | 30만 달러 | 조사 착수·영업 무영향 (12-16) |

12월 16일 로이터·CNA 보도에 따르면 Loro Piana와 Brunello Cucinelli는 조사에 착수했고 "운영에 영향이 없다"고 밝혔습니다. Prada와 Kering(Gucci)은 즉시 답변하지 않았습니다. 12월 31일에는 현지 보도를 통해 Brunello Cucinelli가 **데이터 탈취와 몸값 요구를 공식 확인**했다고 전해졌습니다(한겨레·연합뉴스 인용).

공격자의 주장은 독립적으로 검증되지 않았으며, 일부는 기업이 확인하기 전 단계의 내용입니다.

## 확인된 것과 확인되지 않은 것

| 구분 | 내용 |
| --- | --- |
| **확인됨** | 정부 통계(1,422건·101건·60.6%). 팔라초 키지 회의와 상설 war-room. Garante 신고 2,500건 이상(보도). CSE가 크리스마스 연휴 공격을 받아 약 500만 고객 서비스가 차단됨. Bank of Italy의 계획 제출 요구. Nexi 접근 탐지·공지. Brunello Cucinelli의 공식 확인(현지 보도). |
| **보도됨** | CSE CEO의 "AI·싱가포르·극동" 발언(공식 성명 아님). CSE의 1월 4일까지 중단 계획(La Repubblica). Nexi 42,000건 거래. 명품 4사 대상 공격자 주장·몸값. |
| **확인되지 않음** | 이탈리아 사건들의 공격 주체. CSE 공격의 실제 기법·AI 관여 여부(공식 확인 없음). 명품 4사 데이터의 진위·규모. 다른 유럽 국가 사건과의 연관성. |

## 실무 체크리스트 — 이탈리아 사례에서

1. **취약점 악용 비중이 60%라면, 패치가 1번이다.** 이탈리아 정부 통계에서 가장 큰 변화는 취약점 악용 비중(7.1%→60.6%)입니다. 인터넷 노출 자산 목록을 최신으로 유지하고, 취약점 대응 시간을 시간 단위로 줄입니다.
2. **공유 IT 컨소시엄·공급자의 단일 실패점을 점검하라.** 223개 은행이 하나의 컨소시엄에 의존하는 구조에서는 하나가 멈추면 500만 고객이 멈춥니다. 공급자 의존도를 수치화하고, 대체 경로·종료 계획(DORA 요구)을 확인합니다.
3. **"금융 IT 공급자"를 고위험 공급자로 분류하라.** 이탈리아 정부가 지목한 표적에 "금융 부문 IT 서비스 제공업체"가 포함됩니다. 고객 데이터·계좌 접근 권한을 가진 공급자에 대해 별도의 통제·모니터링·계약 조건을 적용합니다.
4. **신고·통지 부담을 관리하라.** Garante 신고가 2,500건을 넘었다는 것은 기업들의 통지가 몰렸다는 뜻입니다. 사고 분류·통지 템플릿·법무·커뮤니케이션 체계를 미리 만들어 두면 규제 대응이 빨라집니다.
5. **공격자 주장을 사실로 취급하지 말라.** 명품 4사 사례처럼 공격자 주장·미검증 데이터·기업 부인/확인이 뒤섞입니다. 내부 보고서에서는 "주장/확인/부인"을 구분해 기록합니다.
6. **AI 거버넌스: 자율 취약점 탐색의 속도를 전제로 방어를 설계하라.** "몇 초 만에 취약점을 찾는다"는 전제는 패치·탐지·격리의 자동화 없이는 버틸 수 없다는 뜻입니다. 자동 대응 규칙과 예외 승인 절차를 함께 설계합니다.

## 원문·출처

- [Attacchi cyber ai danni di soggetti pubblici e privati, riunione a Palazzo Chigi](https://www.governo.it/it/articolo/attacchi-cyber-ai-danni-di-soggetti-pubblici-e-privati-riunione-palazzo-chigi/33382) — Presidenza del Consiglio dei Ministri, 2026-12-30
- [European banks shut off online services as cyberattacks surge](https://therecord.media/european-banks-shut-online-services-amid-ai-fears) — The Record, 2026-12-31
- [Europe cyberattack wave in December 2026](https://www.cybersecuritydatabase.org/en/reports/europe-cyberattack-wave-december-2026/) — Cybersecurity Database, 2027-01-01 기준
- [Attacco hacker al consorzio CSE, bloccati 5 milioni di clienti online](https://www.quotidiano.net/economia/attacco-hacker-al-consorzio-cse-bloccati-5-milioni-di-clienti-online-nibim10g) — Quotidiano Nazionale, 2026-12
- [Home banking e app sospese da Cse](https://www.repubblica.it/economia/2026/12/30/news/home_banking_app_sospese_cse-425837022/amp/) — La Repubblica, 2026-12-30
- [L'allarme del Garante della privacy: impennata preoccupante di violazioni di dati personali](https://www.dire.it/30-12-2026/1304091-lallarme-del-garante-della-privacy-impennata-preoccupante-di-violazioni-di-dati-personali/) — DIRE, 2026-12-30
- [Ransomware Emperador: il lusso italiano nel mirino](https://www.cybersecurity360.it/nuove-minacce/ransomware/ransomware-emperador-il-lusso-italiano-nel-mirino-il-rischio-nascosto-nei-sistemi-periferici/) — Cyber Security 360, 2026-12-15
- [Brunello Cucinelli, Loro Piana probe reported cyberattack on Italian luxury firms](https://www.channelnewsasia.com/business/brunello-cucinelli-loro-piana-probe-reported-cyberattack-italian-luxury-firms-6720431) — CNA / Reuters, 2026-12-16
- [Italian luxury fashion houses investigating suspected ransomware attacks](https://therecord.media/italy-fashion-ransomware-cyberattacks) — The Record, 2026-12-17
- [Attacco a CSE: che cosa si sa del blocco su milioni di conti correnti](https://www.cybersecurity360.it/nuove-minacce/attacco-a-cse-che-cosa-si-sa-del-blocco-su-milioni-di-conti-correnti/) — Cyber Security 360, 2026-12
- [유럽 덮친 사이버 공격…이탈리아선 피해 10배 이상 급증](https://www.yna.co.kr/view/AKR20261231151200109) — 연합뉴스, 2026-12-31
- [연말 AI 해킹에 뚫린 유럽…공공망·은행 줄줄이 마비](https://www.hani.co.kr/arti/international/international_general/1294612.html) — 한겨레, 2027-01-01
