---
layout: default
title: Publications
permalink: /publications/
---

<style>
.pub-list .pub-gallery {
    display: none;
}

.pub-list .pub-gallery.pub-gallery--show {
    display: flex !important;
    margin-top: 18px;
}

.pub-list .pub-gallery.pub-gallery--featured {
    display: flex !important;
    width: 100%;
    justify-content: center;
}

.pub-list .pub-gallery.pub-gallery--featured img {
    width: 66.666%;
    max-width: 66.666%;
    max-height: none;
    display: block;
    margin: 0 auto;
}
</style>

<section class="section">

    <div class="section-head">
        <div>
            <p class="eyebrow">PUBLICATIONS</p>

            <div class="scholar-row" style="margin: 8px 0 0 0;">
                <a href="https://scholar.google.com/citations?user=i6kV0H8AAAAJ&hl=en&oi=ao"
                   target="_blank"
                   rel="noopener noreferrer">
                    <img src="{{ site.data.site.publications_scholar_image }}"
                         alt="Google Scholar">
                </a>
            </div>

            <p style="margin: 12px 0 0 0;">
                # denotes co-first authors; * denotes corresponding authors
            </p>
        </div>
    </div>

    {% comment %}
    Merge publications and reviews.
    Undated, In Press and In Revision articles appear first.
    Dated publications are sorted in reverse chronological order.
    {% endcomment %}

    {% assign all_publications = site.data.publications | concat: site.data.reviews %}

    {% assign undated_publications = "" | split: "" %}
    {% assign dated_publications = "" | split: "" %}

    {% for item in all_publications %}

        {% assign current_date = item.date | default: "" | strip %}

        {% assign is_undated = false %}

        {% if current_date == "" or current_date == "In Press" or current_date == "In Revision" %}
            {% assign is_undated = true %}
        {% endif %}

        {% if is_undated %}
            {% assign undated_publications = undated_publications | push: item %}
        {% else %}
            {% assign dated_publications = dated_publications | push: item %}
        {% endif %}

    {% endfor %}

    {% assign dated_publications = dated_publications | sort: "date" | reverse %}

    {% assign sorted_publications = undated_publications | concat: dated_publications %}

    <div class="pub-list">

        {% assign article_image_count = 0 %}

        {% for item in sorted_publications %}

        <article class="pub-item">

            <div class="pub-meta">
                <span class="pub-journal">{{ item.journal }}</span>

                {% if item.date %}
                <span>•</span>
                <span class="pub-date">{{ item.date }}</span>
                {% endif %}
            </div>

            <div class="pub-title">
                {% if item.url == '#' or item.url == nil or item.url == empty %}
                    {{ item.title }}
                {% else %}
                    <a href="{{ item.url }}"
                       target="_blank"
                       rel="noopener noreferrer">
                        {{ item.title }}
                    </a>
                {% endif %}
            </div>

            <div>{{ item.authors }}</div>

            {% if item.note %}
            <div class="note">{{ item.note }}</div>
            {% endif %}

            {% if item.images %}

                {% assign hide_this_image = false %}

                {% if item.journal == 'Nucleic Acids Research' or item.journal == 'Advanced Biology' %}
                    {% assign hide_this_image = true %}
                {% endif %}

                {% if article_image_count < 3 and hide_this_image == false %}

                <div class="pub-gallery pub-gallery--show{% if article_image_count == 0 %} pub-gallery--featured{% endif %}">
                    {% for img in item.images %}
                    <img src="{{ img | relative_url }}"
                         alt="{{ item.title }} figure {{ forloop.index }}">
                    {% endfor %}
                </div>

                {% endif %}

                {% assign article_image_count = article_image_count | plus: 1 %}

            {% endif %}

        </article>

        {% endfor %}

    </div>

</section>
</Code
