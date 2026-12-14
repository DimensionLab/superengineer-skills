---
name: solver-choice-checklist
description: Select a defensible solver, formulation and time step before starting a physical simulation or switching methods after a failed run.
---
# Select the method from the engineering decision

## 1. Define the required prediction

1. Name the output, location, load history, operating envelope, tolerable
   error and deadline. A mean pressure loss and a peak pulsation need not
   use the same flow model.
2. Estimate controlling scales. Compare displacement to clearances, flow speed
   to sound speed, and forcing periods to natural periods or diffusion times.
3. Identify the cheapest reference calculation that could answer the question.
   Use it as a check even if local fields require a larger model.

## 2. Identify necessary physics

- [ ] Which fields interact? For resistive heating, estimate the change in
      resistance over the expected temperature rise. At fixed current heating power
      scales as I²R; at fixed voltage it scales as V²/R.
- [ ] Can feedback be neglected within the error budget? If not, solve coupled
      equations together or iterate field exchanges to convergence. Track
      interface energy or force balance, not just each field's residual.
- [ ] Is superposition valid? Check yielding, temperature-dependent properties,
      contact opening, follower loads, large rotations and stability loss.
      Use incremental nonlinear equilibrium when stiffness or constraints change.
- [ ] Is a steady solution meaningful? Compare load duration to response times.
      For a ramp slow relative to relevant vibration periods, test a quasi-static
      approximation. For impact or vortex shedding resolve time history.
      Stationary statistics do not imply a steady instantaneous field.

## 3. Match the discretization

1. For slender members check beam shear assumptions. Use shells where wall
   bending matters but through-thickness normal stress is secondary. Use
   solids for local 3D load transfer; check resolution through thickness.
2. For nearly incompressible solids check volumetric locking. Consider a stable
   mixed formulation. For reduced integration monitor spurious zero-energy
   modes and sensitivity to stabilization. Compare bending compliance by hand.
3. For flow compute Re = ρUL/μ with the appropriate length and velocity.
   Check transition evidence for that geometry, roughness and disturbance level.
   Do not transfer a pipe threshold to an external boundary layer.
4. For turbulent means consider a Reynolds-averaged closure tested for the
   separation, curvature or buoyancy present. Check its wall treatment:
   wall-resolved approaches often target first-cell y⁺ near 1; conventional
   log-law functions need the log region, often y⁺ above 30. Verify the actual
   distribution and formulation limits. For resolved eddies budget 3D spatial
   and temporal resolution, inlet turbulence and statistical sampling.

## 4. Check stability and accuracy separately

- For 1D explicit advection check the CFL limit on Courant number C = |u|Δt/Δx.
  For first-order upwind with forward Euler require C ≤ 1.
  At 20 m/s and 1 mm spacing this gives Δt ≤ 50 μs for that scheme alone.
- For compressible waves include sound speed in the signal speed. For multiple
  dimensions use the actual multidimensional stability criterion. Check
  diffusion too: 1D forward Euler with centred diffusion needs αΔt/Δx² ≤ 1/2.
- For undamped linear structural central differences use Δt below 2/ω_max,
  where ω_max is the largest discrete angular frequency. Small stiff elements
  can dominate. Recheck limits with damping, contact or changing geometry.
- Implicit integration can relax stability limits but can damp peaks or shift
  phase. Start with e.g. 20 steps per shortest relevant period and halve Δt
  until the output change meets its allocation. Check nonlinear convergence.

## 5. Confirm feasibility and evidence

1. Estimate degrees of freedom, nonzeros, time steps, iterations and storage.
   For 10⁷ nonzeros, 8-byte values and 4-byte column indices alone use 120 MB.
   Add row pointers, vectors, preconditioner or factor fill, and output.
2. Measure memory and runtime on a representative small case. Check available
   RAM, accelerator support, communication overhead and licence limits on
   features, parallel workers and intended use before committing resources.
3. Require verification on a known case and validation evidence for the same
   regime and output. Record gaps and retain an alternative for sensitive cases.

## Decision table

| Condition | Candidate | Deciding check |
| --- | --- | --- |
| Small elastic response, fixed constraints | Linear static | Deflection and stress within assumptions |
| Slowly evolving contact | Incremental implicit | Step sensitivity and equilibrium |
| Short impact | Explicit dynamics | Stable step cost and energy balance |
| Stiff thermal transient | Implicit diffusion | Peak and timing under step halving |
| Turbulent mean flow | Reynolds-averaged model | Wall resolution and regime evidence |
