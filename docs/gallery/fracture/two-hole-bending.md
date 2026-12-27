---
title: "Competing ligaments in three-point bending"
description: "Which plastic wake becomes the first connected crack?"
---

# Competing ligaments in three-point bending

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>11 · Plasticity and ductile fracture</span></div>

Two plastic wakes leave the lower notch. Only one of them carries the first connected crack. This test asks which hole the crack reaches first and how closely the curved band follows the published trace. The two targets are the right route in [Hu et al., Fig. 14a](https://www.osti.gov/servlets/purl/1810373#page=24) and the left route in [Fig. 13e](https://www.osti.gov/servlets/purl/1810373#page=23).

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/hu-tpb-geometry.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/hu-tpb-geometry.webp" alt="Three-point bend specimen with competing holes" width="2490" height="547" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 11.1</span>The magnified region contains both ligaments. The initial body has a semicircular notch and two through holes.</figcaption>
</figure>

## Specimen and supports

Take the lower left corner as the origin and measure lengths in mm. The beam is $200\times16$ with nominal thickness 16. Remove the bottom semicircle centered at $(96,0)$ with radius 3, and circles centered at $(92,7)$ and $(100,9)$ with radii 2 and 3. Fix both translations at $(20,0)$ and the vertical translation at $(180,0)$. Prescribe a downward displacement $U$ at $(100,16)$. The sensor at $(99,0)$ measures a different displacement. Multiply the two-dimensional reaction by 16 mm to report a nominal force. Figure 16 of the reference concerns a three-dimensional experiment.

The dimensions were checked against the [published geometry](https://www.vut.cz/uredni-deska/habilitace?action=priloha&priloha=199781#page=60) and the [authors' meshing example](https://github.com/hugary1995/raccoon/blob/7a75da03f9663eda845dbf433585bab9a97a0b5c/tutorials/three_point_bending/gold/beam.geo). Both paths are meshed before loading. There is no damage seed or prescribed weak ligament.

## What changes the path?

Use the R13 E-P-D law in plane strain with three-dimensional plastic tensors. Set $E=72{,}500$ MPa, $\nu=0.34$, $\sigma_y=345$ MPa, $H=1{,}000$ MPa, $\ell=0.1$ mm, $p=1$, $s=10^{-8}$, $g_p=1$ and $\varepsilon_0=0.05$. Hold the plastic and deformation fields fixed in the following partial derivative with respect to $d$,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\mathcal R_d=g_e'(d)W^+ +
\frac{3G_0}{8\ell}\left[\beta+(1-\beta)\exp(-a/\varepsilon_0)-2\ell^2\Delta d\right]
+\eta\dot U\,\frac{d-d_n}{\Delta U}.
$$

</div>


Here $a$ is equivalent plastic strain. The local resistance drops preferentially along a plastic wake when $\beta<1$. The gradient coefficient stays fixed. Use $\eta\dot U=0.05$ MPa mm, a prescribed numerical choice, and solve the nodal variational inequality on $[d_n,1]$. The plastic update always starts from the accepted state. Rejected steps retain the old lower bound.

The main comparison holds $G_0=20$ N/mm and $\psi_c=3.7$ MPa fixed as initial parameters. Hu et al. tabulate an effective toughness. Using their numbers as initial values tests the effect of local coalescence at fixed input. A separate transfer from the round bar is reported below.

## First connected ligament

The reference uses 19,182 triangles with quadratic displacement interpolation. The paired runs here use 24,879 parent triangles, 12,688 scalar nodes and 50,256 displacement nodes. Displacement is piecewise linear on four subtriangles per parent. Damage is linear on the parent. Project $J$ to its volume average on each parent for the volumetric energy. The local parent spacing is about 0.05 mm.

For each hole $H$ define

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
b_H=\max_{\text{edge paths }P:\,\text{notch}\to H}\;\min_{i\in P}d_i .
$$

</div>


For continuous piecewise linear damage, every nonempty strict superlevel set in a triangle is convex and contains a vertex above threshold. If it crosses a shared edge, at least one endpoint is above threshold. Thus $b_H>0.8$ is equivalent to a connected $d>0.8$ band from the notch to $H$. The test stops at its first appearance. Load can remain after this event.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/hu-tpb-routes.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/hu-tpb-routes.webp" alt="Right and left paths, punch force and horizontal trace positions" width="2490" height="2085" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 11.2</span>Black contours mark the damage threshold. Squares repeat the left run with tighter increment limits. Open circles in the trace plot are sampled from the two published paths.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $\beta$ | Steps | Hole | $U$ (mm) | $b_H$ | Min $J$ | Peak (kN) |
|---:|---:|---|---:|---:|---:|---:|
| 1 | 787 | Right | 6.82643 | 0.8007 | 0.1178 | 7.666 |
| 0.1 | 167 | Left | 1.82706 | 0.8161 | 0.2281 | 5.966 |
| 0.1, finer steps | 316 | Left | 1.83237 | 0.8059 | 0.2187 | 5.971 |
| 0.1, finer mesh and steps | 373 | Left | 1.83193 | 0.8031 | 0.1894 | 5.969 |

</div>

The unselected ligament has zero capacity in all four final states. The refined run starts at zero load, halves the starting displacement step and lowers the allowed damage increment from 0.05 to 0.025. First connection moves by 0.29%. Reducing $\eta\dot U$ tenfold in the right-turn case gives the same first hole at 6.86849 mm.

For the right path the horizontal RMS offset is 0.2645 mm over 99.6% of the reference rows. For the left path it is 1.245 mm over 78.1% of the rows, and 1.242 mm after step refinement. A new mesh of 49,435 parent triangles with 0.033 mm local spacing gives 1.236 mm RMS over 77.5% of the reference rows. On 124 common rows, the two meshes at the smaller increment differ by only 0.0084 mm RMS. The switch in destination is reproducible at these inputs. The left path differs appreciably in its entry position.

## Transferring a calibration

For $\beta=0.1$, interpreting the table through $a_*=0.35997$ from the R13 bar gives $G_0=20/g_c(a_*)$ and $\psi_c=3.7/g_c(a_*)$. The resulting values are about 199 N/mm and 36.75 MPa. That calculation reached 9.173 mm without a connected first ligament before its continuation stopped. The transfer and the fixed-initial-parameter test answer different questions. The original calibration of the left path remains unresolved.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/bend-right.csv" download>Right-turn force <small>787 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/bend-left.csv" download>Left-turn force <small>167 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/bend-left-half.csv" download>Refined left-turn force <small>316 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/bend-left-fine.csv" download>Left, finer mesh and steps <small>373 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/bend-paths.csv" download>Route coordinates <small>628 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/bend-links.csv" download>Connected ligaments <small>4 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Hu, Talamini, Stershic, Tupek &amp; Dolbow (2021). <a href="https://doi.org/10.1007/s00466-021-02033-1">A variational phase-field model for ductile fracture with coalescence dissipation</a>. <em>Computational Mechanics</em> 68, 311–335.</li>
</ol></details>

