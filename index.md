---
layout: default
title: Str8lines
description: Carnet d'un Dev en roue libre
per_page: 10
upcoming_drafts:
  - title: "Anatomie d'un Framework Web PHP"
    theme: "architecture"
    excerpt: "Comprendre la nature d'un framework web et sa composition"
    cover: /assets/images/2026-12-16-anatomie-d-un-framework-web.jpeg
  - title: "Comment Choisir Un Framework Web ?"
    theme: "framework"
    excerpt: "Comparaison entre différents frameworks web et détermination de critères de sélection pour un projet"
    cover: /assets/images/2026-08-22-comment-choisir-un-framework-web.jpeg
  - title: "Virgile, un framework de plus ?"
    theme: "framework"
    excerpt: "Origine et avenir du router virgile"
    cover: /assets/images/virgile-logo.png
  - title: "Tween engine & animation 2D"
    theme: "game dev"
    excerpt: "Animer au runtime seulement avec son CPU et sans keyframes."
    cover: https://str8lines.io/public/images/tweens_icon_perroquet_2.png
---
# Comprendre en faisant

Dans ce blog l'objectif est de témoigner de ma passion pour la programmation.
C'est une fenêtre directe sur ce qui se trame dans ma tête : du code beau, sans magie noire, des retours d'expériences et quelques réflexions entre deux lignes de commande.

> *Je ne sais pas me contenter d'un « c'est comme ça qu'on fait » : quand quelque chose est trop abstrait, j'ai besoin de voir ce qu'il y a sous le capot.*

Je fais, j'apprends, un pas en arrière, deux pas en avant, mais surtout... on ne s'arrête pas.
Oh ! Et il m'arrive aussi de tailler le bout de gras sur des sujets plus périphériques : syndrome de l'imposteur, reconversions pro etc.

{% assign published_posts = site.posts | where: "published", true %}
{% assign all_tags = "" | split: "" %}

{% for post in published_posts %}
  {% for tag in post.tags %}
    {% unless all_tags contains tag %}
      {% assign all_tags = all_tags | push: tag %}
    {% endunless %}
  {% endfor %}
{% endfor %}

{% assign sorted_tags = all_tags | sort %}

## À la Une

{% if published_posts.size > 0 %}

<div class="tag-filters-bar" data-tag-filters-bar>
  <button type="button" class="tag-scroll-btn prev" data-scroll-dir="-1" aria-label="Défiler les tags vers la gauche" hidden>
    ‹
  </button>

  <div id="tag-filters">
    <button type="button" data-tag="all">Tous ({{ published_posts.size }})</button>
    {% for tag in sorted_tags %}
      <button type="button" data-tag="{{ tag | escape }}">{{ tag }}</button>
    {% endfor %}
  </div>

  <button type="button" class="tag-scroll-btn next" data-scroll-dir="1" aria-label="Défiler les tags vers la droite" hidden>
    ›
  </button>
</div>

<ul id="posts-list" class="cards-grid">
  {% for post in published_posts %}

  <li class="post-card" data-tags="{{ post.tags | join: '|' | escape }}">
  {% if post.cover %}
    <a class="card-cover" href="{{ post.url | relative_url }}" tabindex="-1" aria-hidden="true">
      <img
        src="{{ post.cover | relative_url }}"
        alt="{{ post.cover_alt | default: post.title | escape }}"
        loading="lazy"
        decoding="async"
      />
    </a>
  {% else %}
    <div class="card-cover placeholder" aria-hidden="true"></div>
  {% endif %}

  <div class="card-body">
    <span class="card-date">{{ post.date | date: "%d/%m/%Y" }}</span>
    <a class="card-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>

  {% if post.tags and post.tags.size > 0 %}
    <ul class="tags" aria-label="Tags de l'article">
      {% for tag in post.tags %}
        <li><button type="button" class="tag-pill" data-tag-pick="{{ tag | escape }}">{{ tag }}</button></li>
      {% endfor %}
    </ul>
  {% endif %}

  </div>

  </li>
  {% endfor %}
</ul>

<div id="pagination-controls" aria-label="Pagination des articles"></div>
{% else %}
  <p>Mais où sont passés ces satanés articles ...?!</p>
{% endif %}

## Loading...

Dans les cartons j'ai encore quelques sujets à évoquer, passés, présents, et futurs... alors restez à l'affût !

{% if page.upcoming_drafts and page.upcoming_drafts.size > 0 %}
<ul class="cards-grid">
  {% for item in page.upcoming_drafts %}
  
  <li class="post-card draft">
  
  {% if item.cover %}
    <div class="card-cover">
      <img
        src="{{ item.cover | relative_url }}"
        alt="{{ item.cover_alt | default: item.title | escape }}"
        loading="lazy"
        decoding="async"
      />
    </div>
  {% else %}
    <div class="card-cover placeholder" aria-hidden="true">
      <span>Brouillon</span>
    </div>
  {% endif %}

  <div class="card-body">
    <span class="card-badge">À venir</span>
    <strong class="card-title">{{ item.title }}</strong>
    
  {% if item.excerpt %}
    <p class="card-excerpt">{{ item.excerpt }}</p>
  {% endif %}

  {% if item.theme %}
    <div class="tags">
      <span class="tag-pill muted">{{ item.theme }}</span>
    </div>
  {% endif %}

  </div>
  </li>

  {% endfor %}
</ul>
{% endif %}

<script>
(function () {
  // Handle filters
	const PER_PAGE = {{ page.per_page | default: 10 }};
	const filterContainer = document.getElementById('tag-filters');
	const buttons = Array.from(document.querySelectorAll('#tag-filters button'));
	const items = Array.from(document.querySelectorAll('#posts-list .post-card'));
	const cardTagButtons = Array.from(document.querySelectorAll('#posts-list .tag-pill[data-tag-pick]'));
	const pager = document.getElementById('pagination-controls');
	if (!items.length || !pager) return;

	let currentTag = 'all';
	let currentPage = 1;

	function matchingItems() {
		if (currentTag === 'all') return items;
		return items.filter((li) => {
		const tags = (li.getAttribute('data-tags') || '').split('|').filter(Boolean);
		return tags.includes(currentTag);
		});
	}

	function render() {
		const matched = matchingItems();
		const totalPages = Math.max(1, Math.ceil(matched.length / PER_PAGE));
		if (currentPage > totalPages) currentPage = 1;

		const start = (currentPage - 1) * PER_PAGE;
		const end = start + PER_PAGE;
		const visibleSet = new Set(matched.slice(start, end));

		items.forEach((li) => {
		li.style.display = visibleSet.has(li) ? '' : 'none';
		});

		buttons.forEach((btn) => {
		btn.setAttribute('aria-pressed', btn.getAttribute('data-tag') === currentTag ? 'true' : 'false');
		});

		pager.innerHTML = '';
		if (totalPages <= 1) return;

		for (let p = 1; p <= totalPages; p += 1) {
		const pageBtn = document.createElement('button');
		pageBtn.type = 'button';
		pageBtn.textContent = String(p);
		if (p === currentPage) pageBtn.setAttribute('aria-current', 'page');
		pageBtn.addEventListener('click', () => {
			currentPage = p;
			render();
		});
		pager.appendChild(pageBtn);
		}
	}

	function selectTag(tag, scrollToFilters) {
		currentTag = tag || 'all';
		currentPage = 1;
		render();
		if (scrollToFilters && filterContainer) {
		filterContainer.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
		}
	}

	buttons.forEach((btn) => {
		btn.addEventListener('click', () => {
		selectTag(btn.getAttribute('data-tag') || 'all', false);
		});
	});

	cardTagButtons.forEach((btn) => {
		btn.addEventListener('click', (event) => {
		event.preventDefault();
		event.stopPropagation();
		selectTag(btn.getAttribute('data-tag-pick') || 'all', true);
		});
	});

  // Self explanatory
	render();

  // Handles scroll buttons on tags filter
  const bar = document.querySelector('[data-tag-filters-bar]');
  const prevBtn = bar ? bar.querySelector('.tag-scroll-btn.prev') : null;
  const nextBtn = bar ? bar.querySelector('.tag-scroll-btn.next') : null;

  function updateScrollButtons() {
    if(!filterContainer || !prevBtn || !nextBtn) return;
    const maxScroll = filterContainer.scrollWidth - filterContainer.clientWidth;
    const hasOverflow = maxScroll > 4;

    prevBtn.hidden = !hasOverflow;
    nextBtn.hidden = !hasOverflow;
    if(!hasOverflow) return;

    prevBtn.disabled = filterContainer.scrollLeft <= 2;
    nextBtn.disabled = filterContainer.scrollLeft >= maxScroll - 2;
  }

  [prevBtn, nextBtn].forEach((btn) => {
    if(!btn || !filterContainer) return;
    btn.addEventListener('click', () => {
      const dir = Number(btn.getAttribute('data-scroll-dir') || '1');
      const step = Math.max(160, Math.round(filterContainer.clientWidth * 0.65));
      filterContainer.scrollBy({ left: dir * step, behavior: 'smooth' });
    });
  });

  if(filterContainer){
    filterContainer.addEventListener('scroll', updateScrollButtons, { passive: true });
    window.addEventListener('resize', updateScrollButtons, { passive: true });
    if('ResizeObserver' in window) new ResizeObserver(updateScrollButtons).observe(filterContainer);
    updateScrollButtons();
  }
})();
</script>