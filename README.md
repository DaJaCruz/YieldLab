# YieldLab

[![Version](https://img.shields.io/badge/version-0.9-005b87)](https://github.com/DaJaCruz/YieldLab)
[![License](https://img.shields.io/badge/license-MIT-397654)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-005b87)](https://dajacruz.github.io/YieldLab/)

**An interactive educational tool for exploring and comparing yield criteria in metal plasticity.**

YieldLab enables the visualization of yield surfaces, anisotropic
material behaviour, directional mechanical properties and associated
plastic flow under plane-stress conditions.

The application runs entirely in the browser, without installation,
external dependencies or server-side computation.

### [Open YieldLab](https://dajacruz.github.io/YieldLab/)

## Available yield criteria

| Yield criterion | Year | Behaviour |
|---|---:|---|
| von Mises | 1913 | Isotropic quadratic |
| Hill48 | 1948 | Orthotropic quadratic |
| CPB06 | 2006 | Orthotropic with strength differential effects |

### Model capabilities

| Feature | von Mises | Hill48 | CPB06 |
|---|:---:|:---:|:---:|
| Isotropic behaviour | ✓ | ✓ | ✓ |
| Anisotropic behaviour | — | ✓ | ✓ |
| Tension-compression asymmetry | — | — | ✓ |
| Adjustable exponent | — | — | ✓ |
| Associated plastic flow | ✓ | ✓ | ✓ |
| Directional yield stress | ✓ | ✓ | ✓ |
| Directional r-values | ✓ | ✓ | ✓ |
| Material diagnostics | ✓ | ✓ | ✓ |
| Cross-criterion comparison | ✓ | ✓ | ✓ |
| 3D surface comparison | ✓ | ✓ | ✓ |
| Interactive shear sections | ✓ | ✓ | ✓ |

## Features

### Interactive visualization

- Two-dimensional yield locus.
- Interactive three-dimensional yield surface.
- Three-dimensional comparison between yield criteria.
- Semi-transparent active surface and reference wireframe.
- Synchronized three-dimensional rotation.
- Common normalized spatial scale.
- Simultaneous shear stress cross-sections.
- Independent reference surface visibility.
- Adjustable shear stress cross-section.
- Associated plastic flow direction.
- Directional tensile and compressive yield stresses.
- Directional plastic strain ratios (r-values).
- Interactive loading orientation.
- Real-time numerical indicators.

### Material parameters

The parameter controls automatically adapt to the selected yield
criterion.

| Criterion | Active parameters |
|---|---|
| von Mises | σ₀ |
| Hill48 | F, G, H, N, σ₀ |
| CPB06 | Cᵢⱼ, a, k, σ₀ |

All equivalent stresses are normalized with respect to the
uniaxial tensile yield stress in the rolling direction.

Out-of-plane shear coefficients do not affect the current
plane-stress representation.

### Cross-criterion comparison

YieldLab allows different yield criteria and material parameter
sets to be compared directly within the same graphical environment.

1. Select a yield criterion.
2. Define the material parameters.
3. Click **Compare** to store the current material.
4. Select another criterion or modify the material parameters.
5. Compare the yield loci, three-dimensional yield surfaces and directional properties.

| Control | Function |
|---|---|
| Compare | Store the current material as a reference. |
| Clear | Remove the stored reference. |
| Reset material | Restore the default material and clear the reference. |

The reference is displayed in the yield locus, three-dimensional
yield surface and directional plots.

### Three-dimensional surface comparison

YieldLab enables the simultaneous visualization of two yield
surfaces in a common normalized stress space.

The active material is represented by a semi-transparent blue
surface. The reference material is represented by an orange
wireframe, allowing direct inspection of differences in yield
surface geometry.

| Graphical representation | Description |
|---|---|
| Blue semi-transparent surface | Active material |
| Orange wireframe | Reference material |
| Solid blue contour during comparison | Active shear section |
| Dashed orange contour | Reference shear section |

Both surfaces share the same spatial scale, viewing orientation
and normalized shear coordinate.

The three-dimensional representation corresponds to the
plane-stress components σ₁₁, σ₂₂ and σ₁₂.

#### Interactive controls

| Control | Function |
|---|---|
| Click and drag | Rotate both surfaces simultaneously. |
| Double-click | Restore the default viewing orientation. |
| Show reference surface | Toggle the reference wireframe without removing the stored material. |
| Shear stress slider | Adjust the common normalized shear section. |
| Reset shear | Restore the zero-shear section. |

#### Common shear sections

The shear stress slider controls the normalized shear coordinate
σ₁₂/σ₀ for both materials.

When the selected shear section does not intersect the reference
surface, its wireframe remains visible and a notification is
displayed.

This functionality allows the influence of anisotropy, yield
criterion selection and tension-compression asymmetry to be
investigated across different shear stress levels.

#### Comparison capabilities

| Representation | Active material | Reference material |
|---|:---:|:---:|
| Yield locus | ✓ | ✓ |
| 3D yield surface | ✓ | ✓ |
| Shear stress section | ✓ | ✓ |
| Directional tensile yield stress | ✓ | ✓ |
| Directional compressive yield stress | ✓ | ✓ |
| Directional r-values | ✓ | ✓ |

## Material diagnostics

YieldLab provides real-time, criterion-specific diagnostics to
identify potentially problematic combinations of constitutive
parameters.

| Diagnostic | Description |
|---|---|
| Convexity | Evaluates criterion-specific convexity conditions. |
| Reference stress | Verifies the reference stress and normalization. |
| Plane-stress yield surface boundedness | Checks whether the yield surface is bounded under plane-stress conditions. |
| Transformation conditioning | Identifies singular or poorly conditioned transformations. |
| Directional yield stress | Checks for finite and positive directional yield stresses. |
| Plastic flow | Evaluates the plastic flow gradient. |
| r-value continuity | Detects potential singularities and asymptotic behaviour. |
| r-value sign | Identifies negative plastic strain ratios. |

### Diagnostic status

- 🟢 **Pass** — All implemented checks are satisfied.
- 🟠 **Warning** — Potentially problematic material behaviour requires further examination.
- 🔴 **Error** — Invalid or singular material response prevents reliable visualization.

### Diagnostic examples

Educational material presets illustrate different constitutive
behaviours.

| Example | Hill48 | CPB06 |
|---|:---:|:---:|
| Negative r-values | ✓ | ✓ |
| Asymptotic r-values | — | ✓ |
| Singular transformation | ✓ | ✓ |
| Unbounded yield locus | ✓ | ✓ |
| Degenerate shear response | — | ✓ |

Directional properties are sampled between 0° and 90° using an
angular resolution of 0.25° for Hill48 and CPB06 diagnostics.

Negative r-values are reported as warnings because their physical
interpretation depends on the material and loading conditions.

These diagnostics do not establish experimental validity or
guarantee convergence in finite element simulations.

## Numerical consistency

YieldLab includes automatic numerical consistency tests based on
the equivalence of the three yield criteria under isotropic
conditions.

| Criterion | Isotropic configuration |
|---|---|
| von Mises | Default |
| Hill48 | F = G = H = 0.5, N = 1.5 |
| CPB06 | Identity transformation, a = 2, k = 0 |

Under these conditions, all three criteria should produce
coincident yield surfaces, identical normalized directional yield
stresses and unit plastic strain ratios.

The consistency tests run automatically when the application
opens. Results are available in the browser console.

Independent cross-validation against the original UMMDp Fortran
implementation remains pending.

