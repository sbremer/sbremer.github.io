---
layout: page
title: Home
---

Hi! This is a small collection of things I've made. Have a look around.

## Recent work

{% assign projects = site.projects | sort: "date" | reverse %}
{% for project in projects limit: 5 %}
- [{{ project.title }}]({{ project.url | relative_url }}) — {{ project.summary }}
{% endfor %}

[All projects →]({{ "/projects/" | relative_url }})
