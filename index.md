---
layout: default
title: TheDyingYAK
description: Notes on red teaming, detection, and why those things fail.
---

<section class="intro">
  <h1>Red team notes. How detections fail, and what to do with that.</h1>
  <p class="muted">A place to write things down so I don't have to remember them twice.</p>
</section>

<section>
  <h2>Writing</h2>
  <ul class="entry-list">
    {% for post in site.posts limit: 6 %}
      <li>
        <a href="{{ post.url | relative_url }}">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d %b %Y" }}</time>
          <span class="entry-title">{{ post.title }}</span>
        </a>
      </li>
    {% endfor %}
  </ul>
  {% if site.posts.size > 6 %}
    <p class="more"><a href="{{ '/writing/' | relative_url }}">All writing</a></p>
  {% endif %}
</section>

<section>
  <h2>Notes</h2>
  <ul class="entry-list">
    {% assign notes = site.notes | sort: "date" | reverse %}
    {% for note in notes %}
      <li>
        <a href="{{ note.url | relative_url }}">
          <span class="kind">{{ note.kind | default: "note" }}</span>
          <span class="entry-title">{{ note.title }}</span>
        </a>
      </li>
    {% endfor %}
  </ul>
</section>

<section>
  <h2>Selected work</h2>
  <ul class="work">
    <li>
      <h3><a href="https://github.com/TheDyingYAK/IDDI">IDDI</a></h3>
      <p>Hashes PE files created under /home and /root on Linux. Red-team deconfliction so you know what you dropped.</p>
    </li>
    <li>
      <h3><a href="https://github.com/TheDyingYAK/opentartarus">OpenTartarus</a></h3>
      <p>Linux remapper for the Razer Tartarus. Profiles, macros, lighting. A Synapse replacement that stays out of Windows.</p>
    </li>
  </ul>
</section>
