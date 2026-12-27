---
title: "Where plastic flow enters a fracture model"
description: "Constitutive checks followed by a comparison on one common mesh."
---

# Where plastic flow enters a fracture model

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">Fracture benchmarks</a><a href="../DiffSolid-Fracture-Benchmarks.pdf">Full report (PDF)</a><span>07 · Plasticity and ductile fracture</span></div>

In a ductile phase-field calculation plastic flow can change the elastic stiffness, the yield stress, the fracture resistance or the energy driving damage. Start with homogeneous states for which the stress and the phase equation can be evaluated independently. Then change the coupling on the same notched mesh. The last comparison is a controlled numerical experiment. Its seven curves share one geometry and do not represent seven independent literature validations.

## Homogeneous extension

In the small-strain Ambati model the accumulated equivalent plastic strain $a$ changes the exponent in the elastic degradation. Use the uniform bar discussed by [Alessi et al., Section 4 and Figs. 10–11](https://doi.org/10.1007/978-3-319-60885-3_1). Write $s=1-d$, $b=2a/a_c$ and $R=G_c/L$. In the ideal residual-free problem the active plastic branch satisfies

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\sigma=E(\varepsilon-a)s^b=Y+Ha,\qquad
Rd=\tfrac12 bE(\varepsilon-a)^2s^{b-1}.
$$

</div>


Use $E=68{,}800$, $Y=320$ and $H=688$ MPa. The transverse strains in the three-dimensional check are $-a/2-0.33(\varepsilon-a)$. During unloading hold the plastic strain fixed and check the yield inequality. For this constitutive comparison the phase equation is evaluated without a history maximum.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-alessi-response.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-alessi-response.webp" alt="Uniform response, length interpretation and staggered return error" width="2490" height="1785" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 7.1</span>The final two panels distinguish the reaction at the displacement solve from the stress after updating damage. A one-pass result can follow a published curve while the updated point still violates yield consistency.</figcaption>
</figure>

With $L=10/30$ mm the printed $138$ MPa m gives $R=414{,}000$ MPa. Interpreting the input as 138 N/mm gives 414 MPa. With the latter toughness and the doubled length convention of [Ambati et al., Eq. (16)](https://doi.org/10.1007/s00466-015-1151-4), $R=207$ MPa. These are separate interpretations. At $R=207$ MPa and $a_c=0.025$, the equilibrated peak is 385.98 MPa. A single alternating sweep at strain increments of 0.001 yields 389.46 MPa and a return mismatch of 25.83 MPa. The force and the updated internal variables must be checked in the same state.

## Homogeneous simple shear

Use [Molnár et al., Fig. 3](https://doi.org/10.1016/j.cma.2020.113004). For an engineering shear $\gamma$ let $e=\gamma/\sqrt{3}$. With $\mu=80{,}770$ MPa, $H=5{,}000$ MPa, $G_c=5$ N/mm and $L=0.1$ mm, the threshold $\psi_c=G_c/(2L)$ is 25 MPa. The monotone solution is

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
a=\frac{(3\mu e-Y)_+}{3\mu+H},\qquad
D=\tfrac32\mu(e-a)^2+Ya+\tfrac12 Ha^2,
$$

</div>


<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
d=1-\frac{\psi_c}{\max(\psi_c,D)},\qquad
q=3\mu(e-a)[(1-d)^2+10^{-8}].
$$

</div>


<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-shear.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-shear.webp" alt="Simple-shear stress, damage, plastic flow and lag errors" width="2490" height="1933" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 7.2</span>The uniform solution is evaluated at 10,001 strains. Eleven states are also checked by assembling the same affine field on 40,000 bilinear quadrilaterals.</figcaption>
</figure>

The elastic peak is 3,479.57 MPa. For yield strengths of 2,000, 1,000 and 500 MPa the computed peaks are 2,040.59, 1,106.66 and 699.91 MPa. These checks exercise the three-dimensional return map and the reaction assembled on a unit square.

## One specimen, seven settings

The plate is $10\times10$ mm in plane strain with a 5 mm horizontal slit from the middle of the left edge. Fix the bottom, prescribe $(0,U)$ at the top and use unit thickness. The mesh contains $200\times200$ fully integrated Q4 elements. Displacement discontinuity is allowed across the slit. Use natural damage flux, current driving energy and the bounds $d_n\le d\le1$. The nominal step is 0.005 mm with reductions on failure. The last state is taken at the load-loss criterion or 1.5 mm.

Set $(K,\mu,Y,H)=(136500,70300,443,300)$ MPa, $G_c=20.9$ N/mm, $L=0.10$ mm and residual stiffness $r=10^{-7}$. Let $W$ be the tensile elastic energy before stiffness reduction, $P=Ha^2/2$, $Z=Ya$ and $g=r+(1-r)(1-d)^2$. The default response degrades distortional energy and tensile volumetric energy. Write $g_e,g_h,g_y$ for the factors on elasticity, hardening and initial yield. A radial correction uses

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
\Delta a=\frac{(q_{\rm tr}-g_yY-g_hHa_n)_+}{3\mu g_e+g_hH}.
$$

</div>


At fixed plastic state, differentiate the potential in the middle column with respect to $d$ and add the surface term. The last column gives the peak reaction for a 1 mm thick plate.

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

| Setting | Damage potential excluding surface term | Peak (kN) |
|---|---|---:|
| Elastic drive | $gW$ | 2.936 |
| Toughness varying with $a$ | $gW$ | 2.697 |
| Kuhn | $g(W+P+Z)$ | 2.470 |
| Alessi | $gW+P+(1-d)^2 Z$ | 2.709 |
| Miehe, local | $g(W+P+Z-39.1875)_+$ | 2.668 |
| Borden, cubic | $g_3(W+W_p)$ | 2.737 |
| Molnár | $g_M(W+P+Z-104.5)_+$ | 2.788 |

</div>

The first two rows leave yield and hardening intact. For Alessi, $g_h=1$ and $g_y=(1-d)^2$. The other four set all three factors equal. The cubic uses $g_3=r+(1-r)(1-d)^2[1+1.9999d]$ and accumulates stress power $W_p$ without triaxiality weighting. The Molnár variant has $g_M=r+(1-d)^2$ and also degrades $\mu\langle\mathrm{tr}\,\varepsilon\rangle_-^2/3$.

The default surface density is $G_c(d^2/L+L\lvert\nabla d\rvert^2)/2$. The variable-toughness setting replaces $G_c$ by $G_c[0.1+0.9(1-z)^2]$ where $z$ clips $(a-0.02)/0.1$ to the unit interval. The Alessi row uses $3G_c(d/L+L\lvert\nabla d\rvert^2)/8$. The local Miehe variant uses $39.1875(d^2+L^2\lvert\nabla d\rvert^2)$ in MPa.

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-panel-force.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-panel-force.webp" alt="Reaction and maximum damage under identical loading" width="2490" height="1869" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 7.3</span>Models with similar peak loads can lose strength over quite different increments. The elastic-drive variant retains 44% of its peak reaction at 1.5 mm.</figcaption>
</figure>

<figure class="ds-frac-plot" style="margin:1.05rem auto 1.2rem;width:100%;display:block">
  <a style="display:block;padding:.28rem;background:white;border:1px solid var(--ds-line);cursor:zoom-in" href="../images/j2-panel-fields.webp" target="_blank" rel="noopener" title="Open full-size figure">
    <img style="display:block;width:100%;height:auto;max-height:40rem;object-fit:contain" src="../images/j2-panel-fields.webp" alt="Damage and plastic strain for seven settings on one mesh" width="1767" height="2801" loading="lazy" decoding="async">
  </a>
  <figcaption style="text-align:left;max-width:none;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.5;font-style:normal;margin:.42rem 0 0"><span style="font-weight:600;color:var(--ds-accent);padding-right:.4rem">Fig. 7.4</span>Only the first three columns compare identical displacements. The final column records the last saved state of each run. High values of local plastic strain in heavily damaged cells are outside the small-strain range.</figcaption>
</figure>

<div class="ds-frac-data" style="padding:.65rem .88rem;margin:1rem 0;background:var(--ds-surface);border:1px solid var(--ds-line);font-size:.69rem">
  <span>Numerical data · CSV</span>
  <a style="display:block;padding:.18rem 0" href="../data/uniform-check.csv" download>Uniform bar check <small>3 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/shear-check.csv" download>Simple shear check <small>4 rows</small></a>
  <a style="display:block;padding:.18rem 0" href="../data/panel-history.csv" download>Seven panel histories <small>1,207 rows</small></a>
</div>

<details class="ds-frac-sources"><summary>Related literature</summary><ol><li>Alessi, Ambati, Gerasimov, Vidoli &amp; De Lorenzis (2018). <a href="https://doi.org/10.1007/978-3-319-60885-3_1">Comparison of Phase-Field Models of Fracture Coupled with Plasticity</a>. <em>Advances in Computational Plasticity</em>, 1–21.</li>
<li>Alessi, Marigo, Maurini &amp; Vidoli (2018). <a href="https://doi.org/10.1016/j.ijmecsci.2017.05.047">Coupling damage and plasticity for a phase-field regularisation of brittle, cohesive and ductile fracture: One-dimensional examples</a>. <em>International Journal of Mechanical Sciences</em> 149, 559–576.</li>
<li>Ambati, Gerasimov &amp; De Lorenzis (2015). <a href="https://doi.org/10.1007/s00466-015-1151-4">Phase-field modeling of ductile fracture</a>. <em>Computational Mechanics</em> 55, 1017–1040.</li>
<li>Borden, Hughes, Landis, Anvari &amp; Lee (2016). <a href="https://doi.org/10.1016/j.cma.2016.09.005">A phase-field formulation for fracture in ductile materials: Finite deformation balance law derivation, plastic degradation, and stress triaxiality effects</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 312, 130–166.</li>
<li>Duda, Ciarbonetti, Sánchez &amp; Huespe (2015). <a href="https://doi.org/10.1016/j.ijplas.2014.09.005">A phase-field/gradient damage model for brittle fracture in elastic–plastic solids</a>. <em>International Journal of Plasticity</em> 65, 269–296.</li>
<li>Kuhn, Noll &amp; Müller (2016). <a href="https://doi.org/10.1002/gamm.201610003">On phase field modeling of ductile fracture</a>. <em>GAMM-Mitteilungen</em> 39, 35–54.</li>
<li>Miehe, Hofacker, Schänzel &amp; Aldakheel (2015). <a href="https://doi.org/10.1016/j.cma.2014.11.017">Phase field modeling of fracture in multi-physics problems. Part II. Coupled brittle-to-ductile failure criteria and crack propagation in thermo-elastic–plastic solids</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 294, 486–522.</li>
<li>Molnár, Gravouil, Seghir &amp; Réthoré (2020). <a href="https://doi.org/10.1016/j.cma.2020.113004">An open-source Abaqus implementation of the phase-field method to study the effect of plasticity on the instantaneous fracture toughness in dynamic crack propagation</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 365, 113004.</li>
<li>Yin &amp; Kaliske (2020). <a href="https://doi.org/10.1016/j.cma.2020.113068">A ductile phase-field model based on degrading the fracture toughness: Theory and implementation at small strain</a>. <em>Computer Methods in Applied Mechanics and Engineering</em> 366, 113068.</li>
</ol></details>

