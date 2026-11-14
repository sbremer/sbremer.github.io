---
layout: page
title: Projects
permalink: /projects/
---

{% assign projects = site.projects | sort: "date" | reverse %}
{% for project in projects %}
### [{{ project.title }}]({{ project.url | relative_url }})
{{ project.summary }}
{% endfor %}
