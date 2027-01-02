---
title: "NSA 등 미국 5대 기관, 즉시 조치할 취약 암호 알고리즘 실명 지목 (12/30)"
version: v1.0
description: "🚨 즉시 완화·교체 필요 (최고 위험군) - DSA (구형 전자서명) - 폐기된 Diffie-Hellman 그룹 (IKE 그룹 22, 23, 24 등)"
date: 2026-12-31 11:30:00 +09:00
categories:
- AIㆍSecurity
tags:
- AI보안
rightpanel: true
badges:
- type: info
  tag: AIㆍSecurity
---
NSA 등 미국 5대 기관이 ‘즉시 조치해야 할 암호 알고리즘’을 실명으로 지목했습니다. (12/30 후속 공동성명)

🚨 즉시 완화·교체 필요 (최고 위험군)
- DSA (구형 전자서명)
- 폐기된 Diffie-Hellman 그룹 (IKE 그룹 22, 23, 24 등)
- 타원곡선 페어링 기반 암호 (Pairing-based)

⚠️ 빠른 전환 필요 (현업 기본값 직격)
- ECDH P-256
- ECDSA P-256
- Ed25519
(P-384·P-521 외 소수체 타원곡선 암호 전체)

12/2 1차 성명 이후, 최첨단 초지능(frontier SI) 연구소의 수학적 발견을 근거로 취약 알고리즘 목록을 구체적으로 못 박았습니다.

Ed25519·P-256은 SSH 키, TLS, JWT, Git 서명 기본값으로 널리 쓰입니다.
DSA·구형 DH·페어링 암호가 레거시나 연동 설정에 남아 있는지부터 바로 점검해 볼 시점입니다.

## 출처

- <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/>

## 원본 게시

- [LinkedIn 원문](https://www.linkedin.com/feed/update/urn:li:activity:7544228413340057600/)
