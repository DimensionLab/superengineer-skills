---
name: verify-against-analytic-solutions
description: Check a numerical implementation against exact or manufactured solutions before trusting a model, changing formulations or diagnosing unexpected results.
---
# Verify the equations are solved correctly

## 1. Select the comparison before running

1. Identify what could go wrong in the intended calculation. Match the
   governing terms, element or flux formulation, boundary condition types,
   material law and time integration as closely as possible.
2. Simplify the geometry until a reference is available. List every disabled
   effect. A conduction test does not check the convection term, and a linear
   cantilever does not verify contact or finite rotations.
3. Derive the reference independently. Record coordinates, sign convention,
   units and whether each quantity is a point value, average or integral.
4. Set tolerances from the numerical error budget in advance. For example,
   require tip displacement error ≤ 0.5% and force imbalance ≤ 0.1% of the
   applied load for a linear beam test. These are example gates, not standards.

## 2. Choose a closed-form case

### Structural bending

- Use a straight, prismatic Euler–Bernoulli beam, constant flexural rigidity EI,
  small deflection, fixed root and transverse tip force P. Omit self-weight.
- Tip deflection magnitude is PL³/(3EI). Root reaction magnitude is P and
  root moment magnitude is PL. Check the resisting directions separately.
- With L = 1 m, P = 100 N, E = 200 GPa and I = 2 × 10⁻⁶ m⁴,
  EI = 400 000 N·m² and tip deflection is 0.08333 mm to four significant figures.
- A shear-flexible beam or solid may differ even on a fine mesh. Quantify
  shear and end effects before attributing that difference to numerical error.
  Do not compare singular local stresses at the point of load application.

### Viscous flow

- For steady, fully developed laminar flow of an incompressible Newtonian
  fluid through a straight circular pipe, impose no slip at radius R.
- With constant dynamic viscosity μ and axial pressure drop Δp over length L,
  neglect axial body force. Then u(r) = Δp(R² − r²)/(4μL) and volume flow
  Q = πR⁴Δp/(8μL). Centreline speed must be twice the cross-section mean.
- Use a periodic fully developed section with equivalent driving gradient,
  or impose the exact inlet profile and compatible outlet conditions.
  Do not include an entrance loss in Δp. Check Reynolds number for consistency.

### Slab conduction

- For steady 1D conduction with constant conductivity k, no generation,
  insulated sides and face temperatures T₀ and T_L, expect
  T(x) = T₀ + (T_L − T₀)x/L and q_x = k(T₀ − T_L)/L in W/m².
- Compare face heat rates with opposing outward normals. A linear field
  may be reproduced exactly on one element; use curvature to test order.

## 3. Manufacture a solution when exact cases miss important terms

1. Choose a smooth field satisfying essential constraints such as continuity.
   Vary it along each active axis and in time for transient tests.
2. Substitute it into the continuous equations. Supply the resulting source,
   initial state and consistent boundary data, including outward flux signs.
3. Example: for −k T″ = s on [0,L], constant k, prescribe
   T = T₀ + A sin(πx/L). Use s = kA(π/L)² sin(πx/L) in W/m³,
   where A is a temperature difference. Both end temperatures equal T₀.
4. Derive sources independently of the discrete operator. Check that terms
   under test do not vanish. Vary the field or boundary data if they do.

## 4. Measure and decide

- [ ] Compare scalar errors as |computed − exact|/|exact| away from zero.
      Near zero use a predefined absolute tolerance with units.
- [ ] Check the field as well as an integral. For example, compute the square
      root of the volume average of squared error with adequate quadrature.
- [ ] On at least three refined levels check error reduction. For spacing
      ratio r, expect error ratio about rᵖ for order p in the chosen norm
      in the asymptotic range. Isolate time, iteration and round-off errors.
- [ ] If a gate fails, check signs, units, boundary enforcement and reference
      assumptions before changing tolerances. Record failures and retest.
- [ ] State what passed and what remains untested. Verification against exact
      mathematics does not validate the physics against measurements.
