---
title: "Localization and cohesive opening"
description: "An independent finite element comparison and four traction–opening laws."
---

# Localization and cohesive opening

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>02 · Analytical checks</span></div>

The central row of a long bar tests whether two independent finite element codes find the same loss of load capacity. A short bar then keeps the descending part of a cohesive law accessible under displacement control.

## Loss of load in a long bar

In the upper right quarter impose $u_x(0,y)=0$, $u_y(x,0)=0$, $u_x(L,y)=U$ and $d(L,y)=0$. Use unit thickness, $L=1$, $H=0.1$, $E=1$, $\nu=0$, $G_c=10^{-4}$, $\ell=0.025$ and $320\times32$ Q4 cells. The strain split is spectral in plane strain, with $g=(1-d)^2+10^{-10}$. Seed one row at $x=0$ and solve for its equilibrium profile at $U=0$. Each subsequent increment uses the previous damage as a fixed nodal lower bound.

Normalize strain by the homogeneous peak strain $\varepsilon_p$ and stress by $\sigma_p$. With $r=U/(L\varepsilon_p)$ the peak scales are

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
(\varepsilon_p,\sigma_p/E)=
\begin{cases}
(e_1,e_1), & e_1=\sqrt{3G_c/(8E\ell)} \quad (\mathrm{AT1}),\\
(e_2,9e_2/16), & e_2=\sqrt{G_c/(3E\ell)} \quad (\mathrm{AT2}).
\end{cases}
$$

</div>


An AT2 seed of 0.01 is overtaken by diffuse damage before the peak. At $r=0.3$ the largest nodal difference from an unseeded run is below $10^{-12}$. The larger seed used here localizes the crack at the center.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/ds463-bar.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/ds463-bar.webp" alt="Stress drop and elastic and fracture energies in long bars" width="2490" height="888" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 2.1</span>Dots bridge the last intact and first failed equilibrium states. The load bracket is the available resolution on the onset of localization.</figcaption>
</figure>

FEniCSx 0.8 independently assembles the two weak forms on the CPU. PETSc solves the displacement system and the reduced-space bound-constrained damage problem with MUMPS. DiffSolid runs in double precision on an H200 NVL. Both calculations use the same mesh, load sequence and irreversibility constraint. We match nodes by coordinates after each accepted state.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Model | Seed | States | Drop bracket in $r$ | Max stress error / $\sigma_p$ | Max nodal error in $d$ |
|---|---:|---:|---|---:|---:|
| AT1 | 0.01 | 36 | (0.9925, 0.9950] | $6.86\times10^{-8}$ | $1.01\times10^{-6}$ |
| AT2 | 0.30 | 35 | (0.93, 0.94] | $1.50\times10^{-7}$ | $3.49\times10^{-6}$ |

</div>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/ds463-fields.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/ds463-fields.webp" alt="Damage localization and independent profiles before and after failure" width="2490" height="1335" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 2.2</span>The fields are reflected across the two symmetry planes. The AT2 solution retains the diffuse damage accumulated before the drop.</figcaption>
</figure>

The two codes locate the drop in the same increment. In units of $G_c$ times the full cross-sectional area, the AT1 crack energy rises from 0.007 to 1.093. The AT2 value rises from 2.032 to 2.940. Diffuse damage outside the final band accounts for much of the larger integral.

## Four softening laws in a short bar

Keep the same symmetry, fixed intact right end, $E$, $\nu$ and $G_c$. Start intact. Set $L=0.05$, $H=0.04$, $f_t=0.02$, $\kappa=10^{-6}$ and $h=\ell/32$. The shorter elastic region reduces snap-back in the end displacement. For $\alpha(d)=2d-d^2$ and $c_0=\pi$, use

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g(d)=\kappa+\frac{(1-d)^p}{(1-d)^p+A d[1+B d(1+C d)]},
\qquad A=\frac{4EG_c}{\pi\ell f_t^2}.
$$

</div>


Measure the opening by subtracting the intact extension at the same stress, $\delta=2U-2L\bar\sigma/[E(1+\kappa)]$. For a peak damage $m$ set $D(d)=1/g(d)-1/g(0)$ and $T=\bar\sigma/f_t$. A first integral of the one-dimensional equilibrium equation gives

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
T^2=\frac{A\alpha(m)}{2D(m)},\qquad
\delta=\frac{2\ell f_t T}{E}\int_0^m
\frac{D(d)\,\mathrm dd}{\sqrt{\alpha(d)-2T^2D(d)/A}} .
$$

</div>


Evaluate this integral with the same residual stiffness as the two-dimensional calculation. The last column gives the maximum post-peak difference in $T$ at matched opening for $\ell=0.01$.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Softening | $p$ | $B$ | $C$ | Max error |
|---|---:|---:|---:|---:|
| Linear | 2 | $-0.5$ | 0 | 0.00317 |
| Cornelissen | 2 | 1.3868 | 0.6567 | 0.000204 |
| Exponential | 2.5 | $2^{5/3}-3$ | 0 | 0.000276 |
| Hyperbolic | 4 | $2^{7/3}-4.5$ | 0 | 0.000271 |

</div>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/ds463-cohesive.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/ds463-cohesive.webp" alt="Cohesive traction versus opening and damage width" width="2490" height="1552" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 2.3</span>The one-dimensional solution provides the solid curves. The symbols are the two-dimensional finite element results.</figcaption>
</figure>

For linear softening the largest spread in stress divided by $f_t$ across $\ell=0.005,0.01,0.02$ is 0.000630 at common load states. The half-width of the damaged layer grows with $\ell$. These measurements check separate effects of the length scale on local width and global response.

## Sources and numerical data

The cohesive law follows [Wu & Nguyen](https://doi.org/10.1016/j.jmps.2018.06.006) and [Wu](https://doi.org/10.1016/j.jmps.2024.105841). In the bar tables, ds and x label DiffSolid and FEniCSx, respectively. RowA01 and RowT30 designate the AT1 and AT2 seeded cases. In the softening data, tau is normalized stress and w is opening in units of $G_c/f_t$.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/bar-load.csv" download>Two independent bar solutions <small>177 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/bar-field.csv" download>Profiles across the reaction drop <small>3,210 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/soft.csv" download>Opening, calculated traction and equilibrium reference <small>156 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Wu &amp; Nguyen (2018). <a href="https://doi.org/10.1016/j.jmps.2018.06.006">A length scale insensitive phase-field damage model for brittle fracture</a>. <em>Journal of the Mechanics and Physics of Solids</em> 119, 20–42.</li>
<li>Wu (2024). <a href="https://doi.org/10.1016/j.jmps.2024.105841">A generalized phase-field cohesive zone model (μPF-CZM) for fracture</a>. <em>Journal of the Mechanics and Physics of Solids</em> 192, 105841.</li>
</ol></details>

