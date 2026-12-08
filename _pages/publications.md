---
layout: archive
title: "Publications"
description: "Journal articles and preprints by Yun-Ao Xiao, including first-author research and collaborative work in astronomy."
permalink: /publications/
author_profile: true
---

{% assign published = site.publications | where: "status", "published" | sort: "date" | reverse %}
{% assign first_author = published | where: "role", "first-author" %}
{% assign coauthored = published | where: "role", "co-author" %}
{% assign preprints = site.publications | where: "status", "preprint" | sort: "date" | reverse %}

<p>{{ published.size }} journal articles, including {{ first_author.size }} first-author papers{% if preprints.size > 0 %}, plus {{ preprints.size }} preprint{% if preprints.size != 1 %}s{% endif %}{% endif %}. See also my <a href="https://orcid.org/0009-0004-2243-8289">ORCID record</a>.</p>

<nav class="publication-nav" aria-label="Publication categories"><a href="#first-author">First author</a><a href="#coauthored">Co-authored</a>{% if preprints.size > 0 %}<a href="#preprints">Preprints</a>{% endif %}</nav>

<h2 id="first-author">First-author publications</h2>
{% for post in first_author %}
  {% include publication-entry.html post=post %}
{% endfor %}

<h2 id="coauthored">Co-authored publications</h2>
{% for post in coauthored %}
  {% include publication-entry.html post=post %}
{% endfor %}

{% if preprints.size > 0 %}
<h2 id="preprints">Preprints</h2>
{% for post in preprints %}
  {% include publication-entry.html post=post %}
{% endfor %}
{% endif %}
