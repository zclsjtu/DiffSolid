---
title: "Two successive cracks in an aluminium plate"
description: "Two finite-strain couplings for a specimen with successive failing ligaments."
---

# Two successive cracks in an aluminium plate

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>12 · Plasticity and ductile fracture</span></div>

A crack joins the starting notch to the middle hole. A second crack leaves the other side of that hole and grows to the right. This sequence tests the competition between two nearby ligaments, the pause between failures and the subsequent load loss. The comparisons use the Al-5052 H34 specimen of [Ambati, Kruse & De Lorenzis, Figs. 20–23](https://doi.org/10.1007/s00466-015-1225-3) and [Hu et al., Figs. 20–21](https://www.osti.gov/servlets/purl/1810373#page=26). The two studies share experimental evidence. Their aluminium geometry differs from the original steel and titanium Sandia challenges.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/ambati16-plate-m2.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/ambati16-plate-m2.webp" alt="Deformed plate at three pin openings" width="2490" height="1312" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 12.1</span>Deformed top surface for the quadratic strain exponent. The white gap includes displacement of the lips and omission of strongly degraded cells. It depends on the display threshold.</figcaption>
</figure>

## Geometry, loading and observables

Use a $62.5\times80\times2$ mm plate. In the reference configuration take the origin at mid-height on the left. The notch ends at $A=(36,0)$. The shoulder locations $(18,\pm6.5)$ are estimates from the drawing.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Feature | Center in mm | Radius in mm |
|---|---|---:|
| Lower hole B | $(38.5,-5)$ | 1.75 |
| Middle hole C | $(40.5,2)$ | 1.75 |
| Upper hole D | $(35.5,8)$ | 3.00 |
| Bonded elastic pins | $(12.5,\pm25)$ | 6.00 |

</div>

Constrain the lower pin centerline in plane. Prescribe the upward displacement $U$ on the upper centerline with zero lateral translation. The bonded pins have the elastic moduli of the plate and remain intact. The boundary condition involves no sliding contact. In a half-thickness model impose zero normal displacement at the midplane and double the integrated reaction. Report the crack front in reference coordinates and the opening in the deformed configuration.

## Strain-dependent degradation

Use $K=64{,}950$ MPa, $\mu=24{,}906$ MPa, $J=\det F$, and $t=\mathrm{tr}(\bar b_e^{\mathrm{tr}})/3$ from the trial isochoric elastic left Cauchy–Green tensor. The radial correction in this variant retains the trial trace. The tensile part of the volumetric energy and the distortional energy drive fracture,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
W_v=\frac K2\left(\frac{J^2-1}{2}-\ln J\right),\qquad
W^+=\frac{3\mu}{2}(t-1)+\mathbf 1_{J\ge1} W_v .
$$

</div>


Let $a$ denote accumulated equivalent plastic strain. The degradation and flow stress in MPa are

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g(d,a)=10^{-7}+(1-d)^{2(a/0.1)^m},\quad
R(a)=182.8+81.7(1-e^{-24.51a}).
$$

</div>


At fixed $d$, let $q$ be the intact trial Mises stress. A plastic increment $x$ solves the following scalar equation on $[0,q/(3\mu t)]$ when the trial state violates yield,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g(d,a_n+x)(q-3\mu t x)=R(a_n+x).
$$

</div>


The left side decreases and the right side increases on this interval. A bracketed return map updates $a$. With $\mathcal H=\max_{\tau\le t_{\rm load}}W^+(\tau)$, the damage equation is

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g_{,d}(d,a)\mathcal H+\frac{G_c}{2\ell}d-2G_c\ell\Delta d=0 .
$$

</div>


Use $G_c=360$ N/mm and $\ell=0.30$ mm. In the convention $G_c(d^2/L+L\lvert\nabla d\rvert^2)/2$ the same coefficients require $L=0.60$ mm. The primary grid has 9,580 trilinear bricks, eight quadrature points per brick and four layers over 1 mm. The median edge in A–C is 0.258 mm. The first step is 0.005 mm and the maximum step is 0.025 mm.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/ambati16-paths.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/ambati16-paths.webp" alt="Force versus opening and centerlines in the second ligament" width="2490" height="1726" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 12.2</span>The upper row compares reactions to the original curves for each exponent. In the lower row the last point of a trace measures extension. Vertical separation over a shared interval measures path change.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Exponent | Peak (N) | Fig. 23 (N) | Peak difference | RMS / reference peak |
|---:|---:|---:|---:|---:|
| 1 | 1,934.16 | 1,943.93 | −0.50% | 1.58% |
| 2 | 1,907.93 | 1,919.02 | −0.58% | 1.25% |

</div>

Both exponents give A–C first and rightward growth from C. The peaks sit about 5% above the experiments. With $m=2$ the apparent gap at 10 mm is about 4.62 mm, compared with 3.40 mm read from the published view. Halving the step limit to 0.0125 mm gives 4.61 mm. This gap is sensitive to how damaged cells are hidden.

The 407 accepted increments were repeated on a reflected full-thickness grid of 19,160 bricks without midplane constraints. The largest reaction difference is below 0.00024 N for either exponent. This checks symmetry on a paired mesh. A separate grid with a 0.160 mm median edge and five layers over half the thickness gives the same destination but a peak of 1,835 N for $m=2$ and a 0.180 mm RMS centerline change. An independent eleven-layer full-thickness grid lost positive element orientation before 10 mm and is excluded from the endpoint comparison.

## Plasticity-assisted coalescence

The second calculation uses the accepted [Hu et al. manuscript, Table 2](https://www.osti.gov/servlets/purl/1810373#page=27). It has $\sigma_y=225$ MPa and $H=250$ MPa. Each of the 11,126 parent tetrahedra has linear damage and 12 linear subcells for displacement. The volumetric response uses the parent mean volume ratio. Use the irreversibility bound $d_n\le d\le1$ with $\ell=0.3$ mm. Only the local fracture resistance is multiplied by $g_c$,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g_c=0.5+0.5e^{-a/0.1},\qquad G_0=13.6/g_c(0.8)\ \mathrm{N/mm}.
$$

</div>


The elastic degradation is $10^{-8}+(1-10^{-8})(1-d)^2/[(1-d)^2+m_Ld(1+d)]$, with $m_L=3G_0/(8\ell\psi_c)$. The gradient force is $-3G_0\ell\Delta d/4$. Compare $\psi_c=1$ MPa with a sensitivity run using $1/g_c(0.8)$ MPa. Only the first uses the tabulated threshold directly.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/hu-aluminium.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/hu-aluminium.webp" alt="Damage, pin force and rightward advance for two threshold choices" width="2490" height="2577" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 12.3</span>At identical openings the directly specified threshold gives an earlier second crack. A connected front is measured from the right rim of C on the outer face.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Threshold (MPa) | Peak (N) | Peak opening (mm) | A–C on surface (mm) | Right rim onset (mm) |
|---:|---:|---:|---:|---:|
| 1 | 1,845 | 1.325 | 1.85 | 2.075 |
| 1.9993 | 1,902 | 2.876 | 3.25 | 4.75 |

</div>

Figure 21 gives about 1,835 N at 2.86 mm. With direct inputs, the $d>0.8$ band reaches C inside the plate at 1.75 mm. The connected surface front reaches $X=54.11$ mm at $U=5.124$ mm. In the sensitivity run it reaches $X=50.17$ mm at $U=6.142$ mm. The paths agree in sequence. The displacement at each event remains sensitive to the threshold convention.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/al-half-m1.csv" download>Half plate, exponent 1 <small>407 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/al-half-m2.csv" download>Half plate, exponent 2 <small>407 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/al-full-m1.csv" download>Full plate, exponent 1 <small>407 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/al-full-m2.csv" download>Full plate, exponent 2 <small>407 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/al-hu-direct.csv" download>Tabulated threshold <small>226 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/al-hu-direct-tip.csv" download>Front, tabulated threshold <small>141 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/al-hu-effective.csv" download>Threshold sensitivity <small>263 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/al-hu-effective-tip.csv" download>Front, sensitivity <small>62 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Ambati, Kruse &amp; De Lorenzis (2016). <a href="https://doi.org/10.1007/s00466-015-1225-3">A phase-field model for ductile fracture at finite strains and its experimental verification</a>. <em>Computational Mechanics</em> 57, 149–167.</li>
<li>Hu, Talamini, Stershic, Tupek &amp; Dolbow (2021). <a href="https://doi.org/10.1007/s00466-021-02033-1">A variational phase-field model for ductile fracture with coalescence dissipation</a>. <em>Computational Mechanics</em> 68, 311–335.</li>
</ol></details>

