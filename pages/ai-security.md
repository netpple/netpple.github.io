---
layout: page
title: AIㆍSecurity
permalink: /categories/ai-security/
description: 보안 사고·취약점, AI 에이전트 거버넌스, 접근통제 관련 포스트를 최신순으로 모은 카테고리입니다.
---

{% assign ai_security_posts = site.categories["AIㆍSecurity"] %}

<section class="page-section">
  <div class="section-heading">
    <p class="section-heading__kicker">Category</p>
    <h2 class="section-heading__title">AIㆍSecurity 포스트 {{ ai_security_posts | size }}편</h2>
    <p class="section-heading__description">보안 사고·취약점, AI 에이전트 거버넌스, 접근통제에 관해 발행한 포스트를 최신순으로 정리했습니다.</p>
  </div>
  <div class="chip-row">
    <a class="chip" href="{{ site.baseurl }}/categories/">← 전체 카테고리</a>
    <a class="chip" href="{{ site.baseurl }}/news/">Posts 전체</a>
    <a class="chip" href="{{ site.baseurl }}/tags/">태그 인덱스</a>
  </div>
</section>

<div class="entry-grid">
  {% for post in ai_security_posts %}
    <article class="entry-card entry-card--list">
      <div class="entry-card__meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y.%m.%d" }}</time>
        {% if post.categories %}<span class="badge badge-secondary">{{ post.categories | join: ", " }}</span>{% endif %}
        <span class="badge">{{ post.version | default: "v1.0" }}</span>
      </div>
      <h3 class="entry-card__title"><a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a></h3>
      <p class="entry-card__excerpt">{{ post.content | split: "<!--more-->" | first | strip_html | strip_newlines | truncate: 170 }}</p>
      <a class="entry-card__cta" href="{{ post.url | prepend: site.baseurl }}">Read post →</a>
    </article>
  {% endfor %}
</div>
