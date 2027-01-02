---
layout: page
title: Categories
permalink: /categories/
description: 주제별 카테고리로 포스트를 모아 봅니다.
---

{% assign ai_security_posts = site.categories["AIㆍSecurity"] %}

<div class="section-heading">
  <p class="section-heading__kicker">Category Navigation</p>
  <h2 class="section-heading__title">카테고리</h2>
  <p class="section-heading__description">포스트를 주제별 카테고리로 모아 탐색할 수 있습니다.</p>
</div>

<div class="series-grid">
  <article class="series-card">
    <div class="series-card__foot">
      <span>{{ ai_security_posts | size }} Posts</span>
      {% assign latest = ai_security_posts | first %}
      {% if latest %}<span>Latest: {{ latest.date | date: "%Y.%m.%d" }}</span>{% endif %}
    </div>
    <h3 class="series-card__title"><a href="{{ site.baseurl }}/categories/ai-security/">AIㆍSecurity</a></h3>
    <p class="series-card__description">보안 사고·취약점, AI 에이전트 거버넌스, 접근통제 관련 포스트를 최신순으로 모았습니다.</p>
    <ol class="entry-card__list">
      {% for post in ai_security_posts limit:5 %}
        <li><a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a> · {{ post.date | date: "%Y.%m.%d" }}</li>
      {% endfor %}
    </ol>
    <a class="entry-card__cta" href="{{ site.baseurl }}/categories/ai-security/">카테고리 전체 보기 →</a>
  </article>

  {% for category in site.categories %}
    {% assign category_name = category[0] %}
    {% assign category_posts = category[1] %}
    {% unless category_name == "AIㆍSecurity" %}
    <article class="series-card">
      <div class="series-card__foot">
        <span>{{ category_posts | size }} Posts</span>
      </div>
      <h3 class="series-card__title">{{ category_name }}</h3>
      <ol class="entry-card__list">
        {% for post in category_posts limit:5 %}
          <li><a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a> · {{ post.date | date: "%Y.%m.%d" }}</li>
        {% endfor %}
      </ol>
    </article>
    {% endunless %}
  {% endfor %}
</div>

<p class="section-note">태그 기준 탐색은 <a href="{{ site.baseurl }}/tags/">Tags</a>, 키워드 검색은 <a href="{{ site.baseurl }}/search/">Search</a>에서 할 수 있습니다.</p>
