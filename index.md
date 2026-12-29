---
layout: default
title: 每日科技简报
---
{% for post in site.posts %}
{% if forloop.first %}
# [{{ post.title }}]({{ post.url | relative_url }})

{{ post.content }}
{% else %}
{% if forloop.index == 2 %}
## 往期简报
{% endif %}
- [{{ post.title }}]({{ post.url | relative_url }})
{% endif %}
{% endfor %}
