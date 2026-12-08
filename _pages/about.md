---
layout: about
title: about
permalink: /
subtitle: Ph.D. student · <a href="https://www.sailab.kr/">Spatial AI Lab</a>, Department of Artificial Intelligence, Hanyang University

profile:
  align: left
  image: prof_pic.jpg
  image_circular: false

selected_papers: true
social: false # icons are placed at the top of the page body instead

announcements:
  enabled: true
  scrollable: true
  limit: 8

latest_posts:
  enabled: false
---

<style>
  @media (min-width: 576px) {
    .profile { width: 22%; }
  }
  .profile .more-info { font-size: 0.85rem; }
  article .clearfix > ul { overflow: hidden; padding-left: 1.6rem; }
  .top-social { text-align: left; margin-bottom: 0.8rem; }
  .top-social .contact-icons { font-size: 1.7rem; line-height: 1; }
  .top-social .contact-icons a { margin-right: 0.55rem; }
  .top-social .contact-icons a svg { width: 1.7rem; height: 1.7rem; margin-bottom: 0; }
  .top-social .contact-icons a img { width: 1.6rem; height: 1.6rem; margin-bottom: 0; }
  .venue-row { display: flex; flex-wrap: wrap; gap: 0.9rem; margin: 0.6rem 0 0.5rem; }
  .venue-card { width: 9.2rem; text-align: center; }
  .venue-logo { height: 3.6rem; background: #fff; border-radius: 0.4rem; box-shadow: 0 1px 3px rgba(0,0,0,0.18); display: flex; align-items: center; justify-content: center; padding: 0.35rem 0.5rem; }
  .venue-logo img { max-height: 100%; max-width: 100%; object-fit: contain; }
  .venue-logo-fill { padding: 0; overflow: hidden; }
  .venue-logo-fill { background: #d1a753; }
  .venue-logo-fill img { width: 100%; height: 100%; max-height: none; object-fit: contain; }
  .venue-label { font-size: 0.85rem; margin-top: 0.35rem; line-height: 1.3; }
  .venue-award { font-size: 0.8rem; color: var(--global-theme-color); font-weight: 600; }
</style>

<div class="social top-social"><div class="contact-icons">{% social_links %}</div></div>

Hi, I'm Heejoon! 👋 Welcome to my website. I am a Ph.D. student in the integrated M.S.–Ph.D. program at [Spatial AI Lab](https://www.sailab.kr/), Hanyang University, advised by Prof. [Je Hyeong Hong](https://sites.google.com/view/hyvision). Before that, I was an undergraduate researcher at [AI & Robotics Lab](http://airlab.khu.ac.kr/), Kyung Hee University, working with Prof. Hyoseok Hwang, and graduated _summa cum laude_ (ranked #1) in Software Convergence.

My research focuses on **camera & LiDAR mapping and localization**, **cross-view geo-localization**, and **visual privacy**. Recently, I have been working on sensor-fusion-based scene coordinate regression for implicit 3D mapping, and on privacy-preserving visual localization.

- **Camera & LiDAR Mapping and Localization** — scene coordinate regression, implicit 3D mapping, sensor fusion
- **Cross-View Geo-Localization** — localizing ground-level images against aerial and satellite views
- **Visual Privacy** — privacy-preserving visual localization, 3D line/ray geometry, minimal solvers, scene inversion attacks

## Experience

<div class="row mt-2 mb-3 align-items-center">
  <div class="col-3 col-sm-2">{% include figure.liquid loading="eager" path="assets/img/kakaomobility.png" class="img-fluid rounded" alt="Kakao Mobility" %}</div>
  <div class="col">
    <b>Kakao Mobility</b> — Autonomous Driving Research Intern <span class="text-muted">(Jan. 2027 – )</span><br>
    <span class="text-muted">HD Mapping & Localization Team.</span>
  </div>
</div>
<div class="row mt-2 mb-2 align-items-center">
  <div class="col-3 col-sm-2">{% include figure.liquid loading="eager" path="assets/img/rotem.png" class="img-fluid rounded" alt="Hyundai Rotem" %}</div>
  <div class="col">
    <b>Hyundai Rotem</b> (Hyundai Motor Group) — 3D Vision Research Intern <span class="text-muted">(Jul. 2025 – Aug. 2025)</span><br>
    <span class="text-muted">Sensor-fusion-based 3D anomaly detection.</span>
  </div>
</div>

## Academic Service

**Conference Reviewer**

<div class="venue-row">
  <div class="venue-card">
    <div class="venue-logo"><img src="{{ '/assets/img/venues/icml.png' | relative_url }}" alt="ICML" loading="lazy"></div>
    <div class="venue-label">ICML 2027</div>
  </div>
  <div class="venue-card">
    <div class="venue-logo venue-logo-fill"><img src="{{ '/assets/img/venues/3dv.jpg' | relative_url }}" alt="3DV" loading="lazy"></div>
    <div class="venue-label">3DV 2027, 2026</div>
  </div>
  <div class="venue-card">
    <div class="venue-logo"><img src="{{ '/assets/img/venues/neurips.png' | relative_url }}" alt="NeurIPS" loading="lazy"></div>
    <div class="venue-label">NeurIPS 2026<br><span class="venue-award">🏅 Top Reviewer</span></div>
  </div>
  <div class="venue-card">
    <div class="venue-logo"><img src="{{ '/assets/img/venues/eccv.png' | relative_url }}" alt="ECCV" loading="lazy"></div>
    <div class="venue-label">ECCV 2026</div>
  </div>
  <div class="venue-card">
    <div class="venue-logo"><img src="{{ '/assets/img/venues/cvpr.png' | relative_url }}" alt="CVPR" loading="lazy"></div>
    <div class="venue-label">CVPR 2026</div>
  </div>
</div>
