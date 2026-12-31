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
    <ul class="home-bio">
      <li>
        I am an MS/PhD student in Electrical and Computer Engineering at King Abdullah University of Science and Technology (KAUST), which I joined
        in September 2025.
      </li>
      <li>
        I work in the <a href="https://ctl.kaust.edu.sa/">Communication Theory Lab</a> of the CEMSE Division under the supervision of Prof.
        Mohamed-Slim Alouini.
      </li>
      <li>I received my bachelor's degree from Beijing University of Posts and Telecommunications (BUPT).</li>
      <li>
        My research is in wireless communications and signal processing. Current topics include high-altitude platform stations (HAPS) and
        non-terrestrial networks, cell-free integrated sensing and communication (ISAC), near-field beamforming for sparse satellite formations, and
        estimation theory.
      </li>
      <li>I serve as a Technical Program Committee member for IEEE ICC 2027 and IEEE WCNC 2027.</li>
      <li>I serve as a reviewer for IEEE JSAC, TWC, TCOM, TMC, TVT, TAES, IoT-J, WCL, OJ-COMS and Access, and for IEEE GLOBECOM, WCNC and ICC, among others.</li>
      <li>
        Papers are listed on the <a href="{{ '/publications/' | relative_url }}">publications</a> page, and the code that accompanies them is on the
        <a href="{{ '/repositories/' | relative_url }}">code</a> page.
      </li>
    </ul>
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
      <h2>Selected publications</h2>
      <a href="{{ '/publications/' | relative_url }}">All publications</a>
    </div>

    <div class="home-publications">{% include selected_papers.liquid %}</div>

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
