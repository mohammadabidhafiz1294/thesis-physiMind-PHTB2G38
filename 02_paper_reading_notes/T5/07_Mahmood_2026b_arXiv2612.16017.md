# Reading Note 07 — Mahmood et al. (2026b), arXiv:2612.16017

## Bibliographic Record

- **Title (arXiv metadata):** Physics-informed calibration of the heavy-quarkonium potentials and a matched classical–quantum neural benchmark for the radial Schrödinger problem
- **Title (PDF heading, without "the" before heavy-quarkonium):** Physics-informed calibration of heavy-quarkonium potentials and a matched classical–quantum neural benchmark for the radial Schrödinger problem
- **Authors (PDF byline):** Tariq Mahmood, Alfredo Raya, HassabAlla M. A. Mahmoud, Aftab Ahmad
- **Identifier:** arXiv:2612.16017v1 [hep-ph] (10 Dec 2026)
- **Venue status:** arXiv preprint (manuscript template with "date of receipt and acceptance should be inserted later"); no journal reference or DOI in arXiv metadata
- **Length:** 12 pages
- **Access status:** **Full text retrieved and read**

## One-Paragraph Summary

`[Explicit]` The paper calibrates three central quark–antiquark potential models (models A, B, C) and a Breit–Fermi spin-dependent extension (model D) against nine spin-averaged charmonium and bottomonium levels below open-flavor thresholds. It uses a differentiable finite-difference radial Schrödinger eigensolver with Hellmann–Feynman gradients, fits all levels jointly, determines a theory uncertainty σ_th by requiring χ²_min/dof = 1, estimates parameter covariance from the Jacobian, and measures predictivity by leave-one-out cross-validation. It then compares, without reference-solution supervision, a classical PINN and a four-qubit physics-informed quantum neural network (PIQNN) on the 1S, 2S, and 1P states of model C with five seeds each. `[Explicit]` The fitted theory uncertainties are 8.4 MeV (model A), 10.1 MeV (model C), and 13.5 MeV (model B); the 2S state reveals a PINN failure in 2/5 charmonium seeds, while the PIQNN is more robust for 2S but less accurate in the 1P tail. `[Explicit]` The calibration target is the quarkonium potential and its theory error, not the neural network's predictive uncertainty; no calibration of NN prediction intervals is performed. `[Inferred]` This is the closest "calibration-adjacent" paper in the T5 pool, but its uncertainty object and task differ from T5's calibrated reliability of eigenstate tracking under sparse sampling and perturbations.

## Problem and Motivation

- `[Explicit]` Heavy quarkonium is described non-relativistically by a static potential interpolating one-gluon exchange at short distance and linear confinement at long distance.
- `[Explicit]` Training/calibration is an inverse problem: infer potential parameters from masses, assess fit quality with more levels than parameters, assign a theory uncertainty, and test predictivity on observables not used in the fit.
- `[Explicit]` A common shortcut fixes three parameters per flavor with three levels per flavor; the fit is then exact by construction, leaves no degrees of freedom for a model uncertainty, and says nothing about predictivity.
- `[Explicit]` The authors also ask whether a quantum-circuit surrogate can match a classical neural surrogate on a physically meaningful Hamiltonian when both are trained without supervision by reference eigenfunctions.

## Method

### Radial Schrödinger problem and potential models

- `[Explicit]` Reduced radial function \(u_{n\ell}(r)=rR_{n\ell}(r)\) satisfies (Eq. 1)
  \[
  -\frac1{m_Q}u''_{n\ell}
  +\left[\frac{\ell(\ell+1)}{m_Q r^2}+V(r)\right]u_{n\ell}
  =E_{n\ell}u_{n\ell},
  \]
  with \(u(0)=u(r_{\max})=0\), \(\int_0^{r_{\max}}u^2dr=1\), in units \(\hbar=c=1\). Meson mass \(M_{n\ell}=2m_Q+E_{n\ell}\).
- `[Explicit]` Fixed constituent masses: \(m_c=1.50\) GeV, \(m_b=4.80\) GeV; the additive constant of the potential absorbs the freedom between \(2m_Q\) and a constant shift.
- `[Explicit]` Discretization: three-point second derivative on N=3000 interior nodes; \(r_{\max}=30\) GeV⁻¹ (charm), 20 GeV⁻¹ (bottom); tridiagonal Hamiltonian diagonalized exactly. Appendix A: varying N (500–6000) and r_max (15–40 GeV⁻¹) shows ≤0.25 MeV change between 500 and 6000 nodes and <0.01 MeV between 3000 and 6000; levels unchanged at 10⁻³ MeV when varying r_max.
- `[Explicit]` **Model A:** Cornell potential \(V_C(r)=-\kappa/r+\sigma r+V_0\) with flavor-dependent κ, σ, V₀ (six parameters).
- `[Explicit]` **Model B:** Cornell with universal κ, σ and one offset per flavor (four parameters).
- `[Explicit]` **Model C:** running-coupling Coulomb term (Richardson-like):
  \[
  V_R(r)=-\frac{4}{3}\frac{\alpha_{\rm eff}(r)}{r}+\sigma r+V_0,\qquad
  \alpha_{\rm eff}(r)=\frac{4\pi}{\beta_0\ln[(r^{-2}+M_B^2)/\Lambda^2]},\quad \beta_0=11-\tfrac23 n_f,
  \]
  with \(n_f=3\), Λ and σ universal, flavor-dependent offsets, M_B profiled as a fifth parameter. The authors call this phenomenological (no two-loop running or renormalon subtraction; Λ ≠ Λ_MS).
- `[Explicit]` **Model D:** spin-dependent Breit–Fermi extension with vector Coulomb and scalar linear terms; spin-spin contact term smeared by a Gaussian width \(1/\varsigma\), spin-orbit and tensor terms added as first-order shifts; four parameters per flavor (α_s, b, ς, V₀). It describes 8 charmonium and 14 bottomonium states with residuals about 6 MeV.

### Experimental input and calibration

- `[Explicit]` Masses and widths from the 2026 Review of Particle Physics. Nine spin-averaged levels below \(D\bar D\)/\(B\bar B\) thresholds: charmonium 1S, 1P, 2S; bottomonium 1S, 1P, 2S, 1D, 2P, 3S.
- `[Explicit]` Special care for η_b(2S) (Belle mass with 4 MeV uncertainty added in quadrature; CLEO alternative differs by ~25 MeV) and incomplete bottomonium 1D/3S multiplets (measured Υ₂(1D) and Υ(3S) masses as proxies, with 3 and 5 MeV allowances added in quadrature; resulting input uncertainties 3.31 and 5.02 MeV). Halving/doubling these allowances changes fitted masses by ≤1.30 MeV and theory uncertainty by ≤0.50 MeV.
- `[Explicit]` Loss (Eq. 5):
  \[
  \chi^2(\theta)=\sum_i\frac{[M_i(\theta)-M_i^{\rm exp}]^2}{\delta_i^2+\sigma_{\rm th}^2},
  \]
  where δ_i is the experimental/input uncertainty and σ_th is a common theory uncertainty fixed by χ²_min/dof = 1.
- `[Explicit]` Gradients of masses with respect to potential parameters follow the Hellmann–Feynman theorem (Eq. 6):
  \[
  \frac{\partial M_{n\ell}}{\partial \theta_a}
  =\int_0^{r_{\max}}u_{n\ell}^2(r)\frac{\partial V}{\partial\theta_a}dr.
  \]
  For the Cornell form the derivatives are ⟨−1/r⟩, ⟨r⟩, and 1; model C's Λ derivative follows from its potential.
- `[Explicit]` Analytic Jacobians drive a trust-region least-squares minimization. Parameter covariance \(C=(J^TWJ)^{-1}\) with \(W=\mathrm{diag}[(\delta_i^2+\sigma_{\rm th}^2)^{-1}]\).
- `[Explicit]` Predictivity: leave-one-out cross-validation (LOO): remove each level, refit, predict the removed level.
- `[Explicit]` The authors explicitly say they do not wrap the calibration in a neural network because with two flavor inputs it would merely reparameterize two parameter vectors and converge to the same minimum; neural methods are reserved for the functional surrogate problem in Section 6.

### Neural/quantum surrogates (Section 6)

- `[Explicit]` Uses model C (universal running-coupling potential) for both flavors. Dimensionless rescaling: \(x=r/r_s\), with \(r_s=2.0\) GeV⁻¹ (charm), 1.2 GeV⁻¹ (bottom), energies scaled by \(\epsilon=1/(m_Qr_s^2)\), so Eq. (1) becomes \(-u''+[\ell(\ell+1)/x^2+V/\epsilon]u=(E/\epsilon)u\).
- `[Explicit]` Trial function (Eq. 9):
  \[
  u_\theta(x)=x^{\ell+1}e^{-x}N_\theta(x),
  \]
  with \(x_{\max}=6.0\) (charm) or 6.5 (bottom); 300 collocation points.
- `[Explicit]` Loss (Eq. 10):
  \[
  \mathcal L=\langle H\rangle_\theta
  +\frac1{x_{\max}}\left\|\frac{Hu_\theta-\langle H\rangle_\theta u_\theta}{\|u_\theta\|}\right\|^2
  +50\sum_k\frac{\langle u_\theta|u_k\rangle^2}{\|u_\theta\|^2},
  \]
  where \(\langle H\rangle_\theta\) is the Rayleigh quotient on the collocation grid and derivatives use automatic differentiation. The 1S and 1P states are trained independently; the 2S state uses the converged 1S network of the same seed in the orthogonality term. No reference wavefunction or energy enters the loss.
- `[Explicit]` Classical network: perceptron with two hidden layers of 32 tanh units (1153 parameters).
- `[Explicit]` Quantum network: statevector simulation of four qubits with three layers; each layer encodes the coordinate on every qubit via \(R_y(w_{\ell q}x+c_{\ell q})\) (data re-uploading), then trainable \(R_z,R_y\) rotations and a ring of CNOT gates; readout is a trainable linear combination of four \(\langle Z_q\rangle\) and four \(\langle Z_qZ_{q+1}\rangle\) expectation values (57 parameters).
- `[Explicit]` Both trained with Adam for 2000 epochs, cosine learning-rate schedule (initial 10⁻² and 2 × 10⁻²), five random seeds per state and flavor. Exact expectation values; no shot noise or hardware noise.

## Data, Evaluation, and Results

### Potential calibration

- `[Explicit]` **Model A:** reproduces the three charmonium levels exactly; six bottomonium levels have rms residual 6.1 MeV. Charm parameters κ_c=0.687, σ_c=0.154 GeV² (same as a three-level fit); bottom parameters κ_b=0.487(20), σ_b=0.187(9) GeV². Required theory uncertainty σ_th=8.4 MeV, set entirely by bottomonium.
- `[Explicit]` **Model B (universal Cornell):** requires σ_th=13.5 MeV; charmonium 1P misses by 21 MeV.
- `[Explicit]` **Model C (running coupling):** requires σ_th=10.1 MeV with one parameter fewer; explains why the effective Coulomb strength fitted separately to charmonium exceeds bottomonium; fitted α_eff(∞)≈0.60; data constrain infrared coupling only to ~0.5–0.75.
- `[Explicit]` Observables not used in fits: charmonium electronic width ratio Γ_ee(2S)/Γ_ee(1S) reproduced within 1% by model C; bottomonium E1 widths with J=1,2 agree with experiment while J=0 widths come out too large; ψ(2S)→γχ_cJ widths overestimated by factors 1.2–2.2 (attributed to relativistic/coupled-channel corrections and node cancellation). States above threshold are 20–90 MeV too high; model D places Υ(4S) 65 MeV too high; these states are not used to rank potentials.
- `[Explicit]` Model D describes 8 charmonium and 14 bottomonium states with residuals about 6 MeV.

### Neural surrogate benchmark (Table 8, 60 trainings)

- **Success criterion:** \(|E_\theta-E_{\rm FD}|<1\) MeV; median absolute energy error and median infidelity \(1-|\langle u_\theta|u_{\rm FD}\rangle|^2\) reported.
- **1S:** PINN 5/5 (charm ΔE=0.001 MeV, infidelity 2.8×10⁻⁶; bottom 0.010 MeV, 1.7×10⁻⁵); PIQNN 5/5 (charm 0.003 MeV, 2.3×10⁻⁶; bottom 0.013 MeV, 1.5×10⁻⁵).
- **2S:** PINN 3/5 charmonium (median ΔE=0.012 MeV, infidelity 9.5×10⁻⁶), 5/5 bottom (0.008 MeV, 1.9×10⁻⁵); PIQNN 5/5 both (charm 0.007 MeV, 7.1×10⁻⁶; bottom 0.005 MeV, 1.6×10⁻⁵).
- **1P:** PINN 5/5 both (charm 0.002 MeV, 2.0×10⁻⁶; bottom 0.002 MeV, 5.3×10⁻⁶); PIQNN 5/5 both but larger errors (charm 0.063 MeV, 1.6×10⁻⁴; bottom 0.041 MeV, 1.3×10⁻⁴).
- `[Explicit]` In the two failed charmonium 2S PINN runs, the network stopped 4.3 and 5.2 MeV above the true level with infidelity up to 8×10⁻³; the authors say it found a nearly orthogonal function with a displaced node—a local minimum of Eq. (10) available to the larger, more flexible model.
- `[Explicit]` For 1P, the circuit reproduces the wavefunction up to about 1.3 fm but deviates in the tail; the authors attribute this to the bounded trigonometric-polynomial output and the \(x^2e^{-x}\) envelope's difficulty in reproducing faster decay from the linear potential.
- `[Explicit]` Simulation cost on one CPU core: about 170 s per state for the circuit vs 5 s for the perceptron (48 gates per evaluation); exact expectation values only, no shot/hardware noise.
- `[Explicit]` "Five seeds are enough to reveal the failure modes described above but not to rank the two methods with statistical confidence where their errors are within a factor of two."

## Limitations and Gaps

1. **Calibration refers to the physical potential model, not neural predictive uncertainty.** `[Explicit]` σ_th is a common theory error fixed by χ²_min/dof = 1; it is not a per-prediction neural uncertainty and is not calibrated for the surrogates. **Calibration of NN ensemble/prediction intervals:** Not reported in the accessible source.
2. **No sparse parameter sampling / amortized tracking.** `[Inferred]` The potential parameter fit uses 9 experimental levels, and the neural surrogates solve a fixed calibrated Hamiltonian. There is no parameter-conditioned network trained on sparse λ values and tested on held-out λ.
3. **No potential perturbations / OOD beyond model comparison.** `[Inferred]` Model comparison (A–D) is a form of model misspecification study, but not a controlled perturbation of a fixed potential with repeated calibration/uncertainty evaluation.
4. **Only 5 seeds per state/flavor.** `[Explicit]` The authors state this is insufficient to rank methods whose errors differ by less than a factor of two.
5. **No shot noise or hardware noise.** `[Explicit]` Quantum simulation is exact statevector; conclusions may not hold on hardware.
6. **Fixed trial envelopes.** `[Explicit]` The circuit's 1P tail error is attributed to envelope/encoding; a better envelope or frequency encoding is future work.
7. **Phenomenological potential C.** `[Explicit]` Not a modern precision static potential; Λ is not Λ_MS; no two-loop running/renormalon subtraction.
8. **Data/code availability:** `[Explicit]` "Data and code will be made available upon reasonable request." No public repository link.
9. **Model D beyond first order/coupled channels:** `[Explicit]` Not done; future work.

## Evidence Assessment

- `[Explicit]` The χ²/σ_th/LOO machinery is a principled frequentist treatment of model/theory uncertainty for a small number of calibrated parameters and nine data points.
- `[Inferred]` This is not the same uncertainty object as T5's. T5 asks whether a neural network's predictive uncertainty for eigenstates/eigenvalues is calibrated under sparse sampling and shift; here the uncertainty is a single fitted model-error scale for the potential, and the neural benchmark reports point errors and seed success counts.
- `[Inferred]` The paper is nonetheless a valuable overlap check because it uses the phrase "physics-informed calibration" and because its PINN vs PIQNN benchmark exposes seed-dependent eigenstate failures (2/5 charmonium 2S runs) without uncertainty calibration.
- `[Inferred]` It has no shared parameter-conditioned model across Hamiltonian parameters; each state is trained per flavor/calibrated Hamiltonian.

## T5 Relevance and Actionable Takeaways

- `[Inferred]` Not one of the three closest papers for T5's core task, but the closest **calibration-adjacent** work in the pool. T5 must explicitly distinguish its notion of calibration (calibrated predictive uncertainty/coverage for eigenstate tracking) from what is done here (fit-based theory uncertainty σ_th from χ²_min/dof = 1 and LOO predictivity for potential parameters).
- `[Recommendation]` Cite it in the novelty/overlap audit to preempt a reviewer objection that "physics-informed calibration" has already been done for Schrödinger problems. Explain the differing uncertainty object, supervision, and task.
- `[Recommendation]` Use its 2S failure example (2/5 seeds stuck in local minima with displaced node) as evidence that seed-dependent eigenstate failures persist even in careful physics-informed solvers, strengthening T5's motivation for calibrated reliability/failure detection.
- `[Recommendation]` Adopt its good practice of reporting per-seed success counts and failure modes, but go beyond it by attaching calibrated uncertainty and evaluating reliability on held-out parameters; also avoid its 5-seed limitation by using more seeds (e.g. 10–20) in T5 where feasible.
- `[Recommendation]` If T5 uses calibration on a held-out parameter set, clearly state that this is supervised post-hoc calibration (reference eigenvalues used only for calibration/evaluation) and distinguish it from physics-only training; in this paper the calibration uses experimental masses directly.

## Key Equations Verified in the Extracted PDF Text

- Eq. (1) radial Schrödinger equation; Eq. (5) χ² with σ_th; Eq. (6) Hellmann–Feynman derivative; Eq. (9) trial function; Eq. (10) variational + residual + orthogonality loss. `[Explicit]`

## Open Questions for T5

- Can an ensemble of physics-only PINNs provide per-prediction uncertainty that correlates with the kind of local-minimum failures seen in 2S here?
- How would calibration metrics behave under potential-family misspecification (e.g. train on model C, test on model A/D)?
- Does a "theory-uncertainty" style global error scale help or hurt per-parameter-point reliability assessment? (T5 should treat global vs local uncertainty as a design choice.)

## Access Notes

- Full text read from arXiv:2612.16017v1 PDF (12 pages). The title in the PDF heading omits "the" before "heavy-quarkonium"; the arXiv metadata title includes it. The manuscript header says "Submitted to PRX Intelligence" only in the companion paper, not this one; this PDF uses a generic Springer-style "Noname manuscript" template.
- No code was accessed. The manuscript was published on arXiv 12 days before this reading; citation status should be refreshed at write-up time.
