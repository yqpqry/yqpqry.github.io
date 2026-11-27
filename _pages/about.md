---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a second-year Ph.D. student at the Center on Frontiers of Computing Studies (CFCS), School of Computer Science, Peking University, advised by Prof. Xiaotie Deng.
I received my bachelor's degree from the School of Mathematical Sciences at Beihang University, where I was advised by Prof. Xiao Zhang.

Publications
======

<ul>
{% assign homepage_papers = site.publications | sort: 'date' | reverse %}
{% for paper in homepage_papers %}
  {% assign paper_url = paper.url | relative_url %}
  {% if paper.paperurl and paper.paperurl != empty %}
    {% assign paper_url = paper.paperurl %}
  {% endif %}
  <li><strong>{{ paper.venue | escape }}</strong> · <a href="{{ paper_url | escape }}">{{ paper.title | escape }}</a></li>
{% endfor %}
</ul>

Research Interests
======

My research interests span offline reinforcement learning, generative models, and large language models for sequential decision-making, with auto-bidding in large-scale auctions as a motivating application. Specifically, I'm interested in out-of-distribution generalization and robust, sample-efficient exploration that enable agents to improve beyond the limitations of offline datasets. Currently, I'm passionate about pushing the limits of LLM reasoning and agentic decision-making through reinforcement learning, as well as uncovering the mechanisms underlying these capabilities.

Contact
======

* Email: [qmyao25@stu.pku.edu.cn](mailto:qmyao25@stu.pku.edu.cn), [qingmaoyao@163.com](mailto:qingmaoyao@163.com)
