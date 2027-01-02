---
title: "공식 JDK 다운로드 주소가 4분간 바뀌었다 (SafeDep 12/24 · 데일리시큐 12/26)"
version: v1.0
description: "오픈소스 자바 개발도구 테무린(Temurin) 17의 리눅스용 다운로드 주소가 외부 도메인으로 바뀐 사고는, 단순 변조보다 훨씬 구체적인 정황이 드러났습니다. • 발단: 공식 봇 계정 2개(eclipse-temurin-bot,…"
date: 2026-12-26 22:04:00 +09:00
categories:
- AIㆍSecurity
tags:
- 336을
- 공급망보안
- Temurin
- Java
- GitHubActions
- 사이버보안
- 접근통제
- 지능통제
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
공식 JDK 다운로드 주소가 4분간 바뀌었습니다 (SafeDep 12/24 · 데일리시큐 12/26)

오픈소스 자바 개발도구 테무린(Temurin) 17의 리눅스용 다운로드 주소가 외부 도메인으로 바뀐 사고는, 단순 변조보다 훨씬 구체적인 정황이 드러났습니다.

• 발단: 공식 봇 계정 2개(eclipse-temurin-bot, adoptium-bot)가 침해된 정황이 확인됐습니다. (초기 침투 경로 미확인)
• 수법: 봇이 GitHub Actions 비밀정보를 '숫자 배열'로 바꿔 공개 로그에 출력했습니다. 원문 문자열만 가리는 GitHub 자동 마스킹(***)을 우회한 겁니다.
• 노출: 마켓플레이스 목록 서명 키(TEMURIN_RSA_PRIVATE)와 Artifactory·Docker Hub·Slack·Jenkins 관련 비밀정보가 공개됐습니다.

약 2시간 뒤인 12/24 15:26:50 UTC(한국 시간 12/25 00:26), adoptium-bot은 리뷰 없이 PR #336을 직접 머지해 Temurin 17.0.21.1+2(Linux x64) 다운로드 주소를 테스트용 DNS 콜백 도메인(dnslog.cn)으로 바꾸고 정상 서명까지 붙인 뒤, 4분 10초 만에 스스로 되돌렸습니다.

일부 커밋에는 "authorized pentest"라는 문구도 있었지만 승인 여부는 확인되지 않았고, Adoptium 측은 '보안 사고(security incident)'로 규정해 12/24 API를 일시 중단·비밀정보를 교체한 뒤 12/25 복구했습니다.

현재까지 공식 배포 파일과 해시값에서 변조 흔적은 없지만, ci-jenkins-pipelines에서 실제 JDK 서명 키(sign_temurin_gpg)를 읽으려 시도한 커밋도 발견돼(Jenkins 로그 미확인) 봇 계정 권한과 CI 비밀정보 관리가 얼마나 중요한지 다시 보여 준 사례입니다.

https://safedep.io/blog/adoptium-ci-secrets

\#공급망보안 \#Temurin \#Java \#GitHubActions \#사이버보안 \#접근통제 \#지능통제 \#쿼리파이 \#QueryPie

## 출처

- <https://safedep.io/blog/adoptium-ci-secrets>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7542573086697746433/)
