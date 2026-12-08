# Manning's Open-Channel Flow Calculator

A web tool for calculating open-channel flow with Manning's equation — built by **Prakash Saud**, B.Arch. student (3rd semester), Far Western University, School of Engineering, Mahendranagar, Nepal.

**Live tool:** open `index.html` in any browser — no server or build step needed.

## What it does

- Four channel shapes: **rectangular, trapezoidal, triangular, circular**
- Inputs with sliders and numeric fields: bottom width, side slope, depth, diameter, bed slope, Manning's n (with material presets and a reference table)
- Two solve modes:
  - **Depth → Discharge** — compute Q from a known flow depth
  - **Discharge → Depth** — solve for the normal depth for a target discharge (iterative)
- SI and US unit systems
- Live, to-scale channel cross-section drawing and a discharge–depth rating curve
- Full results: discharge Q, velocity V, cross-sectional area A, wetted perimeter P, hydraulic radius R, top width, hydraulic depth, Froude number (with subcritical / supercritical regime), critical depth and specific energy
- Step-by-step worked calculation so every number can be checked by hand

## The equation

```
V = (1/n) × R^(2/3) × S^(1/2)
Q = V × A
R = A / P
```

## Verification

This tool grew out of a calculator-testing project in which online Manning's calculators were checked test-by-test against hand calculations. The three original test cases are built into the page as one-tap presets:

| Test | Case | Hand calculation | This tool |
|------|------|------------------|-----------|
| 1 | Rectangular concrete channel (b = 1 m, y = 0.5 m, S = 0.005, n = 0.013) | Q = 1.079 m³/s | matches |
| 2 | Trapezoidal concrete channel (b = 3 m, z = 2, y = 1 m, S = 0.001, n = 0.013) | Q = 9.305 m³/s | ≈ 9.31 m³/s |
| 3 | Trapezoidal irrigation channel (b = 2.5 m, z = 1.5, y = 1.2 m, S = 0.0015, n = 0.030) | Q = 5.528 m³/s | 5.528 m³/s |

Test 2 is the interesting one: the published worked example on the FIRGELLI calculator page reports ≈ 9.1 m³/s for these inputs, about **2.2% below** the value its own formula gives. The error is in that page's example text, not in its calculator. Full details: [calculator-testing-sample.md](calculator-testing-sample.md).

## Project structure

- `index.html` — the complete tool (HTML, CSS and JavaScript in one file)
- `calculator-testing-sample.md` — the original hand-verification study behind the tool

## Author

Prakash Saud — architecture undergraduate with a technical civil engineering background; on-the-job training at Mahakali Irrigation Project Stage-III and Mahakali River Training Project.

- Portfolio: https://prakash-saud-portfolio.vercel.app/
- LinkedIn: https://linkedin.com/in/prakash-saud-93a282420
