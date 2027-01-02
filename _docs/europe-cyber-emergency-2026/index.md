---
title: 유럽 사이버 비상사태 시리즈 (2026.12)
date: 2027-01-02 10:00:00 +09:00
description: 2026년 12월 유럽은 은행과 공공 서비스를 스스로 인터넷에서 끊었습니다. 6개국 은행 18곳, 이탈리아 확인 피해 1,422건, ECB·ENISA 경고까지 — '선제 격리'라는 새 플레이북을 총괄합니다.
rightpanel: true
tags:
- AI보안
- 사이버비상사태
- 유럽
- 금융보안
- 선제격리
- 지능통제AIG
- 접근통제ACP
histories:
- date: 2027-01-02 10:00:00 +09:00
  description: 최초 게시
---

2026년 12월의 유럽은 "일단 인터넷에서 끊는다"는 선택을 반복했습니다. 크리스마스 연휴 동안 이탈리아의 은행 IT 컨소시엄 `CSE`(223개 은행, 약 500만 온라인 고객)가 온라인·모바일 뱅킹을 멈췄고, 프랑스 세무당국은 `impots.gouv.fr`을 1월 4일까지 닫았으며, 네덜란드 지자체 약 95%의 수당 지급을 처리하는 `BNG Bank`는 포털을 내렸습니다. The Record는 최근 2주간 **유럽 6개국 최소 18개 은행**이 온라인 서비스를 제한했다고 보도했습니다.

미국에서 실업보험 포털이 멈추고 주지사들이 비상사태를 선포하던 같은 시기, 유럽에서는 은행과 정부가 **패치를 기다리지 않고 서비스를 먼저 닫는** 쪽으로 무게추가 옮겨졌습니다. 그 배경에는 "패치 공개에서 악용까지 13시간"이라는 기록이 있습니다.

이 시리즈는 프랑스, 이탈리아, 네덜란드·포르투갈·몰타·독일, 그리고 ECB·ENISA 경고와 벨기에·영국·슬로바키아·그리스의 대응을 네 편으로 나눠 정리합니다. **유럽 각국의 개별 공격이 단일 행위자의 소행이라고 확인한 당국은 없다**는 점도 처음부터 분명히 해 둡니다.

<!--more-->

## 이 시리즈를 읽는 방법

- **총괄편(이 글)** — 10개국의 상황을 한 표로 비교하고, 12월의 타임라인·숫자·공통 패턴·확인되지 않은 것을 정리합니다.
- **1탄 프랑스** — C4의 에이전트형 공격 경고와 국세청·France Titres·내무부의 잇단 선제 중단.
- **2탄 이탈리아** — 피해 1,422건(전년 137건), 취약점 악용 비중 7.1%→60.6%, CSE 사건.
- **3탄 네덜란드·포르투갈·몰타·독일** — 은행 18곳이 문을 닫은 현장.
- **4탄 ECB·ENISA와 벨기에·영국·슬로바키아·그리스** — 감독당국의 경고, 영국 DWP·NCSC, 벨기에 세무당국·bpost.

## 한눈에 보는 12월 — 10개국 상황

| 국가 | 시기 | 무엇이 멈췄거나 침해됐나 | 성격 |
| --- | --- | --- | --- |
| **프랑스** | 12-21~31 | C4 경고(12-21) → 토지대장 침해 확인(12-23) → 내무부 업무폰 관리 시스템 중단(12-24) → 하원·선거 정보 사이트 장애(12-29~30) → France Titres 운전면허 신청 중단(12-30) → DGFiP 세무 사이트 `impots.gouv.fr` 중단(12-31, 1-4까지) | 침해 확인 + **예방 중단** |
| **이탈리아** | 12-24~30 | CSE(223개 은행·약 500만 고객) 온라인·모바일 뱅킹 차단, 정부 확인 피해 1,422건(10-1~12-28), Garante 신고 2,500건 이상 | 침해 확인(공격자 주장 일부 미검증) |
| **네덜란드** | 12월 하순 | BNG Bank 포털 중단(지자체 약 95% 수당 지급), Wageningen 116명 주간 수당 미지급, NIBC·ASN Bank·NWB Bank 제한 | 보안 사고 조사 중 + 예방 제한 |
| **포르투갈** | 12-19~23 | 국영 최대 은행 CGD(약 260만 디지털 고객) 웹·홈뱅킹·앱 중단, 정부 '경보 모드' 가동 | 예방 중단(침해 증거 없음) |
| **몰타** | 12-27~28 | Bank of Valletta 인터넷·모바일 뱅킹 중단, 일부 고객 정보 기밀성 영향 확인. APS Bank 해외 접속 제한 | 침해 확인(무단 거래 없음) |
| **독일** | 12월 하순 | Hanseatic Bank, 제3자 제공업체 사건으로 제한된 고객 개인정보 영향 | 침해 확인 |
| **벨기에** | 12-18~22 | 연방재무부(FPS Finance) 약 60만 명 정보 유출, bpost 29만 2천 명 신분증 데이터 유출, Beobank 즉시이체 중단 | 침해 확인 + 예방 제한 |
| **영국** | 11-26~12-31 | DWP 복지·연금 서비스 오프라인(AI-enabled 확인), Ryanair 50만 명, Sainsbury's, Eurostar, Fidelity, Vodafone 2만 5천 명 미만, NCSC 경고(12-31) | 침해 확인 + 예방 차단 |
| **슬로바키아** | 12-30 | 정부청사 일부 서비스 오프라인 | **예방 중단** — AI 증거 없음 |
| **그리스** | 12-04~10 | 정보시스템 총사무국 공격, 12-09 디지털 서비스 몇 시간 오프라인·긴급 업그레이드, OTP·비밀번호 정책 강화 | 침해 시도(유출 증거 없음) |

### 표에 다 담지 못한 2026년 12월의 다른 사건들

- **폴란드**: 12월 17일 에너지 기업 `Orlen`이 공격받아 주유소 카드 결제가 중단되고 리투아니아(주유소 30곳)·슬로바키아 주유소가 일시 폐쇄됐습니다. 가스 거래가 중단되고 Płock 정유소는 IT 시스템에서 분리됐습니다. 같은 날 `Tauron`도 별도 사건을 공개했습니다. 당국은 두 사건의 연관성을 확인하지 않았습니다.
- **스페인**: 국영 철도 `Renfe`가 12월 11일 시작된 침입으로 12월 13일 회원 데이터(이메일·전화번호·해시된 비밀번호·멤버십 번호)가 유출됐다고 12월 18일 통지했습니다. 결제 카드·신분증 번호는 영향 없다고 밝혔습니다.
- **체코**: 12월 중순 내무부 공격으로 여권·신분증·운전면허 발급이 일시 중단됐습니다.
- **크라쿠프(폴란드)**: 크리스마스 연휴 시청 공격으로 시민 대상 전자 서비스 대부분이 차단됐습니다.
- **벨기에 프랑스어 공동체**: 12월 마지막 주말 대규모 사건으로 IT 시스템·공공 서비스가 중단됐습니다.
- **프랑스 민간**: `Leclerc`(충성카드 약 1,600만 가구), `Fnac Darty`(12-21, 애플리케이션 취약점 악용), 회계·급여 소프트웨어 `Cegid` 공격으로 온라인 은행 `Qonto`가 일부 서비스를 중단하고 약 22,000명의 연결을 끊었습니다. 11월에는 `Crédit Mutuel Arkéa`가 제3자 제공업체 플랫폼을 경유한 공격으로 은행 자체 계좌에서 약 1억 1,800만 유로 규모가 빠져나갔습니다(은행은 "규모만 확인", 일부는 회수).
- **이탈리아 민간**: 결제업체 `Nexi`가 12월 10일 탐지한 접근을 12월 21일 공개(약 42,000건 거래 카드 데이터, 일부 CVV 포함 — 보도 집계). 12월 15일에는 랜섬웨어 그룹 `Emperador`가 Gucci·Prada·Loro Piana·Brunello Cucinelli를 유출 사이트에 올려 몸값 총 155만 달러를 요구했습니다(기업 확인 전 주장).
- **벨기에 소매**: `IKEA` 벨기에가 12월 23일 약 93만 5천 명 고객 정보 노출을 통지했다는 집계가 있습니다(벨기에 보안 분석가 정리 기준).

## 타임라인 — 2026년 11월 26일부터 2027년 1월 4일까지

| 날짜 | 사건 |
| --- | --- |
| 11-26 | 영국 DWP, 복지·연금·PIP 온라인 서비스 오프라인(AI-enabled 공격 확인). 약 일주일 뒤 대부분 복구. |
| 12-04 | 그리스 정보시스템 총사무국(ΓΓΠΣΨΔ) 공격 탐지. |
| 12-08 19:00 | 마이크로소프트 .NET `CVE-2026-142748`(NemesIIS) 패치 공개. |
| 12-09 08:30 | 프랑스 C4, 이 취약점의 악용 시도 관측(패치 후 약 13.5시간). 같은 날 ECB 부의장 엘더슨, "주요 사고 약 40%가 제3자 제공업체에서 시작" 연설. 그리스, 21:00~00:00 긴급 업그레이드. |
| 12-10 | 그리스, 추가 보안 조치 발표. CNIL, DGFiP에 6개월 시정명령 공개. 이탈리아 Nexi 접근 탐지. |
| 12-11 | Ryanair, 결제대행 `APEXX` 침해로 약 50만 명 정보 유출 공지. 스페인 Renfe 침입 시작(추정). |
| 12-13 | Renfe, 회원 데이터 유출(12-14 탐지). |
| 12-15 | Sainsbury's Food to Order 침해 공지. 이탈리아 명품 4사 대상 `Emperador` 몸값 요구. |
| 12-17 | Eurostar 공격(제3자 공급업체 앱). 폴란드 Orlen·Tauron 사건. 영국 BoE 총재, 재무위원회에 서한. |
| 12-18 | ENISA·EU CSIRTs Network·Europol 공동성명. 벨기에 연방재무부 피해 공개. bpost 침입 탐지(저녁). Renfe 통지. |
| 12-19 | 포르투갈 CGD 공격(토요일). |
| 12-20~21 | 프랑스 Leclerc·Fnac Darty 공지. 포르투갈 CSSC '경보 모드' 가동(12-21). ECB 투오미넨 위원 인터뷰(12-21). 프랑스 C4 보고서(12-21). |
| 12-22 | Vodafone 사건(12-22). bpost, 29만 2천 명 신분증 데이터 유출 확인(12-22). |
| 12-23 | 프랑스 Fidelity International 통지. 포르투갈 CGD 복구. 프랑스 새 사이버보안법 서명. DGFiP 토지대장 침해 탐지. |
| 12-24 | 프랑스 내무부, 업무용 휴대폰 관리 시스템 중단. |
| 12-27 | 몰타 Bank of Valletta 인터넷·모바일 뱅킹 중단. Vodafone 공개. |
| 12-28 | Bank of Valletta, 일부 고객 정보 기밀성 영향 확인. |
| 12-29~30 | 프랑스 하원 공식 사이트·선거 정보 사이트 장애. 프랑스 France Titres 운전면허 신청 중단(12-30 저녁). 이탈리아 팔라초 키지 긴급 회의(12-30). 슬로바키아 정부청사 예방 조치(12-30). |
| 12-31 | 프랑스 DGFiP, `impots.gouv.fr` 포함 온라인 서비스 중단(1-4 오전까지). 영국 NCSC, "AI 공세 역량의 큰 변화" 블로그 발표. |
| 01-04 | DGFiP·CSE·Beobank 등 서비스 재개 예정일. |

## "선제 격리" — 이번 달의 새 플레이북

이번 달 유럽 대응에서 가장 눈에 띄는 변화는 **"침해를 확인한 뒤 막는다"에서 "확실하지 않으면 먼저 끊는다"로 바뀐 것**입니다.

- 프랑스 총리 세바스티앵 르코르뉘는 12월 30일 이렇게 말했습니다. "공격이 탐지되면, 취약점을 고치고 공격 확산을 막을 때까지 **일시적으로 디지털 서비스를 중단하는 것을 주저하지 않는다**. 우리는 이런 일시적 중단을 받아들여야 한다. 훨씬 큰 피해를 막기 때문이다."
- 프랑스 사이버위기조정센터(C4)는 12월 21일 보고서의 첫 번째 권고로 **"지체 없이 모든 정보시스템을 인터넷에서 격리할 수 있도록 하라"**를 꼽았습니다.
- 슬로바키아 정부청사는 공격의 영향을 아직 특정하지 못한 채 일부 서비스를 내렸고, 포르투갈 CGD는 침해 증거가 없는 상태에서 웹·앱·홈뱅킹을 중단했습니다.

왜 이렇게까지 합니까? 답은 **속도**입니다. C4 보고서는 `CVE-2026-142748`의 패치가 12월 8일 19시에 공개됐고, 다음 날 오전 8시 30분부터 악용 시도가 관측됐다고 기록했습니다. 이탈리아 정부는 "에이전트형 AI는 몇 초 만에 취약점을 찾는다 — 인간이 개입하는 데 필요한 시간보다 훨씬 짧다"고 썼습니다. 미국 주지사들의 표현을 빌리면 "어제의 플레이북으로는 내일의 위협과 싸울 수 없다"는 것입니다.

## 숫자로 보기

| 항목 | 수치 | 출처 |
| --- | --- | --- |
| 12월 유럽에서 온라인 서비스를 제한한 은행 | 6개국 최소 18곳 | The Record, 12-31 |
| ECB에 보고된 은행권 사이버 사고 | 2026년 90건 vs 2025년 45건 | ECB 투오미넨 위원, Handelsblatt 12-21 |
| 주요 사고 중 제3자 제공업체에서 시작한 비율 | 약 40% | ECB 엘더슨 부의장, 12-09 |
| 이탈리아 확인 피해 사고 | 10-01~12-28 1,422건(전년 137건). 12-23~28 101건(전년 6건) | 이탈리아 정부, 12-30 |
| 이탈리아 취약점 악용 비중 | 7.1% → 60.6% | 이탈리아 정부, 12-30 |
| 이탈리아 개인정보보호청 신고 | 11-01 이후 2,500건 이상(2025년 연간 초과) | Garante(보도 인용) |
| 네덜란드 개인정보 유출 신고 | 올해 5,000건 이상(전년 대비 2배 이상) | 한겨레(네덜란드 당국 인용) |
| 포르투갈 탐지 취약점 증가 | 거의 1,000% | 포르투갈 정부, 12-21 |
| 벨기에 연방재무부 유출 | 약 60만 명(약 2만 7천 명은 주소·계좌번호 포함) | 벨기에 재무부 |
| bpost 유출 | 29만 2천 명 신분증 데이터 + B2B 10만 건 | bpost |
| Ryanair 유출 | 약 50만 명(이름·연락처·예약번호) | Ryanair |
| 포르투갈 CGD | 디지털 고객 약 260만 명 영향 | JN |
| 이탈리아 CSE | 223개 은행, 약 500만 온라인 고객 | The Record·이탈리아 정부 |
| 패치 공개 → 악용 관측 | 12-08 19:00 → 12-09 08:30 (약 13.5시간) | C4 보고서 |
| 오픈웨이트 모델이 프론티어 역량에 도달하는 지연 | 4~6개월 (2027년 중 가능성) | 영국 NCSC, 12-31 |

## 공통 패턴 — 유럽판

1. **금융권이 첫 번째 표적**이었습니다. 은행, 보험, 결제, 금융 IT 제공업체가 이탈리아 정부가 지목한 주요 표적입니다.
2. **제3자 제공업체가 사고의 출발점**이 됐습니다. ECB는 주요 사고의 약 40%가 제3자에서 비롯됐다고 했고, CSE(은행 IT), Cegid(회계 소프트웨어), APEXX(결제대행), Brandt Information Services(미국 사례)처럼 "공급자의 공급자"가 반복해서 등장했습니다.
3. **선제 격리**가 기본값이 됐습니다. 침해가 확인되지 않은 시스템도 먼저 내렸습니다.
4. **정부가 직접 나섰습니다.** 프랑스 C4, 이탈리아 팔라초 키지 긴급 회의·상설 war-room, 포르투갈 경보 모드, 벨기에 CCB, 영국 NCSC·BoE가 경고와 조치를 발표했습니다.
5. **"AI"라는 표현의 증거 수준은 나라마다 다릅니다.** 프랑스 C4·이탈리아 정부·ENISA는 에이전트형 AI를 명시했고, 슬로바키아는 AI 증거가 없다고 밝혔으며, 그리스는 "패턴이 AI 도구와 유사하지만 특정 도구는 확인하지 못했다"고 했습니다. 각 글에서 이 차이를 구분해 적었습니다.

## 확인된 것, 보도된 것, 확인되지 않은 것

| 구분 | 내용 |
| --- | --- |
| **확인됨(정부·기업 발표)** | 은행 18곳의 서비스 제한(보도 집계). 프랑스 DGFiP·France Titres·내무부의 중단과 시기. 이탈리아 정부의 1,422건·101건·60.6% 통계. ECB 90건·40% 제3자. ENISA 공동성명. 벨기에 연방재무부 60만 명, bpost 29만 2천 명. Ryanair 50만 명. Bank of Valletta 기밀성 영향 확인. CGD 260만 고객 서비스 중단. DWP AI-enabled 공격. NCSC·BoE 경고. |
| **보도됨** | CSE CEO의 "싱가포르·극동에서 AI를 통해 공격" 발언(CSE 공식 성명 아님). Garante 2,500건 이상(DIRE 인용). 명품 4사 대상 `Emperador` 몸값 요구(기업 확인 전 주장). Vodafone 피해 규모·항목. |
| **확인되지 않음** | **유럽 각국의 개별 공격이 단일 행위자·단일 도구에서 비롯됐다는 확인.** 네덜란드 NCSC는 네덜란드 은행 사건 간 연관성이 "명확하지 않다"고 밝혔고, 폴란드는 Orlen·Tauron 연관 정보가 없다고 했습니다. 각 사건의 공격 주체. 프랑스 C4가 언급한 에이전트형 도구들의 실제 사용 주체와 규모. |

> "AI가 공격했다"는 말은 이제 2026년 12월의 공통 언어가 됐지만, 그 말이 가리키는 증거의 무게는 사건마다 다릅니다. 이 시리즈는 "정부가 그렇게 평가했다", "기업이 그렇게 밝혔다", "언론이 그렇게 보도했다"를 구분해서 읽도록 정리했습니다.

## 보안·인프라 팀을 위한 실무 체크리스트

1. **'인터넷에서 끊는 스위치'를 실제로 만들어 두라.** 시스템 단위로 인터넷 노출을 즉시 차단할 수 있는 절차·권한·연락망을 문서화하고 모의훈련합니다. 프랑스 C4의 첫 번째 권고이자, CGD·BNG·CSE·DGFiP가 택한 대응입니다.
2. **패치 SLA를 시간 단위로 재정의하라.** 공개 취약점은 13시간 만에 악용 시도가 관측됐습니다. 인터넷 노출 자산의 패치·완화 목표를 시간 단위로 정하고, 주말·야간 대응 체계를 만듭니다.
3. **인터넷 노출을 줄여라.** 관리자 인터페이스, 원격 접근, 데이터베이스, 산업 제어 시스템을 VPN·필터링 뒤로 옮기거나 아예 닫습니다. 불필요한 인터넷 노출은 공격면일 뿐입니다.
4. **제3자 공급자의 사고 대응 약속을 계약으로 확인하라.** ECB와 The Record가 반복해 지적한 것은 "가장 약한 고리"입니다. 공급자에게 사고 시 통지 시간, 조사 인력 투입 시간, 대체 인력·대체 벤더, DORA가 요구하는 종료·전환 계획을 문서로 받아 두세요.
5. **AI 에이전트·자동화의 권한과 행위를 통제하라.** ENISA는 AI가 "조언자"에서 "운영자"로 이동했고, 취약점 탐색·패치에서 작동하는 익스플로잇 생성·과도한 권한·노출된 비밀 악용까지 한다고 경고합니다. 사내 에이전트에도 최소 권한, 비밀 관리, 행동 로그, 킬스위치가 필요합니다.
6. **이상 행동 탐지를 '인간보다 빠른 속도'에 맞춰라.** 비밀번호 스프레이, 몰아치다 멈추는(burst) 패턴, 지나치게 빠른 연속 행동이 에이전트형 공격의 단서입니다. 업무 시간·지역 제한, 행동량 제한(rate limit), 자동 대응을 붙입니다.
7. **대민·고객 대체 채널과 커뮤니케이션을 준비하라.** 서비스가 멈출 때 고객이 어디로 가야 하는지(지점·ATM·전화·현금), 어떤 피싱이 예상되는지, EBT·카드 같은 수단의 PIN 차단·재발급 절차까지 미리 문서로 둡니다.
8. **이사회·경영진 보고용 지표를 정하라.** ECB에 보고되는 사고 수, 제3자 비중, 패치 소요, 격리 훈련 결과를 정기 보고 지표로 만듭니다. 경영진의 언어와 감독당국의 언어가 같아야 예산이 나옵니다.

## 시리즈 목차

{% assign eu_series_docs = site.docs | where: 'label', '유럽 사이버 비상사태 시리즈' | sort: 'toc' %}

<ol class="entry-card__list">
{% for series_entry in eu_series_docs %}
  <li><a href="{{ series_entry.url | prepend: site.baseurl }}">{{ series_entry.title }}</a>{% if series_entry.date %} · {{ series_entry.date | date: "%Y.%m.%d" }}{% endif %}<br><small>{{ series_entry.description }}</small></li>
{% endfor %}
</ol>

## 원문·출처

**공동·감독당국**

- [Joint statement on the increased level of cyber threat activities across the Union](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union) — ENISA / EU CSIRTs Network / Europol, 2026-12-18
- [Menace associée aux environnements agentiques offensifs et recommandations (CERTFR-2026-CTI-011)](https://www.cert.cyber.gouv.fr/cti/CERTFR-2026-CTI-011/) — CERT-FR / C4, 2026-12-21
- [Attacchi cyber ai danni di soggetti pubblici e privati, riunione a Palazzo Chigi](https://www.governo.it/it/articolo/attacchi-cyber-ai-danni-di-soggetti-pubblici-e-privati-riunione-palazzo-chigi/33382) — Presidenza del Consiglio dei Ministri, 2026-12-30
- [A major step change in AI's offensive cyber capability demands a response](https://www.ncsc.gov.uk/sites/default/files/2026-12/A-major-step-change-in-AIs-offensive-cyber-capability-demands-a-response_0.pdf) — UK NCSC, 2026-12-31
- [Letter from the Governor to Dame Meg Hillier — 17 December 2026](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-governor-to-dame-meg-hillier-17-december-2026) — Bank of England, 2026-12-17
- [Cyber and Operational Resilience Stress Test (CORST) — 2027 프론티어 AI 시나리오](https://www.bankofengland.co.uk/stress-testing/cyber-stress) — Bank of England
- [ECB Banking Supervision — speech by Frank Elderson (40% third-party)](https://www.bankingsupervision.europa.eu/press/speeches/date/2026/html/ssm.sp261209~f9285d8a10.en.html) — ECB, 2026-12-09
- [ECB Banking Supervision — interview with Anneli Tuominen](https://www.bankingsupervision.europa.eu/press/interviews/date/2026/html/ssm.in261221~7ac61f793e.es.html) — ECB, 2026-12-21
- [ESRB: systemic cyber risk assessment raised to "severe"](https://www.esrb.europa.eu/news/pr/date/2026/html/esrb.pr260707~4e1b68241a.en.html) — ESRB, 2026-07

**보도**

- [European banks shut off online services as cyberattacks surge](https://therecord.media/european-banks-shut-online-services-amid-ai-fears) — The Record, 2026-12-31
- [France pulls the plug on state websites amid 'unprecedented' hacks](https://therecord.media/france-cyberattacks-website-offline) — The Record, 2026-12-31
- [Slovakia confirms cyberattack on government systems](https://therecord.media/slovakia-cyberattack-government-office) — The Record, 2026-12-30
- [Poland's Orlen and Tauron report cyber incidents](https://therecord.media/poland-orlen-tauron-cyber-incidents-disruptions) — The Record, 2026-12-18
- [Europe cyberattack wave in December 2026](https://www.cybersecuritydatabase.org/en/reports/europe-cyberattack-wave-december-2026/) — Cybersecurity Database, 2027-01-01 기준
- [유럽 덮친 사이버 공격…이탈리아선 피해 10배 이상 급증](https://www.yna.co.kr/view/AKR20261231151200109) — 연합뉴스, 2026-12-31
- [유럽 세무당국·은행 줄줄이 해킹…ECB "현금 챙겨라"(종합)](https://www.yna.co.kr/view/AKR20261221163751082) — 연합뉴스, 2026-12-21
- [연말 AI 해킹에 뚫린 유럽…공공망·은행 줄줄이 마비](https://www.hani.co.kr/arti/international/international_general/1294612.html) — 한겨레, 2027-01-01
- [유럽 은행 18곳 온라인 서비스 제한…사이버 사고 2배 급증](https://www.etnews.com/20270101000037) — 전자신문, 2027-01-01
