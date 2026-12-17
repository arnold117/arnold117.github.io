---
layout: page
permalink: /notes/
title: Chinese Notes & Earlier Tutorials
description: Chinese companions to English essays, open-source templates, and earlier technical notes kept online for reference.
nav: false
---

<p>
  <a href="{{ '/blog/' | relative_url }}">&larr; Back to Blog (English)</a>
</p>

{% assign zh_editions = site.notes | where: "kind", "zh-edition" | sort: "date" | reverse %}
{% if zh_editions.size > 0 %}
<h2>中文版与随笔 (Chinese Editions)</h2>
<ul class="post-list">
  {% for note in zh_editions %}
  <li>
    <h3>
      <a class="post-title" href="{{ note.url | relative_url }}">{{ note.title }}</a>
    </h3>
    {% if note.description %}
    <p>{{ note.description }}</p>
    {% endif %}
    <p class="post-meta">
      {{ note.date | date: '%B %d, %Y' }}
      {% if note.en_url %}
      &nbsp;&middot;&nbsp;
      <a href="{{ note.en_url | relative_url }}">English version</a>
      {% endif %}
    </p>
  </li>
  {% endfor %}
</ul>
{% endif %}

{% assign tech_notes = site.notes | where: "kind", "tech" | sort: "date" | reverse %}
{% if tech_notes.size > 0 %}
<h2>技术笔记与模板 (Technical Notes &amp; Templates)</h2>
<ul class="post-list">
  {% for note in tech_notes %}
  <li>
    <h3>
      <a class="post-title" href="{{ note.url | relative_url }}">{{ note.title }}</a>
    </h3>
    {% if note.description %}
    <p>{{ note.description }}</p>
    {% endif %}
    <p class="post-meta">
      {{ note.date | date: '%B %d, %Y' }}
      {% if note.tags and note.tags.size > 0 %}
      &nbsp;&middot;&nbsp;
      {% for tag in note.tags %}
      <i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}{% unless forloop.last %}&nbsp;{% endunless %}
      {% endfor %}
      {% endif %}
    </p>
  </li>
  {% endfor %}
</ul>
{% endif %}
