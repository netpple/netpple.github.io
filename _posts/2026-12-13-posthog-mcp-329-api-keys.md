---
title: "PostHog MCP 서버 버그 — 내부 DB 조회와 AI API 키 329개 탈취"
version: v1.0
description: "팀마다 API 키를 따로 쥐고 있거나 로그에 평문 키가 남는 환경이라면, 게이트웨이 계층에서 키 발급과 MCP 접근 범위를 분리해 두는 게 안전해 보이네요.…"
date: 2026-12-13 11:26:00 +09:00
categories:
- AIㆍSecurity
tags:
- 보안사고
- MCP
- AI게이트웨이
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
MCP 서버의 버그 하나가 내부 DB 조회와 AI API 키 329개 탈취로 이어졌습니다.
팀마다 API 키를 따로 쥐고 있거나 로그에 평문 키가 남는 환경이라면, 게이트웨이 계층에서 키 발급과 MCP 접근 범위를 분리해 두는 게 안전해 보이네요.

https://posthog.com/blog/posthog-attack-dec-2026

## 출처

- <https://posthog.com/blog/posthog-attack-dec-2026>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7537704155138678784/)
