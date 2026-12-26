---
title: 쿼리파이 핸즈온
date: 2025-08-06 18:50:00 +09:00
tags:
 - querypie
 - kubernetes
 - handson
description: 목차 안내
rightpanel: true
---

# {{ page.title }}


## 시작하며 ..

QueryPie를 활용한 쿠버네티스 멀티클러스터 접근 통제 핸즈온 시리즈입니다.
여러 Kubernetes 클러스터를 QueryPie KAC로 연결하고, 인증과 접근 제어를 직접 실습해 보는 내용을 정리합니다.

## 목차

{% assign docs = site.docs | where:'label', '쿼리파이 핸즈온' | sort:'date' %}

{% for post in docs %}

### [{{ post.title }}]({{ post.url }})

<div style="overflow: hidden">  

<img src="{{ post.image }}" alt="{{ post.image }}" width="200" class="align-left" />

<span class="badge badge-info">{{ post.version | default: "v1.0" }}</span>
{% if post.badges %}{% for badge in post.badges %}<span class="badge badge-{{ badge.type }}">{{ badge.tag }}</span>{% endfor %}{% endif %}
<span class="post-date" style="font-style: italic;">{{ post.date | date: "%m/%d %H:%M, %Y" }}</span>

<p>{{ post.description }}</p>

</div>

{% endfor %}
