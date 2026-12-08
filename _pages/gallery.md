---
layout: page
title: gallery
permalink: /gallery/
description: Moments from conferences and research trips.
nav: true
nav_order: 4
---

{% assign events = site.data.gallery %}
{% if events.size == 0 %}

<p class="text-muted">Photos coming soon.</p>
{% endif %}

{% for event in events %}

<h2 class="mt-4">{{ event.title }}</h2>
<p class="text-muted mb-2">{{ event.location }}{% if event.location and event.date %} · {% endif %}{{ event.date }}</p>
<div class="gallery-grid">
  {% for photo in event.photos %}
    <div class="gallery-item">
      {% include figure.liquid loading="lazy" path=photo.src class="img-fluid rounded z-depth-1" zoomable=true caption=photo.caption alt=photo.caption %}
    </div>
  {% endfor %}
</div>
{% endfor %}

<style>
  .gallery-grid { column-count: 3; column-gap: 0.9rem; }
  @media (max-width: 768px) { .gallery-grid { column-count: 2; } }
  .gallery-item { break-inside: avoid; margin-bottom: 0.9rem; }
  .gallery-item figure { margin: 0; }
  .gallery-item img { width: 100%; height: auto; }
  .gallery-item .caption { font-size: 0.82rem; margin-top: 0.3rem; }
</style>
