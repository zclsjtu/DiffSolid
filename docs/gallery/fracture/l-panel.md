---
title: "Mixed-mode fracture in an L-shaped concrete panel"
description: "The re-entrant corner, the turn and the reaction at the loaded edge."
---

# Mixed-mode fracture in an L-shaped concrete panel

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>04 · Quasi-static fracture</span></div>

The re-entrant corner localizes tensile stress. The band initially rises into the upper arm before turning toward the left edge. This benchmark tests that turn and the reaction at the loaded point. It uses the Winkler test reported by [Mandal, Nguyen & Wu, Section 4.1.2, Figs. 3b, 5c and 6c](https://doi.org/10.1016/j.engfracmech.2019.106532).

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/pf-l-panel.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/pf-l-panel.webp" alt="Boundary conditions, mesh near the corner, load and damage path" width="2490" height="1954" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 4.1</span>The full shape appears at the top left. The lower left expands the vertical axis and superposes samples from the published numerical band. Its field is the final state of the constrained run. The shaded force range represents experiment.</figcaption>
</figure>

## Model and boundary conditions

Take the origin at the lower left of a $500\times500$ mm square. Remove the lower right $250\times250$ mm quadrant. The thickness is 100 mm. Clamp the base and prescribe upward motion at $(470,250)$ mm with horizontal motion free. All other surfaces are traction free. Start with zero damage, including the corner. Prescribe $d=0$ within 25 mm of the loading point and in the bottom 30 mm to suppress point-load and support damage. Use zero natural damage flux elsewhere. No initial crack direction is specified.

Use plane stress with $E=20{,}000$ MPa, $\nu=0.18$, $f_t=2.5$ MPa, $G_f=0.130$ N/mm and $b=5$ mm. The concrete phase-field cohesive zone model (PF-CZM) uses the intact stress $\bar\sigma=\mathsf C:\varepsilon$ and full stress degradation $\sigma=(g+10^{-9})\bar\sigma$. Write

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g=\frac{(1-d)^2}{(1-d)^2+a_1d[1+1.3868d(1+0.6567d)]},\qquad
a_1=\frac{4EG_f}{\pi b f_t^2}.
$$

</div>


## History and explicit irreversibility

For a test field $w$ use the phase residual

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
R_d[w]=\int_\Omega\left[
\left(g'(d)\mathcal H+\frac{2G_f}{\pi b}(1-d)\right)w
+\frac{2G_fb}{\pi}\nabla d\cdot\nabla w\right]dA .
$$

</div>


The current Rankine drive is $\mathcal H=\langle\bar\sigma_1\rangle_+^2/(2E)$ with $\bar\sigma_1$ the largest in-plane principal effective stress. Enforce $R_d[\tilde d-d]\ge0$ for every admissible nodal field $d_n\le\tilde d\le1$. The two history calculations use $\mathcal H=\max\{\mathcal H_n,\max(f_t,\bar\sigma_1)^2/(2E)\}$ and a fixed lower bound of zero. They test a different treatment of unloading.

Apply 80 increments of 0.01 mm. Both fields use bilinear quadrilaterals and four integration points per cell. The grid is refined around the corner and across the upper ligament. At each step alternate equilibrium and phase solves, then reassemble the two residuals at the same fields. Measure the vertical nodal reaction at the imposed displacement.

## Force and path

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Treatment | Local spacing (mm) | Q4 elements | Peak (kN) | $U$ at peak (mm) | RMS / Fig. 5c peak |
|---|---:|---:|---:|---:|---:|
| History | 1 | 43,950 | 7.121 | 0.21 | 1.63% |
| History | 0.5 | 155,550 | 7.079 | 0.21 | 2.66% |
| Current drive and bound | 0.5 | 155,550 | 7.081 | 0.21 | 2.29% |

</div>

The published numerical curve peaks at 7.139 kN near 0.21 mm. The digitized lower and upper experimental envelopes peak at 6.68 and 7.61 kN. The table uses the RMS difference over the shared displacement interval, divided by the published numerical peak. For the constrained run the RMS distance outside the experimental band is 0.080 kN over 0–0.793 mm. A peak inside the envelope does not guarantee post-peak agreement.

For each vertical station take the midpoint of the two sides of the $d>0.8$ band in reference coordinates. Compare with the numerical centerline in Fig. 6c without translating the fields. The fine history run gives an RMS offset of 1.03 mm. The constrained run gives 0.82 mm at 174 common stations from $X=103.1$ to 248.7 mm. The published trace continues farther to the left. The unshared part contributes no samples to the offset statistic.

## A separate solver regression on the archived L-panel mesh

The earlier DiffSolid gallery used plane strain, 55,937 one-point triangles and 28,310 nodes. Retain that mesh and the earlier material values $E=25{,}850$ MPa, $\nu=0.18$, $G_f=0.095$ N/mm, $b=2.5$ mm and $f_t=2.7$ MPa. Fix damage to zero for $X>420$ mm. The two loaded nodes on $Y=250$ mm at $470\le X<470.5$ mm have constrained horizontal displacement. Apply 200 increments of 0.005 mm. These forces are compared in the original solver units without a thickness adjustment.

Use the current spectral tensile energy and enforce $d\ge d_n$. The standard split degrades only the tensile stress. The archived hybrid rule reduces the full stress when the previous tensile energy exceeds the compressive energy and leaves it intact otherwise. The binary switch is held fixed within a mechanics solve. This rule differs from the Rankine-driven calculation above.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/l-archive.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/l-archive.webp" alt="Iteration counts, reference differences, changes in reaction and crack traces" width="2490" height="1657" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 4.2</span>The two hybrid runs reach their respective iteration limits on the shaded interval. The spectral replay is compared with its own archive.</figcaption>
</figure>

The standard spectral solve met the original alternating tolerance $8\times10^{-4}$ in every step. The relative Euclidean errors against the archived reaction and terminal damage vectors are $5.13\times10^{-7}$ and $1.14\times10^{-6}$. Raising the hybrid iteration limit from 30 to 120 left steps 39–48 unconverged. The two resulting fields differ by 5.63% even though the reactions differ by only 0.291% in relative norm. These ten steps are flagged in the regression data and excluded from physical validation.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/winkler-archive.csv" download>Archived solver replay <small>603 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/winkler-baseline.csv" download>History, 1 mm spacing <small>81 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/winkler-check.csv" download>History, 0.5 mm spacing <small>81 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/winkler-vi.csv" download>Current drive and damage bound <small>81 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/winkler-paths.csv" download>Turning paths <small>522 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Mandal, Nguyen &amp; Wu (2019). <a href="https://doi.org/10.1016/j.engfracmech.2019.106532">Length scale and mesh bias sensitivity of phase-field models for brittle and cohesive fracture</a>. <em>Engineering Fracture Mechanics</em> 217, 106532.</li>
</ol></details>

