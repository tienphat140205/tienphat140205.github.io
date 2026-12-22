---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 2
description: Selected publications and recent preprints (* denotes equal contribution).
---

<div class="bio-pubs">
  <div class="publications">
    <h2 class="pub-section-title">Selected Publications</h2>
    {% bibliography --group_by none --query @*[published=true]* %}

    <h2 class="pub-section-title">Preprints</h2>
    {% bibliography --group_by none --query @*[published=false]* %}
  </div>
</div>
