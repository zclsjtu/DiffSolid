---
title: "R13 tensile bar and onset of damage"
description: "The load maximum, the onset criterion and a rapid loss of load capacity."
---

# R13 tensile bar and onset of damage

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>10 · Plasticity and ductile fracture</span></div>

The round bar ties the calibration of a finite-strain plasticity model to a measurable loss of load capacity. The force peak is close to the published value. Its position and the width of the descending branch reveal a separate difference. The reference is [Hu et al., Table 1 and Figs. 9–10](https://www.osti.gov/servlets/purl/1810373#page=21).

## Geometry and measurement

Model the half-length meridian of an axisymmetric specimen. The minimum radius is 4.5 mm, the shank radius is 8 mm and the circular notch radius is 13 mm. The cylinder extends to $Z=50$ mm. Set $u_Z=0$ at the waist and $u_R=0$ on the axis. Prescribe uniform $u_Z=u_e$ and zero radial motion at the far end. Use the hoop stretch $1+u_R/R$ and the integration weight $2\pi R$ in the reference meridian. The end reaction already includes the entire circumference.

The abscissa matters. With $\beta=1$, over the first 1 mm of the trace, the force RMS deviations from Fig. 10b are 0.075, 1.763 and 4.194 kN when using $u_e$, $2u_Z(8,15)$ and $2u_e$, respectively. The figures below use $u_e$ for the comparison with the numerical curve. This test does not establish the testing machine's displacement convention.

## Plastic flow and fracture resistance

The E-P-D calculation uses three-dimensional multiplicative $J_2$ plasticity. Let $J=\det F$, $\bar F=J^{-1/3}F$, $\bar b_e=\bar F C_p^{-1}\bar F^T$ and $a$ denote accumulated equivalent plastic strain. The elastic energy is split by volume,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
W_v=\frac{K}{2}\left(\frac{J^2-1}{2}-\ln J\right),
\qquad W^+=\frac{\mu}{2}(\mathrm{tr}\,\bar b_e-3)+\mathbf{1}_{J\ge1}W_v,\qquad
W^-=\mathbf{1}_{J<1}W_v.
$$

</div>


The elastic potential is $g_eW^++W^-$. With residual stiffness $s=10^{-8}$, the Lorentz function and local coalescence factor are

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g_e=s+(1-s)\frac{(1-d)^2}{(1-d)^2+m d(1+p d)},\quad
m=\frac{3G_0}{8\ell\psi_c},\quad
g_c(a)=\beta+(1-\beta)e^{-a/\varepsilon_0}.
$$

</div>


The plastic multiplier is $g_p=1$. In Kirchhoff stress the yield condition is $\sqrt{3/2}\,\lVert\mathrm{dev}\,\tau\rVert\le\sigma_y+Ha$. Each trial starts from the last accepted $C_p^{-1}$ and $a$. The return corrects the deviatoric part and restores unit determinant of the isochoric elastic tensor. On the free damage set, the phase equation reads

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g_e'(d)W^+ +\frac{3G_0}{8\ell}\,g_c(a)
-\frac{3G_0\ell}{4}\Delta d+
\eta\frac{d-d_n}{\Delta t}=0 .
$$

</div>


Use a nodal obstacle $d_n\le d\le1$. The coalescence factor multiplies only the local resistance in this equation. Plastic work influences damage indirectly through the deformation and $g_c$.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $E$ (MPa) | $\nu$ | $\sigma_y$ (MPa) | $H$ (MPa) | $\ell$ (mm) | $p$ |
|---:|---:|---:|---:|---:|---:|
| 72,500 | 0.34 | 345 | 1,000 | 0.1 | 1 |

</div>

For $\beta=1$ use $G_0=20$ N/mm and $\psi_c=3.7$ MPa. Choose $\eta\dot u_e=0.05$ MPa mm for the step study. Backward Euler integration with consistent mass gives the multiplier $\eta\dot u_e/\Delta u_e$. In the base run $\Delta u_e\le0.005$ mm and $\max\Delta d\le0.04$. Both limits are halved in the second run.

## An independent initiation check

At $d=0$ the gradient and viscous terms vanish. For a nonnegative nodal basis $N_i$, the first-order condition for all admissible increments at the intact state becomes

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\max_i \frac{(1-s)\int N_i W^+\,\mathrm dV}
{\psi_c\int N_i g_c(a)\,\mathrm dV}\le1 .
$$

</div>


The center of the waist first reaches equality at $u_e\simeq1.27056$ mm with weighted plastic strain $a_*=0.35997$. This is a discrete onset condition. A finite jump can intervene earlier. The sensitivity run with $\beta=0.5$ and $\varepsilon_0=0.8$ divides both quoted resistance parameters by $g_c(a_*)$ before solving.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/hu-r13-response.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/hu-r13-response.webp" alt="R13 force, displacement, central radius and post-peak comparison" width="2490" height="2037" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.1</span>The last panel aligns the peaks to compare the rates of load loss. The first two panels retain the original displacement scale.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Case | Peak (kN) | $u_e$ at peak (mm) | 90% to 10% interval (mm) |
|---|---:|---:|---:|
| Hu et al., Fig. 10b | 33.944 | 1.3400 | about 0.0057 |
| Base, 3,232 Q4 cells | 33.658 | 1.27288 | 0.000293 |
| Halved limits | 33.655 | 1.27280 | 0.000301 |

</div>

The peak is low by 0.84%. Halving the limits moves it by 0.000074 mm, leaving the 0.067 mm displacement offset. The reference drop is steep and contains few digitizable points. Its width supports an order-of-magnitude comparison.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/hu-r13-meridian.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/hu-r13-meridian.webp" alt="Meridional slices at three fractions of the peak force" width="2490" height="1880" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.2</span>The left column uses reference positions and the right column uses actual deformed coordinates. The marked front is connected to the axis.</figcaption>
</figure>

Use the reference-volume-weighted cell average of $J$ for the volumetric projection. At half of peak load the connected $d>0.8$ radius is 2.841 mm on 3,232 cells and 2.923 mm on 12,608 cells. The finer run loses admissible element geometry later in the drop. Only the coarse solution supplies the low-force field. The crack radii compare discretizations, since the source reports only the force trace.

## Energy released over a very small displacement

Follow each descending curve from 90% to 10% of its own maximum force. Clip the external work integral at these same force levels and difference the stored energy and dissipations of the half-length specimen. The table uses N mm for work and energy, MPa mm for the rate product and µm for the end travel.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| $\eta\dot u_e$ | Travel | Work in | Stored energy released | Plastic | Crack | Viscous |
|---:|---:|---:|---:|---:|---:|---:|
| 0.5 | 2.490 | 43.09 | 1,974.0 | 236.4 | 691.8 | 1,097.6 |
| 0.05 | 0.293 | 5.13 | 1,944.4 | 229.4 | 726.4 | 1,001.8 |
| 0.005 | 0.0301 | 0.530 | 1,939.1 | 227.5 | 731.4 | 988.9 |
| 0.0005 | 0.00302 | 0.054 | 1,938.7 | 226.2 | 732.4 | 988.3 |

</div>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/hu-r13-rate.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/hu-r13-rate.webp" alt="Loss of load and dissipation across four rate products" width="2490" height="1002" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 10.3</span>At the two smallest rate products the drop spans nearly the same interval in displacement divided by the rate product.</figcaption>
</figure>

At the smallest rate product, external work supplies about 0.0028% of the available energy during the drop. Phase viscosity absorbs about 51%. The absolute balance residual stays below 0.44% of the available energy in all four runs. These are quasi-static viscous calculations. Separating the loading rate from the viscosity requires additional observations, and assessing kinetic energy requires an inertial equation.

## Numerical data

The end displacement, gauge extension, force and maximum damage are saved separately.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/r13-base.csv" download>Base calculation <small>356 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/r13-half.csv" download>Halved limits <small>696 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/r13-coalescence.csv" download>Coalescence sensitivity <small>349 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Hu, Talamini, Stershic, Tupek &amp; Dolbow (2021). <a href="https://doi.org/10.1007/s00466-021-02033-1">A variational phase-field model for ductile fracture with coalescence dissipation</a>. <em>Computational Mechanics</em> 68, 311–335.</li>
</ol></details>

