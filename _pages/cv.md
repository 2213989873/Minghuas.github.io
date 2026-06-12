---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D in [Your PhD Field], [Your University], [Year]
* M.S. in [Your Master Field], [Your University], [Year]
* B.S. in [Your Bachelor Field], [Your University], [Year]

Work experience
======
* **Associate Professor**
  * Sun Yat-sen University, School of Computer Science and Engineering
  * 2026 - Present

* [Previous Position]
  * [Institution]
  * [Dates]

<!-- Add more work experience as needed -->
  
<!-- Skills
======
* Skill 1
* Skill 2
* Skill 3 -->

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
<!-- Service and leadership
======
* [Service activity 1]
* [Service activity 2] -->
