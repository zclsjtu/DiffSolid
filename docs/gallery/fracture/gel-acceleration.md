---
title: "Dynamic fracture of a stretched gel"
description: "The speed of two accelerating tips in a prestretched neo-Hookean sheet."
---

# Dynamic fracture of a stretched gel

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>16 · Rubber and gels</span></div>

A stationary notch is released into a strip with fixed boundary displacements. The energy stored in the stretched sheet accelerates the two crack tips. [Chen, Bouchbinder & Karma, supplementary Figs. S3–S4](https://arxiv.org/pdf/1707.03661#page=22) plot the speed of **one** tip against the **full** crack length. This test uses the straight acceleration regime of their simulations. The imposed reflection symmetries exclude later oscillations.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/chen2017-acceleration.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/chen2017-acceleration.webp" alt="Four loading levels, tip speed, and the reference and current crack-tip fields" width="2490" height="2205" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 16.1</span>Lines give computed lengths and velocities. Symbols sample Fig. S4 over the simulated lengths. The two lower views show the same material points at load ratio 4. The contour marks half damage. The colors display the loss of integrity, including the stretched layer within the opening.</figcaption>
</figure>

## Energy, momentum and the phase equation

Here $\phi=1$ denotes intact gel and $\phi=0$ fully broken gel. For plane stress in an incompressible neo-Hookean sheet, the stretch through the thickness is $J^{-1}$ with $J=\det F$ for the in-plane deformation gradient $F=I+\nabla u$. Eliminating that stretch gives

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
W(F)=\frac{\mu}{2}(F:F+J^{-2}-3),\quad P=\mu(F-J^{-2}F^{-T}),\quad g(\phi)=4\phi^3-3\phi^4.
$$

</div>


Both the elastic and kinetic densities carry the same weight $m=g+10^{-10}$. The small constant regularizes the discrete equations. With $v=\dot u$, let

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\mathcal E=mW+e_c(1-g)+\frac{\kappa}{2}\lvert\nabla\phi\rvert^2,\qquad
\mathcal T=\frac{\rho m}{2}\lvert v\rvert^2.
$$

</div>


Variation of the action with a quadratic rate potential $\dot\phi^2/(2\chi)$ and admissible rates $\dot\phi\le0$ gives

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\partial_t(\rho m v)=\operatorname{Div}(mP),\qquad
\frac{\dot\phi}{\chi}=\min\left(0,\kappa\Delta\phi-g'(\phi)\left[W-e_c-\frac{\rho}{2}\lvert v\rvert^2\right]\right).
$$

</div>


The momentum derivative contains $\rho\dot m v$. Multiply the momentum equation by $v$ and the phase equation by $\dot\phi$. The two mass-rate terms then cancel in the energy balance. For the fixed boundary data,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\frac{d}{dt}\int(\mathcal E+\mathcal T)\,dA=-\int\dot\phi^2/\chi\,dA.
$$

</div>


## Scales and initial conditions

Set $c_s=\sqrt{\mu/\rho}$, $\xi=\sqrt{\kappa/(2e_c)}$ and $\tau=(2\chi e_c)^{-1}$. Use units $\rho=\mu=c_s=\xi=1$ with $e_c=0.5$, $\kappa=1$ and $\tau c_s/\xi=0.28$. The stationary one-dimensional profile satisfies $\xi^2(\phi')^2=1-g(\phi)$. Integrating its energy across both flanks gives the normalization

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\Gamma_0=4e_c\xi\int_0^1\sqrt{1-g(z)}\,dz=1.43315\,\mu\xi .
$$

</div>


The paper labels the corresponding nonlinear scale as approximately $1.45\,\xi$. Use $H=300\xi$ and $W_{\rm strip}=900\xi$. For each prescribed energy ratio $r=G_0/\Gamma_0$, solve $G_0=H\mu(\lambda-\lambda^{-1})^2/2$. Fix the outer perimeter to $u=(0,(\lambda-1)Y)$ during propagation. This choice includes a restraint on lateral motion at the grips and the affine values on the vertical ends.

The seed lies on the midline. Its nominal length $a_0/H=0.4/r$ is a numerical input to this comparison. Use the stationary profile around the finite segment, with the first row sampled at distance $0.02\xi$ from its core. The grid straddles the centerline. Relax displacements with the phase frozen until the RMS nodal force density is below $2\times10^{-7}$ in the scaled units. Release the phase at zero initial velocity. The preparation damping is absent during fracture.

## Discrete update

Use reflection about both axes. The quarter-domain stencil covers $2143\times715$ cell centers with spacings $0.209986\xi$ and $0.209937\xi$. The implementation uses DiffSolid's user potential and the translation-invariant center gradients of its bilinear quadrilateral. Average nodal $g$ to the cell, evaluate $P$ and $W$ at the center, and average $W$ back to the nodes for the phase drive. The gradient energy uses nearest-neighbor differences. The nodal mass weight is $m(\phi_i)$. Independent differentiation checks the discrete forces and phase derivative.

With time step $h$ and internal nodal force density $f^n=\operatorname{Div}_h(m^nP^n)$, advance the momentum by $p^+=p^-+h f^n$. Take $(p^++p^-)/(2\rho m^n)$ for the velocity in a forward Euler phase step. Update the displacement by

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
u^{n+1}=u^n+\frac{h\,p^+}{2\rho}\left(\frac1{m^n}+\frac1{m^{n+1}}\right).
$$

</div>


The original study used Beeman integration. We repeated the $r=6$ release with the [modified Beeman formulas, Eqs. A.15–A.19](https://arxiv.org/pdf/2012.04272#page=24). Both accelerations in the predictor and corrector use the updated mass and the old velocity in the mass-rate term. At $h c_s/\xi=0.00014$ through $t c_s/\xi=63.00$, the RMS difference from the momentum update in units of $c_s$ was $8.49\times 10^{-5}$.

## Measured acceleration

Linearly interpolate the crossing $\phi=0.5$ on the row closest to the midline. Set $a=2X_{\rm tip}$ and $v_{\rm tip}=dX_{\rm tip}/dt$. Estimate the slope by least squares over 23 consecutive samples, about $7.7\xi/c_s$ in total. The reported RMS integrates the squared speed difference over the shared $a/H$ interval and divides by its length before taking the square root. There is no alignment shift.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $r$ | Stretch $\lambda$ | $10^4 h c_s/\xi$ | Shared $a/H$ | RMS in $v/c_s$ |
|---:|---:|---:|---|---:|
| 2 | 1.07150 | 5.6 | 0.243 to 1.228 | 0.0354 |
| 3 | 1.08823 | 1.4 | 0.156 to 1.007 | 0.0202 |
| 4 | 1.10251 | 4.2 | 0.128 to 0.748 | 0.0070 |
| 6 | 1.12685 | 2.8 | 0.104 to 0.359 | 0.0041 |

</div>

At $r=4$ and 6 we repeated the simulation with half the time step. At equal physical times, through $t c_s/\xi=110.21$ and 63.00, the largest tip-position differences in units of $\xi$ were $6.82\times 10^{-5}$ and $4.94\times 10^{-5}$. For the same sampling windows the RMS speed differences in units of $c_s$ were $4.24\times 10^{-7}$ and $4.68\times 10^{-7}$.

The maximum energy imbalance, divided by the initial total energy, is $8.61\times 10^{-7}$ over these records. The smallest center determinant is 0.603. In the saved strips adjoining the crack, the minimum corner determinant of the interpolated quadrilaterals is 0.189. The low-$J$ continuation in [Eqs. S15–S16](https://arxiv.org/pdf/1707.03661#page=24) starts at 0.2 and remains inactive at the integration points of these records.

## A field check behind the tip

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/chen2017-limits.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/chen2017-limits.webp" alt="Displacement sensitivity and loss of element orientation" width="2490" height="1446" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 16.2</span>Left, maximum displacement difference through each column in the saved strip. Dashed lines locate the tip. Right, minimum center determinant at each output and the minimum over every preceding step in the half-step runs. The upper red line marks rejection outside the vertical scale. The lower cross marks a rejected minimum within an output interval.</figcaption>
</figure>

At $r=4$ and $t c_s/\xi=110.2059$, halving the step changes the phase in the strip by at most 0.000307. The maximum displacement change is $0.108\xi$. It occurs about $9.47\xi$ behind the tip where $\phi$ is only 0.024. Restricting the comparison to nodes with $\phi>0.9$ in both runs gives $0.000101\xi$ or less. At $r=6$ and $t c_s/\xi=63$ the corresponding maxima are $0.0208\xi$ and $0.0000472\xi$. Close tip histories can coexist with sensitivity in the heavily degraded wake.

## What output intervals can conceal

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/chen2017-probe.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/chen2017-probe.webp" alt="Per-step center and corner determinants in a separate extended calculation" width="2490" height="848" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 16.3</span>Left, minima on 80,000 consecutive steps. Open symbols sample the center minimum at output times. Right, the isolated center inversion within the final interval. These diagnostic samples lie beyond the comparison range of the acceleration experiment.</figcaption>
</figure>

At $r=6$ the reported run stops at $a/H=0.382$. A separate longer run at the same step encountered strong compression behind the tip near $a/H=0.44$ and subsequently lost validity. The half-step run at $r=4$ fails in the interval $114.75408<t c_s/\xi\le115.10394$, near $a/H=0.669$. At $r=6$, the half-step run has a minimum center determinant of 0.7314 at $t c_s/\xi=77.70$. The minimum within the preceding 2,500 steps is $-0.02886$. A check restricted to saved endpoints would accept a block that contains a local inversion. The last row of each geometry table is flagged as rejected. A replay of 80,000 successive increments from $t c_s/\xi=66.50$ reproduces all nine saved state components at the block boundaries. In that interval, a corner in the near-tip strip first becomes nonpositive at step 477,278. The cell centers detect just one inverted step, 554,757, at $t c_s/\xi=77.66598$. The minimum over the monitored corners is nonpositive on 2,789 steps. The comparison covers acceleration up to the ranges in the table. It leaves the later instability and the fracture-energy inset of Fig. S4 open.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/gel-2-speed.csv" download>Speed at 2 <small>661 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-3-speed.csv" download>Speed at 3 <small>496 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-4-speed.csv" download>Speed at 4 <small>356 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-6-speed.csv" download>Speed at 6 <small>160 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-2-tip.csv" download>Tip and energy at 2 <small>683 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-3-tip.csv" download>Tip and energy at 3 <small>518 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-4-tip.csv" download>Tip and energy at 4 <small>378 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-6-tip.csv" download>Tip and energy at 6 <small>182 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-four-half.csv" download>Refinement at 4 <small>294 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-six-half.csv" download>Refinement at 6 <small>159 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-band-4.csv" download>Wake at 4 <small>2,144 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-band-6.csv" download>Wake at 6 <small>2,144 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-monitor-4.csv" download>Geometry at 4 <small>330 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-monitor-6.csv" download>Geometry at 6 <small>223 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-probe.csv" download>Every step in the replay <small>80,000 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/gel-six-beeman.csv" download>Beeman at 6 <small>159 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Chen, Bouchbinder &amp; Karma (2017). <a href="https://doi.org/10.1038/nphys4237">Instability in dynamic fracture and the failure of the classical theory of cracks</a>. <em>Nature Physics</em> 13, 1186–1190.</li>
<li>Vasudevan, Lubomirsky, Chen, Bouchbinder &amp; Karma (2021). <a href="https://doi.org/10.1016/j.jmps.2021.104372">Oscillatory and tip-splitting instabilities in 2D dynamic fracture: The roles of intrinsic material length and time scales</a>. <em>Journal of the Mechanics and Physics of Solids</em> 151, 104372.</li>
</ol></details>

