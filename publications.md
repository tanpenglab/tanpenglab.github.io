
---
layout: default
title: Publications
permalink: /publications/
---

<div class="publications-page">

  <h1>Publications</h1>

  {% assign all_publications = site.data.publications %}

  {% for item in all_publications %}

    <div class="publication-item" style="margin-bottom: 28px;">

      <h3 style="margin-bottom: 6px;">
        {% if item.url and item.url != '#' %}
          <a href="{{ item.url }}" target="_blank" rel="noopener noreferrer">
            {{ item.title }}
          </a>
        {% else %}
          {{ item.title }}
        {% endif %}
      </h3>

      {% if item.authors %}
        <p class="publication-authors" style="margin-bottom: 5px;">
          {{ item.authors }}
        </p>
      {% endif %}

      <p class="publication-journal" style="margin-bottom: 5px;">
        <strong>{{ item.journal }}</strong>
        {% if item.date %}
          <span> | {{ item.date }}</span>
        {% endif %}
      </p>

      {% if item.note %}
        <p class="publication-note" style="margin-bottom: 5px;">
          {{ item.note }}
        </p>
      {% endif %}

      {% if item.images %}
        <div class="publication-image" style="margin-top: 10px; margin-bottom: 10px;">
          {% if item.images contains 'http' %}
            <img src="{{ item.images }}"
                 alt="{{ item.title }}"
                 style="max-width: 100%; height: auto;">
          {% else %}
            <img src="{{ item.images | relative_url }}"
                 alt="{{ item.title }}"
                 style="max-width: 100%; height: auto;">
          {% endif %}
        </div>
      {% endif %}

    </div>

  {% endfor %}

</div>
