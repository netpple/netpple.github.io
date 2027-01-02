---
title: "3탄. 네덜란드·포르투갈·몰타·독일 — 은행 18곳이 문을 닫다"
version: v1.0
description: "최근 2주간 유럽 6개국 최소 18개 은행이 온라인 서비스를 제한했습니다. 네덜란드 BNG Bank, 포르투갈 CGD, 몰타 Bank of Valletta, 독일 Hanseatic Bank — 은행별 사건과 정부의 대응을 정리합니다."
date: 2026-12-31 10:00:00 +09:00
layout: page
toc: 3
categories: security
label: 유럽 사이버 비상사태 시리즈
comments: true
rightpanel: true
badges:
- type: info
  tag: 사례분석
tags:
- 사이버비상사태
- 네덜란드
- 포르투갈
- 몰타
- 독일
- 은행
histories:
- date: 2027-01-02 10:30:00 +09:00
  description: 최초 게시
---

The Record는 2026년 12월 31일 보도에서 "최근 2주간 유럽 6개국에서 최소 **18개 은행**이 온라인 서비스를 제한했다 — 일부는 침해 이후, 일부는 예방 조치로"라고 정리했습니다. 이 글은 그 가운데 네덜란드·포르투갈·몰타·독일의 사건을 다룹니다. 네덜란드에서는 은행 시스템이 멈추면서 일부 지자체가 주민에게 주간 생활수당을 **현금으로** 나눠 주는 일까지 벌어졌습니다.

<!--more-->

## 한눈에 보기

| 국가 | 기관 | 시기 | 무엇이 멈췄나 | 성격 |
| --- | --- | --- | --- | --- |
| 네덜란드 | `BNG Bank` | 12월 하순 | 포털(지자체 약 95% 수당 지급 처리) | 보안 사고 확인, 무단 접근 여부 조사 중. 포털은 최소 12-31까지 중단 |
| 네덜란드 | `NIBC`, `ASN Bank`, `NWB Bank` | 12월 하순~30일 | 저축 플랫폼(2차), 신규 계좌 개설, 지급 업무 제한 | 제한(일부는 예방) |
| 포르투갈 | `CGD` (국영 최대 은행) | 12-19~23 | 웹사이트·홈뱅킹·앱 (디지털 고객 약 260만 명) | **예방 중단** — 침해 증거 없음. 12-23 전면 복구 |
| 몰타 | `Bank of Valletta` | 12-27~28 | 인터넷·모바일 뱅킹 | **침해 확인** — 일부 고객 정보 기밀성 영향, 무단 거래 없음 |
| 몰타 | `APS Bank` | 12월 | 해외에서의 온라인 서비스 접속 제한 | 제한 |
| 독일 | `Hanseatic Bank` | 12월 하순 | (제한된 고객 정보 영향) | 제3자 제공업체 사건 |

## 시간선 — 12월 19일부터 1월 4일까지

| 날짜 | 내용 | 출처 |
| --- | --- | --- |
| 12-19(토) | 포르투갈 `CGD` 공격. 웹사이트·홈뱅킹·앱 선제 중단. | JN |
| 12-21(월) | 포르투갈 사이버공간 안보 최고위원회(CSSC), '경보 모드(Modo de Alerta)' 가동 결정. | JN |
| 12-22(화) | `Dominios.pt`(포르투갈 최대 호스팅·도메인 등록 업체) 공격 사실 보도 — 고객 개인정보·지원 티켓 노출. | JN |
| 12-23(수) | `CGD` 서비스 전면 복구. | JN |
| 12-27(일) | 몰타 `Bank of Valletta`, 의심 활동 탐지 후 인터넷·모바일 뱅킹 선제 중단. | BOV 공지, The Record |
| 12-28(월) | `Bank of Valletta`, 일부 고객 정보의 기밀성이 영향받았다고 확인. | BOV 공지 |
| 12-30(수) | 네덜란드 `NIBC`, 저축 플랫폼 두 번째 폐쇄. `NWB Bank` 지급 업무를 영업일로 제한. | The Record |
| 12-30(수) | 몰타 MFSA·중앙은행 공동성명: 분기 사이버 사건 "현저히 증가", 고객 자금 보호 확인. | MFSA |
| 12-31(목) | `BNG Bank`, 포털 최소 12월 31일까지 운영 중단 발표. | The Record, BNG |
| 01-04 | 벨기에 `Beobank` 즉시이체 재개 예정. | TechPulse |

## 네덜란드 — BNG Bank과 '현금으로 받은 생활수당'

### BNG Bank

네덜란드의 `BNG Bank`는 중앙정부와 지방정부가 공동 소유한 은행으로, **네덜란드 지자체 약 95%의 수당 지급 업무**를 처리합니다.

- BNG는 보안 사고를 확인했고, **시스템에 무단 접근이 있었는지는 아직 조사 중**이라고 밝혔습니다.
- 포털은 최소 12월 31일까지 운영을 중단합니다. BNG는 이 중단이 고객과 지급에 의존하는 사람들에게 **"광범위한 결과(far-reaching consequences)"**를 가져온다고 인정했습니다.

### Wageningen의 116명

The Record는 공영방송 NOS를 인용해 "네덜란드 동부의 대학 도시 바헤닝언(Wageningen)에서 **주민 116명이 매주 받는 생활수당을 받지 못했다**"고 전했습니다. 일부 지자체는 주민에게 **현금을 직접 지급**하거나 다른 은행을 통해 송금했습니다.

지자체가 은행 시스템 하나에 의존해 수당을 지급하다가, 그 은행이 멈추자 주민이 바로 영향을 받는 구조가 그대로 드러났습니다.

### 다른 은행들

- `NIBC`는 12월 30일 **저축 플랫폼을 두 번째로 폐쇄**했습니다.
- 국영 `ASN Bank`는 **신규 고객의 계좌 개설을 중단**했습니다.
- `NWB Bank`는 네덜란드 지역 수자원청(water authorities)을 대상으로 하는 은행으로, 보안 사고는 없었다면서도 **지급 업무를 영업일로 제한**했습니다.

### 당국의 입장

- 네덜란드 국가사이버보안센터(NCSC)는 네덜란드 은행들의 사건이 **서로 연결되어 있는지는 "명확하지 않다(not clear)"**고 밝혔습니다.
- 네덜란드 중앙은행(DNB)은 중단 상황을 면밀히 모니터링하고 있고, 네덜란드은행협회는 "시스템이 오프라인이라는 것이 고객의 돈이 사라졌다는 뜻은 아니다"라고 밝혔습니다.
- 네덜란드 개인정보보호당국은 올해 해킹 관련 유출 신고가 **5,000건을 넘어 지난해의 두 배 이상**이라고 집계했습니다(한겨레 인용).

## 포르투갈 — CGD 260만 고객, 그리고 '경보 모드'

### CGD (Caixa Geral de Depósitos)

포르투갈 국영 최대 은행 `CGD`는 12월 19일(토) 공격을 받았습니다.

- **선제 조치**로 웹사이트, 홈뱅킹, 모바일 앱을 중단했습니다. 디지털 고객은 약 **260만 명**입니다.
- CGD는 고객 자산과 데이터가 안전하며 "예방적 중단은 시스템을 보호하기 위한 것일 뿐 잔고는 영향을 받지 않았다"고 밝혔습니다. 카드, `MB Way`, `Multibanco`(ATM 네트워크)는 계속 작동했습니다.
- 포르투갈 국가사이버보안센터(CNCS)는 **계좌나 기밀 정보의 침해 징후가 없다**고 확인했습니다.
- 서비스는 12월 23일(수) 전면 복구됐습니다.

### 정부의 '경보 모드'

12월 21일, 포르투갈 정부는 리스본에서 사이버공간 안보 최고위원회(CSSC) 회의를 열고 **사이버 위기 대응실(Gabinete de Crise)을 '경보 모드(Modo de Alerta)'로 가동**했습니다. 회의는 대통령부 장관 안토니우 레이탕 아마루(António Leitão Amaro)가 주재했습니다.

- '경보 모드'는 포르투갈 국가 대응 계획의 **3단계 중 2단계**로, 대규모 사이버 위기·사건 대응 계획을 작동시키는 단계입니다. 실제 공격이 확인되기 전이라도 신뢰할 수 있는 징후가 있을 때 발동합니다.
- 회의 후 장관은 "공공·민간 시스템에서 탐지된 **취약점이 거의 1,000% 증가**했다"며 "보안 업데이트를 더 이상 받지 못하는 노후 장비를 시급히 교체해야 한다"고 말했습니다.
- 정부는 위협 악화의 배경으로 **"공격 목적의 인공지능 도구 확산·증식"**을 꼽았습니다.
- 납세 의무(11월분 IRS·IRC 원천징수, 인지세, IRS 3차 분납) 기한을 하루 연장하고 이자·벌금을 면제했습니다.
- 투자: 내년 예산에 **2,300만 유로** 증액, 8년간 **2억 6,000만 유로** 투자 계획.

### 같은 주의 다른 사건

포르투갈 최대 호스팅·도메인 등록 업체 `Dominios.pt`도 공격을 받아 고객 개인정보와 지원 티켓이 노출됐습니다. 회사는 시스템을 격리하고 비밀번호를 재설정하고 개인정보보호위원회(CNPD)에 통지했습니다.

## 몰타 — Bank of Valletta

몰타 최대 은행 `Bank of Valletta`는 12월 27일 의심 활동을 탐지하고 **인터넷·모바일 뱅킹을 예방 차원에서 중단**했습니다. 지점, ATM, 카드 결제는 계속 작동했습니다.

12월 28일 은행은 공지에서 이렇게 밝혔습니다.

> "**일부 고객 정보의 기밀성이 영향을 받았다.** 은행은 범위를 평가하고 있으며, 무단 거래나 잔액 변경의 증거는 없다."

은행은 관계 당국과 연락하고 있다고 덧붙였습니다. The Record는 "Bank of Valletta가 고객 정보의 기밀성에 영향을 준 사이버 사건을 겪었다고 확인했지만, 무단 거래는 발견되지 않았다고 강조했다"고 전했습니다. Bank of Valletta는 12월 27일 탐지, 12월 28일 확인이라는 시간선을 공개 문서로 남겼습니다.

다른 은행으로는 `APS Bank`가 해외에서의 온라인 서비스 접속을 제한했습니다. 12월 30일 몰타 금융서비스청(MFSA)과 몰타 중앙은행은 공동성명에서 "지난 분기 사이버 사건이 현저히 증가했다"면서도 은행들이 고객 자금이 "적절히 보호되고 있음"을 확인했다고 밝혔습니다.

## 독일 — Hanseatic Bank

함부르크에 있는 `Hanseatic Bank`(프랑스 소시에테 제네랄이 과반 지분 보유)는 이렇게 밝혔습니다.

> "지난주 우리는 **제3자 제공업체가 일으킨 IT 인프라의 이상(anomaly)**을 발견했다."

> "제한된 수의 고객의 개인 데이터에 영향을 준 사이버 사건을 확인했다."

은행은 그 제3자 제공업체의 이름을 공개하지 않았습니다. The Record는 "제3자 제공업체들은 프랑스와 이탈리아의 은행 서비스 장애에서도 책임이 지목됐지만, 유럽의 여러 은행은 침해를 신고하지 않고 서비스를 제한했다"고 정리했습니다.

## 함께 보기 — 유럽 은행 서비스 제한 사례

The Record와 각국 보도에서 이름이 확인된 사례를 모으면 다음과 같습니다.

| 은행 | 국가 | 조치 | 성격 |
| --- | --- | --- | --- |
| CSE(223개 은행 IT 컨소시엄) | 이탈리아 | 온라인·모바일 뱅킹 차단 | 공격 확인 |
| Bank of Valletta | 몰타 | 인터넷·모바일 뱅킹 중단 | 침해 확인 |
| APS Bank | 몰타 | 해외 접속 제한 | 제한 |
| BNG Bank | 네덜란드 | 포털 중단 | 보안 사고 |
| NIBC | 네덜란드 | 저축 플랫폼 중단(2차) | 제한 |
| ASN Bank | 네덜란드 | 신규 계좌 개설 중단 | 제한 |
| NWB Bank | 네덜란드 | 지급 업무 영업일 제한 | 예방 |
| CGD | 포르투갈 | 웹·앱·홈뱅킹 중단 | 예방 |
| Hanseatic Bank | 독일 | (제한된 고객 정보 영향) | 제3자 사건 |
| Beobank | 벨기에 | 즉시이체 중단(~1/4) | 제한 |
| Qonto | 프랑스 | 일부 서비스 중단, 22,000명 연결 차단 | Cegid 사건 여파 |
| Crédit Mutuel Arkéa | 프랑스 | (11월) 자체 계좌 송금 피해 | 침해 확인 |

The Record의 집계("6개국 최소 18개 은행")는 이보다 넓은 범위를 포함합니다. 개별 은행의 전체 목록은 공개되지 않았습니다.

## 확인된 것과 확인되지 않은 것

| 구분 | 내용 |
| --- | --- |
| **확인됨** | 유럽 6개국 최소 18개 은행의 서비스 제한(The Record). BNG Bank 보안 사고·포털 중단과 Wageningen 116명 미지급. NIBC·ASN·NWB의 조치. CGD 260만 디지털 고객 서비스 중단(12-19~23). 포르투갈 CSSC 경보 모드·취약점 약 1,000% 증가 발언·예산 계획. Bank of Valletta 기밀성 영향 확인·무단 거래 없음. MFSA·중앙은행 공동성명. Hanseatic Bank의 제3자 제공업체 사건. |
| **보도됨** | 네덜란드 개인정보 유출 신고 5,000건 이상. Dominios.pt 사건. APS Bank 해외 접속 제한. |
| **확인되지 않음** | 네덜란드 은행 사건 간 연관성(NCSC "명확하지 않음"). BNG 무단 접근 여부. 각 사건의 공격 주체. AI 관여 여부(은행들의 공식 확인 없음). 은행별 전체 목록. |

## 실무 체크리스트 — 은행·지급 인프라 사례에서

1. **"서비스 중단"이 곧 "지급 중단"이 되지 않게 하라.** BNG Bank가 멈추자 지자체가 수당을 현금으로 주는 일이 생겼습니다. 핵심 지급 업무에 대해 **대체 실행 경로**(타 은행, 현금, 수동 지급)를 미리 정하고 테스트합니다.
2. **공공·민간 공유 금융기관의 집중 위험을 계산하라.** 지자체 95%가 한 은행을 쓴다는 사실은 그 자체가 시스템 리스크입니다. 의존 비율과 대체 가능성을 문서화합니다.
3. **제3자 제공업체 이상을 조기 탐지하라.** Hanseatic Bank의 사건은 은행 자체 시스템이 아니라 제공업체의 이상에서 시작됐습니다. 공급자 연결 지점의 트래픽·접근 모니터링, 공급자 통지 SLA, 공급자 목록을 유지합니다.
4. **"경보 모드" 같은 사전 단계를 만들어 두라.** 포르투갈의 경보 모드는 실제 공격이 확인되기 전에 부서 간 조정·모니터링을 강화하는 단계입니다. 조직에도 "위협 징후 단계"의 대응 수준을 정해 두면, 위기가 커지기 전에 움직일 수 있습니다.
5. **노후 장비·미지원 소프트웨어를 부채 목록으로 관리하라.** 포르투갈 정부는 "보안 업데이트를 더 받지 못하는 노후 장비를 시급히 교체해야 한다"고 강조했습니다.
6. **고객 불안 대응 메시지를 준비하라.** "시스템이 오프라인이라는 것이 돈이 사라졌다는 뜻은 아니다"(네덜란드은행협회), "무단 거래 증거 없다"(Bank of Valletta) 같은 메시지를 신속히 내보낼 수 있도록 템플릿을 갖춥니다.

## 원문·출처

- [European banks shut off online services as cyberattacks surge](https://therecord.media/european-banks-shut-online-services-amid-ai-fears) — The Record, 2026-12-31
- [País em modo de alerta por temer novos ciberataques](https://www.jn.pt/nacional/artigo/pais-em-modo-de-alerta-por-temer-novos-ciberataques/18161873) — Jornal de Notícias, 2026-12-22
- [유럽 은행 18곳 온라인 서비스 제한…사이버 사고 2배 급증](https://www.etnews.com/20270101000037) — 전자신문, 2027-01-01
- [연말 AI 해킹에 뚫린 유럽…공공망·은행 줄줄이 마비](https://www.hani.co.kr/arti/international/international_general/1294612.html) — 한겨레, 2027-01-01
- [BNG Bank — verstoring bereikbaarheid Mijn BNG Bank](https://www.bngbank.nl/nieuws/verstoring-bereikbaarheid-mijn-bng-bank) — BNG Bank
- [NOS liveblog — sommige gemeenten kunnen geen uitkeringen betalen, cyberincident bij drie banken](https://nos.nl/liveblog/2645724-sommige-gemeenten-kunnen-geen-uitkeringen-betalen-cyberincident-bij-drie-banken) — NOS
- [NCSC: niet duidelijk of bankproblemen met elkaar verband houden](https://nieuws.nl/economie/ncsc-niet-duidelijk-of-bankproblemen-met-elkaar-verband-houden-STg3vO) — ANP/Nieuws.nl
- [ASN Bank tijdelijk geen rekeningen of verzekeringen voor nieuwe klanten](https://newsroom.asnbank.nl/asn-bank-tijdelijk-geen-rekeningen-of-verzekeringen-voor-nieuwe-klanten/) — ASN Bank
- [Waterschapsbank beperkt onlinebetalingen uit voorzorg](https://www.zeelandnet.nl/nieuws/waterschapsbank-beperkt-onlinebetalingen-uit-voorzorg) — ZeelandNet
- [Bank of Valletta — Company Announcement (PDF)](https://cdn.borzamalta.com.mt/download/announcements/BOV619.pdf) — Bank of Valletta, 2026-12-28
- [APS Bank halts overseas app access, bill payments amid cyberattack threats](https://timesofmalta.com/article/aps-halts-overseas-app-access-bill-payments-amid-cyberattack-threats.1139150) — Times of Malta
- [Joint statement by the Malta Financial Services Authority and the Central Bank of Malta](https://www.mfsa.mt/news-item/joint-statement-by-the-malta-financial-services-authority-and-the-central-bank-of-malta/) — MFSA, 2026-12-30
- [Hanseatic Bank — Informationen zum IT-Vorfall](https://www.hanseaticbank.de/informationen?itemId=19432) — Hanseatic Bank
- [Beobank zet instantbetalingen opnieuw uit tot en met 4 januari vanwege cyberaanvallen](https://techpulse.be/nieuws/509634/) — TechPulse
