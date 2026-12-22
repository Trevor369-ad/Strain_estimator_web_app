# 2D stress and strain rosette analysis

EMT 5203 Experimental Stress Analysis, practical exercise.

Live application: (https://github.com/Trevor369-ad/Strain_estimator_web_app.git)

Open `index.html` 
## Sign conventions
- Tensile stress and extension are positive.
- τxy is positive when it acts in the +y direction on the face whose normal is +x.
- Angles are in degrees, anticlockwise from +x.
- Mohr's circle plots shear (τ or γ/2) positive downwards, so rotation on the circle (2θ) has the same sense as rotation of the element (θ). Point X is (σx, τxy) and point Y is (σy, −τxy).
- Units: MPa, GPa for E, microstrain (µε), microradians for shear strain.

## Plane stress equations
- C = (σx + σy)/2, R = √[((σx − σy)/2)² + τxy²]
- σ1,2 = C ± R
- θp1 = ½ atan2(2τxy, σx − σy), θp2 = θp1 ± 90°
- Maximum in-plane shear = R, on the plane θs = θp1 − 45° (normal stress C)
- σx′ = C + ((σx − σy)/2) cos 2θ + τxy sin 2θ
- τx′y′ = −((σx − σy)/2) sin 2θ + τxy cos 2θ
- σy′ = σx + σy − σx′
- Absolute maximum shear, with σ3 = 0: (max(σ1,0) − min(σ2,0))/2

## Strain rosettes
A gauge at angle α reads ε(α) = εx cos²α + εy sin²α + γxy sin α cos α. Solving for three gauges:

| Rosette | εx | εy | γxy |
|---|---|---|---|
| 0°, 45°, 90° | εa | εc | 2εb − εa − εc |
| 0°, 60°, 120° | εa | (2εb + 2εc − εa)/3 | 2(εb − εc)/√3 |

- ε1,2 = (εx + εy)/2 ± √[((εx − εy)/2)² + (γxy/2)²]
- θp = ½ atan2(γxy, εx − εy)
- σ1 = E(ε1 + νε2)/(1 − ν²), σ2 = E(ε2 + νε1)/(1 − ν²)
- σx, σy follow the same form, and τxy = Gγxy with G = E/[2(1 + ν)]
- εz = −ν(εx + εy)/(1 − ν)

## Assumptions
Homogeneous, isotropic, linear elastic material. Plane stress at a free surface. Small strains. Gauge readings are already corrected for temperature and transverse sensitivity.

## Validation
Expected values are worked from the equations above. Computed values are from the application.

### Case 1: σx = 80, σy = 20, τxy = 40, θ = 30°
C = 50, half difference = 30, R = √(30² + 40²) = 50.
σx′ = 50 + 30(0.5) + 40(0.8660) = 99.641. τx′y′ = −30(0.8660) + 40(0.5) = −5.981.

| Quantity | Hand | App |
|---|---|---|
| σ1, σ2 (MPa) | 100, 0 | 100.000, 0.000 |
| θp1 | 26.57° | 26.565° |
| Max shear (MPa) | 50 | 50.000 |
| σx′, τx′y′ (MPa) | 99.64, −5.98 | 99.641, −5.981 |

### Case 2: σx = −40, σy = 60, τxy = −30, θ = −25°
C = 10, half difference = −50, R = √(2500 + 900) = 58.310.
σx′ = 10 − 50(0.6428) − 30(−0.7660) = 0.842. τx′y′ = 50(−0.7660) − 30(0.6428) = −57.586.

| Quantity | Hand | App |
|---|---|---|
| σ1, σ2 (MPa) | 68.31, −48.31 | 68.310, −48.310 |
| θp1 | −74.52° | −74.518° |
| Max shear (MPa) | 58.31 | 58.310 |
| σx′, τx′y′ (MPa) | 0.84, −57.59 | 0.842, −57.586 |

### Case 3: rectangular, εa = 400, εb = 250, εc = −100 µε, E = 200 GPa, ν = 0.3
εx = 400, εy = −100, γxy = 500 − 400 + 100 = 200. Centre 150, R = √(250² + 100²) = 269.258.
E/(1 − ν²) = 219.78 GPa. σ1 = 0.21978 × (419.258 − 35.777) = 84.28.

| Quantity | Hand | App |
|---|---|---|
| ε1, ε2 (µε) | 419.26, −119.26 | 419.258, −119.258 |
| θp | 10.90° | 10.901° |
| σ1, σ2 (MPa) | 84.28, 1.43 | 84.281, 1.433 |

### Case 4: delta, εa = 600, εb = 150, εc = −150 µε, E = 70 GPa, ν = 0.33
εx = 600, εy = (300 − 300 − 600)/3 = −200, γxy = 600/√3 = 346.41. Centre 200, R = √(400² + 173.205²) = 435.890.
E/(1 − ν²) = 78.554 GPa. σ1 = 0.078554 × (635.890 − 77.844) = 43.84.

| Quantity | Hand | App |
|---|---|---|
| ε1, ε2 (µε) | 635.89, −235.89 | 635.890, −235.890 |
| θp | 11.71° | 11.707° |
| σ1, σ2 (MPa) | 43.84, −2.05 | 43.837, −2.046 |
