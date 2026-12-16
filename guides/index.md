---
layout: article
title: "技术文章"
description: "按学习顺序整理的技术笔记：Git、域名、服务器、证书、反向代理与自动部署。"
permalink: /guides/
---

<div class="page-intro">
  <p class="eyebrow">GUIDES · {{ site.guides | size }} 篇</p>
  <h1>技术文章</h1>
  <p class="lede">从 Git、域名到证书和部署的实操笔记，按学习顺序排列。</p>
</div>

{% assign ordered_guides = site.guides | sort: 'guide_order' %}

<ol class="guide-list">
{% for guide in ordered_guides %}
  {% assign guide_chars = guide.content | strip_html | strip_newlines | size %}
  {% assign guide_minutes = guide_chars | divided_by: 400 | plus: 1 %}
  {% assign guide_hours = guide_minutes | divided_by: 60 %}
  {% assign guide_rem = guide_minutes | modulo: 60 %}
  <li class="guide-entry">
    <a class="guide-link" href="{{ guide.url | relative_url }}">
      <span class="guide-number" aria-hidden="true"></span>
      <span class="guide-copy">
        <span class="guide-title">{{ guide.title | escape }}</span>
        {% if guide.description %}<span class="guide-desc">{{ guide.description | escape }}</span>{% endif %}
        <span class="guide-meta">
          {% if guide.date %}<time datetime="{{ guide.date | date: '%Y-%m-%d' }}">{{ guide.date | date: '%Y-%m-%d' }}</time>{% endif %}
          <span>{% if guide_hours > 0 %}约 {{ guide_hours }} 小时{% if guide_rem > 0 %} {{ guide_rem }} 分钟{% endif %}{% else %}约 {{ guide_minutes }} 分钟{% endif %}</span>
        </span>
      </span>
      <span class="guide-arrow" aria-hidden="true">↗</span>
    </a>
  </li>
{% endfor %}
</ol>
