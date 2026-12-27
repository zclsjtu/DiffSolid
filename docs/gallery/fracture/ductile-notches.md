---
title: "Oblique loading of a ductile notched plate"
description: "Changing the direction of the prescribed displacement in a ductile panel."
---

# Oblique loading of a ductile notched plate

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>08 · Plasticity and ductile fracture</span></div>

A horizontal slit in a square plate gives three distinct tests of the loading convention in [Ambati, Gerasimov & De Lorenzis, Figs. 24–28](https://doi.org/10.1007/s00466-015-1151-4). Horizontal and vertical end translations give nearly horizontal damage bands. Combined translation turns the band upward. This last case also illustrates why force projection and displacement normalization should be documented alongside a contour plot.

## Model and boundary conditions

Use a $10\times10$ mm square with unit thickness in plane strain. The slit occupies $0\le X\le5$, $Y=0$ in a coordinate system centered vertically on the left edge. Fix both components of the bottom edge. Impose the uniform top displacement $U\mathbf e_\beta$, where $\mathbf e_\beta=(\cos\beta,\sin\beta)$. Use traction-free slit faces and sides and zero normal damage flux. The reported force is the work-conjugate projection $F=\mathbf R\cdot\mathbf e_\beta$ of the total top reaction.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Quantity | Value |
|---|---|
| Shear and bulk moduli | 70,300 and 136,500 MPa |
| Yield stress and linear hardening | 443 and 300 MPa |
| Toughness, paper length, implementation length | 20.9 N/mm, 0.05 mm, 0.10 mm |
| Critical equivalent plastic strain | 0.1 |
| Mesh and integration | 40,000 Q4 elements, $h=0.05$ mm, four Gauss points per cell |
| Step and minimum intact fraction | At most 0.005 mm, $s_{\min}=10^{-8}$ |

</div>

Set $s=1-d$, $a$ equal to accumulated equivalent plastic strain, $b=2a/0.1$ and $g=s^b+10^{-7}$. Reduce the tensile volumetric and deviatoric elastic energies. For the undegraded trial Mises stress $Q$, solve the following equation when the trial state yields,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
g(s,a_n+x)(Q-3\mu x)=Y_0+H(a_n+x).
$$

</div>


Hold plastic state fixed in the damage variation. The maximum tensile elastic energy $\mathcal H$ is stored per quadrature point. With $L=0.10$ mm the weak equation on unconstrained variations $w$ is

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\int_\Omega \left[\left(\frac{G_c}{L}d-b s^{b-1}\mathcal H\right)w+
G_c L\nabla d\cdot\nabla w\right]\,dV=0.
$$

</div>


The exponent is updated with plastic flow. A maximum history of tensile energy alone does not impose a nodal lower bound on damage for this constitutive law.

## Force response and fields

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-ambati-loading.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-ambati-loading.webp" alt="Three projected load curves and the Cartesian components for oblique loading" width="2490" height="2018" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 8.1</span>The markers locate the reference stages. The fourth panel compares the oblique curve with both components and the work-conjugate projection.</figcaption>
</figure>

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Angle | Computed peak (kN) | Fig. 28 (kN) | RMS path offset (mm) |
|---|---:|---:|---:|
| 90° | 2.749 | 2.815 | 0.0045 |
| 0° | 1.350 | 1.354 | 0.0216 |
| 45° | 2.004 | 0.304 | 0.0819 |

</div>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-ambati-fields-90.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-ambati-fields-90.webp" alt="Vertical loading, plastic strain and damage" width="2490" height="1619" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 8.2</span>Vertical end displacement. The high-strain zones emanating from the tip extend beyond the narrow damage band. Compare with Fig. 25.</figcaption>
</figure>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-ambati-fields-0.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-ambati-fields-0.webp" alt="Horizontal loading, plastic strain and damage" width="2490" height="1619" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 8.3</span>Horizontal end displacement. The damage trace stays close to the original slit line and drops slightly toward the far edge. Compare with Fig. 26.</figcaption>
</figure>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-ambati-fields-45.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-ambati-fields-45.webp" alt="Inclined loading, plastic strain and damage" width="2490" height="1619" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 8.4</span>Oblique translation. The plastic zone extends diagonally upward while the narrow damage band curves toward the right edge. Compare with Fig. 27.</figcaption>
</figure>

## How much does the trace change?

On the undeformed grid compute the weighted center of each vertical column with weights $(d-0.4)_+$. Measure the published trace from the warm-color band after registering the pre-slit. Interpolate both traces at 231 abscissae from 5.2 to 9.8 mm. For the oblique case the exit-side ordinates at 9.8 mm are 2.22 and 2.00 mm. Varying the numerical and color thresholds gives an RMS range of 0.081–0.082 mm. Sub-element differences in the other two rows are descriptive and depend on the raster resolution.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-ambati-diagnostics.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-ambati-diagnostics.webp" alt="Elastic slopes, trace comparison, offsets and work" width="2490" height="2071" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 8.5</span>The low slope of the oblique reference appears before plastic flow localizes. The last panel compares area under the published force curve, computed boundary work and the accumulated plastic work.</figcaption>
</figure>

In the elastic limit, reflection about the slit followed by a rigid translation reverses the horizontal relative displacement while preserving the opening. The reduced end stiffness therefore has no horizontal–vertical cross term. A uniform 45° translation gives $K_{45}=(K_0+K_{90})/2$. The computed initial slope is 79.32 kN/mm, close to 79.42 kN/mm inferred from the two axial curves. The oblique reference reads about 12.22 kN/mm. The path direction is reproduced. The force comparison for oblique loading remains unresolved under this definition of $U$ and $F$.

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/a15-loading.csv" download>Reactions and projections <small>739 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/a15-traces.csv" download>Final trace coordinates <small>693 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Ambati, Gerasimov &amp; De Lorenzis (2015). <a href="https://doi.org/10.1007/s00466-015-1151-4">Phase-field modeling of ductile fracture</a>. <em>Computational Mechanics</em> 55, 1017–1040.</li>
</ol></details>

