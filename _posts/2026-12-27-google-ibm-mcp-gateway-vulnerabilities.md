---
title: "구글·IBM MCP 게이트웨이에서도 보안 구멍 (Rescana 12/26)"
version: v1.0
description: "· Google Agent Mesh(CVE 5건, 최고 CVSS 8.6): 헤더만 보고 JSON-RPC 본문을 안 봐 허용 안 된 MCP 도구 우회 실행 가능 · IBM ContextForge(CVE 11건, 최고 CVSS…"
date: 2026-12-27 09:25:00 +09:00
categories:
- AIㆍSecurity
tags:
- MCP
- AI보안
- AIGateway
- 에이전트거버넌스
- QueryPie
- 쿼리파이
- 지능통제AIG
- 접근통제ACP
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
구글·IBM MCP 게이트웨이에서도 보안 구멍이 나왔습니다 (Rescana 12/26)

· Google Agent Mesh(CVE 5건, 최고 CVSS 8.6): 헤더만 보고 JSON-RPC 본문을 안 봐 허용 안 된 MCP 도구 우회 실행 가능
· IBM ContextForge(CVE 11건, 최고 CVSS 8.5): 타 테넌트·팀 에이전트 무단 호출 및 자격증명 노출 가능
· 두 건 모두 패치 배포 완료 (실제 악용 보고 없음)

AI를 지키려고 둔 게이트웨이 자체도 이제 공격 표면입니다.
프롬프트 말고 런타임 권한·본문 검사가 핵심입니다.

https://www.rescana.com/post/google-agent-mesh-mcp-tool-policy-bypass-credential-exposure-border-jwt-flaws-upgrade-now
\#MCP \#AI보안 \#AIGateway \#에이전트거버넌스 \#QueryPie \#쿼리파이 \#지능통제AIG \#접근통제ACP

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7542742683979616256/)
