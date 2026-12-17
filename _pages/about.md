---
layout: minimal-light
permalink: /
title: "Machine Learning Research"
excerpt: "Jingzhou Hu studies identifiability in representation learning and the interpretability and reliability of AI systems."
author_profile: false
redirect_from:
  - /about/
  - /about.html
  - /me/
  - /me/about/
  - /me/about.html
---

<div class="content-section bio" id="about" role="region" aria-labelledby="about-title">
  <h2 id="about-title">About Me</h2>
  <p>I earned my Ph.D. in Computer Science at the University of Florida, where <a href="https://www.cise.ufl.edu/~kejun/">Prof. Kejun Huang</a> was my advisor. As an undergraduate at Nanjing University, I worked with <a href="https://www.lamda.nju.edu.cn/jiangy/">Prof. Yuan Jiang</a> in the LAMDA Group, founded by <a href="https://cs.nju.edu.cn/zhouzh/">Prof. Zhi-Hua Zhou</a>.</p>
</div>

<div class="content-section" id="research" role="region" aria-labelledby="research-title">
  <h2 id="research-title">Research</h2>
  <p>I study <strong>identifiability</strong> in unsupervised representation learning. During my Ph.D., I used high-dimensional geometry to show when matrix factorization can recover hidden structure from data. I also developed algorithms for this task using nonconvex optimization.</p>
  <p>My broader interests include the <strong>interpretability</strong> and <strong>reliability</strong> of AI systems, especially language models and agents. I like using theory to design experiments that tell competing explanations apart.</p>
</div>

<div class="content-section" id="publications" role="region" aria-labelledby="publications-title">
  <div class="section-heading">
    <h2 id="publications-title">Selected Publications</h2>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">View all <span aria-hidden="true">→</span></a>
  </div>
  {% include publication-list.html featured_only=true heading="h3" %}
</div>

<div class="content-section service-copy" id="service" role="region" aria-labelledby="service-title">
  <h2 id="service-title">Academic Service</h2>
  <dl>
    <dt>Conference reviewer</dt>
    <dd>NeurIPS, ICML, ICLR, AISTATS, AAAI, ICASSP, MLSP, IJCNN</dd>
    <dt>Journal reviewer</dt>
    <dd>IEEE Transactions on Signal Processing and Journal of Machine Learning Research</dd>
  </dl>
</div>

{% assign more_page = site.pages | where: "url", "/more/" | first %}
{% if more_page %}<div class="content-section"><a class="text-link" href="{{ more_page.url | relative_url }}">Beyond research <span aria-hidden="true">→</span></a></div>{% endif %}
