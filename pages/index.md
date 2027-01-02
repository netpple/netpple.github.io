---
layout: page
title: Netpple Engineering Archive
permalink: /
description: QueryPie CTO 김삼영의 기술·보안 아카이브. AI 에이전트 거버넌스, 국내외 보안 사고 분석, 클라우드 운영 경험을 정리합니다.
---
{% assign posts = site.posts | where_exp: "post", "post.excluded_in_search != true" %}
{% assign ai_security_posts = site.categories["AIㆍSecurity"] %}
{% assign ai_security_count = ai_security_posts | size %}
{% assign series_count = 0 %}
{% for section in site.data.toc %}
  {% if section.title == "Series" %}
    {% assign series_count = section.links | size %}
    {% break %}
  {% endif %}
{% endfor %}
{% assign sorted_announcements = site.announcements | where_exp: "announcement", "announcement.published != false" | sort: "date" | reverse %}
{% assign primary_announcement = nil %}
{% for announcement in sorted_announcements %}
  {% if announcement.pinned %}
    {% if announcement.expires_at == nil or announcement.expires_at > site.time %}
      {% assign primary_announcement = announcement %}
      {% break %}
    {% endif %}
  {% endif %}
{% endfor %}

<section class="home-hero">
  <div class="home-hero__content">
    <p class="home-hero__eyebrow">Sam Kim · Tech &amp; Security Archive</p>
    <h1 class="home-hero__title">AIㆍSecurity, 접근통제, 그리고 클라우드 운영 기록</h1>
    <p class="home-hero__description">QueryPie CTO(YC W20) 김삼영의 기술·보안 아카이브. AI 에이전트 거버넌스, 국내외 보안 사고 분석, 클라우드 운영 경험을 정리합니다.</p>
    <div class="home-hero__actions button-row">
      <a class="button button--primary" href="{{ site.baseurl }}/docs/">시리즈 허브 보기</a>
      <a class="button button--ghost" href="{{ site.baseurl }}/news/">Posts 둘러보기</a>
    </div>
    <div class="home-stats">
      <div class="home-stats__item">
        <p class="home-stats__label">Posts</p>
        <p class="home-stats__value">{{ posts | size }}</p>
        <p class="home-stats__meta">운영 기록과 기술 메모</p>
      </div>
      <div class="home-stats__item">
        <p class="home-stats__label">Series</p>
        <p class="home-stats__value">{{ series_count }}</p>
        <p class="home-stats__meta">대표 학습 경로로 정리한 시리즈</p>
      </div>
      <div class="home-stats__item">
        <p class="home-stats__label">AIㆍSecurity</p>
        <p class="home-stats__value">{{ ai_security_count }}</p>
        <p class="home-stats__meta">보안 사고·에이전트 거버넌스·접근통제</p>
      </div>
    </div>
  </div>
</section>

{% if primary_announcement %}
  {% assign primary_cta_url = primary_announcement.cta_url | default: primary_announcement.url %}
  {% if primary_cta_url contains "://" %}
    {% assign primary_cta_href = primary_cta_url %}
  {% else %}
    {% assign primary_cta_href = primary_cta_url | prepend: site.baseurl %}
  {% endif %}
  <section class="home-section home-announcement-section" aria-labelledby="home-announcements-title">
    <div class="home-announcement home-announcement--compact">
      <div class="home-announcement__main">
        <div class="home-announcement__meta">
          <p class="home-announcement__eyebrow">Announcement</p>
          <time datetime="{{ primary_announcement.date | date_to_xmlschema }}">{{ primary_announcement.date | date: "%Y.%m.%d" }}</time>
          <span class="badge">Pinned</span>
        </div>
        <h2 class="home-announcement__title home-announcement__title--compact" id="home-announcements-title">
          <a href="{{ primary_announcement.url | prepend: site.baseurl }}">{{ primary_announcement.title }}</a>
        </h2>
        <p class="home-announcement__summary home-announcement__summary--compact">{{ primary_announcement.summary | truncate: 140 }}</p>
      </div>
      <div class="home-announcement__actions home-announcement__actions--inline">
        <a class="home-announcement__link" href="{{ primary_cta_href }}"{% if primary_cta_url contains "://" %} target="_blank" rel="noreferrer noopener"{% endif %}>
          {{ primary_announcement.cta_label | default: "공지 보기" }}
        </a>
        <a class="home-announcement__archive-link" href="{{ site.baseurl }}/announcements/">모든 공지 보기</a>
      </div>
    </div>
  </section>
{% endif %}

<section class="home-section home-section--compact">
  <div class="home-featured-panel">
    <div class="home-featured-heading">
      <p class="home-featured-heading__eyebrow">Start Here</p>
      <h2 class="home-featured-heading__title">먼저 볼 세 가지</h2>
      <p class="home-featured-heading__description">보안·AI 거버넌스 카테고리, 2026.12 사이버 비상사태 시리즈, 컨테이너 내부 원리 핸즈온으로 시작해 보세요.</p>
    </div>
    <div class="home-feature-grid">
      <article class="home-feature-card">
        <div class="home-feature-card__meta">
          <span class="badge badge-secondary">Category</span>
          <span>AIㆍSecurity · {{ ai_security_count }}편</span>
        </div>
        <h2 class="home-feature-card__title"><a href="{{ site.baseurl }}/categories/ai-security/">AIㆍSecurity 카테고리</a></h2>
        <p class="home-feature-card__summary">보안 사고·취약점, AI 에이전트 거버넌스, 접근통제에 관한 {{ ai_security_count }}편의 글을 한곳에 모았습니다.</p>
        <a class="home-feature-card__cta" href="{{ site.baseurl }}/categories/ai-security/">카테고리 보기 →</a>
      </article>
      <article class="home-feature-card">
        <div class="home-feature-card__meta">
          <span class="badge">Series</span>
          <span>2026.12</span>
        </div>
        <h2 class="home-feature-card__title"><a href="{{ site.baseurl }}/docs/us-cyber-emergency-2026/">미국·유럽 사이버 비상사태 시리즈</a></h2>
        <p class="home-feature-card__summary">미국 5개 주 연쇄 비상사태 총괄과 유럽 4편을 한 흐름으로 정리한 2026년 12월 사이버 비상사태 시리즈입니다.</p>
        <div class="home-feature-card__actions">
          <a class="home-feature-card__cta" href="{{ site.baseurl }}/docs/us-cyber-emergency-2026/">미국 편 보기 →</a>
          <a class="home-feature-card__cta" href="{{ site.baseurl }}/docs/europe-cyber-emergency-2026/">유럽 편 보기 →</a>
        </div>
      </article>
      <article class="home-feature-card">
        <div class="home-feature-card__meta">
          <span class="badge">Talk</span>
          <span>if(kakao)2022</span>
        </div>
        <h2 class="home-feature-card__title"><a href="{{ site.baseurl }}/docs/make-container-without-docker/">if(kakao)2022 도커 없이 컨테이너 만들기</a></h2>
        <p class="home-feature-card__summary">도커 없이 컨테이너를 직접 만들며 내부 동작 원리를 이해하는 if(kakao)2022 핸즈온 시리즈입니다.</p>
        <a class="home-feature-card__cta" href="{{ site.baseurl }}/docs/make-container-without-docker/">시리즈 보기 →</a>
      </article>
    </div>
  </div>
</section>

<section class="home-section">
  <div class="section-heading">
    <p class="section-heading__kicker">Latest Posts</p>
    <h2 class="section-heading__title">최근 포스트</h2>
    <p class="section-heading__description">보안 사고 분석과 AI·클라우드 운영 기록을 최신 순으로 확인할 수 있습니다.</p>
  </div>
  <div class="entry-grid home-posts-grid">
    {% for post in posts limit:6 %}
      <article class="entry-card">
        <div class="entry-card__meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y.%m.%d" }}</time>
          {% if post.categories %}<span class="badge badge-secondary">{{ post.categories | join: ", " }}</span>{% endif %}
        </div>
        <h3 class="entry-card__title"><a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a></h3>
        <p class="entry-card__excerpt">{{ post.content | split: "<!--more-->" | first | strip_html | strip_newlines | truncate: 140 }}</p>
        <a class="entry-card__cta" href="{{ post.url | prepend: site.baseurl }}">자세히 보기 →</a>
      </article>
    {% endfor %}
  </div>
  <div class="button-row button-row--offset">
    <a class="button button--ghost" href="{{ site.baseurl }}/news/">전체 포스트 보기</a>
  </div>
</section>

<section class="home-section">
  <div class="home-about-panel">
    <div>
      <p class="section-heading__kicker">About</p>
      <h2 class="home-about-panel__title">About Sam</h2>
      <p class="home-about-panel__text">
        김삼영은 QueryPie CTO로 접근통제 플랫폼의 기술 방향과 실행을 이끌고 있습니다. 카카오/카카오엔터프라이즈에서
        검색 클라우드와 플랫폼 전환을 이끈 경험을 바탕으로 AI·보안·클라우드 운영 기록을 이 아카이브에 남깁니다.
      </p>
      <div class="button-row button-row--offset">
        <a class="button button--primary" href="{{ site.baseurl }}/about/">프로필 보기</a>
        <a class="button button--ghost" href="{{ site.baseurl }}/categories/">Categories</a>
        <a class="button button--ghost" href="{{ site.baseurl }}/docs/">Series</a>
        <a class="button button--ghost" href="https://www.linkedin.com/in/sam0-kim/" target="_blank" rel="noreferrer noopener">LinkedIn</a>
        <a class="button button--ghost" href="https://github.com/netpple" target="_blank" rel="noreferrer noopener">GitHub</a>
      </div>
    </div>
    <div class="home-about-panel__meta">
      <div class="home-about-panel__meta-item">
        <p class="home-about-panel__meta-label">Current Role</p>
        <p class="home-about-panel__meta-value">QueryPie CTO · 2023 ~ 현재 (YC W20)</p>
      </div>
      <div class="home-about-panel__meta-item">
        <p class="home-about-panel__meta-label">Career Highlight</p>
        <p class="home-about-panel__meta-value">Kakao / Kakao Enterprise · 2014 ~ 2023</p>
      </div>
      <div class="home-about-panel__meta-item">
        <p class="home-about-panel__meta-label">Talk</p>
        <p class="home-about-panel__meta-value"><a href="https://if.kakao.com/2022/session/104" target="_blank" rel="noreferrer noopener">if(kakao)dev2022 - 도커 없이 컨테이너 만들기</a></p>
      </div>
    </div>
  </div>
</section>
