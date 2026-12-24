---
title: Start
author: nathan
layout: page
date: 2026-11-07 16:51:04 +1000
---
HTML within a markdown document will render correctly. Markdown within an HTML document will not be rendered.

Kiwifruit (often abbreviated as kiwi), or _Chinese gooseberry_ is the
edible berry of several species of woody vines in the genus Actinidia.

The most common cultivar group of kiwifruit is oval, about the size of
a large hen's egg (5–8 cm (2.0–3.1 in) in length and 4.5–5.5 cm
(1.8–2.2 in) in diameter). It has a fibrous, dull greenish-brown skin
and bright green or golden flesh with rows of tiny, black, edible
seeds. The fruit has a soft texture, with a sweet and unique flavor.

author: {{ page.author }}
<p>{{ page.date | date_to_string }}<p>
The following is rendered html:
<html>
  <body>
    <h1>{{ page.title }}</h1>
    <p>{{ "Hello World!" | downcase }}</p>
  </body>
</html>

<h2>Tags</h2>
This is a nested list of tags updated at: {{ page.date | date_to_string }}
{% for tag in site.tags %}
  <h3>{{ tag[0] }}</h3>
  <ul>
    {% for post in tag[1] %}
      <li><a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a></li>
    {% endfor %}
  </ul>
{% endfor %}
