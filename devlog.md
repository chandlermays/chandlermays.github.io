---
layout: post
title: Dev Log
description: Milestones and architecture decisions, as they happen
image: null
nav-menu: true
show_tile: false
---

An archive of the development updates I post on [LinkedIn](https://www.linkedin.com/in/chandler-mays-40385516b/): milestones, design decisions, and what I learned along the way. Newest first.

{% for post in site.posts %}
<h3><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a></h3>
<p><em>{{ post.date | date: "%B %-d, %Y" }}{% if post.project %} · {{ post.project }}{% endif %}</em><br />
{{ post.description }}</p>
{% unless forloop.last %}<hr />{% endunless %}
{% endfor %}