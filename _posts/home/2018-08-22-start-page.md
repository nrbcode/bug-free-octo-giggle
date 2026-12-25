---
title: Start
author: nathan
layout: page
date: 2026-11-07 16:51:04 +1000
---
### Jekyll
This is the base Jekyll theme. You can find out more info about customizing your Jekyll theme, as well as basic Jekyll usage documentation at [jekyllrb.com](https://jekyllrb.com/)

You can find the source code for Minima at GitHub:
[jekyll][jekyll-organization] /
[minima](https://github.com/jekyll/minima)

You can find the source code for Jekyll at GitHub:
[jekyll][jekyll-organization] /
[jekyll](https://github.com/jekyll/jekyll)

[jekyll-organization]: https://github.com/jekyll
[Welcome]({% post_url home/2026-11-07-welcome %})

Author: {{ page.author }}. Date: {{ page.date | date_to_string }}. Greeting: {{ "Hello World!" | downcase }}

#### Data files
This is generated from a data file.
<ul>
{% for member in site.data.members %}
  <li>
    <a href="https://github.com/{{ member.github }}">
      {{ member.name }}
    </a>
  </li>
{% endfor %}
</ul>

#### Categories
{% for cat in site.categories %}
  <h4>{{ cat[0] }}</h4>
  <ul>
    {% for post in cat[1] %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </li>
    {% endfor %}
  </ul>
{% endfor%}

#### Tags
{% for tag in site.tags %}
  <h3>{{ tag[0] }}</h3>
  <ul>
    {% for post in tag[1] %}
      <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
    {% endfor %}
  </ul>
{% endfor %}
