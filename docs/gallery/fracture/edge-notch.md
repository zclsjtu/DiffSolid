---
title: "A single edge notch under tension and shear"
description: "A horizontal tensile crack and a curving shear crack in the same square."
---

# A single edge notch under tension and shear

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>03 · Quasi-static fracture</span></div>

The same slit in a unit square produces a horizontal tensile crack and a downward-curving shear crack. The pair tests the tensile energy split, the support conditions and the order in which the staggered solver updates the fields. The comparison follows [Miehe, Hofacker & Welschinger (2010)](https://doi.org/10.1016/j.cma.2010.04.011), Box 1 and the single-edge-notch tests.

## Geometry, units and boundary conditions

The plane-strain square is $1\times1$ mm, with a unit out-of-plane thickness of 1 mm. Coincident nodes along $0\le x<0.5$ at $y=0.5$ give two separate free faces. The tip remains joined. The bottom is fixed in both components. In tension the top moves by $(0,U)$ and the sides are free. In shear the top moves by $(U,0)$ and $u_y=0$ along both vertical sides. The phase field starts at zero and has zero natural flux.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Parameter | Tension | Shear |
|---|---:|---:|
| Q4 elements | 48,960 | 44,521 |
| Nodes including slit | 49,563 | 44,988 |
| Local spacing (mm) | 0.0015 | 0.003 |
| Final displacement (mm) | 0.0061 | 0.0134 |
| Accepted increments | 1,600 | 1,340 |

</div>

Use $\lambda=121.15$ and $\mu=80.77$ kN/mm², $G_c=0.0027$ kN/mm, $\ell=0.015$ mm and $\kappa=10^{-7}$. The increment is $10^{-5}$ mm. In tension reduce it to $10^{-6}$ mm at $U=0.005$ mm.

## Staggered history update

Let $\varepsilon^\pm$ be the spectral parts of the infinitesimal strain, $\langle z\rangle_\pm=(z\pm\lvert z\rvert)/2$. Only the tensile energy degrades,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\psi^\pm=\frac{\lambda}{2}\langle\mathrm{tr}\,\varepsilon\rangle_\pm^2+
\mu\,\varepsilon^\pm:\varepsilon^\pm,\qquad
\psi=[(1-d)^2+\kappa]\psi^+ +\psi^-.
$$

</div>


Take the maximum $H$ of $\psi^+$ over the preceding converged displacements. Solve the AT2 equation with the nodal box $0\le d_{n+1}\le1$. On free degrees of freedom,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\frac{\eta}{\Delta t}(d_{n+1}-d_n)
-G_c\ell\Delta d_{n+1}
+(G_c/\ell+2H)d_{n+1}=2H .
$$

</div>


Next equilibrate $\nabla\cdot\partial_{\varepsilon}\psi=0$ at fixed $d_{n+1}$. The history is frozen during Newton iteration. This is a single staggered pass. The maximum observed nodal decrease in the inviscid tensile test is $5.57\times10^{-5}$. A monotonically increasing history alone does not enforce the pointwise constraint $d_{n+1}\ge d_n$ in this discretization.

## Comparison at the same imposed displacement

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/miehe2010-notch.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/miehe2010-notch.webp" alt="Tension and shear damage fields with force curves" width="2490" height="2136" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 3.1</span>Open markers sample the published force curves. Solid and dashed lines use zero viscosity and a small viscous regularization, respectively.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Test | Reference peak (kN) | Calculated peak (kN) | Peak change | Relative RMS |
|---|---:|---:|---:|---:|
| Tension | 0.7060 | 0.6983 | −1.09% | 8.78% |
| Shear | 0.5330 | 0.5312 | −0.34% | 1.65% |

</div>

The table compares inviscid curves. RMS integrates squared differences of the two piecewise linear curves over their overlapping displacement interval and normalizes by the reference peak. The shift of the sudden drop in tension produces a much larger curve error than the peak difference suggests.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/miehe2010-fields.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/miehe2010-fields.webp" alt="Three stages of tensile failure and shear deflection" width="2490" height="1940" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 3.2</span>The stages use the viscous sensitivity run, with a common damage scale and no deformation magnification.</figcaption>
</figure>

For the viscous comparison take $\eta=10^{-6}$ kN s/mm² and $\dot U=1$ mm/s. The peaks are 0.7004 and 0.5329 kN. At $U=0.0134$ mm locate the shear band by the midpoint of the two interpolated $d=0.8$ crossings on each horizontal row. Its horizontal RMS distance from the reference trace is 0.00197 mm over 137 of 143 readable rows. Changing the threshold from 0.75 to 0.85 gives 0.00197 to 0.00192 mm. The last resolved center lies near $(0.808,0.042)$ mm. The published band extends farther, to about $(0.837,0.023)$ mm.

## Numerical data

The files include reactions from every accepted state and band centers in reference coordinates. Width is the span between the two contour crossings.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/edge-tension.csv" download>Tension <small>1,601 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/edge-shear.csv" download>Shear <small>1,341 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/edge-tension-viscous.csv" download>Viscous tension <small>1,601 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/edge-shear-viscous.csv" download>Viscous shear <small>1,341 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/edge-tension-path.csv" download>Tension path <small>334 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/edge-shear-path.csv" download>Shear path <small>155 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/edge-tension-viscous-path.csv" download>Viscous tension path <small>334 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/edge-shear-viscous-path.csv" download>Viscous shear path <small>153 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Miehe, Hofacker &amp; Welschinger (2010). <a href="https://doi.org/10.1016/j.cma.2010.04.011">A phase field model for rate-independent crack propagation: Robust algorithmic implementation based on operator splits</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 199, 2765–2778.</li>
</ol></details>

