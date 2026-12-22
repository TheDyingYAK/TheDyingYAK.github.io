---
layout: page
title: Writing
permalink: /writing/
lede: Longer pieces. Essays, not checklists.
---

<ul class="entry-list">
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d %b %Y" }}</time>
        <span class="entry-title">{{ post.title }}</span>
      </a>
    </li>
  {% endfor %}
</ul>
