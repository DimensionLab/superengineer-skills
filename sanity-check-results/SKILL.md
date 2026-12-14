---
name: sanity-check-results
description: Estimate expected magnitudes and check balances, symmetry and limiting cases before accepting a simulation or investigating a surprising engineering result.
---
# Try to disprove the result

## 1. Predict the answer before the run

1. Sketch a free body or control volume. Mark loads, reactions, heat and mass
   crossing the boundary, storage and positive directions. Check whether the
   model represents a full device, a sector or a unit depth.
2. Predict sign, location of extrema, characteristic scale and response to
   doubling a key input. Save these predictions before looking at contours.
3. Choose an independent hand estimate with stated omissions. Examples:
   - Uniform axial bar: stress F/A and elastic extension FL/(EA).
   - Incompressible flow: mean speed Q/A and dynamic pressure ρ(Q/A)²/2.
     Dynamic pressure is a scale, not necessarily the pressure loss.
   - Insulated lumped mass: temperature rise Pt/(mc) for constant heating
     power P and heat capacity mc with no phase change.
   - DC resistor: electrical power VI = I²R. Compare against dissipated heat
     rate in steady operation with no other energy output.
4. Set tolerances based on the decision margin and approximation quality.
   A factor-of-ten discrepancy merits immediate investigation, but even a
   2% error can reverse a decision with a 1% margin.

## 2. Reconstruct balances after the run

Use independent integrals of the reported fields or boundary totals.
Check the whole domain and selected subdomains. Internal transfers should
cancel in the global sum; do not count both sides as external sources.

- [ ] **Mass:** for a fixed volume, dM/dt = Σṁ_in − Σṁ_out + ṁ_source.
      Integrate density times normal velocity; account for backflow. In
      transient runs compare integrated net inflow with inventory change.
- [ ] **Energy:** for a fixed open system, change in stored total energy equals
      net heat in minus non-flow work out plus net incoming transported energy
      over the interval. Integrate rates in time. For ordinary port flows include
      enthalpy, kinetic and potential energy. Do not count pressure flow work
      again. Include volumetric sources once and check how losses are represented.
- [ ] **Mechanics:** sum applied loads, body forces and support reactions.
      In statics require zero resultant force **and** moment about a common
      point. Include reaction couples and remote offsets. In dynamics compare
      with rates of linear and angular momentum about a fixed inertial origin
      for a material system, rather than expecting zero.
- [ ] **Electrical:** sum signed branch currents at each ideal circuit node,
      including capacitor currents. Compare supplied and absorbed power,
      including energy storage rates when applicable.

Normalize the absolute imbalance by a meaningful throughput or load scale,
not the near-zero signed sum. Also report the dimensional residual.
For example, with steady inflow 2.000 kg/s and outflow 1.994 kg/s and no
sources, the imbalance is 0.006 kg/s or 0.30% of inflow. This fails a
preselected 0.10% mass-balance gate even if iterative residuals look small.

## 3. Perturb and compare

1. Compare the computed value with the hand estimate in matching units and
   at the same location or averaging basis. Explain the ratio quantitatively.
   Test the simplified model first if the difference cannot be bounded.
2. Check symmetry of geometry, properties, loading and constraints. Reflect
   vector components correctly. If instability or asymmetric flow is possible,
   test a full domain with a small perturbation before enforcing symmetry.
3. Test limiting cases. As the heat transfer coefficient tends to zero at
   finite temperature difference, expect convective heat flux to vanish.
   Double load in a linear unstressed structure and
   expect twice the displacement. Halve the thickness of a uniform slab at
   fixed face temperatures and expect twice the steady 1D conductive flux
   for constant conductivity and no internal sources.
4. Repeat with finer resolution and tighter tolerances. Compare physical
   outputs, not colour scales or residual histories alone.

## 4. Stop signs and next checks

- Peak stress grows at a sharp corner or point constraint under refinement:
  investigate a singularity. Check real radii and load footprints, and compare
  a physically defined stress away from the singular point.
- Huge translation with negligible strain: look for rigid-body modes,
  disconnected parts, open contacts or a missing support.
- Uniform pressure offset or temperature drift: check the pressure reference,
  missing boundary conditions and whether a steady energy balance is possible.
- Unexpected stiffness or tiny reactions: inspect extra restraints, locking,
  load directions, contact paths and unintended symmetry factors.
- Plausible integrated result but nonphysical local values: check mesh quality,
  oscillations, interpolation and material range. A balance can close on a
  wrong model. Withhold acceptance until unexplained discrepancies are resolved.
