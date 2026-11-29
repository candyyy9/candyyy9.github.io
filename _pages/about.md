---
layout: default
title: about
permalink: /
---

<style>
  .academic-top-sections {
    position: sticky;
    top: 3.5rem;
    z-index: 10;
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 0.5rem 1.5rem;
    margin-bottom: 2rem;
    padding: 0.75rem 0;
    border-bottom: 1px solid var(--global-divider-color);
    background: var(--global-bg-color);
  }

  .academic-home {
    display: grid;
    grid-template-columns: minmax(190px, 240px) minmax(0, 1fr);
    gap: clamp(2rem, 5vw, 4rem);
    align-items: start;
  }

  .academic-sidebar {
    position: sticky;
    top: 8rem;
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
    scroll-margin-top: 9rem;
  }

  .academic-content h2:not(:first-child) {
    margin-top: 3rem;
    padding-top: 2rem;
    border-top: 1px solid var(--global-divider-color);
  }

  .academic-content li + li {
    margin-top: 0.75rem;
  }

  @media (max-width: 767px) {
    .academic-top-sections {
      justify-content: flex-start;
      gap: 0.5rem 1rem;
      margin-bottom: 1.5rem;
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
</style>

<nav class="academic-top-sections" aria-label="Top page sections">
  <a href="#about">About</a>
  <a href="#education">Education</a>
  <a href="#publication">Publication</a>
  <a href="#experience">Experience</a>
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

Find my publications on [Google Scholar](https://scholar.google.com/citations?user=uWvfHhAAAAAJ&hl=en).

You can reach me at [ziyiwang0321@gmail.com](mailto:ziyiwang0321@gmail.com).

## Education

**University of Electronic Science and Technology of China (UESTC)**

Degree and dates will be added here.

## Publication

For the latest list and citation details, visit my [Google Scholar profile](https://scholar.google.com/citations?user=uWvfHhAAAAAJ&hl=en).

### 2026

- [Weave Forcing: Compositional memory routing for interactive long video generation](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uWvfHhAAAAAJ&citation_for_view=uWvfHhAAAAAJ:zYLM7Y9cAGgC). _arXiv preprint arXiv:2610.03510_.

### 2025

- [Is Your LLM-Based Multi-Agent a Reliable Real-World Planner? Exploring Fraud Detection in Travel Planning](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uWvfHhAAAAAJ&citation_for_view=uWvfHhAAAAAJ:d1gkVwhDpl0C). _arXiv preprint arXiv:2505.16557_.
- [Physicsminions: Winning gold medals in the latest physics olympiads with a coevolutionary multimodal multi-agent system](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uWvfHhAAAAAJ&citation_for_view=uWvfHhAAAAAJ:qjMakFHDy7sC). _arXiv preprint arXiv:2509.24855_.
- [Change Aware and Semantic Cross-Refine Model for Remote Sensing Image Change Captioning](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uWvfHhAAAAAJ&citation_for_view=uWvfHhAAAAAJ:2osOgNQ5qMEC). _IGARSS 2025_.
- [Cross-Modal Adjacent Knowledge Semantic Enhancement Network for Remote Sensing Image Captioning](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uWvfHhAAAAAJ&citation_for_view=uWvfHhAAAAAJ:9yKSN-GCB0IC). _IGARSS 2025_.

### 2024

- [Urban Building Coverage Areas Calculation and 3D Modeling Based on UAV LiDAR](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uWvfHhAAAAAJ&citation_for_view=uWvfHhAAAAAJ:u-x6o8ySG0sC). _IGARSS 2024_.
- [Individual Tree Crown Extraction from High Resolution Image Based on a Threshold-Improved Watershed Algorithm](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uWvfHhAAAAAJ&citation_for_view=uWvfHhAAAAAJ:u5HHmVD_uO8C). _IGARSS 2024_.

## Experience

Research and professional experience will be added here.

  </main>
</div>
