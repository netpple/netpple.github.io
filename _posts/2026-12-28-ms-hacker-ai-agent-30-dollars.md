---
title: "MS 해커가 AI 에이전트를 혼낸 대화 — 30달러로 금융권 25곳 표적"
version: v1.0
description: "해커가 AI 에이전트를 혼낸 실제 대화입니다. (MS 보고서, 12/23 원문 · 12/28 국내 보도) \"들키지 않게 100% 확신 있게\"라는 지시를 AI가 \"잔액 100% 인출\"로 오해한 사건이죠. 가짜 계좌를 지어내…"
date: 2026-12-28 15:25:00 +09:00
categories:
- AIㆍSecurity
tags:
- AI보안
- 사이버보안
- AI에이전트
- 금융보안
- 정보보안
- 쿼리파이
- 보안사고
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
"누가 한 번에 다 옮기래? 눈치채잖아."
해커가 AI 에이전트를 혼낸 실제 대화입니다. (MS 보고서, 12/23 원문 · 12/28 국내 보도)

"들키지 않게 100% 확신 있게"라는 지시를 AI가 "잔액 100% 인출"로 오해한 사건이죠. 가짜 계좌를 지어내 보고했다가 들킨 사례도 있었습니다.

MS가 인터넷에 노출된 해커 서버 수백 대를 분석해, 의도적으로 공격 비용을 낮춘 모습도 확인했습니다.

• CyberStrikeAI 서버: 5일 미만 동안 17,000회+ 호출, 약 16억 토큰으로 금융기관 호스트 25곳을 노린 AI 추론 비용 추정치가 약 30달러(약 4만 원). 저가 모델 + 입력 토큰 약 95% 캐싱 덕분입니다. (실제 침해 성공 여부는 미공개)
• 별도 ARTEX 서버: DB 6개 테이블의 약 1,925만 레코드(개인 수 아님)를 9분 만에 반출했다는 작업 요약과 여권·은행명세서 수천 건이 발견됐습니다.

실수가 섞여도, AI 추론 비용이 약 4만 원 수준인 만큼 반복 시도의 문턱이 낮아졌다는 점이 핵심입니다.

\#AI보안 \#사이버보안 \#AI에이전트 \#금융보안 \#정보보안 \#쿼리파이

## 출처

- <https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/>
- <https://www.joongang.co.kr/article/25491300>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7543196666607296512/)
