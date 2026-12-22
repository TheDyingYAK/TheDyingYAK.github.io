---
layout: page
title: Notes
permalink: /notes/
lede: Checklists, link dumps, and things I want to find again.
---

<ul class="entry-list">
  {% assign notes = site.notes | sort: "date" | reverse %}
  {% for note in notes %}
    <li>
      <a href="{{ note.url | relative_url }}">
        <time datetime="{{ note.date | date_to_xmlschema }}">{{ note.date | date: "%d %b %Y" }}</time>
        <span class="entry-title">{{ note.title }}</span>
      </a>
    </li>
  {% endfor %}
</ul>
