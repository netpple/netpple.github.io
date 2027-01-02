---
title: "요즘 회사마다 도입하는 AI 게이트웨이 — Hadrian의 사례"
version: v1.0
description: "그런데 키만 모아 두고 보안 없이 쓰면, 두 번째 Okta가 될 수도 있습니다. 미국 방산·항공 제조사 Hadrian의 사례입니다. (12/04 CSO 증언, 모의 AI 레드팀 점검) 기존 레드팀에서 ‘외부 문제없음’ 판정을…"
date: 2027-01-01 12:16:00 +09:00
categories:
- AIㆍSecurity
tags:
- QueryPie
- 지능통제AIG
- 접근통제ACP
- 보안사고
- MCP
- 접근통제
- AI게이트웨이
- 취약점
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
요즘 회사마다 AI 게이트웨이를 도입하고 있습니다.
그런데 키만 모아 두고 보안 없이 쓰면, 두 번째 Okta가 될 수도 있습니다.

미국 방산·항공 제조사 Hadrian의 사례입니다. (12/04 CSO 증언, 모의 AI 레드팀 점검)
기존 레드팀에서 ‘외부 문제없음’ 판정을 받은 지 1~2주 뒤, AI 레드팀이 2시간 만에 Okta 관리자·운영환경·자격증명 금고까지 도달했습니다.

뚫린 건 ‘AI 게이트웨이 개념’이 아니라 허술한 구성이었습니다.
1. Okta SSO가 빠진 경로 에러로 오픈소스 게이트웨이 노출
2. 저장소 스캔으로 미공개 취약점 발견 → 컨테이너 탈출
3. AI 도구 연결(MCP) 서버 30개 동시 생성(미끼 섞어 추적 마비)
4. 게이트웨이에 모아 둔 연동 키 탈취 → Okta 관리자 승격
(당사자 1인 구술 회고라 업체명·로그·타임라인은 미공개)

AI 게이트웨이를 고를 때 ‘어떤 모델을 붙이나’만큼 봐야 할 3가지입니다.
· 모든 외부 경로에 SSO·인증이 예외 없이 걸려 있는가
· 마스터 키를 한곳에 쌓아 두지 않고 단기 토큰 발급과 분리돼 있는가
· 이상 호출·폭주 시 즉시 끊는 킬스위치와 감사 로그가 있는가

지금 사내에 둔 AI 게이트웨이는 어느 쪽에 가깝나요?
1) 모델 연결·비용 관리용  2) 보안·권한 통제까지 포함

\#QueryPie \#지능통제AIG \#접근통제ACP

## 출처

- <https://insights.bostonidentity.com/columns/2026-12-31-guard-your-ai-gateway-like-your-identity-provider-in-one-account-it>
- <https://insights.bostonidentity.com/research/ai-security-podcast-2026-12-04-autonomous-ai-swarm-breached>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7544600017504944128/)
