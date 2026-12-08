# Calculator-Testing Sample — How Online Manning's Calculators Were Verified by Hand

**Prakash Saud** · B.Arch. student (3rd semester), Far Western University, School of Engineering · 7 December 2026

This document records how online engineering calculators were tested: run each tool with chosen inputs, check every output by hand from Manning's equation, and report what matches and what does not. The findings in Test 2 motivated building the calculator in this repository.

## Method — hand calculation from Manning's equation (SI units)

```
V = (1/n) × R^(2/3) × S^(1/2),    Q = V × A,    R = A / P
```

Each result below was worked by hand first, then compared with the value the tool gives for the same inputs. Tests 1 and 2 use the worked examples published on the tools' own pages, so the comparison is against each tool's own published answer. Inputs are example values chosen for the test, not project data.

## Test 1 — WPcalc Manning Equation Calculator: PASS

Tool: https://wpcalc.com/en/engineering/manning-open-channel-flow/
Rectangular concrete channel: bottom width b = 1 m, water depth y = 0.5 m, bed slope S = 0.005, Manning n = 0.013.

| Quantity | Hand calculation | Tool result |
|---|---|---|
| Cross-sectional area, A | 0.500 m² | 0.500 m² |
| Wetted perimeter, P | 2.000 m | — |
| Hydraulic radius, R | 0.250 m | 0.250 m |
| Velocity, V | 2.159 m/s | 2.159 m/s (7.082 ft/s) |
| Discharge, Q | 1.079 m³/s | 1.079 m³/s (38.115 ft³/s) |

**Verdict: PASS** — every output matches the hand calculation to the displayed precision.
**Usability note:** some headings on the English page are still in Russian, and no result shows until Calculate is pressed.

## Test 2 — FIRGELLI Open Channel Flow Calculator: FLAG

Tool: https://firgelliauto.com/blogs/engineering-calculators/open-channel-flow-calculator
Trapezoidal concrete channel: b = 3 m, side slope z = 2, y = 1 m, S = 0.001, n = 0.013.

| Quantity | Hand calculation | Tool's published example |
|---|---|---|
| Cross-sectional area, A | 5.000 m² | 5 m² |
| Wetted perimeter, P | 7.472 m | 7.47 m |
| Hydraulic radius, R | 0.669 m | — |
| Discharge, Q | 9.305 m³/s | ≈ 9.1 m³/s |

Further hand results: top width T = 7.000 m, V = 1.861 m/s, Froude number Fr = 0.703, specific energy E = 1.177 m — subcritical flow.

**Verdict: FLAG** — the example text is about 2.2% below the value its own stated formula gives (9.31 m³/s). The area and perimeter in the example are correct, and the tool's calculator uses the correct formula, so the error sits in the example text, not in the calculation.
**Usability note:** the page carries two tools with different default inputs (main calculator and interactive visualizer), which is confusing — the visualizer's displayed 14.6 m³/s belongs to its own defaults, not to these inputs.

## Test 3 — WPcalc, trapezoidal irrigation channel: PASS

Example inputs, the kind of canal check done in irrigation work: lined-earth channel, b = 2.5 m, z = 1.5, y = 1.2 m, S = 0.0015, n = 0.030. The tool returned the same values as the hand calculation.

| Quantity | Hand calculation | Tool result |
|---|---|---|
| Cross-sectional area, A | 5.160 m² | 5.160 m² |
| Wetted perimeter, P | 6.827 m | 6.827 m |
| Hydraulic radius, R | 0.756 m | 0.756 m |
| Velocity, V | 1.071 m/s | 1.071 m/s |
| Discharge, Q | 5.528 m³/s | 5.528 m³/s |

**Verdict: PASS.**

## Findings reported to the tool owners

1. FIRGELLI: the worked example's discharge should read ≈ 9.3 m³/s, not ≈ 9.1 m³/s.
2. WPcalc: translate the remaining Russian headings on the English page.
3. FIRGELLI: label clearly which default inputs belong to the main calculator and which belong to the visualizer.

*Prepared 7 December 2026 as a work sample for the Tools Reviewer application. All numbers above are from the hand calculations shown; nothing here is project data.*
