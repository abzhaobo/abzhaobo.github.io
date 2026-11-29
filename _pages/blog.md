---
layout: default
permalink: /blog/
title: Misc 其他
nav: true
nav_order: 3
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 25
  sort_field: date
  sort_reverse: true
  trail:
    before: 1 # The number of links before the current page
    after: 3 # The number of links after the current page
---

<div class="post">

<!-- {% assign blog_name_size = site.blog_name | size %}
{% assign blog_description_size = site.blog_description | size %}

{% if blog_name_size > 0 or blog_description_size > 0 %}

  <div class="header-bar">
    <h1>{{ site.blog_name }}</h1>
    <h2>{{ site.blog_description }}</h2>
  </div>
  {% endif %} -->

<div class="header-bar blog-header-bar" style="text-align: left; padding-top: 1rem; padding-bottom: 1.25rem;">
  <div class="row align-items-center">
    <!-- 左侧：专栏标题 -->
    <div class="col-12 col-md-5 text-center text-md-left mb-3 mb-md-0">
      <h1 class="m-0">{{ site.blog_name }}</h1>
    </div>
    <!-- 右侧：胡金铨语录电影截图卡片 -->
    <div class="col-12 col-md-7">
      <div class="text-center text-md-right">
        {% include figure.liquid
           path="assets/img/hujinquan.jpeg"
           class="img-fluid rounded shadow-sm blog-header-quote-img"
           zoomable=true
           alt="胡金铨语录"
        %}
      </div>
    </div>
  </div>
</div>

{% if site.display_tags or site.display_categories %}

  <div class="tag-category-list">
    <ul class="p-0 m-0">
      {% for tag in site.display_tags %}
        <li>
          <i class="fa-solid fa-hashtag fa-sm"></i> <a href="{{ tag | slugify | prepend: '/blog/tag/' | relative_url }}">{{ tag }}</a>
        </li>
        {% unless forloop.last %}
          <p>&bull;</p>
        {% endunless %}
      {% endfor %}
      {% if site.display_categories.size > 0 and site.display_tags.size > 0 %}
        <p>&bull;</p>
      {% endif %}
      {% for category in site.display_categories %}
        <li>
          <i class="fa-solid fa-tag fa-sm"></i> <a href="{{ category | slugify | prepend: '/blog/category/' | relative_url }}">{{ category }}</a>
        </li>
        {% unless forloop.last %}
          <p>&bull;</p>
        {% endunless %}
      {% endfor %}
    </ul>
  </div>
  {% endif %}

{% assign featured_posts = site.posts | where: "featured", "true" %}
{% if featured_posts.size > 0 %}
<br>

<div class="container featured-posts">
{% assign is_even = featured_posts.size | modulo: 2 %}
<div class="row row-cols-{% if featured_posts.size <= 2 or is_even == 0 %}2{% else %}3{% endif %}">
{% for post in featured_posts %}
<div class="card-item col">
<a href="{{ post.url | relative_url }}">
<div class="card hoverable">
<div class="row g-0">
<div class="col-md-12">
<div class="card-body">
<div class="float-right">
<i class="fa-solid fa-thumbtack fa-xs"></i>
</div>
<h3 class="card-title text-lowercase">{{ post.title }}</h3>
<p class="card-text">{{ post.description }}</p>

                    {% if post.external_source == blank %}
                      {% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
                    {% else %}
                      {% assign read_time = post.feed_content | strip_html | number_of_words | divided_by: 180 | plus: 1 %}
                    {% endif %}
                    {% assign year = post.date | date: "%Y" %}

                    <p class="post-meta">
                      {{ read_time }} min read &nbsp; &middot; &nbsp;
                      <a href="{{ year | prepend: '/blog/' | prepend: site.baseurl}}">
                        <i class="fa-solid fa-calendar fa-sm"></i> {{ year }} </a>
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </a>
        </div>
      {% endfor %}
      </div>
    </div>
    <hr>

{% endif %}

  {% comment %}
    Optional per-post frontmatter for compact list styling:
    - categories: [AI] / [Academic] / [Essays] / [Data]  (auto-maps to cool / accent / warm / sage tint)
    - thumbnail: assets/img/...             (displays a small zoomable thumbnail on the right)
    - bg_img: assets/img/...                (displays a subtle faded background strip)
    - bg_color: warm                        (manual override: accent/warm/cool/sage/neutral or CSS color)
    - description: "..."                    (displays an optional single-line subtitle)
  {% endcomment %}
  {% if page.pagination.enabled %}
    {% assign postlist = paginator.posts %}
  {% else %}
    {% assign postlist = site.posts %}
  {% endif %}

  {% assign ai_count = 0 %}
  {% assign academic_count = 0 %}
  {% assign essays_count = 0 %}
  {% assign data_count = 0 %}
  {% for p in postlist %}
    {% assign p_cat = p.categories | first %}
    {% if p_cat == 'AI' %}
      {% assign ai_count = ai_count | plus: 1 %}
    {% elsif p_cat == 'Academic' %}
      {% assign academic_count = academic_count | plus: 1 %}
    {% elsif p_cat == 'Essays' %}
      {% assign essays_count = essays_count | plus: 1 %}
    {% elsif p_cat == 'Data' %}
      {% assign data_count = data_count | plus: 1 %}
    {% endif %}
  {% endfor %}

  <div class="blog-category-filter" role="tablist" aria-label="Blog categories">
    <button type="button" class="blog-cat-btn active" role="tab" aria-selected="true" data-blog-cat="all">
      All <span class="blog-cat-count">{{ postlist.size }}</span>
    </button>
    <button type="button" class="blog-cat-btn" role="tab" aria-selected="false" data-blog-cat="AI">
      <span class="cat-dot cat-dot-cool" aria-hidden="true"></span>AI <span class="blog-cat-count">{{ ai_count }}</span>
    </button>
    <button type="button" class="blog-cat-btn" role="tab" aria-selected="false" data-blog-cat="Academic">
      <span class="cat-dot cat-dot-accent" aria-hidden="true"></span>Academic <span class="blog-cat-count">{{ academic_count }}</span>
    </button>
    <button type="button" class="blog-cat-btn" role="tab" aria-selected="false" data-blog-cat="Essays">
      <span class="cat-dot cat-dot-warm" aria-hidden="true"></span>Essays <span class="blog-cat-count">{{ essays_count }}</span>
    </button>
    <button type="button" class="blog-cat-btn" role="tab" aria-selected="false" data-blog-cat="Data">
      <span class="cat-dot cat-dot-sage" aria-hidden="true"></span>Data <span class="blog-cat-count">{{ data_count }}</span>
    </button>
  </div>

  <ul class="post-list post-list-compact">
    {% for post in postlist %}
      {% include post_compact_item.liquid post=post %}
    {% endfor %}
  </ul>

<script>
  (function () {
    var btns = document.querySelectorAll('.blog-cat-btn[data-blog-cat]');
    var items = document.querySelectorAll('.post-list-compact .compact-post-item[data-post-cat]');
    if (!btns.length || !items.length) return;

    btns.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var cat = btn.getAttribute('data-blog-cat');
        btns.forEach(function (b) {
          var active = b === btn;
          b.classList.toggle('active', active);
          b.setAttribute('aria-selected', active ? 'true' : 'false');
        });
        items.forEach(function (item) {
          item.hidden = cat !== 'all' && item.getAttribute('data-post-cat') !== cat;
        });
      });
    });
  })();
</script>

{% if page.pagination.enabled %}
{% include pagination.liquid %}
{% endif %}

</div>
