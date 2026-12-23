# YieldLab

![Version](https://img.shields.io/badge/version-1.0-005b87)
[![License](https://img.shields.io/badge/license-MIT-397654)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-005b87)](https://dajacruz.github.io/YieldLab/)

**An interactive educational tool for exploring and comparing yield criteria in metal plasticity.**

YieldLab enables the visualization and investigation of yield
surfaces, anisotropic material behaviour, directional mechanical
properties and associated plastic flow under plane-stress
conditions.

The application runs entirely in the browser, without installation,
external dependencies or server-side computation.

### [Launch YieldLab](https://dajacruz.github.io/YieldLab/)

Explore isotropic and kinematic hardening, yield surface
evolution and cyclic plasticity with
[HardeningLab](https://dajacruz.github.io/HardeningLab/).

## Available yield criteria

| Yield criterion | Year | Behaviour |
|---|---:|---|
| von Mises | 1913 | Isotropic quadratic |
| Hill48 | 1948 | Orthotropic quadratic |
| CPB06 | 2006 | Orthotropic with strength differential effects |
| Yld2000-2d | 2003 | Orthotropic non-quadratic |
| Yld2004-18p | 2005 | Orthotropic non-quadratic |

## Model capabilities

| Feature | von Mises | Hill48 | CPB06 | Yld2000-2d | Yld2004-18p |
|---|:---:|:---:|:---:|:---:|:---:|
| Isotropic behaviour | ✓ | ✓ | ✓ | ✓ | ✓ |
| Anisotropic behaviour | — | ✓ | ✓ | ✓ | ✓ |
| Tension-compression asymmetry | — | — | ✓ | — | — |
| Adjustable exponent | — | — | ✓ | ✓ | ✓ |
| Associated plastic flow | ✓ | ✓ | ✓ | ✓ | ✓ |
| Directional yield stress | ✓ | ✓ | ✓ | ✓ | ✓ |
| Directional r-values | ✓ | ✓ | ✓ | ✓ | ✓ |
| Material diagnostics | ✓ | ✓ | ✓ | ✓ | ✓ |
| Cross-criterion comparison | ✓ | ✓ | ✓ | ✓ | ✓ |
| 3D surface comparison | ✓ | ✓ | ✓ | ✓ | ✓ |

## Material parameters

The parameter controls automatically adapt to the selected yield
criterion.

| Criterion | Anisotropy coefficients | Additional parameters |
|---|---:|---|
| von Mises | 0 | σ₀ |
| Hill48 | 4 active under plane stress | σ₀ |
| CPB06 | 12 | a, k, σ₀ |
| Yld2000-2d | 8 | m, σ₀ |
| Yld2004-18p | 18 | m, σ₀ |

All equivalent stresses are normalized with respect to the
uniaxial tensile yield stress in the rolling direction.

Out-of-plane shear coefficients do not affect the current
plane-stress representation.

## Features

### Interactive visualization

- Two-dimensional yield locus.
- Interactive three-dimensional yield surface.
- Adjustable shear stress cross-sections.
- Associated plastic flow direction.
- Directional tensile and compressive yield stresses.
- Directional plastic strain ratios (r-values).
- Interactive loading orientation.
- Real-time numerical indicators.
- Interactive anisotropy coefficient controls.
- Educational material presets.

### Cross-criterion comparison

YieldLab allows different yield criteria and material parameter
sets to be compared within the same graphical environment.

1. Select a yield criterion.
2. Define the material parameters.
3. Click **Compare** to store the current material.
4. Select another criterion or modify the material parameters.
5. Compare the resulting mechanical responses.

| Control | Function |
|---|---|
| Compare | Store the current material as a reference. |
| Clear | Remove the stored reference. |
| Reset material | Restore the default material and clear the reference. |

### Three-dimensional visualization

Two yield surfaces can be represented simultaneously in a common
normalized stress space.

| Representation | Description |
|---|---|
| Blue semi-transparent surface | Active material |
| Orange wireframe | Reference material |
| Solid blue contour during comparison | Active shear section |
| Dashed orange contour | Reference shear section |

Both materials share the same spatial scale, viewing orientation
and normalized shear coordinate.

The three-dimensional representation corresponds to the
plane-stress components σ₁₁, σ₂₂ and σ₁₂.

### Interactive controls

| Control | Function |
|---|---|
| Click and drag | Rotate both surfaces simultaneously. |
| Double-click | Restore the default viewing orientation. |
| Show reference surface | Toggle reference visibility. |
| Shear stress slider | Adjust the common normalized shear section. |
| Reset shear | Restore the zero-shear section. |

### Comparison capabilities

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
| Plane-stress yield surface boundedness | Evaluates boundedness under plane-stress conditions. |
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

- Negative plastic strain ratios.
- Asymptotic r-values.
- Singular stress transformations.
- Unbounded yield surfaces.
- Degenerate shear responses.

Directional diagnostics for anisotropic materials are evaluated
between 0° and 90° using an angular resolution of 0.25°.

Negative r-values are reported as warnings because their physical
interpretation depends on the material and loading conditions.

These diagnostics do not establish experimental validity or
guarantee convergence in finite element simulations.

## Numerical consistency

YieldLab includes automatic numerical consistency tests based on
the mathematical relationships between the implemented yield
criteria.

| Criterion | von Mises equivalent configuration |
|---|---|
| von Mises | Default |
| Hill48 | F = G = H = 0.5, N = 1.5 |
| CPB06 | Identity transformation, a = 2, k = 0 |
| Yld2000-2d | All coefficients equal to 1, m = 2 |
| Yld2004-18p | All coefficients equal to 1, m = 2 |

Under these conditions, all five criteria should produce
coincident yield surfaces, identical normalized directional yield
stresses and unit plastic strain ratios.

Additional numerical checks include

- Isotropic equivalence between Yld2000-2d and Yld2004-18p.
- Positive homogeneity.
- Tension-compression symmetry for the Barlat criteria.
- Invariance under exchange of the Yld2004-18p transformations.
- Independence from inactive out-of-plane shear coefficients.
- Detection of singular transformations.

The consistency tests run automatically when the application
opens. Results are available in the browser console.

Independent cross-validation against the original UMMDp Fortran
implementation remains pending.

## Dataset and export

- Import CPB06 material datasets from CSV files.
- Navigate between individual material samples.
- Export directional properties as CSV files.
- Export graphical representations as PNG images.

An example dataset is available in the
[examples](examples/YieldLab_example.csv) directory.

## Getting started

### Online

Open [YieldLab](https://dajacruz.github.io/YieldLab/) in a modern
web browser.

### Offline

Download [index.html](index.html) and open it directly in a
web browser.

Alternatively, clone the repository.

    git clone https://github.com/DaJaCruz/YieldLab.git
    cd YieldLab

Open `index.html` in your preferred browser.

No additional software or package installation is required
to run the application.

## Educational applications

YieldLab can be used to investigate

- Isotropic and anisotropic yielding.
- Quadratic and non-quadratic yield functions.
- Tension-compression asymmetry.
- Yield surface geometry.
- Associated plastic flow and normality.
- Directional plastic strain ratios.
- Constitutive parameter admissibility.
- Differences between phenomenological yield criteria.

## Version history

| Version | Main developments |
|---|---|
| v1.0 | Yld2000-2d, Yld2004-18p, extended material diagnostics and cross-model numerical consistency tests. |
| v0.9 | Three-dimensional yield surface comparison, reference wireframe and synchronized rotation. |
| v0.8 | Multiple yield criteria, Hill48, von Mises and cross-criterion comparison. |
| v0.7 | Material diagnostics, singularity detection and diagnostic material presets. |
| v0.6 | Interactive shear stress sections and dynamic yield locus visualization. |
| Earlier versions | Interactive CPB06 visualization, directional properties and dataset support. |

## References

1. von Mises, R. (1913). Mechanik der festen Körper im plastisch-deformablen Zustand. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*, 582–592.

2. Hill, R. (1948). A theory of the yielding and plastic flow of anisotropic metals. *Proceedings of the Royal Society A*, 193, 281–297. [DOI](https://doi.org/10.1098/rspa.1948.0045)

3. Barlat, F., Brem, J. C., Yoon, J. W., Chung, K., Dick, R. E., Lege, A. J., Pourboghrat, F., Choi, S. H., & Chu, E. (2003). Plane stress yield function for aluminum alloy sheets — Part 1: Theory. *International Journal of Plasticity*, 19, 1297–1319. [DOI](https://doi.org/10.1016/S0749-6419(02)00019-0)

4. Barlat, F., Aretz, H., Yoon, J. W., Karabin, M. E., Brem, J. C., & Dick, R. E. (2005). Linear transformation-based anisotropic yield functions. *International Journal of Plasticity*, 21, 1009–1039. [DOI](https://doi.org/10.1016/j.ijplas.2004.06.004)

5. Cazacu, O., Plunkett, B., & Barlat, F. (2006). Orthotropic yield criterion for hexagonal closed packed metals. *International Journal of Plasticity*, 22(7), 1171–1194. [DOI](https://doi.org/10.1016/j.ijplas.2005.06.001)

## Related projects

- [HardeningLab](https://github.com/DaJaCruz/HardeningLab)

- [Unified Material Model Driver for Plasticity (UMMDp)](https://github.com/migueljgoliveira/unified-material-model-driver-for-plasticity)
- [Yield Criteria Visualization](https://github.com/migueljgoliveira/yield-criteria-visualization)

## Author

**Daniel J. Cruz**  
University of Aveiro, Portugal  
[djcruz@ua.pt](mailto:djcruz@ua.pt)

## License

This project is distributed under the [MIT License](LICENSE).
