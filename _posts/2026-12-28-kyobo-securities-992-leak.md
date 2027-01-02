---
title: "교보증권 해킹 — 고객·임직원 992명 개인정보 유출 (12/28)"
version: v1.0
description: "경로는 홈페이지의 '비로그인 조회 서비스'였습니다. 12월 25일 새벽 1시 54분경 외부 IP가 반복 접근했고, 약 14시간 30분 뒤인 오후 4시 23분경 인지해 차단했습니다. (12/26 금융위·금감원·개인정보위·KISA…"
date: 2026-12-28 17:20:00 +09:00
categories:
- AIㆍSecurity
tags:
- 교보증권
- 금융보안
- 개인정보유출
- 정보보안
- 접근통제
- 접근통제ACP
- 쿼리파이
- 보안사고
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
교보증권에서도 고객·임직원 992명의 개인정보가 유출됐습니다. (12/28 · 교보증권 공지·연합뉴스)

경로는 홈페이지의 '비로그인 조회 서비스'였습니다.
12월 25일 새벽 1시 54분경 외부 IP가 반복 접근했고, 약 14시간 30분 뒤인 오후 4시 23분경 인지해 차단했습니다. (12/26 금융위·금감원·개인정보위·KISA 신고, 현재까지 2차 피해 보고 없음)

• 고객 857명: ID·전화번호 (일부는 고객명·암호화된 고유식별번호·계좌명·주소·이메일 등 포함)
• 임직원 135명: 성명·부서명·사번·이메일
(AI 활용 여부는 확인되지 않았습니다.)

구체적인 취약점 세부는 아직 공개되지 않았지만, 인증 없이 닿는 공개 API·조회 페이지의 접근 제한과 호출량 점검부터 다시 살펴볼 때입니다.

\#교보증권 \#금융보안 \#개인정보유출 \#정보보안 \#접근통제 \#접근통제ACP \#쿼리파이

## 출처

- <https://www.yna.co.kr/view/AKR20261228116500008>
- <https://www.iprovest.com/weblogic/MNBoardServlet?mode=detail&pageNum=1&pubyn=Y&rnum=1&scr_id=3&seqno=27869&shColum=&shKeyword=&webuseyn=Y>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7543225003455078400/)
