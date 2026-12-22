# Reading Note 03 — Raissi, Perdikaris & Karniadakis (2017), Part I

## Bibliographic Record

- **Title:** Physics Informed Deep Learning (Part I): Data-driven Solutions of Nonlinear Partial Differential Equations
- **Authors:** Maziar Raissi, Paris Perdikaris, George Em Karniadakis
- **Identifier:** arXiv:1711.10561v1 [cs.AI] (28 Nov 2017); arXiv DOI: [10.48550/arXiv.1711.10561](https://doi.org/10.48550/arXiv.1711.10561)
- **Venue:** arXiv preprint (Part I of a two-part treatise); the later 2019 *Journal of Computational Physics* article is a different publication and is not the file read here
- **Length:** 22 pages
- **File read:** Local project PDF, `PINNs Data-driven Solutions of Nonlinear PDE.pdf`
- **Access status:** **Full text retrieved and read**

## One-Paragraph Summary

`[Explicit]` This is the foundational PINN paper for data-driven solution of nonlinear PDEs. It introduces continuous-time models that represent the latent solution u(t,x) with a deep neural network and train it by minimizing a mean-squared loss combining data mismatch (initial/boundary observations) with the PDE residual evaluated by automatic differentiation; it also introduces discrete-time Runge–Kutta models to avoid a large number of collocation points. The paper demonstrates the approach on Burgers' equation, a 1D nonlinear Schrödinger equation with periodic boundary conditions, and Allen–Cahn-type discrete-time problems. `[Explicit]` The authors explicitly state that quantifying uncertainty in neural-network predictions is a key open question not captured by the methodology in its present form. `[Inferred]` The paper supplies the residual-loss and optimization template used by most T5-related eigen-solvers, but it does not solve stationary eigenvalue problems, does not study parametric eigenstate tracking, and does not provide UQ or calibration.

## Problem and Setting

- `[Explicit]` General form of a parametrized nonlinear PDE:
  \[
  u_t + \mathcal N[u;\lambda]=0,
  \]
  where \(\mathcal N[\cdot;\lambda]\) is a nonlinear operator parametrized by λ.
- `[Explicit]` Given noisy or scattered measurements of u, the goal is to learn a neural network surrogate u(t,x) that respects the PDE.
- `[Explicit]` The paper distinguishes two settings: continuous-time models (collocation on the whole space-time domain) and discrete-time models (Runge–Kutta time stepping, requiring fewer collocation points).
- `[Explicit]` Part I is about data-driven **solutions** of PDEs, not data-driven discovery of the PDE (that is the subject of Part II).

## Method

### Continuous-time PINN

- `[Explicit]` Define the residual
  \[
  f(t,x):=u_t+\mathcal N[u;\lambda],
  \]
  with derivatives computed by automatic differentiation of the network.
- `[Explicit]` The shared network u(t,x) is trained by minimizing (Eq. 4)
  \[
  \mathrm{MSE}=\mathrm{MSE}_u+\mathrm{MSE}_f,
  \]
  where
  \[
  \mathrm{MSE}_u=\frac1{N_u}\sum_{i=1}^{N_u}|u(t_u^i,x_u^i)-u^i|^2,
  \qquad
  \mathrm{MSE}_f=\frac1{N_f}\sum_{i=1}^{N_f}|f(t_f^i,x_f^i)|^2.
  \]
- `[Explicit]` \(N_u\) denotes initial and boundary training data; \(N_f\) denotes collocation points where the PDE residual is enforced.
- `[Explicit]` For periodic boundary conditions, an additional periodic-boundary loss \(\mathrm{MSE}_b\) is added (Eq. 6):
  \[
  \mathrm{MSE}=\mathrm{MSE}_0+\mathrm{MSE}_b+\mathrm{MSE}_f.
  \]
- `[Explicit]` Optimization uses L-BFGS (full-batch quasi-Newton) in the reported continuous-time experiments.
- `[Explicit]` For complex solutions, the network has two outputs for real and imaginary parts; the residual loss is computed in complex form.

### Discrete-time PINN

- `[Explicit]` The Runge–Kutta scheme with q stages is encoded through intermediate quantities \(u^{n+c_i}\) and \(u^{n+1}\) (Eqs. 7–8), and a physics-informed network is trained on the resulting discrete residual. This reduces the number of collocation points needed in time.
- `[Explicit]` The paper demonstrates a discrete-time prediction on the Allen–Cahn equation with a single large time step (from t=0.1 to t=0.9, Δt=0.8), using 4 hidden layers × 200 neurons and initial scattered measurements.

## Experiments, Data, and Results

### 1. Burgers' equation (continuous time)

- `[Explicit]` PDE and domain (Eq. 3):
  \[
  u_t+u u_x-\frac{0.01}{\pi}u_{xx}=0,\qquad x\in[-1,1],\ t\in[0,1],
  \]
  with initial condition \(u(0,x)=-\sin(\pi x)\), Dirichlet boundaries \(u(t,\pm1)=0\).
- `[Explicit]` Results: relative L2 error 6.7 × 10⁻⁴ using 10,000 collocation points and 100 initial/boundary points; the paper includes a table over different numbers of data points, hidden layers, and neurons (Tables 1–2).
- `[Explicit]` Training took a few minutes and achieved a solution in the shock-forming regime.

### 2. 1D nonlinear Schrödinger equation (continuous time)

- `[Explicit]` PDE and domain (Eq. 5):
  \[
  i h_t + 0.5 h_{xx} + |h|^2 h = 0,\qquad x\in[-5,5],\ t\in[0,\pi/2],
  \]
  with initial condition \(h(0,x)=2\,\mathrm{sech}(x)\) and periodic boundary conditions.
- `[Explicit]` Reference data were generated with a spectral Fourier discretization (256 modes) and a fourth-order explicit Runge–Kutta integrator (time step \(\pi/(2\times10^6)\)) using Chebfun.
- `[Explicit]` Training set: \(N_0=50\) initial-state measurements, \(N_b=50\) boundary collocation points, \(N_f=20{,}000\) interior collocation points sampled with space-filling Latin hypercube sampling.
- `[Explicit]` Network: 5 layers with 100 neurons per layer, tanh activation, two outputs for real/imaginary parts.
- `[Explicit]` Relative L2 error: 1.97 × 10⁻³.

### 3. Allen–Cahn equation (discrete time)

- `[Explicit]` The paper uses a discrete-time PINN with 4 hidden layers × 200 neurons, predicting the solution at t=0.9 from a single initial snapshot at t=0.1 using a time step Δt=0.8.
- `[Explicit]` Relative L2 error: 6.99 × 10⁻³.

### Other evaluation details

- `[Explicit]` The paper reports relative L2 errors and plots predicted vs exact solutions; it reports model/compute comparisons and ablation tables over network size and data count for Burgers.
- `[Explicit]` Code is publicly available at `https://github.com/maziarraissi/PINNs`.
- **Uncertainty quantification / calibration metrics:** Not reported in the accessible source; the authors explicitly list uncertainty quantification as future work.
- **Multiple random seeds / error bars:** Not reported in the accessible source for the main results.
- **Sensitivity to measurement noise:** Not reported in the accessible source for Part I.
- **Eigenvalue problems, eigenstate tracking, or sparse parameter sampling:** Not reported in the accessible source.

## Evidence Assessment

- `[Explicit]` The PINN loss is a sum of data-fit and physics-residual terms; automatic differentiation supplies derivatives with respect to inputs.
- `[Explicit]` Collocation cost grows with space-time dimension; the paper introduces discrete-time models to mitigate this, especially in higher dimensions.
- `[Inferred]` The approach is a soft-constraint method: initial/boundary conditions and the PDE are penalized rather than hard-wired, though later work (including Vitoria et al.) shows hard constraints can be valuable for eigenvalue problems.
- `[Inferred]` The paper does not address non-uniqueness/trivial solutions or eigenvalue ordering; its nonlinear Schrödinger example is an initial-value/periodic-boundary evolution problem, not a stationary eigenproblem.

## Limitations and Gaps

1. **No uncertainty quantification.** `[Explicit]` The authors state it is not captured by the methodology in its present form and requires further investigation.
2. **No probabilistic calibration.** `[Explicit]` No predictive intervals, NLL, coverage, or ensemble method appear.
3. **Soft constraints only in the main formulation.** `[Explicit]` Boundary/initial data are penalty terms; no hard-constraint trial functions are used.
4. **No stationary eigenvalue solver or eigenstate tracking.** `[Inferred]` The nonlinear Schrödinger equation solved here is an evolution equation; the stationary eigenvalue problem is outside the paper's scope.
5. **No sparse parameter sampling.** `[Inferred]` The two coordinates are time and space, not a family of Hamiltonians; no sampling-budget study across a physical parameter is reported.
6. **No multi-seed error bars.** `[Inferred]` Reported relative errors are single-run values; training variance is not characterized.

## T5 Relevance and Actionable Takeaways

- `[Explicit]` This is the canonical source for the PINN residual loss, collocation sampling, and automatic-differentiation workflow that T5's deterministic baseline will use.
- `[Explicit]` Its stated UQ gap is a direct, citable motivation for T5's uncertainty-calibration objective (though many later works have since addressed PINN UQ in other settings; see the novelty audit).
- `[Inferred]` T5 cannot claim novelty for PINN residual losses, L-BFGS/Adam training, or PINN solutions of nonlinear Schrödinger evolution equations. The T5 contribution must be about reliability/calibration for eigenstate tracking, not the PINN recipe itself.
- `[Recommendation]` In the T5 baseline description, cite Raissi et al. for the residual loss and data/collocation loss decomposition, but note that T5 adds normalization and orthogonality constraints, a hard Dirichlet ansatz, and a parameter-conditioned ensemble/calibration layer that are not in this paper.
- `[Recommendation]` Use the paper's statement "quantifying uncertainty ... is not captured" as historical framing, while acknowledging that the T5 novelty audit must check more recent PINN-UQ literature before claiming a gap.

## Key Equations Verified in the Extracted PDF Text

- Eq. (4): MSE = MSE_u + MSE_f. `[Explicit]`
- Eq. (6): MSE = MSE_0 + MSE_b + MSE_f for periodic BCs. `[Explicit]`
- Burgers' PDE (Eq. 3) and nonlinear Schrödinger equation (Eq. 5) as reconstructed above. `[Explicit]`
- The relative L2 values 6.7 × 10⁻⁴ (Burgers), 1.97 × 10⁻³ (Schrödinger), and 6.99 × 10⁻³ (Allen–Cahn) are explicitly stated in the text.

## Open Questions

- Would a hard-constrained PINN with normalization/orthogonality be more stable than soft penalties for stationary problems? (Addressed by later works; see Vitoria et al.)
- How should predictive uncertainty be represented and calibrated for physics-constrained neural PDE/eigenvalue solvers? (Core T5 question; not answered here.)
- How do errors behave under distribution shift over a parameter that is not a space-time coordinate? (Not studied here.)

## Access Notes

- Full text read from the local 22-page PDF. The file is the 2017 arXiv Part I preprint; it should be cited under that title and year, not as the 2019 JCP article.
- Equations and numeric values were verified in the extracted text. Formatting artifacts from PDF extraction (e.g. missing minus signs, ligatures) should be checked against the PDF before quotation.
