# Quasilocal-Toolkit: Constrained Geometric Vorticity

This toolkit provides the numerical validation of the constrained geometric vorticity framework, specifically focusing on Theorem 5.2 and its physical implications for angular momentum evolution in geometric flows with surgical singularities.

## 1. Mathematical Framework
The implementation tests a 1+1D axisymmetric reduction of the framework to provide numerical evidence for mathematical consistency. The system utilizes the following metric:

ds² = -A(r)dt² + B(r)dr² + r²(dθ² + sin²θ dϕ²)

### Core Variables
* **Vorticity Amplitude (α)**: The amplitude field of the vorticity.
* **Rotational Phase (f)**: The phase modulation derived from the Clebsch field.
* **Theorem 5.2**: Defines the quasilocal angular momentum at radius r as J(r) = (1/3) * α(r) * r² * f(r).

## 2. Key Physical Insights & Validation
The toolkit addresses the "violent" regimes of spacetime (such as black hole dynamics) through a specific surgical protocol:

* **Surgical Excision**: High-curvature regions are detected via a geometric threshold based on the Ricci tensor and distance to the boundary. this is not necessary for the flux formula to hold, infact interior data is deemed redundant and angular momentum is calculated from the boundary data.
* **Gradient Soliton**: The excised region is replaced with a gradient soliton satisfying the condition V+ = 0, rather than being treated as a vacuum.
* **Numerical Exactness**: Validation shows that the Boundary Integral and Direct Formula match at machine precision (approximately 10^-17).
* **Naive Excision Correction**: The results confirm that a naive volume integral is incorrect by a factor of 2.64, as it fails to account for the soliton replacement.


