---
title: "Plastic work and fracture of a double-notched plate"
description: "Twelve sections show how plastic flow and degradation change the damaged zone."
---

# Plastic work and fracture of a double-notched plate

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>14 · Plasticity and ductile fracture</span></div>

A smooth net-stress curve can conceal two difficulties. The work that drives damage depends on which stress enters the plastic power. After the load drops, a step controller based on crack energy can suppress vibrations. The following comparisons separate the constitutive choice, the spatial distribution of damage and the time resolution of these oscillations.

## A uniform stress test

Follow [Borden et al. (2016), Sections 5.1–5.2](https://doi.org/10.1016/j.cma.2016.09.005) and write damage as $d=1-c$. With $a$ the equivalent plastic strain, use

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g_m=(1-d)^2[1+(2-m)d],\qquad k(a)=320+688a\quad\text{in MPa}.
$$

</div>


The material has $E=68{,}800$ MPa and $\nu=0.33$. For the uniform test set $A=G_c/(2\ell_0)$ equal to 34.5 MPa for $m=2$ and 10.39997 MPa for $m=10^{-4}$. This matches the elastic tensile strength of the two laws. The linear hardening slope is taken from Table 2. The three-dimensional model below has its own values of $A$.

The yield surface is $\lVert\mathrm{dev}\,\tau\rVert=\sqrt{2/3}\,g_p k(a)$ with Kirchhoff stress $\tau$. The equivalent strain rate is $\dot a=\sqrt{2/3}\dot\gamma$. For $g_p=g_m$, the stress power in Eqs. (65) and (68) and the integral of intact flow strength therefore give distinct inputs,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\dot W_p^{\rm stress}=g_m k(a)\dot a,\qquad
\dot W_p^{\rm intact}=k(a)\dot a.
$$

</div>


Both runs retain the same yield surface. With $g_p=1$ this uniform test cannot distinguish the two definitions of work. With $g_p=g_m$ the two predictions separate on the softening branch.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-borden-bound.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-borden-bound.webp" alt="Constitutive bound and two plastic work conventions" width="2490" height="1975" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 14.1</span>The lower panels normalize computed stress by the reference at the same strain. A bound above one excludes the corresponding reference value under the stated uniaxial assumptions.</figcaption>
</figure>

For a monotone homogeneous tensile test without triaxiality weighting let $T=\mathcal H+(W_p-W_0)_+$, where $\mathcal H$ is the maximum tensile elastic energy density. In equilibrium

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
Ad=(1-d)[m+3(2-m)d]T.
$$

</div>


Write $G_m(T)=g_m(d(T))$. For $0<m\le2$ the equilibrium damage increases with $T$ and $G_m$ decreases. With $w=(W_p-W_0)_+$, the stress-power choice gives $dw/da\le G_m(w)k(a)$ after activation. Before activation $W_p\le\int_0^a k(z)\,dz$. Integration gives a useful bound in the ideal zero-residual limit,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\int_0^w\frac{dz}{G_m(z)}\le\left(320a+344a^2-W_0\right)_+ .
$$

</div>


This limits the damage attainable with stress power and bounds stress from below at given intact uniaxial response. The intact-work variant follows the published curves more closely. We use it for the next test. The figure comparison does not identify the original source code.

## Sixteen plate calculations

A $152.4\times25.4\times2.37$ mm plate has opposed semicircular notches of radius 4.06 mm at midlength. The ends move apart at 0.0042 mm/s each. Divide total extension by 152.4 mm and total axial reaction by the initial net area of 40.9536 mm². The loading rate is $5.512\times10^{-5}$ per second. Use three symmetry planes, quadratic NURBS with 5,952 nonempty spans and 10,524 control points, and $3^3$ Gauss points per span. The density is 2,700 kg/m³.

With $L=2\ell_0=0.6452$ mm the damage residual contains $G_c(d/L-L\Delta_X d)+g_m'(d)T$. The finite-strain return restores the unit determinant of the isochoric elastic tensor. Use a residual stiffness of $10^{-7}$. Cases labeled T divide the intact work increment by

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\phi=0.1+3.8\exp\left(-1.8\frac{\mathrm{tr}\,\tau}{3\lVert\mathrm{dev}\,\tau\rVert}\right).
$$

</div>


<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Degradation | $G_c$ (N/mm) | $W_0$ (MPa) | Largest peak error |
|---|---:|---|---:|
| Quadratic | 60 | 0, 10, 20, 80 | 0.264% |
| Cubic | 18.06 | 0, 10, 20, 80 | 0.107% |
| Quadratic + T | 60 | 0, 5.25, 10.5, 42 | 0.307% |
| Cubic + T | 18.06 | 0, 3.3, 8.5, 40 | 0.045% |

</div>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/b16-iga16-safe.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/b16-iga16-safe.webp" alt="Sixteen stress histories with original sample points" width="2490" height="2071" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 14.2</span>The same strain axis is used for the numerical and reference curves. Crosses indicate a cutoff at the last positive checkpoint before an inverted region was detected.</figcaption>
</figure>

Advance momentum with a consistent mass matrix and generalized alpha integration at $\rho_\infty=0$, followed by one history-driven phase solve per step. The displacement residual applies to the damage used in that solve. A separate check subdivides the rational spline mapping in Bernstein form and bounds its determinant throughout each span at stored states. Positive quadrature values alone can miss an inverted region.

All sixteen cases support a comparison down to 75% of peak on the descending branch. Fifteen reach half load before the geometric cutoff. The exception is the cubic case without T at 20 MPa. The largest half-load strain difference among the fifteen is 1.43%. Cutoffs are retained in the downloadable curves.

## Through-thickness evolution

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/b16-twelve.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/b16-twelve.webp" alt="Twelve computed sections with threshold and elapsed time" width="2490" height="1709" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 14.3</span>Each column follows one threshold. Intact material has value one. The first row gives nominal strain. Times below it are measured from the first row of that column.</figcaption>
</figure>

The article omits the time and threshold of individual views in Figs. 12–13. For each column choose the threshold with the closest first-row spatial distribution and keep it for the two later sections. Match progression by mean damage, then remove the mean from both fields to compare spatial contrast. The resulting shape RMS differences range from 0.0031 to 0.0346. These are comparisons at comparable damage levels. They provide no independent validation of the event time.

## What the integration points miss

At step 5,068 in the cubic 20 MPa case, the minimum determinant at the Gauss points is 0.99597. At a corner of one span it is $-0.000555$. The first zero on a line from this corner toward the nearest Gauss point lies only 0.020 µm from the corner. The stress comparison stops at step 5,067.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/b16-lobatto.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/b16-lobatto.webp" alt="Loss of orientation near a span corner, lower bounds and the stress drop under two integration rules" width="2490" height="677" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 14.4</span>Left, the minimum over corners and centers in a diagnostic replay. Middle, smallest sampled determinant and its conservative lower bound over all spans in blocks of 50 Lobatto steps. Right, the cross ends the Gauss curve. Circles indicate reference values from Fig. 11.</figcaption>
</figure>

Repeat from the unloaded state with four Gauss–Lobatto points per direction, including the endpoints. Both rules integrate degree-five polynomials exactly in one dimension. The nonlinear integrands differ at the sampled locations. The mesh, material, loading and time controller are unchanged. All 6,156 accepted increments have a positive lower bound on $J$, with no rejection by the added geometry test. The peak stress is 375.02 MPa and the nominal strain at half load after the peak is 0.55523%. The corresponding deviations from Fig. 11 are 0.045% and 0.123%.

## Time resolution of the load drop

The quadratic case at $W_0=20$ MPa without T reaches 5% of peak with $d_{\max}\ge0.8$ at 98.5090941 s. Restart the same trajectory with all internal variables, velocity and acceleration. Continue the imposed end motion for 480 microseconds. The baseline adapts its step using the change in fracture energy. Each comparison imposes an additional maximum step after the load drop.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/b16-time.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/b16-time.webp" alt="Post-drop stress, adaptive step, kinetic energy and mean section damage" width="2490" height="1904" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 14.5</span>All runs share one physical clock. With only energy control the last 240 microseconds contain six increments. A small crack-energy increment can coexist with continuing vibrations.</figcaption>
</figure>

At 480 microseconds, energy control gives a mean section damage of 0.9581. A cap of 0.125 microseconds gives 0.9788. Their stress histories differ by 29.86 MPa RMS. Reducing the cap from 0.5 to 0.25 and then to 0.125 microseconds decreases successive stress differences from 3.49 to 1.96 MPa RMS. The corresponding final section differences fall from 0.00032 to 0.00011 RMS across 15,145 stations. The last pair differs by 0.10 MPa RMS over the first 60 microseconds and 2.50 MPa over the last 240. Agreement at the final section alone misses the accumulated waveform error.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/borden16-stress.csv" download>Sixteen sampled stress histories <small>8,724 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/borden16-sections.csv" download>Times and field comparisons <small>12 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/borden16-drop.csv" download>Post-drop time histories <small>13,887 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/borden16-final.csv" download>Section damage at 480 microseconds <small>15,145 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/borden16-geometry.csv" download>Gauss geometry check <small>80 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/borden16-lobatto.csv" download>Lobatto calculation <small>6,156 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Borden, Hughes, Landis, Anvari &amp; Lee (2016). <a href="https://doi.org/10.1016/j.cma.2016.09.005">A phase-field formulation for fracture in ductile materials: Finite deformation balance law derivation, plastic degradation, and stress triaxiality effects</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 312, 130–166.</li>
</ol></details>

