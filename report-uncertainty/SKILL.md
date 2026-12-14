---
name: report-uncertainty
description: Quantify and report uncertainty by source when comparing predictions with tests, assessing a design margin or communicating engineering results.
---
# Give every result an uncertainty statement

## 1. Define what the number means

1. Specify the quantity, units, reference state, location, time window and
   operating range. Distinguish an individual prediction from a mean estimate.
2. Record the decision threshold and whether the concern is an upper or lower
   limit. Set the uncertainty budget before inspecting the result.
3. State assumptions and the conditions under which they hold. Flag material
   extrapolations, changes of flow regime and untested load combinations.

## 2. Build a source ledger

For each contribution record evidence, estimate, units, sign if known,
interpretation (standard uncertainty, bound or scenario), and shared causes.

- **Inputs:** include geometry tolerances, material scatter, calibration,
  loads and boundary data. Separate variability between specimens from
  uncertainty about their population mean. Account for common calibration.
- **Model form:** identify omitted physics, constitutive assumptions and
  closure choices. Use independent tests in the relevant range to assess
  discrepancy. The spread between two models is sensitivity evidence, not
  automatically a probability distribution or an upper bound.
- **Numerical:** estimate mesh and time-step effects with refinement studies.
  Convert relative Grid Convergence Index (GCI) in percent to an absolute
  estimate by multiplying its fraction by the magnitude of the fine result.
  Report iteration and finite sampling effects too. GCI is not a standard
  deviation and has no automatic 95% coverage interpretation.
- **Code and round-off:** verify with known solutions. Compare precision,
  scaling and summation order when differences are small. Investigate defects
  and correct them before release; a suspected bug is not random scatter.

Correct known biases where justified and retain uncertainty in the correction.
Never enter zero for an unknown contribution. Label a partial budget as such.

## 3. Propagate comparable contributions

1. Express inputs as standard uncertainties uᵢ where justified. For a uniform
   distribution over ±a about its midpoint use u = a/√3. A tolerance alone
   does not establish uniformity. For an expanded uncertainty U with known
   coverage factor k use u = U/k under the stated convention.
2. For y = f(x), estimate sensitivities cᵢ = ∂f/∂xᵢ analytically or by centred
   perturbations. Halve the perturbation to check linearity and watch for
   numerical noise. Each cᵢuᵢ must have the units of y.
3. For independent standard contributions use root sum of squares:
   u_c = √[Σ(cᵢuᵢ)²]. With correlations add 2 cᵢcⱼ cov(xᵢ,xⱼ) for each
   distinct pair (i, j), once per pair, to the
   **variance** before taking the square root. Avoid counting the same source twice.
4. Near thresholds, contact switches or strongly nonlinear responses, propagate
   joint samples with justified distributions and dependencies. Check quantile
   stability and failed runs. Report asymmetric intervals when appropriate.
5. Keep non-probabilistic estimates separate unless a conversion is justified.
   For simultaneous hard additive bounds, a conservative bound is the sum
   of absolute bounds. Do not silently treat an estimated GCI as a hard bound.

## 4. Separate verification from validation

- [ ] Verification: check implementation against exact solutions and estimate
      solution errors for the actual calculation. This addresses mathematics.
- [ ] Validation: compare simulation S with independent measured data D for
      a specified quantity at matched conditions. Record E = S − D.
- [ ] Following ASME V&V 20 concepts, assess comparison uncertainty from
      experimental, numerical and input sources on a consistent basis, including
      covariance where necessary. Do not include the unknown model discrepancy
      being assessed in this comparison budget.
- [ ] A discrepancy large relative to comparison uncertainty warrants investigation.
      A small discrepancy does not prove model correctness outside the test range.
      Keep calibration data distinct from validation evidence.

## 5. Round and communicate

For a predicted temperature rise of 42.37 K, suppose independent input effects
contribute standard uncertainties of 0.60 K and 0.80 K. Their combined standard
uncertainty is √(0.60² + 0.80²) K = 1.0 K. Report **42.4 K ± 1.0 K**
(input only, k = 1), with a separate mesh estimate of 0.3 K if obtained.
If model discrepancy remains unknown, state that total uncertainty is unquantified.

- Round uncertainty to one or two significant figures and the result to the
  same decimal place. Preserve extra digits until the final decision.
- Give coverage factor and assumptions for expanded uncertainty U = k u_c.
  Only claim approximate 95% coverage for k = 2 with suitable distribution
  and effective degrees of freedom. State the basis for any one-sided interval.
- If the relevant interval overlaps a limit, report the unresolved margin
  and dominant sources. Apply the governing decision rule, not rounding.
