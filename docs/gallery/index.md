---
title: Gallery
---

<div class="ds-gallery-index" markdown="1">

<p class="ds-gallery-index__lead">
Explore fracture benchmarks, element formulations and solver performance. Click a figure for the full resolution.
</p>
<div class="ds-frac-access" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.55rem 1.05rem;padding:.95rem 0;margin:.55rem 0 1.5rem;font-size:.72rem">
  <a style="font-size:.86rem;font-weight:600" href="fracture/">Fracture benchmarks →</a>
  <span>Analytical checks, quasi-static cracks, plasticity, rubber and dynamics. Each study includes model parameters, numerical measurements and references.</span>
</div>

<div class="ds-gallery-cards">

<a class="ds-gallery-card" href="dynamic-fracture/">
  <span class="ds-gallery-card__media">
    <img src="assets/stories/kalthoff-borden-gpu/01_damage_evolution.png" alt="" loading="lazy" width="640" height="360" />
  </span>
  <span class="ds-gallery-card__body">
    <span class="ds-gallery-card__title">Dynamic fracture</span>
    <span class="ds-gallery-card__desc">Borden branching, Kalthoff morphology, S3 velocity, explicit GPU scaling.</span>
  </span>
</a>

<a class="ds-gallery-card" href="quasi-static-pf-fracture/">
  <span class="ds-gallery-card__media">
    <img src="assets/stories/quasi-static-pf-fracture/01_lpanel_standard_damage.png" alt="" loading="lazy" width="640" height="360" />
  </span>
  <span class="ds-gallery-card__body">
    <span class="ds-gallery-card__title">Quasi-static phase-field fracture</span>
    <span class="ds-gallery-card__desc">L-panel cohesive fracture — Miehe vs hybrid split, VI-Newton; PBC unit cells.</span>
  </span>
</a>

<a class="ds-gallery-card" href="volumetric-locking/">
  <span class="ds-gallery-card__media">
    <img src="assets/stories/volumetric-locking/01_cook_convergence.png" alt="" loading="lazy" width="640" height="360" />
  </span>
  <span class="ds-gallery-card__body">
    <span class="ds-gallery-card__title">Volumetric locking</span>
    <span class="ds-gallery-card__desc">Cook's membrane convergence; axisymmetric necking with F-bar, F-bar-Patch, and EAS.</span>
  </span>
</a>

<a class="ds-gallery-card" href="solver-efficiency/">
  <span class="ds-gallery-card__media">
    <img src="assets/stories/solver-efficiency/01_implicit_2d_all_solvers.png" alt="" loading="lazy" width="640" height="360" />
  </span>
  <span class="ds-gallery-card__body">
    <span class="ds-gallery-card__title">Solver efficiency</span>
    <span class="ds-gallery-card__desc">DiffSolid AmgX on H200 vs FEniCSx CPU×64; explicit GPU throughput on Kalthoff benchmarks.</span>
  </span>
</a>

</div>

<p class="ds-gallery-index__note">
Figures are for <strong>visualisation and portfolio purposes</strong> only — no solver source or full result archives.
<a href="../quickstart/">Quick Start</a> · <a href="../theory/">Theory</a>
</p>

</div>
