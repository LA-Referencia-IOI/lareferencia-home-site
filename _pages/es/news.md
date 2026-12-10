---
layout: page
title: "Noticias"
description: "Últimas novedades"
language: es
language_reference: news-index
published: true
---

<header class="contact-page-header">
  <h1 class="contact-page-title">Noticias</h1>
</header>

{% assign news_items = site.news | where: "language", page.language | where: "published", true | sort: "date" | reverse %}

{% if news_items.size > 0 %}
<div id="news-pagination" data-per-page="5" data-total="{{ news_items.size }}">
  <ul class="post-item-list" id="news-list">
    {% for item in news_items %}
      {% assign item_image = item.image %}
      <li class="post-item{% if item_image == nil or item_image == '' %} post-item--text-only{% endif %}" data-index="{{ forloop.index0 }}">
        {% if item_image and item_image != "" %}
          <a class="post-item-media" href="{{ item.url | relative_url }}">
            <img src="{{ item_image | relative_url }}" alt="{{ item.title | escape }}" loading="lazy">
          </a>
        {% endif %}
        <div class="post-item-body">
          <a class="post-item-title" href="{{ item.url | relative_url }}">{{ item.title }}</a>
          <p class="post-meta">{{ item.date | date: "%d %b %Y" }}</p>
          <p class="post-item-excerpt">{{ item.summary | default: item.excerpt | strip_html | strip_newlines | truncate: 180 }}</p>
        </div>
      </li>
    {% endfor %}
  </ul>
  {% include pagination.html %}
</div>
{% else %}
  <p>No hay noticias publicadas en este idioma por ahora.</p>
{% endif %}
