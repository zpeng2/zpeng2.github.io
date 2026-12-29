---
layout: page
permalink: /teaching/
title: teaching
# description: Course materials, schedules, and resources for classes taught.
nav: true
nav_order: 6
calendar: true
---

<!-- The courses are listed in _data/courses.yml. Edit that file to add or change one. -->
<div class="courses">
  {% assign courses_by_year = site.data.courses | group_by: "year" | sort: "name" | reverse %}
  {% for year_group in courses_by_year %}
  <h2 class="year">{{ year_group.name }}</h2>
  <div class="course-list">
    {% for course in year_group.items %}
    <div class="course-item">
      <h3 class="course-title">
        {% if course.url %}<a href="{{ course.url }}">{{ course.title }}</a>{% else %}{{ course.title }}{% endif %}
      </h3>
      <div class="course-meta">
        <span class="course-term">{{ course.term }}</span>
        <span class="course-school">{{ course.school }}</span>
      </div>
      {% if course.description %}
      <div class="course-description">{{ course.description | markdownify }}</div>
      {% endif %}
    </div>
    {% endfor %}
  </div>
  {% endfor %}
</div>
