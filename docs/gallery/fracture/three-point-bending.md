---
title: "Three-point bending of a notched concrete beam"
description: "Bending failure with the published mesh and the experimental load envelope."
---

# Three-point bending of a notched concrete beam

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>06 · Quasi-static fracture</span></div>

A short vertical ligament makes it possible to test the mesh transfer, reaction convention and tensile softening in one calculation. The mesh and loading come from [Wu and Huang's public bending input](https://github.com/jianyingwu/pfczm-abaqus/blob/9cdc19ef3ba41e3dc2ddbbdb63be4f533f87769e/bending_bfgs.inp). The experimental band is from the [OpenGeoSys benchmark data](https://github.com/ufz/ogs/tree/b6a3103acc936f9909e536897c3099ab45e0f4e4/Tests/Data/PhaseField/tpb_jupyter_notebook/figures). The field equations are solved by staggered iteration in DiffSolid.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/pf-notched-beam.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/pf-notched-beam.webp" alt="Beam and supports, mesh near the rectangular notch, damage, and total force" width="2490" height="1961" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 6.1</span>The contour shows the state at 1 mm downward motion. The lower right panel uses the full loading-point force. The legend distinguishes both the step size and the damage constraint.</figcaption>
</figure>

## Geometry and input

Take the bottom left corner as the origin. The plane-stress beam measures $450\times100$ mm with 100 mm thickness. The central slot occupies $222.5<X<227.5$ mm up to $Y=50$ mm. Fix the translations at $(0,0)$ and the vertical motion at $(450,0)$. Drive $(225,100)$ downward through 1 mm with horizontal translation free. The original connectivity gives 19,823 bilinear elements, 19,974 nodes and a net area of 44,750 mm². Use four Gauss points per element and zero natural phase flux.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Input | Value |
|---|---|
| Young's modulus and Poisson ratio | 20,000 MPa and 0.20 |
| Tensile strength | 2.4 MPa |
| Fracture energy | 0.113 N/mm |
| Regularization length $b$ | 2.5 mm |
| Softening | Concrete, $p=2$, $a_2=1.3868$, $a_3=0.6567$ |

</div>

## Constitutive and solver checks

Use the effective plane stress $\bar\sigma=\mathsf C:\varepsilon$ and its largest in-plane principal value $\bar\sigma_1$. The [public element routine](https://github.com/jianyingwu/pfczm-abaqus/blob/9cdc19ef3ba41e3dc2ddbbdb63be4f533f87769e/pfczm_bfgs.for) supplies the concrete degradation and strength threshold. In the present implementation

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\sigma=(g+10^{-9})\bar\sigma,\qquad
g=\frac{(1-d)^2}{(1-d)^2+a_1d(1+a_2d+a_2a_3d^2)},\qquad
a_1=\frac{4EG_f}{\pi b f_t^2}.
$$

</div>


Update $\mathcal H=\max\{\mathcal H_n,\max(f_t,\bar\sigma_1)^2/(2E)\}$. The phase equation on the free set is

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g'(d)\mathcal H+\frac{2G_f}{\pi b}(1-d)-\frac{2G_fb}{\pi}\Delta d=0.
$$

</div>


At $d=0$ and $\mathcal H=f_t^2/(2E)$ the first two terms cancel. This tests the strength and surface-energy factors independently of the mesh. Equilibrium and the projected phase residual are reassembled at the same trial fields before committing the step.

The prescribed displacement $U$ is positive downward. Its conjugate force is the magnitude of the loading-point reaction. The sum of the two vertical supports gives the same force. The source input also requests a reaction at a single support. Using that quantity alone would halve the force in this symmetric setup. The separate mouth measurement is $u_x(227.5,0)-u_x(222.5,0)$.

## Loading history and the experimental range

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Damage treatment | Steps | Peak (kN) | $U$ at peak (mm) | External work (N mm) |
|---|---:|---:|---:|---:|
| History, 0.010 mm | 100 | 1.4161 | 0.110 | 484.68 |
| History and $d\ge d_n$, 0.005 mm | 200 | 1.4175 | 0.105 | 484.83 |

</div>

The reaction decreases to 0.076 kN at 1 mm. In both runs the $d>0.8$ zone reaches $Y=84.75$ mm from the top of the slot. In the first run one node can decrease in damage by up to $1.29\times10^{-5}$ in a step. The second enforces the lower bound. Since the step changes at the same time, this comparison measures their combined effect.

The experimental boundary curves peak at 1.24 and 1.57 kN. The computed peak lies between them. Softening is slower in the calculation. At 0.241 mm the numerical load lies about 0.215 kN above the upper trace. Intersecting the original polylines at 2,001 stations from 0.020 to 0.804 mm gives 0.094 kN RMS distance outside the band. This is a check against the measured response. It does not imply numerical agreement with an independent Abaqus run.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/beam-baseline.csv" download>History solution <small>101 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/beam-check.csv" download>History and damage bound <small>201 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Wu &amp; Nguyen (2018). <a href="https://doi.org/10.1016/j.jmps.2018.06.006">A length scale insensitive phase-field damage model for brittle fracture</a>. <em>Journal of the Mechanics and Physics of Solids</em> 119, 20–42.</li>
</ol></details>

