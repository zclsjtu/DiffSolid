---
title: "Interacting notches and competing equilibria"
description: "Circular notches, an I-shaped coupon and offset slits test competing paths."
---

# Interacting notches and competing equilibria

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>10 · Plasticity and ductile fracture</span></div>

In the ductile plates of [Ambati, Gerasimov & De Lorenzis (2015), Figs. 6–23](https://doi.org/10.1007/s00466-015-1151-4) the net section, plastic zone and initial defect compete. The examples examine three different questions. Which regions lose stiffness first? When does the last ligament stop carrying load? Can different equilibrium states satisfy the same displacement constraint?

## Common law and loading

Use small-strain plane strain with a three-dimensional $J_2$ return and unit thickness. The bottom edge is fixed. Prescribe $(0,U)$ at the top and zero traction and zero normal damage flux on free surfaces. Elastic and plastic constants are $K=71{,}660$, $\mu=27{,}280$, $Y=345$ and $H=250$ MPa. Take $G_c=9.31$ N/mm. Write $a$ for equivalent plastic strain and $s=1-d$ for the intact fraction. The tensile elastic energy $W^+$ includes the tensile volumetric term and all deviatoric elastic energy. The strain-dependent law is

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
b=2(a/0.1)^m,\qquad g=s^b+10^{-7},\qquad
\frac{G_c}{L}d-G_c L\Delta d=b s^{b-1}\mathcal H,
$$

</div>


with $\mathcal H$ the maximum of $W^+$. Use $m=1$ unless stated. Set $L=0.16$ mm for the round notches and $L=0.40$ mm for the I-shaped coupon. The trial deviatoric stress is reduced by $g$ before testing yield. Plastic flow and the exponent are iterated from the last committed state.

## Opposed semicircular notches

The strip is 18 mm wide and 50 mm high. Place semicircles at $(\pm9,0)$ with the origin at the center. The net ligament measures 13 mm for radius 2.5 mm and 8 mm for radius 5 mm. Use 10,152 and 10,716 bilinear quadrilaterals respectively, with four Gauss points per element. The maximum imposed step is 0.005 mm.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/a15-r25.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/a15-r25.webp" alt="Equivalent plastic strain and damage near the two smaller notches" width="2490" height="1723" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.1</span>Rows one and two use standard Q4. Rows three and four use mean dilatation. At the middle opening the second solution retains a load-bearing ligament.</figcaption>
</figure>

For the small radius change only the treatment of volume strain. In the mean-dilatation calculation, replace the spherical part of the three-dimensional embedded strain by its element average, retaining the deviatoric field. The same end values of $s$, including zero, are available in both runs.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Observable | Fig. 23 | Q4 | Mean dilatation |
|---|---:|---:|---:|
| Peak (kN) | 6.448 | 6.378 | 6.284 |
| Half-load opening (mm) | 1.449 | 1.212–1.214 | 1.474–1.479 |
| Force at 1.299 mm (kN) | 4.187 | 0.001 | 4.017 |
| Relative curve error | — | 29.78% | 6.65% |

</div>

The post-peak interval distinguishes these discretizations more strongly than the peak load. The relative error is the $L^2$ norm of the force difference divided by the reference norm over common openings.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/a15-radii.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/a15-radii.webp" alt="Reaction versus displacement for the two notch radii" width="2490" height="988" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.2</span>Left, the plastic volume constraint changes the loss of load. Right, the three exponents change the opening at which load drops sharply. The symbols sample Fig. 23.</figcaption>
</figure>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/a15-r5.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/a15-r5.webp" alt="Plastic localization and final damage for three exponents" width="2490" height="995" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.3</span>The views show the final accepted state for each exponent. Both strain and damage share fixed scales within their own rows.</figcaption>
</figure>

For the larger radius the baseline peak is 4.665 kN, compared with 4.710 kN. The principal drop occurs near 0.796 mm. The displayed runs use $s_{\min}=10^{-8}$. Varying $m$ is a constitutive sensitivity test. The slant of the last band is sensitive to the selected equilibrium branch.

## Offset notches

Move the two centers to $(-9,5)$ and $(9,-5)$ mm and retain the 2.5 mm radius. There are 10,832 full-integration Q4 elements. The median square root of element area in the central region is 0.160 mm. Two runs start undamaged, with maximum increments of 1.25 and 0.625 micrometers. Their alternating iteration limits are 1,100 and 1,500. Both require equilibrium before accepting a step.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/a15-offset.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/a15-offset.webp" alt="Offset notches at one terminal opening for two increment limits" width="2490" height="2354" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.4</span>Equivalent plastic strain above and damage below at 0.87 mm. A diagonal ligament and a path with a nearly vertical segment produce similar load maxima.</figcaption>
</figure>

Both peaks are 6.043 kN, compared with 6.045 kN in Fig. 16. The first post-peak half-load crossings are near 0.643 and 0.512 mm, earlier than the published 0.814 mm. The second path has a pronounced kink. These runs do not establish a converged pathway. In a separate fixed-history test, changing only the initial iterate at the same opening gave two load-bearing solutions and one separated solution. The residual alone cannot tell which branch a specimen will follow.

## I-shaped specimen

The coupon height is 140 mm. End blocks measure $60\times20$ mm and the straight central strip is 40 mm wide. The shoulder radius is 10 mm. Compare the variable exponent of Table 1 with the fixed $b=2$ of Table 2.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/a15-coupon.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/a15-coupon.webp" alt="Force and damage for an I-shaped coupon" width="2490" height="1783" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.5</span>The variable exponent promotes damage in the central strip. The fixed exponent allows damage at the shoulder. Each view uses a 42 mm square in reference coordinates. The ordinates indicate the part of the coupon shown.</figcaption>
</figure>

On the 8,788-element mesh the variable-exponent peak is 16.92 kN and the fixed-exponent peak is 16.56 kN. Figure 8 gives 17.09 and 17.53 kN. For the fixed law the load drops at 3.60 mm, far earlier than the reported 6.98 mm. Refinement changes the central crack in the variable-exponent model. The onset region is a more robust observation here than the final trace.

### Two solutions at the same end displacement

Consider one fixed-exponent increment close to the shoulder instability. Start both branches from identical material histories within each discretization. Impose $d_n\le d\le1-10^{-8}$ and use the current $W^+$ in this increment to obtain an incremental potential. The preceding curves use history driving. Stability is assessed only in this additional current-energy test.

Let $Q$ be the intact trial equivalent stress. Minimizing over the nonnegative plastic increment eliminates the quadratic term in the return map and adds

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
-\frac{(gQ-Y-Ha_n)_+^2}{2(3\mu g+H)}
$$

</div>


to the trial energy density. Include the crack surface term and take the second variation at fixed end displacement. The critical cone contains the subspace with every bound node fixed and lies inside the space with all damage nodes free. A negative direction on the smaller subspace proves instability. Positive definiteness on the larger space suffices for local stability.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/i-two-states.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/i-two-states.webp" alt="Lower and higher damage equilibria and directional energy changes" width="2490" height="1622" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.6</span>Each row uses the same old state for both equilibria. The displacement elements are Q4 above and Q8 below, with Q4 damage in both. The probes lie at the circled nodes.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Displacement | $U$ (mm) | Probe damage, low / high | Reaction, low / high (kN) | Negative directions |
|---|---:|---|---|---|
| Q4 | 3.5960 | 0.430 / 0.652 | 16.563 / 16.533 | 0 / 1 |
| Q8 | 6.9425 | 0.295 / 0.412 | 17.176 / 17.152 | 0 / 1 |

</div>

Within each row the two reactions are nearly equal. A symmetric factorization of the tangent detects one negative direction for the higher-damage solution on both subspaces. The lower-damage solution is positive definite on the larger space. These are local stability results for a single increment. Inferring a dynamic path also requires inertia and the evolving state.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/a15-interaction.csv" download>Ten force histories <small>4,058 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/a15-equilibria.csv" download>Two roots with each driver <small>8 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Ambati, Gerasimov &amp; De Lorenzis (2015). <a href="https://doi.org/10.1007/s00466-015-1151-4">Phase-field modeling of ductile fracture</a>. <em>Computational Mechanics</em> 55, 1017–1040.</li>
</ol></details>

