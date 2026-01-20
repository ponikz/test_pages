---
layout: default
title: "Главная"
---

# Привет!

Это мой небольшой блог на Jekyll, опубликованный с помощью GitVerse Pages.

## Последние записи

<ul>
    {% for post in site.posts %}
    <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
    {% endfor %}
</ul>
 
---

Если вы здесь впервые — добро пожаловать
