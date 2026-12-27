---
title: "Dynamic branching in a brittle plate"
description: "Phase-field length conventions, branch positions, speed and crack-energy increments."
---

# Dynamic branching in a brittle plate

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>17 · Dynamic plate fracture</span></div>

A sudden tensile traction drives an initially horizontal crack into two branches. We compare the branch positions, propagation speed and energy history against [Borden et al. (2012)](https://doi.org/10.1016/j.cma.2012.01.008). Figure and equation numbers refer to the [open ICES report, Section 4.2 and Appendix A](https://www.oden.utexas.edu/media/reports/2011/1114.pdf#page=21).

## Loading and precrack

The plane-strain plate spans $0\le x\le100$ mm and $-20\le y\le20$ mm. The precrack extends 50 mm from the left along $y=0$. Opposing normal tractions of 1 MPa are applied as a step at the top and bottom. Solve the symmetric half with reflected spline coefficients and reconstruct the full plate. The symmetry retains the two mirror branches and excludes asymmetric bifurcations.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $E$ | $\nu$ | $\rho$ | $G_c$ | $\epsilon$ | $k$ | End time |
|---|---:|---|---|---|---|---|
| 32 GPa | 0.2 | 2,450 kg/m³ | 3 J/m² | 0.25 mm | $10^{-8}$ | 80 µs |

</div>

Use $c=1-d$ for intactness and $g=k+(1-k)c^2$. In terms of positive and negative spectral strain energies $\psi^\pm$,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\rho\ddot u=\nabla\cdot\sigma,\qquad
\sigma=\partial_\varepsilon(g\psi^++\psi^-),\qquad
\Gamma=\int_\Omega\frac{G_c}{4\epsilon}
\left(d^2+4\epsilon^2\lVert\nabla d\rVert^2\right)\,\mathrm dA.
$$

</div>


Equating both coefficients to those in $G_c(d^2/\ell+\ell\lVert\nabla d\rVert^2)/2$ gives $\ell=2\epsilon=0.50$ mm in the AT2 convention. With $r$ the distance to the initial segment, set

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
H_0=10^3\frac{G_c}{4\epsilon}\max(1-r/\epsilon,0).
$$

</div>


At the force stage take $H=\max(H_n,\psi^+)$ and $q=4\epsilon(1-k)H/G_c$. The unconstrained phase equation is $(1+q)d-4\epsilon^2\Delta d=q$ with a natural edge condition.

Solve the initial phase problem before applying the traction. The crack already carries energy. On the finest grid it is 0.203946 J/m per unit thickness. In the energy comparison use $\Delta\Gamma(t)=\Gamma(t)-\Gamma(0)$ and retain both quantities in the data.

## Numerical method

Use uniform quadratic $C^1$ B-splines, nine Gauss points per span and consistent mass. For generalized alpha with $\rho_\infty=0.5$ the weights on the new state are $\alpha_m=1$, $\alpha_f=2/3$, $\beta=4/9$ and $\gamma=5/6$. At the common force stage update the tensile history and iterate the phase and mechanics blocks until both residuals satisfy their tolerances. The finest case advances 3,200 steps.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/b12-branches.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/b12-branches.webp" alt="Brittle crack branching at three times and comparison with published observables" width="2490" height="2287" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 17.1</span>Calculated damage fields and the fine-grid comparison. The fracture-energy curve uses the increment from the initialized precrack.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Span (mm) | Step (µs) | Elastic error | Crack increment error | Branch RMS (mm) |
|---:|---:|---:|---:|---:|
| 0.2500 | 0.100 | 0.154% | 0.025% | 0.175 |
| 0.1250 | 0.050 | 0.232% | 0.046% | 0.342 |
| 0.0625 | 0.025 | 0.267% | 0.059% | 0.184 |

</div>

Each row uses the corresponding published grid. The energy errors are relative $L^2$ norms over the common time interval. Different reference curves preclude estimating a spatial convergence order from these three rows.

## Path, speed and pressure

At 80 µs, take both damage ridges on $72\le x\le98$ mm. The fine-grid branches reach 3 mm separation at $x=70.575$ mm, compared with 70.783 mm read from the reference. Track the leading upper $c=0.25$ contour to measure speed before it reaches the edge. The relative RMS error of interval-average speed on the fine grid is 4.75%. This test is insensitive to fluctuations inside a sampling interval.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/b12-speed3.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/b12-speed3.webp" alt="Crack-speed histories and sampling errors on three meshes" width="2490" height="2403" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 17.2</span>The intervals follow the time samples of the published curves. A moving front is measured on the upper branch.</figcaption>
</figure>

Over the full run the maximum damage at quadrature points on successively finer meshes is 1.03274, 1.00359 and 1.00173. Adding bounds $0\le d_A\le1$ to spline coefficients changes the final ridge RMS to 0.185 mm. The two $d>0.8$ sets have a Dice coefficient of 0.9989. These bounds control the range of the field. The tensile history still supplies the irreversibility treatment.

The pressure map in Fig. 11 remains a separate discrepancy. At 70 µs on the middle grid with the source's 50-fold display magnification, the calculated upper opening ends about 1.87 mm farther right in display coordinates. The agreement in energy and branching does not extend to a quantitative claim about that local pressure map.

## Numerical data

The fine-grid energy balance uses time in µs and energy per unit thickness in J/m.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/borden-12.csv" download>Elastic, fracture, kinetic and external work histories <small>3,200 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/borden-12-branches.csv" download>Final branches <small>1,285 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/borden-12-tip.csv" download>Tip history and damage range <small>5,600 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Borden, Verhoosel, Scott, Hughes &amp; Landis (2012). <a href="https://doi.org/10.1016/j.cma.2012.01.008">A phase-field description of dynamic brittle fracture</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 217–220, 77–95.</li>
</ol></details>

