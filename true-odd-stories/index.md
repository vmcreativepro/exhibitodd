---
layout: default
title: "True Odd Stories"
description: "Every Exhibit Odd episode: documented true stories with transcripts, sources and image credits."
---
<h1>True Odd Stories</h1>
<p>Every Exhibit Odd episode, with the full transcript and sources.</p>
{% assign cats = site.stories | map: "series_slug" | uniq | sort %}
<p class="meta">{% for c in cats %}{% assign first = site.stories | where: "series_slug", c | first %}<a href="{{ '/true-odd-stories/' | append: c | append: '/' | relative_url }}">{{ first.series_label }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
<ul class="list">
{% assign all = site.stories | sort: "date" | reverse %}
{% for s in all %}<li><a href="{{ s.url | relative_url }}">{{ s.title }}</a><br><span class="meta">{{ s.series_label }} · {{ s.date | date: "%B %-d, %Y" }}</span></li>
{% endfor %}
</ul>
