---
layout: single
title: "研究团队"
permalink: /team/
author_profile: true
---

## 团队简介

课题组主要围绕自然语言处理、事件抽取、情感分析、多模态数据分析、大语言模型及财经文本智能分析等方向开展研究，注重基础理论、算法模型和实际应用相结合。


<style>
.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 320px), 1fr));
  gap: 18px;
  margin: 20px 0 30px;
}

.team-card {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding: 16px;
  border: 1px solid rgba(128,128,128,0.3);
  border-radius: 10px;
}

.team-photo {
  width: 95px;
  height: 125px;
  object-fit: cover;
  border-radius: 5px;
  flex-shrink: 0;
}

.team-placeholder {
  width: 95px;
  height: 125px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(128,128,128,0.12);
  border-radius: 5px;
  flex-shrink: 0;
  font-size: 28px;
}

.team-info {
  flex: 1;
  min-width: 0;
}

.team-info h3 {
  margin: 0 0 8px;
  font-size: 1.1em;
}

.team-info p {
  margin: 5px 0;
  font-size: 0.85em;
  line-height: 1.6;
}

@media (max-width: 480px) {
  .team-card {
    gap: 12px;
    padding: 12px;
  }

  .team-photo,
  .team-placeholder {
    width: 75px;
    height: 100px;
  }
}
</style>

{% for group in site.data.team %}
{% if group.members.size > 0 %}

<h2>{{ group.title }}</h2>

<div class="team-grid">
{% for member in group.members %}
  <div class="team-card">
    {% if member.photo and member.photo != "" %}
    <img class="team-photo"
         src="{{ member.photo | relative_url }}"
         alt="{{ member.name }}"
         loading="lazy">
    {% else %}
    <div class="team-placeholder">
      {{ member.name | slice: 0, 1 }}
    </div>
    {% endif %}

    <div class="team-info">
      <h3>{{ member.name }}</h3>
      <p>{{ member.grade }}</p>

      {% if member.research and member.research != "" %}
      <p><strong>研究方向：</strong>{{ member.research }}</p>
      {% endif %}

      {% if member.achievements and member.achievements != "" %}
      <p><strong>代表性成果：</strong>{{ member.achievements }}</p>
      {% endif %}

      {% if member.destination and member.destination != "" %}
      <p><strong>毕业去向：</strong>{{ member.destination }}</p>
      {% endif %}

      {% if member.homepage and member.homepage != "" %}
      <p><a href="{{ member.homepage }}">个人主页</a></p>
      {% endif %}
    </div>
  </div>
{% endfor %}
</div>

{% endif %}
{% endfor %}


<!-- ## 学生科研与学业成果
- 万伟，TOIS论文1篇。
- 陈宇欣（2024级硕士研究生），获国家奖学金，《软件学报》论文1篇。
- 刘涛（2023级硕士研究生），获国家奖学金，ACL 2025 论文1篇。 -->

## 学科竞赛

### 研究生

| 年份 | 学生 | 竞赛 | 奖项 |
| --- | --- | --- | --- |
| 2025 | 熊振威、陈宇欣、刘涛 | 华为杯中国研究生数学建模竞赛 | 国家三等奖 |
| 2025 | 万伟、温志伟、刘也驰 | 华为杯中国研究生数学建模竞赛 | 国家三等奖 |
| 2025 | 陈玉星、刘超、黄毅斌 | 江西省研究生数学建模竞赛 | 省一等奖 |

### 本科生

| 年份 | 学生 | 竞赛 | 奖项 |
| --- | --- | --- | --- |
| 2026 | 胡强 | 第十七届蓝桥杯 C/C++程序设计全国总决赛 | 三等奖 |
| 2026 | 胡强 | 第十七届蓝桥杯 C/C++程序设计江西赛区 | 一等奖 |
| 2026 | 潘荣轩 | 第十七届蓝桥杯 C/C++程序设计江西赛区 | 二等奖 |

## 学生科研项目

### 博士研究生科研项目

- 帅宇鑫，篇章级复杂事件论元抽取，江西省研究生创新专项资金项目（2025）。

### 硕士研究生科研项目

- 陈宇欣，基于多结构重构和剪枝图的复杂句多方面情感分析，第二十届学生科研课题（2025），优秀结题。
- 万伟，基于三折多焦点异构图的对话情感四元组分析，第二十届学生科研课题（2025），合格结题。

### 本科生创新创业训练项目

- 涂紫妍，基于预热插值融合与双偏置增强的事件论元抽取，大学生创新创业计划校级一般项目（2026）。
- 陈欣雨，基于双向预测迭代和角色更新的篇章级事件论元抽取，大学生创新创业计划校级重点项目（2025），合格结题。

## 团队培养方式

通过定期课题组会、论文研读、科研进展交流和个性化指导，帮助学生提升学术素养、研究能力与创新能力。
