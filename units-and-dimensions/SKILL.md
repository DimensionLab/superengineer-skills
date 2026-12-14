---
name: units-and-dimensions
description: Track units and check dimensional homogeneity when converting data, setting up a physical model or reporting engineering calculations.
---
# Carry units from input to result

## 1. Establish a unit contract

1. List each quantity, symbol, physical meaning, source unit and working unit.
   Include geometry, material tables, constants, loads and initial conditions.
2. Choose a coherent working system. With metres, kilograms and seconds,
   force is in N, pressure in Pa and energy in J. Add K and A as needed.
3. For a unitless input interface, derive the required units from the base set.
   With N, mm and s, mass is in N·s²/mm = 1000 kg, not kg.
   Steel at 7850 kg/m³ then has density 7.85 × 10⁻⁹ tonne/mm³.
4. Check a known dimension after import. A length error of a factor of ten
   changes area by a factor of 100 and second moment of area by 10⁴.
5. Resolve missing units before computing. If two interpretations are plausible,
   show both outcomes as conditional; never pick the plausible-looking result.

## 2. Carry the conversion factors

- Write factors as ratios equal to unity. Convert area and volume by raising
  the entire length conversion to the appropriate power.
- Distinguish pound-force (1 lbf ≈ 4.44822 N) from mass (1 lbm = 0.45359237 kg).
  For mass in lbm and acceleration in ft/s², use F = ma/g_c with
  g_c ≈ 32.174 lbm·ft/(lbf·s²), or convert to SI first. Local gravity is not g_c.
- Identify the pressure reference. Absolute pressure equals gauge pressure
  plus the reference pressure. At 101 kPa ambient, 200 kPa gauge is 301 kPa
  absolute. Use absolute pressure in the ideal gas law and pressure differences
  across walls for net loading. Do not add ambient twice.
- Use absolute temperature for gas laws and fourth-power radiation terms.
  A state of 20 °C is 293.15 K; a rise of 20 °C is 20 K, not 293.15 K.
- Separate energy from power. A constant 2 kW over 3 h delivers 6 kWh
  = 21.6 MJ. Integrate time-varying power rather than using peak power.
- Distinguish frequency in Hz from angular frequency in rad/s. Convert
  50 Hz to 2π × 50 rad/s before using an angular-frequency formula.

## 3. Check every equation

1. Expand derived units before substituting numbers. For example,
   Pa = N/m² = kg/(m·s²). Require equal dimensions on both sides.
2. Check each term in a sum separately. Include units of fitted coefficients;
   a correlation expecting a numerical diameter in mm may fail with m.
3. Require dimensionless arguments for logarithms and exponentials.
   For exp(−t/τ), convert both times to the same unit. Check angle conventions.
4. Track integration measures. Surface flux in W/m² integrated over area
   gives W. A plane model may instead return W/m of out-of-plane depth.
5. Check meaning as well as dimensions. Torque in N·m is not work in J;
   RMS current is not peak current even though both are in A.

## Worked check: uniform pressure on a strip

- Pressure difference: 0.20 MPa = 0.20 N/mm².
- Loaded width: 50 mm. Line load: (0.20 N/mm²)(50 mm) = 10 N/mm.
- Loaded length: 300 mm. Resultant: (10 N/mm)(300 mm) = 3000 N.
- Independent check: (200 000 Pa)(0.050 m)(0.300 m) = 3000 N.
- Apply pressure to the face **or** the equivalent line load to the beam.
  Do not multiply by width again if the reported reaction already includes it.

## Release checklist

- [ ] Every reported value, interval endpoint and uncertainty carries a unit,
      directly or in a column heading. Label dimensionless results with 1 or %.
- [ ] Plots identify axes, reference states, signs and normalization bases.
- [ ] All conversions are reversible within rounding; round only at output.
- [ ] A second calculation in another coherent system gives the same result.
