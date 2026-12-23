---
layout: default
title: Games & Software
permalink: /software/
redirect_from:
  - /games/
---

<div class="article-search">
  <div class="search-box">
    <svg class="search-icon" viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></svg>
    <input type="search" id="article-search-input" placeholder="Search games & software by title, tag or description&hellip;" autocomplete="off">
    <button type="button" id="article-search-clear-btn" class="search-clear-btn" aria-label="Clear search" hidden>&times;</button>
  </div>
  <p id="article-search-empty" class="description" hidden>Nothing matches that. <a href="/software/" id="article-search-clear">Clear search</a></p>
</div>

{% assign all_projects = site.games %}
{% if site.software %}
  {% assign all_projects = all_projects | concat: site.software %}
{% endif %}
{% assign all_projects = all_projects | sort: 'date' | reverse %}
{% for project in all_projects %}
  {% unless project.exclude_from_listing %}
  {% assign tag_slugs = "" %}
  {% for tag in project.tags %}
    {% assign one_tag_slug = tag | slugify %}
    {% assign tag_slugs = tag_slugs | append: one_tag_slug | append: " " %}
  {% endfor %}
  <div class="article-preview" data-tags="{{ tag_slugs | strip }}">
    {% if project.image %}
      <a href="{{ project.url }}">
        <img src="{{ project.image }}" alt="{{ project.title }}" class="article-thumbnail">
      </a>
    {% endif %}
    <div class="article-content">
      <h2><a href="{{ project.url }}">{{ project.title }}</a></h2>

    {% if project.tags %}
      <div class="tags">
        {% for tag in project.tags %}
          <a class="tag" href="#{{ tag | slugify }}">{{ tag }}</a>
        {% endfor %}
      </div>
    {% endif %}

    {% if project.description %}
      <p class="description">{{ project.description }}</p>
    {% endif %}
    </div>
  </div>
  {% endunless %}
{% endfor %}

<script>
(function () {
  var input = document.getElementById('article-search-input');
  var emptyMsg = document.getElementById('article-search-empty');
  var clearLink = document.getElementById('article-search-clear');
  var clearBtn = document.getElementById('article-search-clear-btn');
  var cards = Array.prototype.slice.call(document.querySelectorAll('.article-preview'));

  function updateClearBtn() {
    clearBtn.hidden = !input.value;
  }

  function clearSearch() {
    input.value = '';
    applyFilter('');
    updateClearBtn();
    if (history.replaceState) history.replaceState(null, '', location.pathname);
  }

  function slugify(s) {
    return s.toLowerCase().trim().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '');
  }

  function applyFilter(query) {
    query = (query || '').toLowerCase().trim();
    var visible = 0;
    cards.forEach(function (card) {
      var matches = !query || card.textContent.toLowerCase().indexOf(query) !== -1;
      card.hidden = !matches;
      if (matches) visible++;
    });
    emptyMsg.hidden = visible !== 0;
  }

  function filterByTagSlug(slug) {
    var match = null;
    cards.forEach(function (card) {
      if (!match && (' ' + card.dataset.tags + ' ').indexOf(' ' + slug + ' ') !== -1) {
        var tagEl = card.querySelector('.tag[href="#' + slug + '"]');
        if (tagEl) match = tagEl.textContent.trim();
      }
    });
    if (match) {
      input.value = match;
      applyFilter(match);
      return true;
    }
    return false;
  }

  input.addEventListener('input', function () {
    applyFilter(input.value);
    updateClearBtn();
    if (history.replaceState) {
      var slug = input.value.trim() ? slugify(input.value) : '';
      history.replaceState(null, '', slug ? '#' + slug : location.pathname);
    }
  });

  document.querySelectorAll('.article-preview .tag').forEach(function (tagEl) {
    tagEl.addEventListener('click', function (e) {
      e.preventDefault();
      var slug = tagEl.getAttribute('href').slice(1);
      filterByTagSlug(slug);
      updateClearBtn();
      if (history.replaceState) history.replaceState(null, '', '#' + slug);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });
  });

  clearLink.addEventListener('click', function (e) {
    e.preventDefault();
    clearSearch();
  });

  clearBtn.addEventListener('click', function () {
    clearSearch();
    input.focus();
  });

  var startingHash = location.hash.slice(1);
  if (startingHash) {
    if (!filterByTagSlug(decodeURIComponent(startingHash))) {
      input.value = decodeURIComponent(startingHash);
      applyFilter(input.value);
    }
  }
  updateClearBtn();
})();
</script>
