---
title: Fracture benchmarks
description: Analytical solutions, experiments and published computations for brittle, ductile and hyperelastic fracture.
---

# Fracture benchmarks

<p class="ds-frac-intro" style="color:var(--ds-ink-soft);line-height:1.6;margin:0 0 .8rem">Choose a specimen to inspect its governing equations, loading, mesh, fracture fields and numerical measurements. Open any figure at full size or download the corresponding data tables.</p>

<div class="ds-frac-strip" style="border-block:1px solid var(--ds-line);display:flex;flex-wrap:wrap;gap:.5rem .9rem;padding:.65rem 0;margin:.6rem 0 1rem;font-size:.69rem"><a href="../">All galleries</a><a href="DiffSolid-Fracture-Benchmarks.pdf">Download the complete report (PDF)</a><a href="DiffSolid-Fracture-Data.zip" download>All numerical tables (ZIP)</a><span>18 studies · 5 topics</span></div>

## Analytical checks

<div class="ds-frac-topic" style="display:flex;flex-wrap:wrap;gap:.7rem 1rem;align-items:start">
  <a class="ds-frac-topic__media" style="display:block;flex:1 0 10rem;background:white;padding:.38rem;border:1px solid var(--ds-line);margin-top:.22rem" href="localization/"><img style="display:block;width:100%;height:auto;object-fit:contain;max-height:15rem" alt="Damage localization and independent profiles before and after failure" src="images/ds463-fields-thumb.webp" width="861" height="461" loading="lazy"></a>
<div class="ds-frac-topic__links" style="flex:1.7 0 min(16rem,100%);display:flex;flex-direction:column">
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="profiles/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">01</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Profiles and unloading</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Why a small error in crack energy can hide a large error in the damage gradient.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="localization/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">02</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Localization and softening</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">An independent finite element comparison and four traction–opening laws.</span>
  </a>
</div>
</div>

## Quasi-static fracture

<div class="ds-frac-topic" style="display:flex;flex-wrap:wrap;gap:.7rem 1rem;align-items:start">
  <a class="ds-frac-topic__media" style="display:block;flex:1 0 10rem;background:white;padding:.38rem;border:1px solid var(--ds-line);margin-top:.22rem" href="edge-notch/"><img style="display:block;width:100%;height:auto;object-fit:contain;max-height:15rem" alt="Three stages of tensile failure and shear deflection" src="images/miehe2010-fields-thumb.webp" width="860" height="670" loading="lazy"></a>
<div class="ds-frac-topic__links" style="flex:1.7 0 min(16rem,100%);display:flex;flex-direction:column">
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="edge-notch/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">03</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Edge-notch tension and shear</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">A horizontal tensile crack and a curving shear crack in the same square.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="l-panel/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">04</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">L-shaped concrete panel</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">The re-entrant corner, the turn and the reaction at the loaded edge.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="wedge/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">05</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Wedge splitting</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">A nearly vertical ligament and the force conjugate to the imposed opening.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="three-point-bending/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">06</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Notched concrete beam</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Bending failure with the published mesh and the experimental load envelope.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="three-holes/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">07</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Three-hole beam</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">A path-selection test with a lower hole competing against the middle hole.</span>
  </a>
</div>
</div>

## Plasticity and ductile fracture

<div class="ds-frac-topic" style="display:flex;flex-wrap:wrap;gap:.7rem 1rem;align-items:start">
  <a class="ds-frac-topic__media" style="display:block;flex:1 0 10rem;background:white;padding:.38rem;border:1px solid var(--ds-line);margin-top:.22rem" href="two-hole-bending/"><img style="display:block;width:100%;height:auto;object-fit:contain;max-height:15rem" alt="Right and left paths, punch force and horizontal trace positions" src="images/hu-tpb-routes-thumb.webp" width="860" height="720" loading="lazy"></a>
<div class="ds-frac-topic__links" style="flex:1.7 0 min(16rem,100%);display:flex;flex-direction:column">
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="coupling/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">08</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Plasticity and damage coupling</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Constitutive checks followed by a comparison on one common mesh.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="ductile-notches/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">09</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Single-edge notch</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Changing the direction of the prescribed displacement in a ductile panel.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="competing-cracks/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">10</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Interacting notches</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Circular notches, an I-shaped coupon and offset slits test competing paths.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="notched-round-bar/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">11</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">R13 tensile bar</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">The load maximum, the onset criterion and a rapid loss of load capacity.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="two-hole-bending/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">12</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Two-hole bend bar</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Which plastic wake becomes the first connected crack?</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="aluminium/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">13</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Three-hole aluminium plate</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Two finite-strain couplings for a specimen with successive failing ligaments.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="double-notch/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">14</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Three-dimensional double notch</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Twelve sections show how plastic flow and degradation change the damaged zone.</span>
  </a>
</div>
</div>

## Rubber and gels

<div class="ds-frac-topic" style="display:flex;flex-wrap:wrap;gap:.7rem 1rem;align-items:start">
  <a class="ds-frac-topic__media" style="display:block;flex:1 0 10rem;background:white;padding:.38rem;border:1px solid var(--ds-line);margin-top:.22rem" href="rubber/"><img style="display:block;width:100%;height:auto;object-fit:contain;max-height:15rem" alt="Crack advance in reference and deformed coordinates for a 12 mm notch" src="images/dent-motion-thumb.webp" width="860" height="612" loading="lazy"></a>
<div class="ds-frac-topic__links" style="flex:1.7 0 min(16rem,100%);display:flex;flex-direction:column">
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="rubber/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">15</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Tearing and notch size</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">A far-field energy test and five double-edge-notched rubber sheets.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="gel-acceleration/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">16</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Dynamic gel fracture</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">The speed of two accelerating tips in a prestretched neo-Hookean sheet.</span>
  </a>
</div>
</div>

## Dynamic plate fracture

<div class="ds-frac-topic" style="display:flex;flex-wrap:wrap;gap:.7rem 1rem;align-items:start">
  <a class="ds-frac-topic__media" style="display:block;flex:1 0 10rem;background:white;padding:.38rem;border:1px solid var(--ds-line);margin-top:.22rem" href="dynamic-branching/"><img style="display:block;width:100%;height:auto;object-fit:contain;max-height:15rem" alt="Brittle crack branching at three times and comparison with published observables" src="images/b12-branches-thumb.webp" width="860" height="790" loading="lazy"></a>
<div class="ds-frac-topic__links" style="flex:1.7 0 min(16rem,100%);display:flex;flex-direction:column">
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="dynamic-branching/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">17</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Brittle branching</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Phase-field length conventions, branch positions, speed and crack-energy increments.</span>
  </a>
  <a style="display:grid;grid-template-columns:1.2rem 1fr;column-gap:.33rem;padding:.32rem 0 .58rem;border-bottom:1px solid var(--ds-line)" href="plastic-branching/">
    <span class="ds-frac-topic__number" style="font-size:.6rem;padding-top:.19rem;font-variant-numeric:tabular-nums;color:var(--ds-ink-soft)">18</span>
    <span class="ds-frac-topic__title" style="font-weight:600;font-size:.78rem;color:var(--ds-accent);line-height:1.4">Plasticity and branching</span>
    <span class="ds-frac-topic__desc" style="grid-column:2;color:var(--ds-ink-soft);font-size:.68rem;line-height:1.46;margin-top:.16rem">Can plastic flow change a forked crack into a straight or turning crack?</span>
  </a>
</div>
</div>

## Measurements and numerical data

A crack can enter the wrong hole while the peak load changes by less than a tenth of a percent. A damage contour can look stationary while the stress still oscillates. The following conventions keep those measurements separate across the collection.

### Solvers and reference data

The fracture calculations use DiffSolid on NVIDIA GPUs. The studies combine its element operations, constitutive interfaces and GPU solvers with case-specific assembly and time-integration routines. The linear elastic, plastic and hyperelastic cases call different material updates. The dynamic gel uses a structured stencil derived from a quadrilateral. The uniaxial checks include closed-form calculations and quadrature. The independent FEniCSx calculation uses its own CPU assembly and solve.

The case pages give boundary data, units, material parameters, spatial and temporal discretizations, and the quantities sampled. The accompanying CSV files contain numerical observables from these calculations. Input meshes and reference datasets from other projects are linked at their sources. A trace sampled from a printed graph inherits the width of the line, the axis calibration and the resolution of the available image. Extra digits in the tables allow a numerical comparison of runs.

The data archive includes the source page and checksum of each table, a guide to units and a summary of numerical measurements. The summary is recalculated from the exported tables.

### Reactions and global response

Let $U$ be a scalar actuator displacement, $g_D(U)$ the vector of prescribed displacements and $R_D$ the corresponding reactions exerted on the body. The conjugate force is $F=R_D^\top g_D'(U)$. A force assembled per unit thickness must be multiplied by the physical thickness to compare with a total load. If an extensometer measures the opening $C$ at a different pair of points, the plotted horizontal coordinate may be $C$ even though the work increment is $F\,dU$.

### Crack paths

Use material coordinates for the path unless the caption gives a deformed view. The phase-field band, the gap between displaced faces and a photograph of a free surface are distinct measurements. A precrack may be a geometric slit, a prescribed phase profile or a row of weakened nodes. The specimen description identifies which one is used.

For a reference line sampled at $N$ stations, let $I$ index the stations reached by the computed band. If the transverse offsets there are $e_i$, report the coverage and the conditional root mean square (RMS) distance,

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
c=\frac{\lvert I\rvert}{N},\qquad e_{\rm rms}=\left(\frac{1}{\lvert I\rvert}\sum_{i\in I}e_i^2\right)^{1/2}.
$$

</div>


The pair distinguishes a short accurate segment from a complete path. When a specimen has competing holes, an additional connectivity test asks which ligament first carries a continuous high-damage band. One damaged point on a hole boundary does not establish a connection.

### Transient records

Compare histories on a common physical clock. For piecewise linear samples, form the union of both time grids over their shared interval $[t_0,t_1]$. If the differences at the joint knots are $e_i$ and $h_i$ is the interval between knots, exact integration of the squared interpolant gives

<div markdown="1" style="display:block;overflow:auto hidden;max-width:100%;position:relative;padding:.1rem 0">

$$
e_{\rm rms}^2=\frac{\sum_i h_i(e_i^2+e_i e_{i+1}+e_{i+1}^2)}{3(t_1-t_0)}.
$$

</div>


A speed plotted against crack length tests a different relation. The gel study gives the coordinate, speed estimator and comparison range explicitly. Wherever an event time is read from a sequence of stored fields, the first crossing is resolved only to the output interval.

