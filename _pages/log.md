---
layout: default
permalink: /log/
title: log
nav: true
nav_order: 3
---

<div class="post">

  <header class="post-header mb-4">
    <h1 class="post-title">log</h1>
    <p class="post-description">release notes, changelogs, and automated updates</p>
  </header>

  {% if site.log %}{% assign log_entries = site.log | where_exp: "item", "item.hidden != true" | sort: "date" | reverse %}{% else %}{% assign log_entries = "" | split: "" %}{% endif %}

  {% if log_entries.size == 0 %}
    <p class="text-muted py-4" style="font-family: var(--global-font-family-mono, monospace); font-size: 0.88rem;">
      [no log entries yet]
    </p>
  {% else %}
    <ul class="post-list list-unstyled">
      {% for entry in log_entries %}
        {% assign read_time = entry.content | number_of_words | divided_by: 180 | plus: 1 %}
        {% assign tags = entry.tags | join: "" %}
        {% assign categories = entry.categories | join: "" %}

        <li class="mb-4 pb-3 border-bottom">
          <div class="d-flex flex-wrap justify-content-between align-items-baseline mb-1">
            <h3 class="mb-0">
              <a class="post-title" href="{{ entry.url | relative_url }}">{{ entry.title }}</a>
            </h3>
            <span class="text-muted" style="font-family: var(--global-font-family-mono, monospace); font-size: 0.78rem;">
              {{ entry.date | date: '%Y.%m.%d' }} &middot; {{ read_time }} min read
            </span>
          </div>

          {% if entry.description %}
            <p class="mb-2 text-muted" style="font-size: 0.95rem;">{{ entry.description }}</p>
          {% endif %}

          {% if tags != "" or categories != "" %}
            <div class="post-tags" style="font-family: var(--global-font-family-mono, monospace); font-size: 0.75rem;">
              {% for category in entry.categories %}
                <span class="mr-2 text-muted">[{{ category }}]</span>
              {% endfor %}
              {% for tag in entry.tags %}
                <span class="mr-2 text-muted">#{{ tag }}</span>
              {% endfor %}
            </div>
          {% endif %}
        </li>
      {% endfor %}
    </ul>
  {% endif %}

</div>
