---
layout: swiss-page
title: Teaching
title_zh: 教学
subtitle: Corporate Finance · Asset Pricing · AI in Finance
subtitle_zh: 公司金融 · 资产定价 · 金融AI
permalink: /teaching/
---

{% for course in site.data.teaching %}
<div class="swiss-course">
  <div class="swiss-course__title"><span data-lang-en="{{ course.course }}" data-lang-zh="{{ course.course_zh | default: course.course }}">{{ course.course }}</span></div>
  <div class="swiss-course__meta"><span data-lang-en="{{ course.school }}, {{ course.university }}" data-lang-zh="{{ course.school_zh | default: course.school }}，{{ course.university_zh | default: course.university }}">{{ course.school }}, {{ course.university }}</span> · <span data-lang-en="{{ course.term }}" data-lang-zh="{{ course.term_zh | default: course.term }}">{{ course.term }}</span></div>
  {% if course.description %}
  <div class="swiss-course__desc" style="margin-top:0.5rem;"><span data-lang-en="{{ course.description }}" data-lang-zh="{{ course.description_zh | default: course.description }}">{{ course.description }}</span></div>
  {% endif %}
</div>
{% endfor %}

<h2 class="swiss-section__heading" style="margin-top:3rem;"><span data-lang-en="Teaching Projects" data-lang-zh="教学研究项目">Teaching Projects</span></h2>
<div class="swiss-course">
  <div class="swiss-course__title"><a href="https://finance.xmu.edu.cn/info/1016/76954.htm"><span data-lang-en="Integrating Green Finance into the Undergraduate Financial Economics Curriculum" data-lang-zh="绿色金融赋能金融经济学课程思政的体系化建设与创新人才培养研究">Integrating Green Finance into the Undergraduate Financial Economics Curriculum</span></a></div>
  <div class="swiss-course__meta"><span data-lang-en="Project lead · Xiamen University · 2025" data-lang-zh="项目负责人 · 厦门大学校级课程思政教学研究项目 · 2025 年">Project lead · Xiamen University · 2025</span></div>
</div>
