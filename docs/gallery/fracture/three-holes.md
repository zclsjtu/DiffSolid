---
title: "Crack selection in a three-hole PMMA beam"
description: "A path-selection test with a lower hole competing against the middle hole."
---

# Crack selection in a three-hole PMMA beam

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>07 · Quasi-static fracture</span></div>

The first hole encountered by the crack lies just to the right of the notch. A crack that skirts it must cross another ligament to reach the middle hole. This makes the beam sensitive to the notch location. [Mandal, Nguyen & Wu, Section 4.1.5, Figs. 10–14](https://doi.org/10.1016/j.engfracmech.2019.106532) distinguish the Ingraffea–Grigoriu experiment at $e_1=5.00$ in from their numerical example at $e_1=5.15$ in.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/pmma-destinations.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/pmma-destinations.webp" alt="Two crack destinations, specimen geometry, and opening responses" width="2490" height="1523" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 7.1</span>The two windows have the same axes. White markers in the left window trace the experiment in Fig. 11a. Those at the right trace the simulation in Fig. 11c. Both tests use b = 0.075 in. The two force curves use the stated specimen thickness.</figcaption>
</figure>

## Geometry and control

Place the origin at the center of a $20\times8$ in beam of thickness $t=0.5$ in. The three holes of radius 0.25 in have centers at $X=-4$ in and $Y=-1.25,0.75,2.75$ in. Split the lower edge vertically at $X=-e_1$ up to $Y=-2.5$ in. Use distinct nodes on the two faces. Fix both translations at $(-9,-4)$ and the vertical translation at $(9,-4)$ in. Apply a downward displacement $U$ at $(0,4)$ in. Keep $d=0$ within 0.55 in of the two supports and load point. Use zero normal phase flux elsewhere.

Let $C(u)$ be the difference in horizontal displacement of the right and left notch-mouth nodes. With damage fixed, solve linear equilibrium for a unit downward displacement to obtain $\hat u$. The indirect displacement constraint then gives

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
U=C_{\rm target}/C(\hat u),\quad u=U\hat u,\quad F=-t\,R_y(0,4).
$$

</div>


Here $R_y$ is the signed force per unit thickness at the load node. Increase the crack mouth opening displacement (CMOD) in increments of 0.0006 in to 0.021 in. Recompute the multiplier at every alternate iteration. This allows $U$ to decrease while CMOD increases.

## Material and phase balance

Use plane stress with $E=475{,}000$ psi, $\nu=0.35$, $f_t=2{,}500$ psi, $G_f=1.8$ lbf/in. For PMMA this implementation takes the linear softening member of the cohesive phase-field family. Write $\bar\sigma=\mathsf C:\varepsilon$ and $\sigma=(g+10^{-9})\bar\sigma$ with

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g=\frac{(1-d)^2}{(1-d)^2+[4EG_f/(\pi b f_t^2)]d(1-d/2)},\quad
\mathcal H=\frac{\langle\bar\sigma_1\rangle_+^2}{2E}.
$$

</div>


The Rankine driving energy uses the largest in-plane principal effective stress. At each update find $d_n\le d\le 1$ such that for $w=\tilde d-d$ with every admissible $\tilde d$,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\int_\Omega \left[\left(g'(d)\mathcal H+\frac{2G_f(1-d)}{\pi b}\right)w+
\frac{2G_fb}{\pi}\nabla d\cdot\nabla w\right]\,dA\ge0 .
$$

</div>


## Does the mesh decide which hole is reached?

Two independently generated triangular meshes have local spacing near 0.01 in, three quadrature points per element and $b=0.075$ in. For each mesh, shift the notch 0.15 in by smoothly moving nearby nodes while retaining connectivity. Hold every hole, support and loading point fixed. All triangles retain positive area. The table gives the first peak force in lbf and the terminal destination.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Triangles | At 5.00 in | At 5.15 in |
|---|---|---|
| A, 205,158 | lower, 1,056.6 | middle, 1,084.8 |
| B, 205,436 | lower, 1,056.4 | lower, 1,084.7 |

</div>

Define the capacity of a route as the largest value of $q$ for which $\{d\ge q\}$ connects the notch to a hole. The two meshes select the lower hole at 5.00 in. At 5.15 in their peak forces differ by only 0.12 lbf, yet they connect to different holes. At 5.15 in, mesh A gives middle-hole capacity 0.995 and lower-hole capacity zero. On all 183 sampled rows of Fig. 11c, the midpoint of the $d=0.8$ band differs horizontally by 0.069 in RMS. The simulation at the experimental offset misses the experimental destination.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/pmma-repeat.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/pmma-repeat.webp" alt="Fixed geometry on three triangular meshes and repeated force curves" width="2490" height="974" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 7.2</span>From left to right the fields use mesh A, mesh B and the fine mesh C at the same 5.15 in offset, b = 0.075 in and CMOD = 0.021 in. Markers sample Fig. 11c. The dotted force curve halves the increment on mesh A.</figcaption>
</figure>

Halving the CMOD increment on mesh A gives a peak of 1,084.8 lbf and reaches the middle hole. Mesh C has 729,917 triangles with local spacing 0.005 in. It reaches the lower hole and peaks at 1,081.8 lbf. The numerical path in Fig. 11c is recovered on mesh A. This test does not establish a unique destination independent of the discretization.

At a quarter of the original increment, mesh A reaches the middle hole and peaks at 1,098.3 lbf. Integrating squared differences of the final damage fields on the same triangles gives relative $L^2$ errors of 10.6% and 25.0% for successive halvings. Each value uses the finer solution as denominator. The RMS force differences over the full CMOD interval are 23.8 and 24.2 lbf.

## Resolution and the second load peak

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/pmma-resolution.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/pmma-resolution.webp" alt="Fields at the shorter phase length, dimensional and normalized opening curves" width="2490" height="1527" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 7.3</span>Both fields use a 5.15 in offset and b = 0.05 in. Markers sample the published PF-CZM calculation in Figs. 11b and 13a. The upper graph gives total forces. In the lower graph each curve is divided by its own peak.</figcaption>
</figure>

At $b=0.05$ in use mesh C again. The peak reaches 948.2 lbf at CMOD 0.0084 in. The crack reaches the middle hole. The comparison grid has 334,400 bilinear quadrilaterals at 0.01 in local spacing with four-point integration. It retains the damage bound, replaces the drive by $\max(\mathcal H_n,\max(f_t,\bar\sigma_1)^2/(2E))$ and reaches the lower hole. The two runs change the spatial discretization and driving rule together.

Connectivity can be timed without interpreting a force drop. At fixed nodal coordinates and connectivity on mesh C, $b=0.075$ in first connects to the lower hole between 0.0162 and 0.0168 in CMOD. With $b=0.05$ in the first route reaches the middle hole between 0.0174 and 0.0180 in CMOD. The first hole in each of the nine runs is unchanged at thresholds 0.65, 0.80, 0.90 and 0.95.

At 183 of 183 reference rows the triangular-grid centerline differs from Fig. 11b by 0.033 in RMS. The force recovers after the first drop, rises to 562 lbf and drops to 154 lbf as the band reaches the middle hole. The increment from 0.0174 to 0.0180 in requires 878 alternate iterations. Five further steps bring the force back to 179 lbf at 0.021 in. The calculation was restarted from step 29 on a second GPU. The displacement, damage, actuator reaction and CMOD were checked at the restart before continuing.

The published force trace peaks near 1,866 lbf. The history calculation gives 938 lbf at the same CMOD of 0.0084 in. Dividing that force by the thickness gives 1,877 lbf/in, a different physical quantity. The table files retain both observables. For each run the final actuator force was recomputed from twice the elastic energy divided by $U$ and from six independent cuts. The maximum relative discrepancy was $1.35\times 10^{-9}$. The absolute load discrepancy with Fig. 13a remains open. For the curves divided by their own peaks, the RMS differences over 0 to 0.021 in are 0.050 and 0.145 for triangles and quadrilaterals, respectively.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-500.csv" download>5.00 in <small>35 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-515.csv" download>5.15 in <small>35 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-pair-500.csv" download>Shift to 5.00 in <small>35 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-pair-515.csv" download>Shift to 5.15 in <small>35 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-515fine.csv" download>Mesh C <small>35 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-515half.csv" download>Half step on A <small>70 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-515quarter.csv" download>Quarter step on A <small>140 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-refinement.csv" download>Successive refinements <small>2 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-050.csv" download>Shorter length, triangles <small>35 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-history.csv" download>Shorter length, quadrilaterals <small>35 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-paths.csv" download>Computed paths <small>1,085 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-links.csv" download>Ligament capacities <small>7 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/pmma-progress.csv" download>Connectivity histories <small>324 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Mandal, Nguyen &amp; Wu (2019). <a href="https://doi.org/10.1016/j.engfracmech.2019.106532">Length scale and mesh bias sensitivity of phase-field models for brittle and cohesive fracture</a>. <em>Engineering Fracture Mechanics</em> 217, 106532.</li>
</ol></details>

