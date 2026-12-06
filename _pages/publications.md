---
layout: page
permalink: /publications/
title: Publications
description: Peer-reviewed articles, book chapters, and conference abstracts in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

<script>
(function () {
  document.querySelectorAll(".publications ol.bibliography > li").forEach((item) => {
    const titleEl = item.querySelector(".title");
    if (!titleEl || titleEl.querySelector("a")) return;

    const links = Array.from(item.querySelectorAll(".links a[href]"));
    const preferred =
      links.find((a) => /html|doi|pdf/i.test(a.textContent.trim())) ||
      links.find((a) => /^https?:\/\//i.test(a.getAttribute("href") || ""));

    if (!preferred) return;

    const href = preferred.getAttribute("href");
    const link = document.createElement("a");
    link.href = href;
    link.target = "_blank";
    link.rel = "noopener noreferrer";
    link.className = "pub-title-link";
    link.textContent = titleEl.textContent.trim();

    const arrow = document.createElement("i");
    arrow.className = "fa-solid fa-arrow-up-right-from-square pub-title-arrow";
    arrow.setAttribute("aria-hidden", "true");
    link.appendChild(arrow);

    titleEl.textContent = "";
    titleEl.appendChild(link);
  });
})();
</script>
