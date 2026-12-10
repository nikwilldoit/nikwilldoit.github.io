---
layout: page
title: Blog
heading: Words &amp; thoughts
kicker: THE BLOG
description: Notes on software, technology, things I’m learning and ideas worth sharing.
permalink: /blog/
---
<div class="post-list">
{% assign sorted_posts = site.posts | sort: 'date' | reverse %}
{% for post in sorted_posts %}
  <a class="post-row" href="{{ post.url | relative_url }}"><span class="post-date">{{ post.date | date: '%b %d, %Y' }}</span><span class="post-title-wrap"><strong>{{ post.title }}</strong>{% if post.description %}<small>{{ post.description }}</small>{% elsif post.excerpt %}<small>{{ post.excerpt | strip_html | truncate: 110 }}</small>{% endif %}</span><span class="project-arrow">↗</span></a>
{% else %}
  <p class="empty-state">No posts yet. Add a Markdown file to <code>_posts</code> and it will appear here automatically.</p>
{% endfor %}
</div>
