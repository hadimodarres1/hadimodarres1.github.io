---
layout: collection
author_profile: true
entries_layout: grid
classes: wide

---
Hi! I'm Hadi, a data scientist working in healthcare.

I'm currently focusing on building and deploying analytical tools using large-scale health data to support earlier diagnosis, better service planning, and improved outcomes for patients. I enjoy working on end-to-end solutions — from shaping questions with clinicians and policy teams, to developing reproducible pipelines and interpretable models that can be used in real operational settings.

Previously, I led data science at a medical device start-up developing AI tools for detecting cognitive impairment, and before that worked as an analytics consultant across a range of sectors. I hold a PhD in Engineering from the University of Cambridge, and my background spans academic research, healthcare, and applied machine learning.

Below are examples of projects from my recent work and PhD that reflect my interest in using data science to solve meaningful, real-world problems.

{% assign items = site.projects | sort: "order" %}

<div class="entries-grid">
  {% include documents-collection.html entries=items type="grid" %}
</div>

