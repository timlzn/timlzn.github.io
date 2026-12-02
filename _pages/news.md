---
layout: page
title: News
permalink: /news/
nav: true
nav_order: 1
---

{% assign updates = site.news | sort: 'date' | reverse %}
<ul class="news-archive">
{% for item in updates %}
  <li>
    <time datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: '%b %Y' }}</time>
    <div>{% if item.inline %}{{ item.content | emojify }}{% else %}<a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% endif %}</div>
  </li>
{% endfor %}
</ul>
