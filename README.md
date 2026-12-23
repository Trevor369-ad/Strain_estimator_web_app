# 2D stress and strain rosette analyser

EMT 5203 Experimental Stress Analysis, practical exercise.

**Live application:** https://trevor369-ad.github.io/Strain_estimator_web_app/

## Features
- Principal stresses and directions, maximum shear, and stresses on a chosen plane
- Mohr's circle (drag to rotate the plane) and rotated stress element
- Rectangular (0°, 45°, 90°) and delta (0°, 60°, 120°) rosettes
- Strain Mohr's circle, gauge layout and principal axes
- Built-in validation table (tolerance 0.002)

## Sign conventions
- Tensile stress and extension are positive.
- Positive τxy acts in +y on the +x face.
- θ is measured counter-clockwise from the x-axis to the plane's outward normal n. The t-axis is 90° counter-clockwise from n.
- On Mohr's circle, τ (or γ/2) is positive downward, so a rotation θ of the element is a rotation 2θ in the same direction on the circle.
- γxy is engineering shear strain, positive when the right angle between +x and +y closes.

## Equations

### Plane stress
- C = (σx + σy)/2, R = √[((σx − σy)/2)² + τxy²]
- σ1,2 = C ± R
- θp1 = ½ atan2(2τxy, σx − σy), θp2 = θp1 + 90°
- Maximum in-plane shear = R, at θs = θp1 − 45°, where σn = C
- Absolute maximum shear = max(R, |σ1|/2, |σ2|/2)
- σn = C + ((σx − σy)/2) cos 2θ + τxy sin 2θ
- σt = C − ((σx − σy)/2) cos 2θ − τxy sin 2θ
- τnt = −((σx − σy)/2) sin 2θ + τxy cos 2θ

### Strain rosettes
| Rosette | εx | εy | γxy |
|---|---|---|---|
| Rectangular | εa | εc | 2εb − εa − εc |
| Delta | εa | (2εb + 2εc − εa)/3 | 2(εb − εc)/√3 |

- ε1,2 = (εx + εy)/2 ± √[((εx − εy)/2)² + (γxy/2)²]
- θp1 = ½ atan2(γxy, εx − εy)
- ε3 = −ν(εx + εy)/(1 − ν)
- σ1 = E(ε1 + νε2)/(1 − ν²), σ2 = E(ε2 + νε1)/(1 − ν²)
- σx and σy follow the same form, and τxy = Eγxy/[2(1 + ν)]

## Assumptions
Isotropic, linear elastic material in plane stress, with small strains.

## Validation

### S1: σx = 80, σy = 20, τxy = 40 MPa, θ = 30°
C = 50, R = √(30² + 40²) = 50. σn = 50 + 30 cos 60° + 40 sin 60° = 99.641. τnt = −30 sin 60° + 40 cos 60° = −5.981.

| Quantity | Hand | App |
|---|---|---|
| σ1 (MPa) | 100.000 | 100.000 |
| σ2 (MPa) | 0.000 | 0.000 |
| θp1 (°) | 26.565 | 26.565 |
| τmax (MPa) | 50.000 | 50.000 |
| σn (MPa) | 99.641 | 99.641 |
| τnt (MPa) | −5.981 | −5.981 |

### S2: σx = −40, σy = 60, τxy = −30 MPa, θ = −20°
C = 10, R = √(50² + 30²) = 58.310. σn = 10 − 50 cos(−40°) − 30 sin(−40°) = −9.019. τnt = 50 sin(−40°) − 30 cos(−40°) = −55.121.

| Quantity | Hand | App |
|---|---|---|
| σ1 (MPa) | 68.310 | 68.310 |
| σ2 (MPa) | −48.310 | −48.310 |
| θp1 (°) | −74.518 | −74.518 |
| τmax (MPa) | 58.310 | 58.310 |
| σn (MPa) | −9.019 | −9.019 |
| τnt (MPa) | −55.121 | −55.121 |

### Rectangular: εa = 400, εb = 200, εc = −100 µε, E = 200 GPa, ν = 0.3
γxy = 2(200) − 400 + 100 = 100. ε1,2 = 150 ± √(250² + 50²).

| Quantity | Hand | App |
|---|---|---|
| εx (µε) | 400.000 | 400.000 |
| εy (µε) | −100.000 | −100.000 |
| γxy (µε) | 100.000 | 100.000 |
| ε1 (µε) | 404.951 | 404.951 |
| ε2 (µε) | −104.951 | −104.951 |
| θp1 (°) | 5.655 | 5.655 |
| σ1 (MPa) | 82.080 | 82.080 |
| σ2 (MPa) | 3.634 | 3.634 |

### Delta: εa = 300, εb = −100, εc = 200 µε, E = 70 GPa, ν = 0.33
εy = (−200 + 400 − 300)/3 = −33.333. γxy = 2(−100 − 200)/√3 = −346.410.

| Quantity | Hand | App |
|---|---|---|
| εx (µε) | 300.000 | 300.000 |
| εy (µε) | −33.333 | −33.333 |
| γxy (µε) | −346.410 | −346.410 |
| ε1 (µε) | 373.703 | 373.703 |
| ε2 (µε) | −107.037 | −107.037 |
| θp1 (°) | −23.051 | −23.051 |
| σ1 (MPa) | 26.581 | 26.581 |
| σ2 (MPa) | 1.279 | 1.279 |
