# YieldLab

An interactive educational tool for visualizing yield criteria and exploring the influence of constitutive parameters on the plastic behaviour of materials.

YieldLab provides an interactive environment for investigating the relationship between constitutive parameters, yield surface geometry and directional material properties.

The application runs directly in a web browser without installation or external dependencies.

## Available yield criteria

| Yield criterion | Authors | Year |
|---|---|---|
| CPB06 | Cazacu, Plunkett and Barlat | 2006 |

## Features

- Interactive adjustment of constitutive parameters
- Two-dimensional yield loci
- Interactive three-dimensional yield surfaces
- Constant shear stress sections
- Associated plastic flow visualization
- Directional yield stresses in tension and compression
- Directional Lankford coefficients (r-values)
- Material comparison
- CSV dataset import
- PNG and CSV export
- Offline operation

## Getting started

Clone the repository or download its contents.

```bash
git clone https://github.com/DaJaCruz/YieldLab.git
```

Open `index.html` in a modern web browser.

All numerical calculations are performed locally using JavaScript.

## CPB06 yield criterion

The Cazacu–Plunkett–Barlat criterion describes orthotropic yielding and tension–compression asymmetry through a linear transformation of the deviatoric stress tensor.

$$
\boldsymbol{\Sigma}=\mathbb{C}:\mathbf{s}
$$

The equivalent stress is defined as

$$
\bar{\sigma}=B\left[
\sum_{i=1}^{3}
\left(|\Sigma_i|-k\Sigma_i\right)^a
\right]^{1/a}
$$

| Parameter | Description |
|---|---|
| $a$ | Yield criterion exponent |
| $k$ | Strength differential parameter |
| $\mathbb{C}$ | Linear transformation tensor |
| $B$ | Normalization coefficient |
| $\sigma_0$ | Reference yield stress |

The current implementation considers plane-stress conditions.

## Example dataset

An illustrative dataset containing eight materials is available in [YieldLab_example.csv](examples/YieldLab_example.csv).

| Material | a | k | Description |
|---|---:|---:|---|
| 1 | 2 | 0.00 | von Mises reference |
| 2 | 4 | 0.00 | Isotropic |
| 3 | 6 | 0.00 | Isotropic |
| 4 | 8 | 0.00 | Isotropic |
| 5 | 6 | 0.25 | Positive strength differential parameter |
| 6 | 6 | -0.25 | Negative strength differential parameter |
| 7 | 6 | 0.00 | Orthotropic |
| 8 | 6 | 0.12 | Orthotropic with strength differential |

All example materials use a reference yield stress of 400 MPa.

## Numerical implementation

The CPB06 equivalent stress is evaluated directly in JavaScript.
Numerical differentiation is used to calculate the plastic flow gradient and Lankford coefficients.

Direct numerical verification against the original [UMMDp](https://github.com/migueljgoliveira/unified-material-model-driver-for-plasticity) Fortran implementation is pending.

## Reference

Cazacu, O., Plunkett, B., & Barlat, F. (2006). Orthotropic yield criterion for hexagonal close packed metals. *International Journal of Plasticity, 22*(7), 1171–1194.

## Material diagnostics

YieldLab provides real-time material diagnostics to help users
identify potentially problematic combinations of constitutive
parameters.

The diagnostics are automatically updated whenever material
parameters are modified or a material is loaded from a dataset.

| Diagnostic | Description |
|---|---|
| Convexity | Checks the analytical convexity conditions of CPB06. |
| Reference stress | Verifies the equivalent stress normalization. |
| Plane-stress yield surface boundedness | Checks whether the yield surface is bounded under plane-stress conditions. |
| Transformation conditioning | Identifies singular or poorly conditioned transformations. |
| Directional yield stress | Checks for finite and positive tensile and compressive yield stresses. |
| Plastic flow | Evaluates the plastic flow gradient. |
| r-value continuity | Detects potential singularities and asymptotic behaviour. |
| r-value sign | Identifies negative plastic strain ratios. |

### Diagnostic status

- 🟢 **Pass** — All implemented checks are satisfied.
- 🟠 **Warning** — Potentially problematic material behaviour requires further examination.
- 🔴 **Error** — Invalid or singular material response prevents reliable visualization.

### Diagnostic examples

Four educational material presets are available to illustrate
potentially problematic constitutive behaviour.

| Preset | Behaviour |
|---|---|
| Negative r-values | Negative plastic strain ratios at intermediate loading orientations. |
| Asymptotic r-values | Singular plastic strain ratios associated with a vanishing thickness strain rate. |
| Unbounded yield locus | Loss of yield surface boundedness under transverse loading. |
| Degenerate shear response | Loss of shear resistance due to a zero in-plane shear coefficient. |

### Numerical considerations

Directional properties are evaluated between 0° and 90°
using an angular resolution of 0.25°. Sign changes in the
thickness plastic strain rate are refined numerically.

The analytical convexity conditions for CPB06 are evaluated
independently of yield surface boundedness.

Negative r-values are reported as warnings because their
physical interpretation depends on the material and loading
conditions.

These diagnostics are intended for educational purposes and
preliminary material assessment. They do not establish
experimental validity or guarantee convergence in finite
element simulations.

## Author

**Daniel J. Cruz**

University of Aveiro, Portugal

[djcruz@ua.pt](mailto:djcruz@ua.pt)
