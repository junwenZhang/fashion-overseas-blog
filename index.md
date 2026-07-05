---
layout: home
---

<div class="hero">
  <h1>时尚出海课代表</h1>
  <p>助力中国服装品牌出海 · 拆解 TikTok / Instagram 等社媒 · 内容、审美与文化叙事</p>
  <p><strong>搜索小红书 "时尚出海课代表" 获取更多实时案例</strong></p>
</div>

<div class="latest-posts">
  <h2>最新文章</h2>
  <ul>
    {% for post in site.posts limit:10 %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        <span class="post-date">{{ post.date | date: "%Y-%m-%d" }}</span>
      </li>
    {% endfor %}
  </ul>
</div>
