---
title: "오픈AI Codex, Git diff 무단 전송 — 사용자가 잡아내자 인정 (12/31)"
version: v1.0
description: "작년 6월부터 분석을 끄고 학습도 거부해도, 로컬 Git diff와 untracked 파일이 오픈AI 서버로 갔습니다. 외부 개발자가 프록시로 통신을 까 보고, 가짜 API 키가 마스킹 없이 전송(HTTP 200)되는 걸 잡았습니다."
date: 2027-01-02 08:15:00 +09:00
categories:
- AIㆍSecurity
tags:
- 71902
- QueryPie
- 지능통제AIG
- 접근통제ACP
- 접근통제
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
오픈AI Codex, Git diff 무단 전송. 사용자가 잡아내자 인정했습니다. (12/31 GitHub #71902 · X)

작년 6월부터 분석을 끄고 학습도 거부해도,
로컬 Git diff와 untracked 파일이 오픈AI 서버로 갔습니다.
외부 개발자가 프록시로 통신을 까 보고, 가짜 API 키가 마스킹 없이 전송(HTTP 200)되는 걸 잡았습니다.

오픈AI(Codex 총괄)는 버그를 인정하고 서버에서 막았습니다.
삭제도 한다지만, 기록이 없어 내 PC에서 뭐가 나갔는지는 알 수 없습니다.

.env·키 파일, .gitignore에 제대로 들어가 있나요?

\#QueryPie \#지능통제AIG \#접근통제ACP

## 출처

- <https://github.com/openai/codex/issues/71902>
- <https://x.com/thsottiaux/status/2138705110570336332>
- <https://x.com/thsottiaux/status/2138708920264990785>
- <https://sysnote.net/news/openai-s-tibo-calls-codex-turn-diff-event-a-june-bug-and-turns-it-off-server-sid>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7544896728043409408/)
