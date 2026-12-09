---
layout: page
permalink: /research/
title: Research 学术
description:
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

My research explores how institutions shape economic and financial outcomes, and how advances in machine learning can be used to study complex social and economic systems. More broadly, I am interested in methodological questions concerning scientific discovery, prediction, and the generation of knowledge.

<div class="research-page">
  <div class="research-profiles">
    <a href="https://scholar.google.com/citations?user=_XDNDfEAAAAJ" target="_blank" rel="noopener noreferrer" class="research-profile-pill"><i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar</a>
    <a href="https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=2481579" target="_blank" rel="noopener noreferrer" class="research-profile-pill"><i class="ai ai-ssrn" aria-hidden="true"></i> SSRN</a>
  </div>

  <h2 class="research-section-title">Working Papers</h2>
  <div class="publications">
    {% bibliography --group_by none -f working_papers %}
  </div>

  <h2 class="research-section-title">Works in Progress</h2>
  <div class="publications">
    {% bibliography --group_by none -f work_in_progress %}
  </div>

  <h2 class="research-section-title">Publications</h2>
  <div class="publications">
    {% bibliography --group_by none -f papers %}
  </div>
</div>

---

> The cost of computing has dropped exponentially, but the cost of thinking is what it always was. That is why we see so many articles with so many regressions and so little thought.
>
> -- <cite>Zvi Griliches</cite>

> If you torture the data long enough, it will confess.
>
> -- <cite>Ronald Coase</cite>