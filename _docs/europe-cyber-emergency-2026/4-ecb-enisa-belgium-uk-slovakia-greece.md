---
title: "4탄. ECB·ENISA 경고와 벨기에·영국·슬로바키아·그리스"
version: v1.0
description: "ECB는 은행 사고가 90건으로 두 배가 됐고 40%는 제3자에서 시작됐다고 밝혔습니다. ENISA·유로폴은 AI가 '조언자'에서 '운영자'로 이동했다고 경고했습니다. 벨기에·영국·슬로바키아·그리스의 12월을 정리합니다."
date: 2026-12-31 11:00:00 +09:00
layout: page
toc: 4
categories: security
label: 유럽 사이버 비상사태 시리즈
comments: true
rightpanel: true
badges:
- type: info
  tag: 사례분석
tags:
- 사이버비상사태
- ECB
- ENISA
- 벨기에
- 영국
- 슬로바키아
- 그리스
histories:
- date: 2027-01-02 10:40:00 +09:00
  description: 최초 게시
---

2026년 12월 9일, 유럽중앙은행(ECB) 감독위원회 부의장 프랭크 엘더슨은 연설에서 이렇게 말했습니다. "회복탄력성은 사슬에서 가장 약한 고리만큼만 강하다." 그리고 12월 18일, ENISA·EU CSIRT 네트워크·유로폴은 공동성명에서 "AI의 사용이 조언자에서 **운영자**로 이동했다"고 선언했습니다. 감독당국과 규제기관은 먼저 움직였고, 벨기에·영국·슬로바키아·그리스는 각자의 방식으로 12월을 보냈습니다.

<!--more-->

## 한눈에 보기

- **ECB** — 2026년 은행권 사이버 사고 신고 **90건**(2025년 45건의 2배). 주요 사고 약 **40%**가 제3자 제공업체에서 시작. 감독위원은 현금 보유를 권고하고 AI를 "게임 체인저"로 불렀습니다.
- **ENISA·EU CSIRTs Network·유로폴(12-18)** — AI가 조언자에서 운영자로 이동. **AI 지원 공격 프레임워크(AOF)**가 다단계 작전 수행. 마이크로소프트 .NET `CVE-2026-142748` 캠페인 언급. "속도와 규모의 패러다임 전환."
- **벨기에** — 연방재무부(FPS Finance) 약 **60만 명** 정보 유출, `bpost` **29만 2천 명** 신분증 데이터 유출. 사이버보안센터(CCB) 국장 "필수 데이터는 이미 도난됐다고 가정하라."
- **영국** — DWP가 11월 26일 서비스를 내렸고 총리는 "AI 도구를 활용한 공격"이라고 확인. Ryanair 50만 명, Sainsbury's, Eurostar, Fidelity, Vodafone 2만 5천 명 미만. NCSC는 12월 31일 "AI 공세 역량의 큰 변화"를 경고. BoE는 2027 스트레스 테스트에 프론티어 AI 시나리오를 넣었습니다.
- **슬로바키아** — 12월 30일 정부청사가 예방 차원에서 일부 서비스를 내렸습니다. AI 사용의 공개 증거는 없습니다.
- **그리스** — 12월 4일 공격 탐지. 12월 9일 디지털 서비스를 몇 시간 내리고 긴급 업그레이드. AI 패턴과 유사하다는 평가는 있었지만 특정 도구는 확인하지 못했습니다.

## ECB — 두 배로 늘고, 40%는 제3자에서

### 숫자

- ECB 감독위원회 위원 **아넬리 투오미넨(Anneli Tuominen)**은 12월 21일 공개된 독일 경제지 `Handelsblatt` 인터뷰에서 "은행들이 2026년 ECB에 **90건의 사이버 사고**를 보고했고, 이는 지난해 같은 기간의 두 배"라고 말했습니다. 하반기에 급증했다고 했습니다.
- ECB 감독위원회 부의장 **프랭크 엘더슨(Frank Elderson)**은 12월 9일 연설에서 "중요 은행들이 보고한 주요 사고의 약 **40%가 제3자 제공업체에서 시작됐다**"고 밝혔습니다. 그가 남긴 문장은 이 한 줄입니다.

> "회복탄력성은 사슬에서 가장 약한 고리만큼만 강하다."

### 투오미넨 인터뷰의 다른 문장들

- "우리는 **완전히 다른 속도와 훨씬 더 큰 규모**의 공격에 대비해야 한다는 것이 분명하다."
- "누구도 자기 돈이 사라질까 봐 겁낼 필요는 없다. 그러나 은행 고객들은 더 많은 지연과 장애에 대비해야 한다." — 현금을 준비하라는 권고의 맥락입니다.
- AI를 두고 "게임 체인저(game changer)"라고 표현했습니다.

### 다른 감독당국의 움직임

- **유럽시스템위험위원회(ESRB)**는 2026년 프론티어 AI 모델에 관한 경고와 함께 시스템적 사이버 위험 평가를 **"elevated"에서 "severe"로 상향**했습니다(2026년 7월).
- **이탈리아 중앙은행**은 감독 대상 기관에 12월 31일까지 공식 사이버 방어 강화 계획을 제출하도록 요구했습니다.
- **영국 중앙은행(BoE)**의 2027년 사이버·운영 회복탄력성 스트레스 테스트(CORST)는 **프론티어 AI가 관련된 운영 중단** 시나리오를 사용합니다. 참가 기관은 2027년 여름, 결과 발표는 2027년 4분기 예정이며 자발적 참여입니다.

## ENISA·EU CSIRT 네트워크·유로폴 공동성명 (12월 18일)

공동성명의 핵심 문단을 번역하면 이렇습니다.

> "특히 다단계 작전을 수행할 수 있는 **AI 지원 공세 프레임워크(AI-enabled offensive frameworks, AOF)**의 등장과 접근성 증가는 공세적 사이버 역량의 중요한 발전이며, 특정 악의적 활동의 속도·규모·접근성을 높일 가능성이 있다."

> "AI의 사용은 주로 리서치·코드 생성·콘텐츠 생성을 돕는 **조언자** 역할에서, 공격 수명주기 안에서 **다단계 작업을 수행하는 운영자** 역할로 이동하고 있으며, 인간의 감독은 줄어들고 있다. AI는 대규모 취약점 탐색에 쓰였을 뿐 아니라 **공개된 패치로부터 작동하는 익스플로잇을 생성**하는 데에도 쓰였다. 또한 이런 프레임워크는 설정 오류, 과도한 사용자 권한, 노출된 비밀(secrets)을 악용할 수 있다."

> "이는 **공격자 측의 인간 운영 한계가 줄어들기 시작하면서 속도와 규모의 패러다임 전환**이 될 수 있다."

공동성명은 최근 사례로 "마이크로소프트 .NET Framework의 인터넷 정보 서비스(IIS) 서버 취약점 `CVE-2026-142748`(EUVD-2026-149816)을 악용한 유행 캠페인"을 들었습니다. 그리고 "AI 지원 공세 프레임워크는 이미 EU에서 사용됐고 여러 회원국이 관련 사건에 대응하고 있다"고 명시했습니다. EU CSIRT 네트워크 의장은 "자동화된 취약점 탐색·악용의 발전이 **일시적 증가가 아니라 지속적인 운영 수요 증가**를 가져올 수 있다"고 경고했습니다.

성명은 또한 **AI를 활용하는 방어 프레임워크**를 포함한 대비를 촉구하고, 관련 지침으로 CERT-EU의 "From Penetration Testing to Cyber Threat: Beware of ARTEX", "AI-driven attacks are here. Close the doors before the break", ENISA의 초안 기술 권고를 안내했습니다. 정책적으로는 2026년 9월 11일부터 시행된 **사이버복원력법(CRA) 단일 신고 플랫폼**과 NIS2의 사고 보고 의무를 언급했습니다.

## 벨기에 — 세무당국 60만 명, bpost 29만 2천 명

### 연방재무부(FPS Finance)

벨기에 연방재무부는 12월 18일 공격 사실을 공개했습니다. 요약하면 이렇습니다.

- **약 60만 명**의 납세자 정보가 유출됐습니다. 약 2만 7천 명은 주소와 **계좌번호**까지 포함됐습니다(2020년 중반 이전 파일).
- 공격자는 이미 **국가등록번호나 이름**을 갖고 있었고, 이를 키로 며칠간 데이터 교환 질의를 했습니다(대변인 프란시스 아딘스). 재무부는 해당 데이터 교환을 차단했습니다.
- 유출된 데이터만으로는 은행 계좌·`itsme` 계정에 접근하거나 신분증을 쓸 수는 없지만, "다른 출처의 정보와 결합하면 표적 사기 시도를 더 믿게 만들 수 있다"고 당국은 경고했습니다.
- 재무부는 사이버보안센터(CCB), 개인정보보호당국(DPA), 연방경찰에 통지하고, 12월 21일부터 `eBox`(정부 디지털 우편함)와 우편으로 개별 통지했습니다.
- 재무부가 보유한 데이터가 700만 명 이상이므로, 유출은 **약 12명 중 1명꼴**에 해당합니다(유럽 언론 집계).
- 벨기에 재무부는 같은 해 10월에도 전산망 공격으로 세금 포털 접속을 차단한 적이 있습니다.

### bpost

벨기에 우편·택배 공기업 `bpost`는 12월 18일(금) 저녁 침입을 탐지했습니다. 웹숍과 발송 라벨 도구가 멈추면서 크리스마스 성수기 배송에 차질이 생겼습니다. 12월 22일 bpost는 다음을 확인했습니다.

- **`Sign4Me`**(등기우편 수령) 서비스를 이용한 시민 **292,000명의 신분증 데이터**가 유출됐습니다. `itsme`로 인증한 사용자는 영향을 받지 않았습니다.
- 별도의 B2B 데이터베이스 약 **100,000건**(이름·업무 이메일·업무 주소)도 유출됐습니다. 다만 이 데이터베이스는 우편·택배 운영 시스템과 직접 연결되지는 않습니다.
- 회사는 CCB·DPA·연방경찰(사이버범죄수사대)에 통지하고 영향받은 사람에게 직접 연락했습니다.
- 일부 유통업체는 bpost와의 디지털 연결을 끊고 일부 배송을 다른 택배사로 돌렸습니다.

벨기에 CCB 국장 **미겔 더 브뤼커(Miguel De Bruycker)**는 "**필수 데이터는 이미 도난당했다고 가정하라**"고 공개적으로 말했습니다. 벨기에에서는 12월 한 달에만 55건의 사건이 공개됐고, 그중 절반 이상에서 데이터 유출이 확인되거나 가능성이 있다고 벨기에 보안 분석가가 정리했습니다(현지 집계).

### 그 밖의 벨기에 사건

- `Beobank`(크레디뮈튀엘 계열)는 연휴 기간 **즉시이체를 중단**하고 1월 4일까지 이어 갔습니다.
- 벨기에 프랑스어 공동체(Fédération Wallonie-Bruxelles)는 12월 마지막 주말 **대규모 사이버 사건**으로 여러 IT 시스템과 공공 서비스가 중단됐다고 공개했습니다.

## 영국 — DWP에서 NCSC·BoE까지

### DWP (11월 26일)

영국 최대 부처인 **노동연금부(DWP)**는 11월 26일 일부 복지·연금 시스템을 오프라인으로 내렸습니다. 연금 청구, `Universal Credit`, `Personal Independence Payment(PIP)` 포털을 쓸 수 없었습니다.

앤디 번햄(Andy Burnham) 총리는 의회에서 이렇게 말했습니다.

> "공격이 드러났을 때 관찰된 활동의 속도와 성격은 **이것이 AI 도구를 활용해 가능해진 공격**이라는 것을 보여 줍니다. 우리는 이 시나리오에 대비하고 있었고, 숙련된 계획을 실행해 서비스를 예방 차원에서 내렸습니다."

정부는 헬프라인 운영을 위해 직원 **600명**을 추가 투입했습니다. 대부분의 서비스는 약 일주일 뒤 복구됐고, 정부는 "지급 지연은 없었고 고객 데이터 유실의 증거도 없다"고 밝혔습니다. 총리는 모든 정부 부처의 사이버 방어를 검토하라고 지시했습니다.

### 연말 민간 공격 — 결제대행·공급자 앱이 입구

| 대상 | 시기 | 내용 |
| --- | --- | --- |
| `Ryanair` (+ `Jet2`, `Virgin Atlantic`) | 12-11 | 제3자 결제대행 **`APEXX`** 침해. Ryanair 약 **50만 명**의 이름·연락처·예약번호 유출(결제 정보 없음). Jet2 7만 5천 명(23명 결제 정보 접근), Virgin Atlantic 약 100명. APEXX는 "최근 보안 사건을 식별해 신속히 봉쇄했다"고 밝혔고, 완전 해결까지 Ryanair 결제를 처리하지 않았습니다. |
| `Sainsbury's` | 12-15 | 크리스마스 음식 사전주문 사이트 `Food to Order` 침해. 이름·이메일·자택 주소·전화번호가 접근됐을 수 있음. 비밀번호·Nectar·카드 번호·주문은 영향 없음. |
| `Eurostar` | 12-17 | **제3자 공급업체 앱** 사건. 이름·이메일·여행 정보(날짜·노선·예약번호), 일부는 전화번호·생년월일·이동 지원 요청. 결제·여권·비밀번호는 무영향. |
| `Fidelity International` | 12-23 | UK Personal Investing 고객의 이름·이메일·생년월일·우편번호가 고객 이메일 발송 플랫폼을 통해 접근됨. 무단 접근 제거, 자산은 안전. |
| `Vodafone` | 12-22 사건, 12-27 공개 | 시스템의 "제한된 부분"에 대한 무단 접근으로 **2만 5천 명 미만** 고객의 "제한된 정보" 노출. 시스템을 즉시 오프라인, 통신 서비스는 무영향. 일부 고객 이메일에는 계좌번호·정렬코드·카드 정보 일부가 포함됐다는 보도도 있습니다. |
| `New Look`, `Premier Inn` | 12월 | 연합뉴스가 최근 공격 피해 업체로 언급. |

### NCSC의 12월 31일 경고 — "큰 변화"

영국 국가사이버보안센터(NCSC)는 12월 31일 블로그 "AI의 공세 사이버 역량의 큰 변화(step change)는 대응을 요구한다"를 냈습니다. 내용은 AI 보안연구소(AISI)와 함께 진행한 **`GPT Astra` 모델 테스트**입니다.

- 이번에는 **미리 심어 둔 취약 경로가 없는** 강화된 기업 네트워크 시뮬레이션에 상위 수준의 목표만 주어졌는데, 가장 유능한 모델이 복잡한 공격 경로를 찾아 실행했습니다. 네트워크 곳곳의 정보를 조합해 가설을 세우고 검증하며 **스스로 도구를 만들거나 변형**했습니다.
- 올해 초 최신 모델은 훨씬 쉬운 과제도 실패했습니다. 몇 달 뒤 `Claude Mythos` 세대는 알려진 취약 경로가 있는 과제를 간헐적으로 완수했고, `GPT Astra` 세대는 더 어려운 과제를 해냈습니다.
- NCSC는 균형을 강조했습니다. "이 결과를 오늘날 AI가 모든 강화된 조직을 안정적으로 침해할 수 있다는 증거로 읽어서는 안 된다. 탐지 가능성이 있다." 동시에 "시뮬레이션 환경이 많은 기업 네트워크보다 더 안전할 가능성이 크므로, 최신 모델이 영국 기업의 상당 부분을 독자적으로 침해할 수 있을 가능성도 있다"고 썼습니다.
- 권고: **인터넷에 연결된 경계부터** 시작해 필요 없는 접근을 제거하고, 레거시 시스템은 오프라인으로 내리며, 취약점을 **시간 단위로 패치**, 상시 모니터링, 격리·복구를 준비하라.
- "오픈웨이트 모델은 프론티어보다 4~6개월 뒤처지므로, `Astra`급 사이버 역량이 **2027년 중 오픈 모델에서 가능**해질 것"이라고 전망했습니다.

### Bank of England — 프론티어 AI를 스트레스 테스트에

- BoE 총재 앤드루 베일리(Andrew Bailey)는 12월 17일 하원 재무위원회 위원장 메그 힐리어에게 보낸 서한에서 "프론티어 기술은 악의적 행위자가 금융 부문을 포함해 사이버 공격을 수행하는 데에도 쓰일 수 있다"며, AI가 더 많은 취약점을 찾으면 기업의 패치 부담이 커질 수 있다고 적었습니다. 또한 **"장애가 항상 예방된다고 말할 수는 없다"**고 했습니다.
- 2027년 CORST는 **프론티어 AI가 관련된 운영 중단**의 금융 안정성 영향을 탐구합니다. 2027년 여름 참가, 4분기 결과 발표 예정입니다.
- BoE·PRA·FCA는 2014년부터 위협 인텔리전스 기반 침투 테스트 `CBEST`를 운영해 왔습니다.

## 슬로바키아 — 예방적 셧다운, AI 증거는 없음

- 12월 30일, 슬로바키아 **정부청사(Government Office)**는 사이버 공격 이후 **예방 차원에서 일부 서비스를 오프라인**으로 내렸다고 밝혔습니다. 영향받은 시스템은 밝히지 않았고, 웹사이트는 유지보수 안내를 띄웠습니다. 필수 공공 서비스는 정상 작동했다고 했습니다.
- 정부청사는 "공격에 사용된 기법과 도구는 정부 기관과 핵심 인프라를 겨냥한 알려진 해킹 캠페인에서 관찰된 것과 유사하다"고 말했습니다.
- 다만 The Record는 **"정부청사 공격에 AI가 사용됐다는 공개 증거는 없다"**고 명시했습니다. 슬로바키아 국가보안청(NBU)은 12월 초 "비정상적으로 많은 사이버 공격과 해커들의 AI 활용 증가"를 경고했고, 부총리실(회복계획·지식경제)은 12월 1일 "복합적" 사이버 사건을 탐지해 행정·인사 데이터가 노출됐을 수 있다고 밝혔습니다.

## 그리스 — 6일간의 공격, 그리고 OTP

- **12월 4일**, 그리스 정보시스템·디지털 거버넌스 총사무국(ΓΓΠΣΨΔ)이 공격을 탐지했습니다. 공격은 12월 9일 기준 **6일째 계속**되고 있었습니다.
- **12월 9일 21:00~00:00**, 정부는 긴급 업그레이드를 위해 `TAXISnet` 인증이 필요한 `gov.gr` 서비스와 세무·관세 플랫폼(`TAXISnet`, `ICISnet`, `ICIS`, `TAXIS`)을 중단했습니다. 재산신고 플랫폼 `Πόθεν Έσχες`는 12월 4일부터 폐쇄됐다가 **OTP(휴대폰 일회용 비밀번호) 인증**으로 다시 열렸습니다.
- AP는 "그리스 역사상 가장 심각한 공격 중 하나로 묘사된 AI 지원 사이버 공격"이라며 "정부가 수요일(12월 9일) 늦게 디지털 서비스를 몇 시간 동안 오프라인으로 내렸다"고 전했습니다.
- 디지털거버넌스부는 공격 패턴이 AI 도구와 유사해 보인다고 평가하면서도 **특정 AI 에이전트·프레임워크·모델을 지목하지 못했습니다.** 12월 9일에는 10~15분 동안 약 **1,300개 컴퓨터에서 약 20,000건의 침입 시도**가 있었습니다.
- 지금까지 **개인정보 유출 증거는 발견되지 않았습니다.** 다만 당국은 데이터 유출 시도를 인지하고 조사를 계속했습니다.
- **12월 10일** 추가 조치: 2027년 초부터 `TAXISnet` 비밀번호를 **6개월마다 의무 변경**, 3개월에 걸쳐 단계 적용, `Πόθεν Έσχες`에 OTP 인증을 도입한 뒤 다른 공공 서비스로 확대. 정부 보안 운영, DDoS 보호, 온프레미스 모니터링, 데이터센터 업그레이드, 재해복구 인프라를 포함한 **3억 2,000만 유로** 규모의 포트폴리오를 제시했습니다.
- 공격 주체는 확인되지 않았습니다.

## 확인된 것과 확인되지 않은 것

| 구분 | 내용 |
| --- | --- |
| **확인됨** | ECB 90건 vs 45건·40% 제3자(엘더슨·투오미넨). ESRB 위험 등급 상향. ENISA·EU CSIRTs Network·유로폴 공동성명. 벨기에 FPS Finance 약 60만 명·약 2만 7천 명 주소·계좌번호. bpost 29만 2천 명 신분증 데이터·B2B 10만 건. DWP11월 26일 오프라인·AI-enabled 확인. Ryanair 50만 명·Jet2 7만 5천 명·Virgin Atlantic 약 100명. Sainsbury's·Eurostar·Fidelity·Vodafone. NCSC 12월 31일 블로그. BoE 2027 CORST 프론티어 AI 시나리오. 슬로바키아 정부청사 예방 조치. 그리스 공격 탐지·긴급 업그레이드·추가 조치. |
| **보도됨** | Vodafone 피해 항목(계좌번호·카드 정보 일부). 그리스 1,300개 컴퓨터·20,000건 시도. 벨기에 12월 55건 사건 집계. New Look·Premier Inn. |
| **확인되지 않음** | 각 사건의 공격 주체. 그리스 공격의 AI 관여 여부(패턴 유사성만 언급). 슬로바키아 공격의 AI 관여(증거 없음). 유럽 전역 사건들의 상호 연관성. 벨기에 FPS Finance의 침입 경로 세부. |

## 실무 체크리스트 — 감독당국·영국 사례에서

1. **제3자 공급자 목록과 "가장 약한 고리"를 정기 보고하라.** ECB의 40%는 추상적 통계가 아니라 공급자 관리의 문제입니다. 핵심 공급자별로 접근 범위, 사고 통지 시간, 대체 가능성을 정리하고 이사회에 보고합니다.
2. **DORA·NIS2·CRA의 보고 의무를 체크리스트로 만들어라.** 사고 발생 시 어디에(국가 CSIRT·감독당국·CRA 신고 플랫폼), 무엇을, 언제까지 보내야 하는지 미리 정리합니다.
3. **패치·취약점 관리를 "시간 단위"로.** NCSC는 인터넷 연결 경계부터 줄이고, 레거시는 오프라인으로 내리며, 취약점을 시간 단위로 패치하라고 권고합니다. 자산 목록이 없으면 이 속도는 불가능합니다.
4. **AI 공격에 대한 방어 자동화와 AI 스트레스 테스트.** ENISA는 AI를 활용하는 방어 프레임워크를 권고했고, BoE는 2027년 프론티어 AI 시나리오 테스트를 준비합니다. 자동 대응 규칙과 시나리오 훈련을 정기화합니다.
5. **신분증·신원 확인 데이터를 별도 등급으로 보호하라.** bpost의 신분증 데이터 29만 2천 명처럼, 신분증·국가등록번호 데이터는 유출 시 피해가 장기간 지속됩니다. 보관 최소화, 암호화, 접근 통제를 강화합니다.
6. **감독당국 언어로 위험을 설명하라.** ECB·BoE·ENISA는 "속도, 규모, 제3자, 회복탄력성"이라는 언어를 씁니다. 내부 보고도 같은 언어로 맞추면 경영진과 감독당국의 판단 기준이 일치합니다.
7. **AI 거버넌스: 프론티어 모델의 능력 변화를 위험 등록부에 반영하라.** NCSC는 오픈웨이트 모델이 4~6개월 지연으로 프론티어 역량에 도달할 것으로 봅니다. 모델·에이전트 도입 심사에 "공세적 사이버 역량"을 항목으로 넣고, 자율 에이전트의 도구 사용 권한을 제한합니다.

## 원문·출처

- [Joint statement on the increased level of cyber threat activities across the Union](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union) — ENISA / EU CSIRTs Network / Europol, 2026-12-18
- [ECB Banking Supervision — speech by Frank Elderson](https://www.bankingsupervision.europa.eu/press/speeches/date/2026/html/ssm.sp261209~f9285d8a10.en.html) — ECB, 2026-12-09
- [ECB Banking Supervision — interview with Anneli Tuominen](https://www.bankingsupervision.europa.eu/press/interviews/date/2026/html/ssm.in261221~7ac61f793e.es.html) — ECB, 2026-12-21
- [ESRB: systemic cyber risk assessment (프론티어 AI 경고)](https://www.esrb.europa.eu/news/pr/date/2026/html/esrb.pr260707~4e1b68241a.en.html) — ESRB, 2026-07
- [A major step change in AI's offensive cyber capability demands a response](https://www.ncsc.gov.uk/sites/default/files/2026-12/A-major-step-change-in-AIs-offensive-cyber-capability-demands-a-response_0.pdf) — UK NCSC, 2026-12-31
- [Letter from the Governor to Dame Meg Hillier — 17 December 2026](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-governor-to-dame-meg-hillier-17-december-2026) — Bank of England, 2026-12-17
- [Cyber and Operational Resilience Stress Test (CORST)](https://www.bankofengland.co.uk/stress-testing/cyber-stress) — Bank of England
- [FPS Finance targeted by a cyberattack](https://fin.belgium.be/en/news/update-23122026-fps-finance-targeted-cyberattack) — Belgian FPS Finance, 2026-12-23 갱신
- [Belgian tax authority hit by cyberattack affecting 600,000 people](https://www.euronews.com/2026/12/21/belgian-tax-authority-hit-by-cyberattack-affecting-600000-people) — Euronews, 2026-12-21
- [Cyberattaque chez Bpost : les données de carte d'identité de 292.000 citoyens piratées](https://www.rtbf.be/article/cyberattaques-bpost-confirme-que-les-donnees-de-carte-d-identite-de-292-000-citoyens-ont-ete-illegalement-exfiltrees-pendant-le-week-end-11833998) — RTBF, 2026-12-22
- [Cyberattack Wave Hits Belgian Tax Office, bpost and Argenta](https://theeuropeanpost.eu/brussels-today/cyberattack-wave-hits-belgian-tax-office-bpost-and-argenta/) — The European Post, 2026-12-21
- [Slovakia confirms cyberattack on government systems](https://therecord.media/slovakia-cyberattack-government-office) — The Record, 2026-12-30
- [Greece tightens cybersecurity after major AI-assisted attack](https://apnews.com/article/greece-cyberattack-security-ai-0e82fc4057e979e8eac8507888899074) — AP, 2026-12-10
- [Greece responds to AI-patterned government attack without naming the tooling](https://www.security.io/articles/2026/12/11/greece-ai-patterned-government-cyberattack) — Security.io, 2026-12-11
- [Government digital services to go offline from 9pm to midnight tonight for emergency upgrade](https://en.protothema.gr/2026/12/09/government-digital-services-to-go-offline-from-9pm-to-midnight-after-cyberattack/) — ProtoThema, 2026-12-09
- [Greece to tighten online security after AI-assisted cyberattack](https://cdsnews.com/article/greece-to-tighten-online-security-after-ai-assisted-cyberattack-561725/) — CDS News / Straits Times, 2026-12-10
- [Data breach impacts 500k customers — Ryanair](https://www.rte.ie/news/ireland/2026/1211/1602644-ryanair-data-breach-customers/) — RTÉ, 2026-12-11
- [Ryanair and Jet2 hit by data breach on 575,000 passengers](https://www.bbc.com/news/articles/cwgkl47djn35o) — BBC, 2026-12-11
- [Eurostar warns customers after cyber attack](https://www.computerweekly.com/news/366656132/Eurostar-warns-customers-after-cyber-attack) — Computer Weekly, 2026-12-21
- [Eurostar hit by cyber-attack that may have stolen customer travel details](https://www.theguardian.com/business/2026/dec/21/eurostar-cyber-attack-customer-travel-details-rail-renfe) — The Guardian, 2026-12-21
- [All the major organisations hit by cyber attacks as hackers target Fidelity](https://www.the-independent.com/news/uk/home-news/fidelity-breach-customer-information-uk-cyber-attack-b3107714.html) — The Independent, 2026-12-24
- [Vodafone says 'limited information about some customers' accessed in cyber-attack](https://www.theguardian.com/business/2026/dec/27/vodafone-says-limited-information-about-some-customers-affected-by-cyber-attack) — The Guardian, 2026-12-27
- [UK telecommunications company Vodafone says digital business hit by a cyberattack](https://apnews.com/article/britain-vodafone-cyberattack-cc2facd4cbe91853f9dfa14572ae3614) — AP, 2026-12-27
- [What December's Cyber Attacks Mean for UK Businesses](https://www.filiotech.com/blog/breaches/uk-cyber-attacks-december-2026) — FilioTech, 2026-12-27 갱신
- [Sainsbury's, New Look and DWP: Why UK Companies Are Being Hit by Cyber Attacks Before Christmas](https://www.bbntimes.com/technology/sainsbury-s-new-look-and-dwp-why-uk-companies-are-being-hit-by-cyber-attacks-before-christmas) — BBN Times, 2026-12-15
- [유럽 세무당국·은행 줄줄이 해킹…ECB "현금 챙겨라"(종합)](https://www.yna.co.kr/view/AKR20261221163751082) — 연합뉴스, 2026-12-21
- [연말 AI 해킹에 뚫린 유럽…공공망·은행 줄줄이 마비](https://www.hani.co.kr/arti/international/international_general/1294612.html) — 한겨레, 2027-01-01
