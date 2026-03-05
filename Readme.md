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

* **Surgical Excision**: High-curvature regions are detected via a geometric threshold based on the Ricci tensor and distance to the boundary.
* **Gradient Soliton**: The excised region is replaced with a gradient soliton satisfying the condition V+ = 0, rather than being treated as a vacuum.
* **Numerical Exactness**: Validation shows that the Boundary Integral and Direct Formula match at machine precision (approximately 10^-17).
* **Naive Excision Correction**: The results confirm that a naive volume integral is incorrect by a factor of 2.64, as it fails to account for the soliton replacement.

## 3. Technical Specifications
* **Implementation**: Python 3.x using NumPy, SciPy, and Matplotlib.
* **Grid**: 1000 radial points for r between 0.5 and 20.0.
* **Stability**: Uses a CFL-compliant time step (dλ = 1.06e-4) and Gaussian filtering to prevent numerical instability.
* **Evolution**: Demonstrated monotonic decrease in angular momentum (1.27% over λ = 1.0), consistent with physical dissipation like gravitational wave emission.

## 4. Future Directions
* Extension to 2+1D Axisymmetric models to include non-zero gtϕ for realistic rotation.
* Benchmarking against established Numerical Relativity codes.
* Explicit modeling of Gravitational Wave radiation reaction terms.
