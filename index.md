---
layout: default
---

<main class="home-main">
<section class="home-hero">
  <div class="home-hero-media">
    <img class="profile-photo" src="berkeley_headshot.JPG" alt="Headshot of Ajay Patel" width="240" height="240">
  </div>
  <div class="home-hero-copy">
    <p class="hero-kicker">Data Scientist, Research &amp; Development · Pittsburgh Pirates</p>
    <h1>Ajay Patel</h1>
    <p>
      At the Pirates, I build statistical models and research to inform front-office decisions, game strategy, and player acquisition in professional baseball. I love getting to break down my work and challenge its standing with others, and in that same vein, I'm always open to new connections and opportunities!
    </p>
    <div class="hero-actions">
      <a class="hero-btn hero-btn-primary" href="#featured-work">Selected work</a>
      <a class="hero-btn hero-btn-secondary" href="/resume/">Resume</a>
    </div>
  </div>
</section>

<section class="career-path" aria-label="Career and education timeline">
  <div class="career-path-heading">
    <h2>Career &amp; Education</h2>
    <p class="timeline-scroll-hint">Scroll for more! →</p>
  </div>
  <div class="career-timeline-viewport" role="region" aria-label="Career timeline, newest to oldest" tabindex="0">
  <ol class="career-timeline">
    <li>
      <p class="timeline-date">Oct 2026–Present</p>
      <h3>Pittsburgh Pirates</h3>
      <p>Data Scientist, Research &amp; Development</p>
    </li>
    <li>
      <p class="timeline-date">Mar 2025–Oct 2026</p>
      <h3>Pittsburgh Pirates</h3>
      <p>Junior Data Scientist, Research &amp; Development</p>
    </li>
    <li>
      <p class="timeline-date">Aug 2026</p>
      <h3>UC Berkeley</h3>
      <p>Master of Information and Data Science</p>
    </li>
    <li>
      <p class="timeline-date">Dec 2024</p>
      <h3>University of Rochester</h3>
      <p>BS in Data Science</p>
    </li>
    <li>
      <p class="timeline-date">May–Aug 2024</p>
      <h3>Los Angeles Dodgers</h3>
      <p>Baseball Strategy &amp; Information Intern</p>
    </li>
    <li>
      <p class="timeline-date">Jun–Aug 2023</p>
      <h3>Optum</h3>
      <p>Software Engineering Intern</p>
    </li>
    <li>
      <p class="timeline-date">May–Dec 2022</p>
      <h3>ShotQuality</h3>
      <p>Data Science Intern</p>
    </li>
  </ol>
  </div>
</section>

<section class="home-recent" id="featured-work">
  {% assign featured_portalpoint = site.posts | where_exp: "item", "item.path == '_posts/2026-08-01-portalpoint.md'" | first %}
  {% assign featured_api = site.posts | where_exp: "item", "item.path == '_posts/2026-05-01-pytorch-api.md'" | first %}
  {% assign featured_yac = site.posts | where_exp: "item", "item.path == '_posts/2024-01-06-bdb.md'" | first %}
  <div class="section-head">
    <h2>Selected Work</h2>
    <a href="/blog/">Browse all projects</a>
  </div>
  <div class="recent-grid">
    <article class="recent-card">
      <h3><a href="{{ featured_portalpoint.url | relative_url }}">PortalPoint</a></h3>
      <p>I led the data science work on a college basketball transfer portal tool, including player projections, clustering, and team-fit recommendations.</p>
    </article>
    <article class="recent-card">
      <h3><a href="{{ featured_api.url | relative_url }}">Deploying a PyTorch Sentiment Analysis API</a></h3>
      <p>Built and deployed a DistilBERT sentiment API, with caching and autoscaling to support a production-style workload.</p>
    </article>
    <article class="recent-card">
      <h3><a href="{{ featured_yac.url | relative_url }}">NFL Big Data Bowl: Expected YAC</a></h3>
      <p>Our team modeled expected yards after catch from player tracking data and placed runner-up in the 2024 Big Data Bowl.</p>
    </article>
  </div>
</section>
</main>
