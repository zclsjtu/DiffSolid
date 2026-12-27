---
title: "Energy release and failure of rubber sheets"
description: "A far-field energy test and five double-edge-notched rubber sheets."
---

# Energy release and failure of rubber sheets

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>15 · Rubber and gels</span></div>

Two tests separate the far-field energy release from propagation through a ligament. The first measures the change in elastic energy at fixed stretch. The second compares five load curves and follows the crack in both material and spatial coordinates.

## A slit in a long strip

Use an incompressible neo-Hookean sheet of initial dimensions $152\times10\times0.5$ mm and shear modulus $\mu=1$ MPa. In plane stress the thickness stretch is $1/\det F_2$ for in-plane gradient $F_2$. Displace the top and bottom apart symmetrically at fixed horizontal coordinates. The vertical ends are free. Starting at one free end, cut a traction-free slit along the centerline. Damage evolution is switched off for this energy measurement.

In the homogeneous portion between the grips, the principal stretches are $1,\lambda,\lambda^{-1}$. With initial height $H_0$ and thickness $B$,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
G_\infty=H_0 W(\lambda)=\frac{\mu H_0}{2}(\lambda-\lambda^{-1})^2,\qquad
G_{ij}=\frac{\Pi(a_i,\lambda)-\Pi(a_j,\lambda)}{B(a_j-a_i)} .
$$

</div>


Here $\Pi$ is total stored energy. The difference uses two separately equilibrated specimens. Use $a=15,20,25,30,40$ mm, $\lambda=1.05,1.10,1.20,1.30,1.40,1.50$ and uniform Q4 sizes 0.25, 0.125 and 0.10 mm. The 90 states give 72 adjacent differences. Their largest relative deviation from the long-strip formula is 0.055%. On the finest mesh it is 0.0541%.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/rubber-energy.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/rubber-energy.webp" alt="Energy release in a stretched rubber strip" width="2490" height="1021" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 15.1</span>The analytical limit depends on the stretch. Finite-length effects can persist under mesh refinement.</figcaption>
</figure>

This check uses the [Rivlin–Thomas tearing relation](https://doi.org/10.1002/pol.1953.120100303) and the elastic limit of the [long-strip setup in Section 3.1.1](https://arxiv.org/abs/2210.09075).

## Double-edge-notched tension

The propagation problem uses the two-dimensional compressible law of [Miehe & Schänzel, Section 6.2](https://doi.org/10.1016/j.jmps.2013.06.007). Put $J=\det F$, $b=2\nu/(1-2\nu)$, and

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
W(F)=\mu\left[\frac{F:F-2}{2}+\frac{J^{-b}-1}{b}\right],
\qquad
P=\big[(1-d)^2+k\big]\,\mu\left(F-J^{-b}F^{-T}\right).
$$

</div>


Take $H$ as the running maximum of $W$ through the preceding accepted displacement. Use one history pass per increment, with $\mathrm{Div}\,P=0$ and the free phase equation

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\frac{\eta}{\Delta t}(d-d_n)-G_c\ell\Delta d+
(G_c/\ell+2H)d=2H.
$$

</div>


<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $\mu$ | $\nu$ | $G_c$ | $\ell$ | $k$ | $\eta$ |
|---|---:|---|---|---|---|
| 0.203 MPa | 0.45 | 2.67 N/mm | 1 mm | $10^{-7}$ | 0.001 MPa per unit rate |

</div>

The full specimen is $80\times200\times3$ mm. In the $40\times100$ mm quarter, measure $X$ from the outer edge toward the center. The right boundary is a symmetry plane. The lower boundary is free over the physical slit $0\le X<a$ and has $u_Y=0$ on the intact ligament. Move the top by $u_g$ with zero lateral slip. Report total extension $2u_g$ and force $2B R_q$ where $R_q$ is the quarter-model top reaction per unit thickness.

Use 192,000 bilinear elements per quarter, $h=0.05$ mm near the ligament, and $3\times3$ Gauss–Lobatto quadrature including the corners. Set the single-end speed to 1 mm per time unit, the increment limit to 0.25 mm and the maximum change in damage to 0.03 per accepted increment. The numerical rate fixes the viscous scale for the calculation.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/rubber-dent-c2.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/rubber-dent-c2.webp" alt="Five double-edge-notch load curves" width="2490" height="2118" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 15.2</span>Each curve uses the same material law and fixed lateral grip motion. Symbols follow the experimental data for the corresponding cut length.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Cut per side (mm) | Test peak (N) | Computed peak (N) | Change | Computed extension at peak (mm) |
|---:|---:|---:|---:|---:|
| 12 | 37.45 | 38.79 | +3.57% | 64.89 |
| 16 | 33.77 | 33.45 | −0.96% | 55.89 |
| 20 | 28.78 | 28.76 | −0.06% | 50.45 |
| 24 | 24.97 | 24.44 | −2.14% | 45.67 |
| 28 | 20.03 | 19.80 | −1.14% | 39.98 |

</div>

The experiment is due to [Hocine et al.](https://doi.org/10.1023/A:1020967429222). The plotted points were read from [Fig. 8.1b of this open comparison](https://open.metu.edu.tr/bitstream/handle/11511/102551/10530909.pdf#page=125). The tabulated precision describes the numerical comparison. Uncertainty in the plotted symbols limits the experimental precision.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/dent-motion.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/dent-motion.webp" alt="Crack advance in reference and deformed coordinates for a 12 mm notch" width="2490" height="1771" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 15.3</span>The same material damage is shown in two configurations. Deformation is drawn at its physical scale.</figcaption>
</figure>

Increasing the cut length lowers the maximum load and the extension at failure. The symmetry constraints select a symmetric ligament failure. These tests assess load loss and large deformation under that condition.

## Numerical data

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/strip-release.csv" download>Energy release by adjacent slit length <small>72 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/dent-loads.csv" download>Reactions and phase field for five cut lengths <small>2,241 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/dent-states.csv" download>States shown for the 12 mm cut <small>4 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Hocine, Abdelaziz &amp; Imad (2002). <a href="https://doi.org/10.1023/A:1020967429222">Fracture problems of rubbers: J-integral estimation based upon η factors and an investigation on the strain energy density distribution as a local criterion</a>. <em>International Journal of Fracture</em> 117, 1–23.</li>
<li>Miehe &amp; Schänzel (2014). <a href="https://doi.org/10.1016/j.jmps.2013.06.007">Phase field modeling of fracture in rubbery polymers. Part I: Finite elasticity coupled with brittle failure</a>. <em>Journal of the Mechanics and Physics of Solids</em> 65, 93–113.</li>
<li>Rivlin &amp; Thomas (1953). <a href="https://doi.org/10.1002/pol.1953.120100303">Rupture of rubber. I. Characteristic energy for tearing</a>. <em>Journal of Polymer Science</em> 10, 291–318.</li>
<li>Shrimali &amp; Lopez-Pamies (2023). <a href="https://doi.org/10.1016/j.eml.2022.101944">The “pure-shear” fracture test for viscoelastic elastomers and its revelation on Griffith fracture</a>. <em>Extreme Mechanics Letters</em> 58, 101944.</li>
</ol></details>

