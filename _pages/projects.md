---
layout: page
title: Fieldwork
permalink: /projects/
nav: true
nav_order: 3
---

{% assign expeditions = site.projects | where: "category", "fieldwork" | sort: "importance" %}
<ul class="field-register">
{% for expedition in expeditions %}
  {% assign cover_path = expedition.path | split: "/" | last | replace: ".md", ".jpg" | prepend: "/assets/img/fieldwork/" %}
  {% assign cover = site.static_files | where: "path", cover_path | first %}
  <li{% if cover %} class="has-cover" style="--cover: url('{{ cover_path | relative_url }}')"{% endif %}>
    <div>
      <h2><a href="{{ expedition.url | relative_url }}">{{ expedition.title }}</a></h2>
      <p>{{ expedition.description }}</p>
    </div>
  </li>
{% endfor %}
</ul>
