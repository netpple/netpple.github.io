---
title: "데이터독 해킹 — 직원 인증정보 유출로 소수 파트너 API 키 노출 (12/31 로이터 · 1/1 ZDNet)"
version: v1.0
description: "일반 고객 전체가 아니라, 데이터독 파트너 네트워크(재판매·연동사) 소속 소수 계정에서 난 사고입니다. 12월 29일 탐지된 이번 사고에서 공격자는 유출된 직원 인증정보로 내부 관리용 키(Application Key)에…"
date: 2027-01-01 11:06:00 +09:00
categories:
- AIㆍSecurity
tags:
- QueryPie
- 지능통제AIG
- 접근통제ACP
- 보안사고
- 접근통제
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
데이터독 해킹, 직원 인증정보 유출로 소수 파트너 API 키 노출 (12/31 로이터 · 1/1 ZDNet)

일반 고객 전체가 아니라, 데이터독 파트너 네트워크(재판매·연동사) 소속 소수 계정에서 난 사고입니다.

12월 29일 탐지된 이번 사고에서 공격자는 유출된 직원 인증정보로 내부 관리용 키(Application Key)에 접근했습니다.
이를 통해 일부 파트너의 API 키, 조직 설정, 담당자 이름·이메일이 열람됐습니다.
(데이터독은 읽기 전용 접근으로 변경·악용 흔적은 없고, 일반 고객과 백엔드는 무관하다고 공지했습니다.)

유출된 API 키는 비밀번호 없이도 폐기 전까지 그대로 작동합니다.
데이터독을 쓰는 팀이라면 연휴 뒤 3가지만 점검해 두면 됩니다.

1. 보안·인프라 메일함에 `Datadog Security Notification` 도착 여부 확인 (미수신 조직은 영향 없음 공지)
2. 파트너 네트워크 소속이라면 안내된 API 키 즉시 교체
3. 노출된 담당자 이름·이메일을 노린 데이터독 사칭 피싱 주의

직접 뚫린 게 아니라 ‘직원 인증정보 + 파트너 관리용 키’를 타고 넘어온 사례입니다.
우리가 쓰고 있는 외부 SaaS에 지금도 살아 있는 파트너·연동 키가 몇 개인지, 한 번쯤 따져볼 시점입니다.

\#QueryPie \#지능통제AIG \#접근통제ACP

## 출처

- <https://zdnet.co.kr/view/?no=20270101082226>
- <https://www.investing.com/news/stock-market-news/hackers-breached-datadog-system-and-accessed-partner-data-the-information-reports-5108996>
- <https://siliconangle.com/2026/12/31/datadog-confirms-leaked-employee-credentials-gave-hackers-access-to-partner-accounts/>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7544580341374599169/)
