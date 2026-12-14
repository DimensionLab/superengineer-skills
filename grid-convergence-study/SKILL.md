---
name: grid-convergence-study
description: Estimate spatial or temporal discretization uncertainty with Richardson extrapolation and Roache’s Grid Convergence Index when checking simulation accuracy.
---
# Measure convergence of the quantity that matters

## 1. Design the study

1. Define a scalar φ, extraction location or integral, time or averaging window,
   units and allowable numerical error. Repeat for each decision quantity.
   Replace singular point stresses with a physically justified measure.
2. Use three systematically refined levels. Number them fine (1), medium (2),
   coarse (3). Aim for equal ratios r = h₂/h₁ = h₃/h₂ ≥ 1.3.
   In 3D, doubling resolution in all directions costs about eight times as many cells.
3. For comparable grids on a fixed domain use h = (V/N)^(1/d), where V is
   area or volume, d is spatial dimension and N is cell count. Document local
   spacings too. A global count can hide unchanged gaps or wall layers.
4. Preserve geometry, material laws, load, discretization scheme and boundary
   treatment. Refine important directions systematically. Check that refinement
   does not switch the wall model or the physical solution branch.
5. For a spatial study hold time step fixed and sufficiently small. For a
   temporal study use h = Δt on a fixed well-resolved grid, compare at the
   same physical times and keep all levels stable. Check interactions with
   an extra run refining both if space and time errors may cancel.
6. Tighten iterative tolerances and extend sampling until changes in φ are
   small against **both** adjacent differences. A useful target is below
   one tenth of the smaller difference. Keep unrounded values.

## 2. Diagnose the sequence before extrapolating

Define e₂₁ = φ₂ − φ₁, e₃₂ = φ₃ − φ₂ and R = e₂₁/e₃₂.
For equal refinement ratios and a leading error C hᵖ:

- 0 < R < 1: monotone, shrinking differences. Estimate p = ln(1/R)/ln(r).
- R < 0: alternating differences. Even if shrinking, do not use the monotone
  formula. Check changing peak locations, phase, mesh alignment and noise.
- R ≥ 1: stagnating or diverging. Check stability, unresolved features,
  boundary layers, nonlinear convergence and consistency of the three runs.
- Zero or noise-sized difference: order is unresolved, not proof of zero error.

For unequal ratios solve e₃₂/e₂₁ = (h₃ᵖ − h₂ᵖ)/(h₂ᵖ − h₁ᵖ) for a positive p
on a monotone sequence. Use each pair's own ratio below. If no credible order
exists, refine further and report the observed range, not a GCI or error bound.

## 3. Estimate discretization uncertainty

1. Compare observed order with the formal order and expected regularity.
   Unexpectedly high p can indicate cancellation. Add a finer level and check
   order stability if doubtful. Three points alone can fit a misleading power law.
2. Richardson estimate: φ_ext = φ₁ + (φ₁ − φ₂)/(r₂₁ᵖ − 1), r₂₁ = h₂/h₁.
3. Use safety factor Fs = 1.25 for a credible three-grid estimate.
   With only two grids use Fs = 3.0 and an independently justified assumed p;
   label this preliminary. Two grids cannot establish order or convergence trend.
4. Absolute fine-grid estimate U₂₁ = Fs |e₂₁|/(r₂₁ᵖ − 1).
   Relative GCI₂₁ = 100 U₂₁/|φ₁| in percent. Near zero report absolute units.
   Compute U₃₂ and GCI₃₂ analogously, normalizing the latter by |φ₂|.
5. For equal ratios and similar nonzero values, GCI₃₂/(rᵖ GCI₂₁) should be
   near unity. This is a consistency check, not independent evidence when p
   comes from the same three values. Seek confirmation on another triplet.

## Worked example: pressure drop

| Level | h (mm) | φ (Pa) |
| --- | ---: | ---: |
| Fine | 1 | 101 |
| Medium | 2 | 104 |
| Coarse | 4 | 116 |

- r = 2, e₂₁ = 3 Pa, e₃₂ = 12 Pa, R = 0.25, p = ln(4)/ln(2) = 2.
- φ_ext = 101 Pa − 3 Pa/(4 − 1) = 100 Pa.
- U₂₁ = 1.25 × 3 Pa/3 = 1.25 Pa; GCI₂₁ ≈ 1.238%.
- U₃₂ = 5 Pa; GCI₃₂ ≈ 4.808%; consistency ratio ≈ 0.971.

## Report

- [ ] Give the grid series, differences, observed or assumed order and Fs.
- [ ] Report the computed result (101 Pa) with estimated spatial numerical
      uncertainty (1.25 Pa), not a confidence interval on the extrapolation.
- [ ] Compare against the assigned tolerance. List time, iteration, sampling
      and model uncertainties separately; this GCI does not cover them.
