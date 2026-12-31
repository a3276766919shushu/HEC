---
layout: default
title: about
permalink: /
profile_image: prof_pic.jpg # photo file in assets/img/
updates_limit: 4 # number of news items shown on the home page
---

<section class="home-intro">
  {% if page.profile_image %}
    <div class="home-portrait">
      <img class="home-orbit" src="{{ '/assets/img/research/orbit.svg' | relative_url }}" alt="">
      <img
        class="home-photo"
        src="{{ page.profile_image | prepend: '/assets/img/' | relative_url }}"
        alt="{{ site.first_name }} {{ site.last_name }}"
      >
    </div>
  {% endif %}
  <div class="home-text">
    <h1 class="home-name">{{ site.first_name }} {{ site.last_name }}</h1>
    <p class="home-role">MS/PhD student in Electrical and Computer Engineering at KAUST</p>
    <p class="home-bio">
      I study how satellite and airborne networks can focus radio signals, share spectrum, and map wireless coverage. I work with Prof. Mohamed-Slim
      Alouini in the <a href="https://ctl.kaust.edu.sa/">Communication Theory Lab</a>. I received my bachelor's degree from Beijing University of
      Posts and Telecommunications.
    </p>
    <p class="home-links">
      <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}">Google Scholar</a>
      <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
      <a href="mailto:changhao.he@kaust.edu.sa">changhao.he@kaust.edu.sa</a>
      <a href="mailto:hch@bupt.cn">hch@bupt.cn</a>
    </p>
  </div>
</section>

<div class="home-lower">
  <section>
    <div class="home-section-head">
      <h2>Selected research</h2>
      <a href="{{ '/publications/' | relative_url }}">All publications</a>
    </div>

    <article class="research-card">
      <img
        class="research-figure"
        src="{{ '/assets/img/publication_preview/twc2026-leo-beam-focusing.webp' | relative_url }}"
        alt="System model: a sparse LEO satellite formation focusing a beam on an airborne user"
      >
      <div>
        <span class="home-label">IEEE Transactions on Wireless Communications · 2026</span>
        <h3><a href="https://doi.org/10.1109/TWC.2026.3760180">Beam focusing with sparse LEO satellite formations</a></h3>
        <p>
          How sharply can a group of satellites focus a beam on one user while limiting interference nearby? We derive a geometric bound on that
          trade-off.
        </p>
        <div class="research-links">
          <a href="https://doi.org/10.1109/TWC.2026.3760180">Paper</a>
          <a href="https://arxiv.org/abs/2607.10764">arXiv</a>
          <a href="{{ '/videos/leo-beam-focusing/' | relative_url }}">Video</a>
        </div>
      </div>
    </article>

    <article class="research-card">
      <img
        class="research-figure research-figure-crop"
        src="{{ '/assets/video/iotj2026-uav-radio-maps-poster.webp' | relative_url }}"
        alt="A UAV sampling a radio environment map"
      >
      <div>
        <span class="home-label">IEEE Internet of Things Journal · 2026</span>
        <h3><a href="https://doi.org/10.1109/JIOT.2026.3766824">Mapping wireless coverage with a UAV</a></h3>
        <p>We study where a drone should measure next, and how the width of the prior affects both the accuracy of the map and its uncertainty.</p>
        <div class="research-links">
          <a href="https://doi.org/10.1109/JIOT.2026.3766824">Paper</a>
          <a href="https://arxiv.org/abs/2610.40723">arXiv</a>
          <a href="{{ '/videos/uav-radio-maps/' | relative_url }}">Video</a>
        </div>
      </div>
    </article>

    <article class="research-card research-card-text">
      <div>
        <span class="home-label">Preprint · 2026</span>
        <h3><a href="https://arxiv.org/abs/2611.40060">Localization with pinching antennas</a></h3>
        <p>How does the number of feed ports limit the ability of a cell-free network to locate a target?</p>
        <div class="research-links">
          <a href="https://arxiv.org/abs/2611.40060">arXiv</a>
        </div>
      </div>
    </article>

    <div class="research-more">
      <span class="home-label">Also selected</span>
      <ul>
        <li>
          <a href="https://doi.org/10.1109/LWC.2026.3742528">Effective DoF Collapse in Sparse Near-Field Beamforming: A Block-Rank-1 Mechanism</a>,
          IEEE Wireless Communications Letters, 2026.
        </li>
        <li>
          <a href="https://arxiv.org/abs/2612.02750">On the Spectrum Coexistence of High-Altitude Platform Stations-based Networks</a>, preprint,
          2026.
        </li>
      </ul>
    </div>

  </section>

  <aside class="home-news">
    <div class="home-section-head">
      <h2>News</h2>
      <a href="{{ '/news/' | relative_url }}">Archive</a>
    </div>
    {% assign updates = site.news | reverse %}
    {% for item in updates limit: page.updates_limit %}
      <section class="news-item">
        <time class="home-label" datetime="{{ item.date | date: '%Y-%m' }}">{{ item.date | date: '%b %Y' }}</time>
        {{ item.content }}
      </section>
    {% endfor %}

    <section class="home-service">
      <h2>Academic service</h2>
      <p>Technical Program Committee member for IEEE ICC 2027 and IEEE WCNC 2027.</p>
      <p>Reviewer for IEEE JSAC, TWC, TCOM, TMC, TVT, TAES, IoT-J, WCL, OJ-COMS and Access, and for IEEE GLOBECOM, WCNC and ICC, among others.</p>
    </section>

  </aside>
</div>

<p class="home-visitors">
  <a href="https://info.flagcounter.com/DCTo">
    <img
      src="https://s05.flagcounter.com/count2/DCTo/bg_FFFFFF/txt_000000/border_CCCCCC/columns_2/maxflags_20/viewers_0/labels_0/pageviews_0/flags_0/percent_0/"
      alt="Flag Counter"
    >
  </a>
</p>
