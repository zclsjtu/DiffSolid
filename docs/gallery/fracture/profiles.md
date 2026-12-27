---
title: "Crack profiles and irreversible unloading"
description: "Why a small error in crack energy can hide a large error in the damage gradient."
---

# Crack profiles and irreversible unloading

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>01 · Analytical checks</span></div>

A small error in total fracture energy can hide a large error in the microstress. The stationary crack gives separate tests of the phase field, its gradient and its integral. Two unloading experiments then distinguish the history-field approximation from a unilateral constraint.

## A finite bar

Use one quarter of a bar of length $2L$, height $2H$ and unit thickness under plane strain. Set $u_x=0$ at $x=0$, $u_y=0$ at $y=0$ and $u_x=U$ at $x=L$. All other mechanical components are free. Unspecified phase-field boundaries have zero normal microtraction. The reaction on the quarter model gives $\bar\sigma=R/H$ and $\bar\varepsilon=U/L$.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $L$ | $H$ | $E$ | $\nu$ | $G_c$ | $\ell$ |
|---:|---:|---:|---:|---:|---:|
| 1 | 0.1 | 1 | 0 | 0.0001 | 0.025 |

</div>

With $d=0$ intact and $d=1$ broken, the crack regularization is

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\mathcal G[d]=\int_\Omega \frac{G_c}{c_0}
\left(\frac{\alpha(d)}{\ell}+\ell\,\nabla d\cdot\nabla d\right)\,\mathrm dV,
\qquad c_0=4\int_0^1\sqrt{\alpha(z)}\,\mathrm dz.
$$

</div>


At zero load fix $d(0,y)=1$. In the positive part of the profile $2\ell^2 d''=\alpha'(d)$. The free end has $d'(L)=0$. For $s=x/\ell$ the solutions are

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Model | $\alpha$ | $c_0$ | Equilibrium profile |
|---|---|---|---|
| AT1 | $d$ | $8/3$ | $\max(1-s/2,0)^2$ |
| AT2 | $d^2$ | $2$ | $\cosh(L/\ell-s)/\cosh(L/\ell)$ |
| PF-CZM | $2d-d^2$ | $\pi$ | $1-\sin(\min(s,\pi/2))$ |

</div>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/ds463-profile.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/ds463-profile.webp" alt="Symmetric bar and three stationary damage profiles" width="2490" height="1407" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 1.1</span>The compact supports end at twice the length scale for AT1 and at half pi times the length scale for PF-CZM. The finite AT2 bar retains a small tail.</figcaption>
</figure>

Evaluate the interpolated fields by independent piecewise quadrature. Each entry is the largest relative error in percent over the three models. The field and its gradient use the $L^2$ norm. The crack energy per unit area uses $G_c$ as reference.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $\ell/h$ | TRI3 field | Gradient | Energy | Q4 field | Gradient | Energy |
|---:|---:|---:|---:|---:|---:|---:|
| 2 | 3.7997 | 14.2750 | 1.0353 | 3.4143 | 14.2747 | 1.0363 |
| 4 | 0.7557 | 7.1964 | 0.2600 | 0.6397 | 7.1968 | 0.2601 |
| 8 | 0.1595 | 3.6058 | 0.0662 | 0.1595 | 3.6059 | 0.0662 |
| 16 | 0.0681 | 1.8039 | 0.0163 | 0.0592 | 1.8039 | 0.0163 |

</div>

At four elements per length scale the energy error is about 0.26% while the gradient error is 7.2%. Halving the element size halves the gradient error. This matters when the output of interest is a local microtraction.

## Can unloading distinguish the two updates?

Remove the central constraint on $d$ and use $320\times32$ bilinear quadrilaterals. Degrade the tensile spectral energy by $g(d)=(1-d)^2+10^{-10}$. Define $r=\bar\varepsilon/\varepsilon_p$ using the homogeneous peak strain in the zero-residual-stiffness limit,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\varepsilon_p^{\mathrm{AT1}}=\sqrt{\frac{3G_c}{8E\ell}},
\qquad
\varepsilon_p^{\mathrm{AT2}}=\sqrt{\frac{G_c}{3E\ell}}.
$$

</div>


The AT2 test follows $0\to0.8\to0\to0.9\to0.25\to1$ in $r$. Homogeneity makes the gradient term vanish and $d=r_{\max}^2/(3+r_{\max}^2)$. At the first reversal $d=0.1758$ and the unloading modulus is $0.6793E$. With 27 load states, both updates give maximum nodal errors below $2.2\times10^{-14}$ and stress errors below $1.5\times10^{-13}E\varepsilon_p$ in double precision.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/ds463-cycle.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/ds463-cycle.webp" alt="Uniform tension, cyclic loading and nonuniform unloading" width="2490" height="1568" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 1.2</span>The last panel separates two irreversibility treatments that agree throughout the homogeneous cycle.</figcaption>
</figure>

Now solve the AT2 damage equation alone on a unit square with zero boundary flux. Write $Y$ for the positive elastic energy density. First prescribe $\ell Y/G_c=1/6$ everywhere, giving $d_n=1/4$. Then set this ratio to zero on the left and $1/2$ on the right. The variational inequality (VI) takes the current $Y$ and enforces $d\ge d_n$. The history update retains the maximum $Y$ at each point. On the free part of the domain,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
-\ell^2\Delta d + (1+2\ell Y/G_c)d=2\ell Y/G_c.
$$

</div>


Continuity of $d$ and normal microtraction at $x=1/2$ determines the interface value. The VI profile also joins the old plateau tangentially. On $320\times320$ cells the measured interface values are 0.33847 (VI) and 0.38765 (history), against 0.33856 and 0.38763 analytically. Retaining the previous driving energy extends the damage into the unloaded region.

## Sources and numerical data

The benchmarks use the homogeneous response discussed by [Pham, Marigo & Maurini](https://doi.org/10.1016/j.jmps.2011.03.010), the crack-profile and irreversibility analysis of [Gerasimov & De Lorenzis](https://doi.org/10.1016/j.cma.2019.05.038) and the cohesive regularization of [Wu](https://doi.org/10.1016/j.jmps.2024.105841).

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/profiles.csv" download>Profile errors by mesh and model <small>24 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/uniform.csv" download>Uniform tension and unloading <small>64 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Gerasimov &amp; De Lorenzis (2019). <a href="https://doi.org/10.1016/j.cma.2019.05.038">On penalization in variational phase-field models of brittle fracture</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 354, 990–1026.</li>
<li>Pham, Marigo &amp; Maurini (2011). <a href="https://doi.org/10.1016/j.jmps.2011.03.010">The issues of the uniqueness and the stability of the homogeneous response in uniaxial tests with gradient damage models</a>. <em>Journal of the Mechanics and Physics of Solids</em> 59, 1163–1190.</li>
<li>Wu (2024). <a href="https://doi.org/10.1016/j.jmps.2024.105841">A generalized phase-field cohesive zone model (μPF-CZM) for fracture</a>. <em>Journal of the Mechanics and Physics of Solids</em> 192, 105841.</li>
</ol></details>

