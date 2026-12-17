---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<style>
  .pub-simple ol.bibliography { list-style: square; padding-left: 1.5rem; }
  .pub-simple ol.bibliography li { margin-bottom: 0.5rem; }
</style>

<div class="pub-simple">

<h2>Conference</h2>

{% bibliography --template bib_simple --query @inproceedings --group_by none --sort_by year --order descending %}

<h2>Journal</h2>

{% bibliography --template bib_simple --query @article --group_by none --sort_by year --order descending %}

</div>
