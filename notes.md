---
layout: page
title: All Notes
permalink: /notes/
---

Browse all research notes in this garden.

## By Research Stage

### Evergreen
{% assign evergreen = site.notes | where: "status", "evergreen" | sort: "title" %}
{% if evergreen.size > 0 %}
<ul>
{% for note in evergreen %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title }}</a></li>
{% endfor %}
</ul>
{% else %}
*No evergreen notes yet.*
{% endif %}

### Budding
{% assign budding = site.notes | where: "status", "budding" | sort: "title" %}
{% if budding.size > 0 %}
<ul>
{% for note in budding %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title }}</a></li>
{% endfor %}
</ul>
{% else %}
*No budding notes yet.*
{% endif %}

### Seedling
{% assign seedling = site.notes | where: "status", "seedling" | sort: "title" %}
{% if seedling.size > 0 %}
<ul>
{% for note in seedling %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title }}</a></li>
{% endfor %}
</ul>
{% else %}
*No seedling notes yet.*
{% endif %}

---

## By Category

### Market Analysis
{% assign market = site.notes | where_exp: "note", "note.tags contains 'market-analysis'" | sort: "title" %}
{% if market.size > 0 %}
<ul>
{% for note in market %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title }}</a></li>
{% endfor %}
</ul>
{% else %}
*No market analysis notes yet.*
{% endif %}

### Card Sets & Expansions
{% assign sets = site.notes | where_exp: "note", "note.tags contains 'sets'" | sort: "title" %}
{% if sets.size > 0 %}
<ul>
{% for note in sets %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title }}</a></li>
{% endfor %}
</ul>
{% else %}
*No set analysis notes yet.*
{% endif %}

### Grading
{% assign grading = site.notes | where_exp: "note", "note.tags contains 'grading'" | sort: "title" %}
{% if grading.size > 0 %}
<ul>
{% for note in grading %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title }}</a></li>
{% endfor %}
</ul>
{% else %}
*No grading notes yet.*
{% endif %}

### Investment
{% assign investment = site.notes | where_exp: "note", "note.tags contains 'investment'" | sort: "title" %}
{% if investment.size > 0 %}
<ul>
{% for note in investment %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title }}</a></li>
{% endfor %}
</ul>
{% else %}
*No investment notes yet.*
{% endif %}

---

## All Notes (A-Z)

{% assign all_notes = site.notes | sort: "title" %}
<ul class="note-list">
{% for note in all_notes %}
  <li>
    <a href="{{ note.url | relative_url }}">{{ note.title }}</a>
    {% if note.status %}
    <span class="status-badge status-{{ note.status }}">{{ note.status }}</span>
    {% endif %}
  </li>
{% endfor %}
</ul>
