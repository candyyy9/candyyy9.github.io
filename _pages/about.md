---
layout: default
title: about
permalink: /
---

<style>
  body > header {
    display: none;
  }

  body .container[role="main"] {
    max-width: 1160px;
    padding-top: 5rem;
  }

  .academic-top-sections {
    position: fixed;
    top: 0;
    right: 0;
    left: 0;
    z-index: 1000;
    border-bottom: 1px solid var(--global-divider-color);
    background: var(--global-bg-color);
  }

  .academic-top-inner {
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    align-items: center;
    gap: 0.5rem 1.5rem;
    max-width: 1160px;
    min-height: 3.5rem;
    margin: 0 auto;
    padding: 0.75rem 15px;
  }

  .academic-home {
    display: grid;
    grid-template-columns: minmax(190px, 240px) minmax(0, 1fr);
    gap: clamp(2rem, 5vw, 4rem);
    align-items: start;
  }

  .academic-sidebar {
    position: sticky;
    top: 4.5rem;
    padding-bottom: 2rem;
  }

  .academic-portrait {
    display: block;
    width: min(100%, 190px);
    aspect-ratio: 1;
    margin-bottom: 1.25rem;
    border-radius: 50%;
    object-fit: cover;
  }

  .academic-name {
    margin: 0 0 0.25rem;
    font-size: 1.75rem;
    line-height: 1.2;
  }

  .academic-affiliation {
    margin-bottom: 1.25rem;
    color: var(--global-text-color-light);
    line-height: 1.5;
  }

  .academic-links,
  .academic-sections {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.45rem;
  }

  .academic-links {
    margin-bottom: 1.5rem;
    overflow-wrap: anywhere;
  }

  .academic-sections {
    padding-top: 1rem;
    border-top: 1px solid var(--global-divider-color);
  }

  .academic-content {
    min-width: 0;
    padding-bottom: 3rem;
  }

  .academic-content h2 {
    scroll-margin-top: 5rem;
  }

  .academic-content h2:not(:first-child) {
    margin-top: 3rem;
    padding-top: 2rem;
    border-top: 1px solid var(--global-divider-color);
  }

  .academic-content li + li {
    margin-top: 0.75rem;
  }

  .publication-cards {
    display: grid;
    gap: 1.5rem;
    margin-top: 1.5rem;
  }

  .publication-card {
    display: grid;
    grid-template-columns: minmax(190px, 38%) minmax(0, 1fr);
    overflow: hidden;
    border: 1px solid var(--global-divider-color);
    border-radius: 1rem;
    background: var(--global-bg-color);
    box-shadow: 0 8px 24px rgba(30, 40, 60, 0.09);
  }

  .publication-cover {
    position: relative;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 220px;
    padding: 1.25rem;
    overflow: hidden;
    color: #fff;
    background: linear-gradient(135deg, var(--cover-start), var(--cover-end));
  }

  .publication-cover::after {
    position: absolute;
    right: -2rem;
    bottom: -4rem;
    width: 12rem;
    height: 12rem;
    border: 1.5rem solid rgba(255, 255, 255, 0.16);
    border-radius: 50%;
    content: "";
  }

  .publication-cover.has-figure {
    display: block;
    padding: 0;
    background: #fff;
  }

  .publication-cover.has-figure::after {
    display: none;
  }

  .publication-cover.has-figure .publication-badge {
    position: absolute;
    top: 1rem;
    left: 1rem;
  }

  .publication-figure {
    display: block;
    width: 100%;
    height: 220px;
    object-fit: contain;
    background: #fff;
  }

  .publication-badge {
    position: relative;
    z-index: 1;
    align-self: flex-start;
    padding: 0.3rem 0.65rem;
    border-radius: 999px;
    background: #ff607b;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    color: #fff;
    font-size: 0.75rem;
    font-weight: 700;
    line-height: 1.2;
  }

  .publication-cover-topic {
    position: relative;
    z-index: 1;
    max-width: 12rem;
    color: #fff;
    font-size: clamp(1.25rem, 2vw, 1.8rem);
    font-weight: 700;
    line-height: 1.15;
    letter-spacing: 0.03em;
    text-transform: uppercase;
  }

  .publication-details {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.7rem;
    min-width: 0;
    padding: 1.35rem 1.5rem;
  }

  .publication-title {
    margin: 0;
    font-size: 1.15rem;
    font-weight: 700;
    line-height: 1.35;
  }

  .publication-title a {
    color: var(--global-text-color);
  }

  .publication-authors,
  .publication-venue {
    margin: 0;
    font-size: 0.9rem;
    line-height: 1.5;
  }

  .publication-venue {
    color: var(--global-text-color-light);
    font-style: italic;
  }

  .publication-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: auto;
  }

  .publication-action {
    display: inline-flex;
    align-items: center;
    min-height: 2.1rem;
    padding: 0.35rem 0.85rem;
    border-radius: 999px;
    background: #ff607b;
    color: #fff;
    font-size: 0.85rem;
    font-weight: 600;
    text-decoration: none;
  }

  .publication-action:hover,
  .publication-action:focus {
    background: #e84766;
    color: #fff;
    text-decoration: none;
  }

  @media (max-width: 900px) {
    .publication-card {
      grid-template-columns: 1fr;
    }

    .publication-cover {
      min-height: 160px;
    }

    .publication-figure {
      height: 180px;
    }
  }

  @media (max-width: 767px) {
    .academic-top-inner {
      justify-content: flex-start;
      gap: 0.5rem 1rem;
    }

    .academic-home {
      grid-template-columns: 1fr;
      gap: 1.75rem;
    }

    .academic-sidebar {
      position: static;
      padding-bottom: 0;
    }

    .academic-portrait {
      width: 140px;
    }

    .academic-sections {
      display: none;
    }
  }

  @media (max-width: 420px) {
    .academic-top-inner {
      gap: 0.5rem 0.65rem;
      font-size: 0.9rem;
    }
  }
</style>

<script>
  document.currentScript.closest('.container[role="main"]').classList.remove('mt-5');
</script>

<nav class="academic-top-sections" aria-label="Top page sections">
  <div class="academic-top-inner">
    <a href="#about">About</a>
    <a href="#education">Education</a>
    <a href="#publication">Publication</a>
    <a href="#experience">Experience</a>
  </div>
</nav>

<div class="academic-home">
  <aside class="academic-sidebar" aria-label="Profile and section links">
    <img
      class="academic-portrait z-depth-1"
      src="{{ '/assets/img/ziyi-wang-480.webp' | relative_url }}"
      alt="Portrait of Ziyi Wang"
      width="190"
      height="190"
    >
    <h1 class="academic-name">Ziyi Wang</h1>
    <p class="academic-affiliation">University of Electronic Science and Technology of China (UESTC)</p>

    <div class="academic-links">
      <a href="mailto:ziyiwang0321@gmail.com">Email</a>
      <a href="https://scholar.google.com/citations?user=uWvfHhAAAAAJ&amp;hl=en" target="_blank" rel="noopener noreferrer">Google Scholar</a>
      <a href="https://github.com/candyyy9" target="_blank" rel="noopener noreferrer">GitHub</a>
    </div>

    <nav class="academic-sections" aria-label="Page sections">
      <a href="#about">About</a>
      <a href="#education">Education</a>
      <a href="#publication">Publication</a>
      <a href="#experience">Experience</a>
    </nav>

  </aside>

  <main class="academic-content" markdown="1">
## About

I am **Ziyi Wang** at the University of Electronic Science and Technology of China (UESTC).

My research interests include **video generation**, **multimodal learning**, and **vision-language-action (VLA) models**.

## Education

- **2025–Present:** Master's student, University of Electronic Science and Technology of China (UESTC).
- **2021–2025:** Bachelor's degree, University of Electronic Science and Technology of China (UESTC).

## Publication

For the latest list and citation details, visit my [Google Scholar profile](https://scholar.google.com/citations?user=uWvfHhAAAAAJ&hl=en).

<div class="publication-cards">
<article class="publication-card">
  <div class="publication-cover has-figure">
    <span class="publication-badge">arXiv 2026</span>
    <img class="publication-figure" src="{{ '/assets/img/publications/weave-overview.png' | relative_url }}" alt="Figure 2 from Weave Forcing: semantic slot routing and masked memory weaving" loading="lazy">
  </div>
  <div class="publication-details">
    <h3 class="publication-title"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:zYLM7Y9cAGgC" target="_blank" rel="noopener noreferrer">Weave Forcing: Compositional memory routing for interactive long video generation</a></h3>
    <p class="publication-authors"><strong>Z Wang</strong>, J Yao, H Qiu, W Shi, C Wang, J He, B Hong, H Li</p>
    <p class="publication-venue">arXiv:2610.03510</p>
    <div class="publication-actions">
      <a class="publication-action" href="https://arxiv.org/abs/2610.03510" target="_blank" rel="noopener noreferrer">Paper</a>
      <a class="publication-action" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:zYLM7Y9cAGgC" target="_blank" rel="noopener noreferrer">Scholar</a>
    </div>
  </div>
</article>

<article class="publication-card">
  <div class="publication-cover has-figure">
    <span class="publication-badge">arXiv 2025</span>
    <img class="publication-figure" src="{{ '/assets/img/publications/wandaplan-overview.png' | relative_url }}" alt="Figure 1 from WandaPlan: travel planning agents and fraud scenarios" loading="lazy">
  </div>
  <div class="publication-details">
    <h3 class="publication-title"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:d1gkVwhDpl0C" target="_blank" rel="noopener noreferrer">Is Your LLM-Based Multi-Agent a Reliable Real-World Planner? Exploring Fraud Detection in Travel Planning</a></h3>
    <p class="publication-authors">J Yao, J Xu, T Xin, <strong>Z Wang</strong>, S Zhu, S Yang, D Wang</p>
    <p class="publication-venue">arXiv:2505.16557</p>
    <div class="publication-actions">
      <a class="publication-action" href="https://arxiv.org/abs/2505.16557" target="_blank" rel="noopener noreferrer">Paper</a>
      <a class="publication-action" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:d1gkVwhDpl0C" target="_blank" rel="noopener noreferrer">Scholar</a>
    </div>
  </div>
</article>

<article class="publication-card">
  <div class="publication-cover has-figure">
    <span class="publication-badge">arXiv 2025</span>
    <img class="publication-figure" src="{{ '/assets/img/publications/physicsminions-overview.png' | relative_url }}" alt="Figure 1 from PhysicsMinions: visual, logic and review studios" loading="lazy">
  </div>
  <div class="publication-details">
    <h3 class="publication-title"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:qjMakFHDy7sC" target="_blank" rel="noopener noreferrer">Physicsminions: Winning gold medals in the latest physics olympiads with a coevolutionary multimodal multi-agent system</a></h3>
    <p class="publication-authors">F Yu, J Yao, <strong>Z Wang</strong>, et al.</p>
    <p class="publication-venue">arXiv:2509.24855</p>
    <div class="publication-actions">
      <a class="publication-action" href="https://arxiv.org/abs/2509.24855" target="_blank" rel="noopener noreferrer">Paper</a>
      <a class="publication-action" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:qjMakFHDy7sC" target="_blank" rel="noopener noreferrer">Scholar</a>
    </div>
  </div>
</article>

<article class="publication-card">
  <div class="publication-cover" style="--cover-start: #24546b; --cover-end: #64a2ac">
    <span class="publication-badge">IGARSS 2025</span>
    <span class="publication-cover-topic">Change<br>Captioning</span>
  </div>
  <div class="publication-details">
    <h3 class="publication-title"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:2osOgNQ5qMEC" target="_blank" rel="noopener noreferrer">Change Aware and Semantic Cross-Refine Model for Remote Sensing Image Change Captioning</a></h3>
    <p class="publication-authors">L Wang, <strong>Z Wang</strong>, H Qiu, M Zhang, H Li</p>
    <p class="publication-venue">IGARSS 2025</p>
    <div class="publication-actions">
      <a class="publication-action" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:2osOgNQ5qMEC" target="_blank" rel="noopener noreferrer">Scholar</a>
    </div>
  </div>
</article>

<article class="publication-card">
  <div class="publication-cover" style="--cover-start: #3c5870; --cover-end: #87aab5">
    <span class="publication-badge">IGARSS 2025</span>
    <span class="publication-cover-topic">Image<br>Captioning</span>
  </div>
  <div class="publication-details">
    <h3 class="publication-title"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:9yKSN-GCB0IC" target="_blank" rel="noopener noreferrer">Cross-Modal Adjacent Knowledge Semantic Enhancement Network for Remote Sensing Image Captioning</a></h3>
    <p class="publication-authors">L Wang, <strong>Z Wang</strong>, H Qiu, M Zhang, H Li</p>
    <p class="publication-venue">IGARSS 2025</p>
    <div class="publication-actions">
      <a class="publication-action" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:9yKSN-GCB0IC" target="_blank" rel="noopener noreferrer">Scholar</a>
    </div>
  </div>
</article>

<article class="publication-card">
  <div class="publication-cover" style="--cover-start: #36596d; --cover-end: #87a7a0">
    <span class="publication-badge">IGARSS 2024</span>
    <span class="publication-cover-topic">UAV LiDAR<br>3D Modeling</span>
  </div>
  <div class="publication-details">
    <h3 class="publication-title"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:u-x6o8ySG0sC" target="_blank" rel="noopener noreferrer">Urban Building Coverage Areas Calculation and 3D Modeling Based on UAV LiDAR</a></h3>
    <p class="publication-authors">H Tang, <strong>Z Wang</strong></p>
    <p class="publication-venue">IGARSS 2024</p>
    <div class="publication-actions">
      <a class="publication-action" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:u-x6o8ySG0sC" target="_blank" rel="noopener noreferrer">Scholar</a>
    </div>
  </div>
</article>

<article class="publication-card">
  <div class="publication-cover" style="--cover-start: #3d5d56; --cover-end: #8aa992">
    <span class="publication-badge">IGARSS 2024</span>
    <span class="publication-cover-topic">Tree Crown<br>Extraction</span>
  </div>
  <div class="publication-details">
    <h3 class="publication-title"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:u5HHmVD_uO8C" target="_blank" rel="noopener noreferrer">Individual Tree Crown Extraction from High Resolution Image Based on a Threshold-Improved Watershed Algorithm</a></h3>
    <p class="publication-authors"><strong>Z Wang</strong>, H Tang</p>
    <p class="publication-venue">IGARSS 2024</p>
    <div class="publication-actions">
      <a class="publication-action" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=uWvfHhAAAAAJ&amp;citation_for_view=uWvfHhAAAAAJ:u5HHmVD_uO8C" target="_blank" rel="noopener noreferrer">Scholar</a>
    </div>
  </div>
</article>
</div>

## Experience

Research and professional experience will be added here.

  </main>
</div>
