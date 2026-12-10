
---
layout: page
title: Blog
heading: Blog
description: Notes, ideas and things I've learned.
permalink: /blog/
---

<div class="post-list">

  {% assign sorted_posts = site.posts | sort: 'date' | reverse %}

  {% for post in sorted_posts %}
    <a class="post-row" href="{{ post.url | relative_url }}">
      <span class="post-date">{{ post.date | date: '%b %d, %Y' }}</span>

      <span class="post-title-wrap">
        <strong>{{ post.title }}</strong>

        {% if post.description %}
          <small>{{ post.description }}</small>
        {% endif %}
      </span>

      <span class="project-arrow">→</span>
    </a>
  {% else %}
    <p class="empty-state">No posts yet.</p>
  {% endfor %}

</div>
