---
title: Research
nav:
  order: 1
  tooltip: Published works
---

# Research

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

{% include section.html %}

{% comment %}
To feature a paper, set lookup to its DOI or title, then remove the comment tags.

## Highlighted

{% include citation.html lookup="" style="rich" %}

{% include section.html %}
{% endcomment %}

## All

{% include search-box.html %}

{% include search-info.html %}

{% include list.html data="citations" component="citation" style="rich" %}
