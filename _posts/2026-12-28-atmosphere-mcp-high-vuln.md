---
title: "AI 에이전트 프레임워크 Atmosphere, High 취약점 (CVSS 7.5)"
version: v1.0
description: "자바(Java) 기반 오픈소스이고, 4.0.29~4.0.81 버전이 영향받았습니다. 문제가 된 건 딱 두 가지입니다. 1. 뒷문엔 승인 자물쇠가 없음"
date: 2026-12-28 10:23:00 +09:00
categories:
- AIㆍSecurity
tags:
- 취약점
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
AI 비서 만드는 도구 'Atmosphere'에서 심각도 High(CVSS 7.5) 취약점이 공개됐습니다. (12/27 · GitHub 보안 권고)
자바(Java) 기반 오픈소스이고, 4.0.29~4.0.81 버전이 영향받았습니다.

문제가 된 건 딱 두 가지입니다.

1. 뒷문엔 승인 자물쇠가 없음
원래 AI가 위험한 기능(삭제·변경 등)을 쓰려면 사람 승인(@RequiresApproval)과 권한 검사(@Authorize)를 거쳐야 합니다.
그런데 같은 기능을 MCP(외부 AI 도구 연결 통로)로 등록할 때 개발자가 검사 함수를 빠뜨려, 입구 인증이 켜져 있어도 도구별 승인·권한 검사를 건너뛰고 바로 실행됐습니다.

2. 주소 철자만 살짝 바꿔도 경비원이 통과시킴
관리자만 봐야 하는 감사 로그, 다른 사용자의 프롬프트·응답 미리보기, 에이전트 파일이 익명으로 열렸습니다.
보안 필터가 날것의 URL만 정규식으로 검사해서, 주소 끝에 '/' 하나를 붙이거나 글자 하나를 인코딩(%73)하기만 해도 그대로 통과했습니다.

Atmosphere를 쓰고 계시다면 4.0.82 이상으로 바로 업데이트하시면 됩니다. (당장 어렵다면 관리자 API는 인증 필수 옵션 활성화 권장)

개인적으로는 이런 사례를 보며, AI 비서 코드 안의 개별 자물쇠에만 의존하기보다 앞단에서 모든 통로를 한 번에 검사하는 별도 통제면(AI 게이트웨이·AIG)을 두는 것도 함께 고민해 볼 만하다는 생각이 듭니다.

(GHSA-f342-wcmw-m2ww)

\#AI보안 \#MCP \#에이전트보안 \#접근통제ACP \#지능통제AIG \#쿼리파이 \#QueryPie

## 출처

- <https://github.com/Atmosphere/atmosphere/security/advisories/GHSA-f342-wcmw-m2ww>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7543121399549349888/)
