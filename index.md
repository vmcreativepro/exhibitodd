---
layout: default
title: "Exhibit Odd: True Odd Stories"
description: "Documented historical oddities, case files, court records, and animal stories with primary-source citations and full transcripts."
---
<h1>True Odd Stories</h1>
<p>Documented historical oddities, case files, court records, and animal stories. Every episode has a full transcript and its sources.</p>
<h2>Latest</h2>
<ul class="list">
{% assign latest = site.stories | sort: "date" | reverse %}
{% for s in latest limit: 20 %}<li><a href="{{ s.url | relative_url }}">{{ s.title }}</a><br><span class="meta">{{ s.series_label }} · {{ s.date | date: "%B %-d, %Y" }}</span></li>
{% endfor %}
</ul>
<p><a href="{{ '/true-odd-stories/' | relative_url }}">Browse all True Odd Stories</a></p>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Exhibit Odd",
  "url": "{{ site.url }}{{ site.baseurl }}",
  "sameAs": [
    "https://www.youtube.com/@exhibitoddfiles",
    "https://www.instagram.com/exhibitoddfiles",
    "https://www.facebook.com/exhibitoddfiles",
    "https://www.tiktok.com/@exhibitoddfiles"
  ]
}
</script>
