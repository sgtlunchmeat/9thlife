---
layout: page
title: Homebrew
permalink: /homebrew/
---

<ul>
  {% assign brews = site.pages | where_exp: "item", "item.path contains 'homebrew/'" %}
  {% for item in brews %}
    {% unless item.path == "homebrew/index.md" %}
      <li><a href="{{ item.url | relative_url }}">{{ item.title | default: item.path }}</a></li>
    {% endunless %}
  {% endfor %}
</ul>