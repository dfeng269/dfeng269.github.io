---
layout: single
title: "个人主页"
permalink: /
author_profile: true
description: "黄登烽，同济大学附属上海市第十人民医院病理科科研人员，研究方向包括用单细胞以及空间多组学解析结直肠癌肿瘤微环境。"
---

<div class="update-gallery" aria-label="论文代表图滚动展示">
  <div class="update-gallery__track">
  {% for item in site.data.updates limit:3 %}
    {% if item.image %}
    <a class="update-gallery__card" href="{{ item.url }}" target="_blank" rel="noopener noreferrer" aria-label="查看论文：{{ item.title }}">
      <img src="{{ item.image | relative_url }}" alt="{{ item.image_alt | default: item.title }}" loading="eager" decoding="async">
      <span>{% if item.journal %}{{ item.journal }} · {{ item.date }}{% else %}{{ item.title }}{% endif %}</span>
    </a>
    {% endif %}
  {% endfor %}
  {% for item in site.data.updates limit:3 %}
    {% if item.image %}
    <a class="update-gallery__card" href="{{ item.url }}" target="_blank" rel="noopener noreferrer" tabindex="-1" aria-hidden="true">
      <img src="{{ item.image | relative_url }}" alt="" loading="lazy" decoding="async">
      <span>{% if item.journal %}{{ item.journal }} · {{ item.date }}{% else %}{{ item.title }}{% endif %}</span>
    </a>
    {% endif %}
  {% endfor %}
  </div>
</div>

## 最新动态

<div class="update-list">
{% for item in site.data.updates limit:3 %}
  <article class="update-item">
    <time datetime="{{ item.date }}">{{ item.date }}</time>
    <div class="update-item__body">
      <h3>{% if item.url %}<a href="{{ item.url }}" target="_blank" rel="noopener noreferrer">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}</h3>
      {% if item.description %}<p>{{ item.description }}</p>{% endif %}
    </div>
  </article>
{% endfor %}
</div>

{% if site.data.updates.size > 3 %}
<div class="update-more">
  <a href="{{ '/publications/' | relative_url }}" aria-label="查看更多发表论文">&gt;&gt; 更多</a>
</div>
{% endif %}

## 学习和工作经历
- **2027.01-至今**      武汉朗来科技发展有限公司，高级研究员
- **2020.09—2026.12**  同济大学附属上海市第十人民医院病理科，科研助理
- **2018.09—2020.08**　中国科学院脑科学与智能技术卓越创新中心，博士后
- **2012.09—2018.06**　中国科学技术大学，神经生物学博士
- **2008.09—2012.06**　蚌埠医学院（现蚌埠医科大学），生物科学学士

