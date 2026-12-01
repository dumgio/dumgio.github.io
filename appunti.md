---
layout: page
title: Appunti
permalink: /blog/
---

<div class="post-list">
  {% for post in site.posts %}
  <div class="post-item">
    <span class="post-date">{{ post.date | date: "%d.%m.%Y" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </div>
  {% else %}
  <p>Nessun appunto pubblicato ancora.</p>
  {% endfor %}
</div>
