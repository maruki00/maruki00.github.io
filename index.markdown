---
layout: home
---

<div class="blog-controls">
  <!-- Search Bar -->
  <input
    type="text"
    id="search-input"
    placeholder="Search posts by title, keyword, or tag..."
    aria-label="Search posts"
  />

  <!-- Tags Filter -->
  <div id="tag-filters">
    <button class="tag-btn active" data-tag="all">All posts</button>
    {% assign all_tags = site.tags | sort %}
    {% for tag in all_tags %}
      <button class="tag-btn" data-tag="{{ tag[0] | slugify }}">#{{ tag[0] }}</button>
    {% endfor %}
  </div>
</div>

<!-- Posts List -->
<ul id="posts-list" class="post-list">
  {% for post in site.posts %}
    <li
      class="post-item"
      data-title="{{ post.title | downcase | escape }}"
      data-tags="{% for tag in post.tags %}{{ tag | slugify }} {% endfor %}"
      data-excerpt="{{ post.excerpt | strip_html | downcase | escape }}"
    >
      <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
      <h3>
        <a class="post-link" href="{{ post.url | relative_url }}">
          {{ post.title | escape }}
        </a>
      </h3>
      {% if post.tags.size > 0 %}
        <div class="post-tags">
          {% for tag in post.tags %}
            <span class="tag-badge">#{{ tag }}</span>
          {% endfor %}
        </div>
      {% endif %}
    </li>
  {% endfor %}
</ul>

<p id="no-results" style="display: none;">No matching posts found.</p>

<style>
  .blog-controls {
    margin: 1.5rem 0 2rem;
  }
  #search-input {
    width: 100%;
    padding: 0.65rem 0.9rem;
    font-size: 0.95rem;
    border: 1px solid #d1d5db;
    border-radius: 8px;
    margin-bottom: 1rem;
    box-sizing: border-box;
  }
  #tag-filters {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
  }
  .tag-btn {
    padding: 0.3rem 0.7rem;
    font-size: 0.82rem;
    border-radius: 999px;
    border: 1px solid #d1d5db;
    background: #fff;
    cursor: pointer;
  }
  .tag-btn.active {
    background: #0f172a;
    color: #fff;
    border-color: #0f172a;
  }
  .post-tags {
    margin-top: 0.35rem;
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
  }
  .tag-badge {
    font-size: 0.78rem;
    background: #f1f5f9;
    padding: 0.15rem 0.5rem;
    border-radius: 6px;
    color: #334155;
  }
</style>

<script>
  (function () {
    const searchInput = document.getElementById('search-input');
    const tagButtons = document.querySelectorAll('.tag-btn');
    const postItems = document.querySelectorAll('.post-item');
    const noResults = document.getElementById('no-results');

    let activeTag = 'all';

    function filterPosts() {
      const query = searchInput.value.trim().toLowerCase();
      let visibleCount = 0;

      postItems.forEach((item) => {
        const title = item.dataset.title || '';
        const tags = item.dataset.tags || '';
        const excerpt = item.dataset.excerpt || '';

        const matchesTag = activeTag === 'all' || tags.split(/\s+/).includes(activeTag);
        const matchesQuery =
          !query || title.includes(query) || tags.includes(query) || excerpt.includes(query);

        if (matchesTag && matchesQuery) {
          item.style.display = '';
          visibleCount++;
        } else {
          item.style.display = 'none';
        }
      });

      noResults.style.display = visibleCount === 0 ? 'block' : 'none';
    }

    searchInput.addEventListener('input', filterPosts);

    tagButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        tagButtons.forEach((b) => b.classList.remove('active'));
        btn.classList.add('active');
        activeTag = btn.dataset.tag;
        filterPosts();
      });
    });
  })();
</script>
