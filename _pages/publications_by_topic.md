---
layout: page
permalink: /publications/by-topic/
title: Publications
publications_view: topic
years: [2026, 2025, 2024, 2023, 2022, 2021, 2019, 2018]
topics:
  - Security architectures for autonomous AI systems
  - Making security and distributed ML practical
  - Understanding computational limits of security in ML
  - Program Analysis and Synthesis
nav: false
---

<div class="publications">

{% include publication_views.html %}

{% for topic in page.topics %}
  <h2>{{ topic | escape }}</h2>
  {% for y in page.years %}
    {% bibliography -f papers -q @*[topic={{ topic }} && year={{y}}]* %}
  {% endfor %}
{% endfor %}

</div>
