---
title: "Dynamic branching and plastic deflection"
description: "Can plastic flow change a forked crack into a straight or turning crack?"
---

# Dynamic branching and plastic deflection

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>17 · Dynamic plate fracture</span></div>

An elastic crack and an elastoplastic crack can reach almost the same horizontal position and leave very different fracture patterns. The comparison uses [Molnár et al. (2020), Section 4.1 and Fig. 7](https://molnar-research.com/articles/Molnar_2020_CMAME.pdf#page=11). All three cases have identical plate geometry, slit, mesh and applied tractions.

## Loading, constitutive choice and time integration

Use a $100\times40$ mm plate under plane strain with a 50 mm traction-free horizontal slit starting at the left edge. Suddenly apply opposed uniform normal tractions of 1 MPa at the upper and lower edges. The entire plate is meshed with 138,433 irregular Q4 elements and four Gauss points per cell. The median near-tip edge is approximately 0.126 mm. No reflection constraint selects the propagation direction.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $E$ | $\nu$ | $\rho$ | $G_c$ | $\ell$ | Step | HHT $\alpha$ |
|---|---:|---|---|---|---|---:|
| 32 GPa | 0.2 | 2,450 kg/m³ | 3 J/m² | 0.50 mm | 10 ns | −0.05 |

</div>

In $\rho\ddot u=\nabla\cdot\sigma$ use row-sum mass lumping. The elastic branch degrades the tensile spectral strain energy. The two elastoplastic branches have zero hardening and use the following split, with $\varepsilon_e=\varepsilon-\varepsilon_p$ and $\theta=\mathrm{tr}\,\varepsilon_e$,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
A=\mu\,\varepsilon_e:\varepsilon_e+\frac{\lambda}{2}\max(\theta,0)^2,\qquad
B=\frac{\lambda}{2}\min(\theta,0)^2,\qquad
W=gA+B .
$$

</div>


At integration points use $g=(1-\mathrm{clip}(d,0,1))^2+10^{-8}$. The Mises yield limit is $g\sigma_y$. The equivalent plastic strain $a$ enters the history through the accumulated work at the undegraded yield strength. The threshold is $T=G_c/(2\ell)$,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
H_{n+1}=\max(H_n,A_{n+1}+\sigma_y a_{n+1}-T,0),\qquad
(1+2\ell H_n/G_c)d_{n+1}-\ell^2\Delta d_{n+1}=2\ell H_n/G_c .
$$

</div>


For the elastic case replace $A$ by the tensile spectral energy and omit plastic work. Each HHT increment uses $d_n$ for the stress update and $H_n$ for the new phase field. Reassemble the consistent phase residual after the preconditioned conjugate-gradient solve. The three runs represent a suddenly loaded plate and do not test the onset of inertia during slow loading.

## How to measure a turn

Take the connected collection of nodes with $d>0.9$ attached to the initial slit. At 80 µs, after 8,000 steps, the forward extent is $\max X-50$ mm and the span is $\max Y-\min Y$. Neither projection measures arc length.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Material | Advance (mm) | Vertical span (mm) | Observed topology |
|---|---:|---:|---|
| Elastic | 42.98 | 18.90 | Fork |
| $\sigma_y=6$ MPa | 43.61 | 1.18 | Nearly straight |
| $\sigma_y=2$ MPa | 10.57 | 37.11 | Turns toward both edges |

</div>

The first two advances differ by 0.64 mm while the spans differ by a factor of about sixteen. Changing the cutoff from 0.8 to 0.95 preserves that distinction. For the 2 MPa case the span changes from 40.0 to 7.83 mm over the same cutoff range at 80 µs. A connected high-damage path to the edges takes longer to develop.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/m20-regimes.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/m20-regimes.webp" alt="Elastic fork, nearly horizontal plastic crack and vertical deflection on the same plate" width="2490" height="2384" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 17.1</span>Three material responses at common physical times. The traces measure the horizontal and vertical extents of the connected damage band.</figcaption>
</figure>

## Comparison with the printed paths

The source panels do not identify every terminal time. At a fixed 80 µs compare only stations shared by the computations and the visible traces. Take transverse rows for the 2 MPa turn and longitudinal columns for the other cases. On common stations the RMS offsets are 1.168 mm for the elastic fork, 0.286 mm for 6 MPa and 0.104 mm for 2 MPa. The respective sample counts are 433, 341 and 145.

Extending the same runs gives 505 of 512 visible stations for the elastic plate at 105 µs, 388 of 388 at 6 MPa at 120 µs and 316 of 316 at 2 MPa at 105 µs. RMS offsets over these larger portions are 1.199, 0.285 and 0.112 mm. This second measurement tests coverage. It provides no independent estimate of the time in a published snapshot.

## When has a crack reached an edge?

Local edge damage can start before the crack from the center arrives. For a loaded edge $B$, compare $\max_B d$ with the largest level at which a high-damage path connects the slit to $B$. In a bilinear element with two high opposite corners, the interior saddle value determines whether the two regions connect. Testing only mesh edges can miss that passage.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/m20-edge.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/m20-edge.webp" alt="Damage at an edge and along the route from the slit, at three resolutions" width="2490" height="1581" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 17.2</span>The upper and lower rows track the two loaded edges for the 2 MPa material. Circles denote the first sampled value above 0.9. The median edge length refers to the outer band traversed by the turning crack.</figcaption>
</figure>

In the outer band $45<X<66$ mm and $\lvert Y\rvert\ge10$ mm, the median element edge decreases from about 0.48 to 0.13 mm. All three meshes have a median near-tip edge close to 0.13 mm. The two finer outer bands are obtained with different distributions of refinement. Each pair of times lists the top edge first. The sampling interval is 1 µs.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Elements | Local threshold (µs) | Connection to slit (µs) |
|---:|---:|---:|
| 92,048 | 92 / 93 | 99 / 97 |
| 89,104 | 63 / 62 | 81 / 80 |
| 138,433 | 62 / 66 | 79 / 81 |

</div>

On the two meshes with fine outer bands the local criterion anticipates crack arrival by 15–18 µs. The order of the two arrivals changes between meshes. Both resolve the turn to the edges.

## Explicit bounds on damage

A running maximum of the driving energy alone does not give the discrete phase equation a maximum principle. At 80 µs the history solution on the 138,433-element mesh has a maximum nodal damage of 1.01378. The stress routine clips the quadrature value. The recorded nodal solution retains the overshoot.

Repeat the 2 MPa test on the identical mesh. Keep $H_n$, the HHT update and the time step unchanged. With $A_n d=b_n$ denoting the assembled phase equation above, require

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
d_n\le d_{n+1}\le 1,\qquad
(A_n d_{n+1}-b_n)^\top(w-d_{n+1})\ge0
$$

</div>


for all nodal $w$ between those bounds. An active-set solve enforces the inequalities and checks the residual on the free set and its sign at each active bound.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/m20-constraint.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/m20-constraint.webp" alt="Matched damage fields with and without explicit bounds and connectivity to the two edges" width="2490" height="1193" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 17.3</span>The fields at 80 microseconds use identical axes and a common display range. The graphs retain the capacity of the strongest connected path to each loaded edge. Circles mark the first sample above 0.9.</figcaption>
</figure>

At 80 µs the largest difference between nodal solutions is 0.1163. Both connected components extend 10.57 mm past the original tip and span 37.11 mm at level 0.9. Adding the bounds preserves the first sampled arrival at each loaded edge, 79 and 81 µs. Here the visible route is insensitive to this correction even though the local phase values differ. The comparison addresses the path and arrival sequence. The small-strain plastic model is unsuitable for interpreting the very large strains inside nearly separated cells.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/molnar-passage.csv" download>Edge maxima and path capacities <small>153 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/molnar-extent.csv" download>Forward advance and transverse span at three thresholds <small>549 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/molnar-constraint.csv" download>Matched history and bounds <small>41 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Molnár, Gravouil, Seghir &amp; Réthoré (2020). <a href="https://doi.org/10.1016/j.cma.2020.113004">An open-source Abaqus implementation of the phase-field method to study the effect of plasticity on the instantaneous fracture toughness in dynamic crack propagation</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 365, 113004.</li>
</ol></details>

