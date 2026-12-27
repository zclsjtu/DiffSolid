---
title: "Wedge splitting of concrete"
description: "A nearly vertical ligament and the force conjugate to the imposed opening."
---

# Wedge splitting of concrete

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>05 · Quasi-static fracture</span></div>

The load is applied at two locations, while the crack opening is measured at two other locations. This distinction matters for the peak displacement and for the work of the applied forces. The targets are the Trunk test and the numerical PF-CZM curve reported in [Mandal, Nguyen & Wu, Section 4.1.3, Figs. 8–9](https://doi.org/10.1016/j.engfracmech.2019.106532).

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/pf-wedge.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/pf-wedge.webp" alt="Wedge test, refined mesh, downward crack and splitting load" width="2490" height="1978" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 5.1</span>The plate is shown to scale in the upper left. The lower left expands the horizontal axis to show the ligament. Open markers there sample the numerical trace in Fig. 9c. The final field uses the current Rankine force and a damage bound.</figcaption>
</figure>

## Boundary conditions and measured force

Take a plane-stress square of side 800 mm and thickness 400 mm with origin at the bottom left. Remove a $100\times100$ mm central recess at the top. The 10 mm wide slot beneath it terminates at $(400,375)$ mm. Restrain vertical motion at $(200,0)$ and $(600,0)$. Impose horizontal displacements $-U/2$ and $U/2$ at $(350,750)$ and $(450,750)$ respectively. Vertical motion at both loading points is free. This represents prescribed splitting motions. There is no wedge contact calculation.

Let $R_L,R_R$ be the horizontal reactions. The actuator displacement $U$ and its conjugate force $F$ satisfy

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\delta W=R_L(-\delta U/2)+R_R(\delta U/2)=F\,\delta U,\qquad F=(R_R-R_L)/2.
$$

</div>


Measure the crack mouth opening displacement as $u_x(405,700)-u_x(395,700)$ in mm. Integrate external work against $U$. At peak load the two forces in the fine constrained run are opposite to within $4\times10^{-7}$ N. The plotted value is 44.94 kN.

## Material and solution

Use $E=28{,}300$ MPa, $\nu=0.18$, $G_f=0.373$ N/mm, $f_t=2.12$ MPa and $b=5$ mm. For $s=1-d$ the plane-stress degradation and surface density are

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g=\frac{s^2}{s^2+a_1d[1+1.3868d(1+0.6567d)]},\qquad
a_1=\frac{4EG_f}{\pi b f_t^2},
$$

</div>


<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\psi_\Gamma=\frac{G_f}{\pi b}\big(2d-d^2+b^2\lvert\nabla d\rvert^2\big).
$$

</div>


The mechanical stress is $(g+10^{-9})\bar\sigma$ where $\bar\sigma$ is the intact elastic stress. Solve alternating displacements and damage on graded, fully integrated Q4 meshes. Prevent damage for $Y\ge680$ mm and within 27 mm of each point support. At other free edges the natural damage flux is zero. Prescribe $U$ in 0.02 mm steps up to 2.50 mm on the coarse mesh and 2.70 mm on the fine mesh.

Use the largest in-plane effective principal stress $\bar\sigma_1$. In the history runs $\mathcal H=\max\{\mathcal H_n,\max(f_t,\bar\sigma_1)^2/(2E)\}$. The variational inequality (VI) instead uses $\mathcal H=\langle\bar\sigma_1\rangle_+^2/(2E)$ and $d_n\le d\le1$. The phase residual consists of $g'\mathcal H$ and the first variation of $\psi_\Gamma$. Recheck both residuals at the final iterate of each increment.

## Comparison at the crack mouth

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Drive | Local spacing (mm) | Elements | Peak (kN) | CMOD at peak (mm) | RMS / Fig. 8c peak |
|---|---:|---:|---:|---:|---:|
| History | 2 | 33,022 | 45.700 | 0.2981 | 1.44% |
| History | 1 | 89,884 | 44.942 | 0.2955 | 0.43% |
| VI | 1 | 89,884 | 44.939 | 0.2955 | 0.34% |

</div>

The numerical reference peaks at 44.890 kN and a CMOD of 0.2881 mm. Its peak differs from the reported experiment, about 50.02 kN at 0.2901 mm. The constrained calculation underestimates the experimental peak by 10.1% and is about 6.46 kN above the experimental curve at a CMOD near 0.80 mm.

Both fine grids produce a nearly straight downward band. At $U=2.70$ mm the constrained run reaches $Y=149$ mm at $d>0.8$. Relative to the trace of Fig. 9c its horizontal RMS offset is 0.50 mm over 151 shared stations from $Y=149.3$ to 373.1 mm. This measures the overlapping segment. The reference includes further growth.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/trunk-baseline.csv" download>History, 2 mm spacing <small>126 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/trunk-check.csv" download>History, 1 mm spacing <small>136 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/trunk-vi.csv" download>VI, 1 mm spacing <small>136 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/trunk-paths.csv" download>Downward paths <small>447 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Mandal, Nguyen &amp; Wu (2019). <a href="https://doi.org/10.1016/j.engfracmech.2019.106532">Length scale and mesh bias sensitivity of phase-field models for brittle and cohesive fracture</a>. <em>Engineering Fracture Mechanics</em> 217, 106532.</li>
</ol></details>

