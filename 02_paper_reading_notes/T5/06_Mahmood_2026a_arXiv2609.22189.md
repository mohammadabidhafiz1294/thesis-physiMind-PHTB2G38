# Reading Note 06 — Mahmood et al. (2026a), arXiv:2609.22189

## Bibliographic Record

- **Title:** Physics-Informed Classical and Quantum Neural Networks for One-Dimensional Schrödinger Eigenvalue Problems
- **Authors:** Tariq Mahmood, Waqas Arshad, Bilal Naseer, Alfredo Raya
- **Identifier:** arXiv:2609.22189v1 [quant-ph] (28 Aug 2026); PDF dated 22 Sep 2026; header says "Submitted to PRX Intelligence"
- **Venue status:** arXiv preprint (no journal reference or DOI in arXiv metadata or the PDF)
- **Length:** 20 pages
- **Access status:** **Full text retrieved and read**

## One-Paragraph Summary

`[Explicit]` The authors formulate PINNs and physics-informed quantum neural networks (PIQNNs) for the 1D time-independent Schrödinger equation and benchmark them on the harmonic oscillator, infinite square well, and finite square well. Both methods use an ansatz that enforces the origin and asymptotic behavior, a composite loss with PDE residual, normalization, boundary, and orthogonality to lower states, and train the eigenvalue jointly with the network/circuit. Eigenvalues are compared against exact spectra and three classical numerical methods (matrix Numerov, finite difference, shooting). The PINN and PIQNN recover low-lying eigenvalues to roughly parts per million to parts per 10⁴ in most entries; the authors report that the quantum circuit converges more reliably for higher excited states. `[Explicit]` There is no uncertainty quantification, no parameter sweep, and no sparse-sampling or potential-perturbation study. `[Inferred]` This is a conventional deterministic solver benchmark adjacent to T5, not a direct competitor on calibrated reliability of parametric eigenstate tracking.

## Method

### Classical PINN

- `[Explicit]` Trial wavefunction (Eq. 1):
  \[
  u_{\rm trial}(x)=x\,B(x)\,N_{\rm ANN}(x),
  \]
  where x enforces regularity at the origin, \(B(x)=e^{-\gamma x^2}\) enforces Gaussian decay, and \(N_{\rm ANN}\) is a feedforward network.
- `[Explicit]` Hamiltonian (Eq. 2) \(\hat H=-\frac{\hbar^2}{2m}\frac{d^2}{dx^2}+V(x)\); residual at collocation point \(x_i\) (Eq. 3) is \(R(x_i;\theta,\epsilon)=\hat H u_{\rm trial}(x_i)-\epsilon u_{\rm trial}(x_i)\).
- `[Explicit]` The eigenvalue ε is either a trainable scalar or evaluated by the Rayleigh quotient (Eq. 4).
- `[Explicit]` Composite loss (Eqs. 5–9):
  - residual loss \(L_{\rm PDE}=\frac1{N_x}\sum_i R(x_i;\theta,\epsilon)^2\);
  - normalization loss \(L_{\rm norm}=\left(\int |u_{\rm trial}|^2dx-1\right)^2\);
  - boundary loss \(L_{\rm BC}=\frac1{N_b}\sum_j u_{\rm trial}(x_j^{(b)})^2\);
  - orthogonality loss \(L_{\rm ortho}=\sum_{k=0}^{n-1}\left(\int u_{\rm trial}(x)u_k(x)dx\right)^2\);
  - total \(L_{\rm total}=\lambda_{\rm PDE}L_{\rm PDE}+\lambda_{\rm norm}L_{\rm norm}+\lambda_{\rm BC}L_{\rm BC}+\lambda_{\rm ortho}L_{\rm ortho}\).
- `[Explicit]` Hyperparameters: \(\lambda_{\rm PDE}=1.0\), \(\lambda_{\rm norm}=5.0\), \(\lambda_{\rm BC}=\lambda_{\rm ortho}=10.0\); single hidden layer with tanh activation, 32–64 units; learning rate 0.001; 5000 epochs; collocation domain [−10, 10] with 800 grid points.
- `[Explicit]` Orthogonality is enforced softly against previously converged lower states.

### PIQNN

- `[Explicit]` The classical network is replaced by a parameterized quantum circuit; trial function \(U(x)=x\,e^{-\gamma x^2}N_{\rm QNN}(x)\) (Eq. 11).
- `[Explicit]` Angle embedding \(\phi(x)=\bigotimes_{i=1}^{n_q} R_y(x)|0\rangle\) (Eq. 12); variational part is L entangling layers of single-qubit rotations and CNOT gates (Eq. 13); output is the expectation of \(\bigotimes_i \sigma_z^{(i)}\) (Eq. 14).
- `[Explicit]` Gradients use the parameter-shift rule; optimization with Adam.
- `[Explicit]` Configuration: 4 qubits, 3 strongly entangling layers, implemented with PyTorch and PennyLane.
- `[Explicit]` Loss (Eq. 15) has the same four terms: residual, normalization, boundary at \(x_{\max}\), and orthogonality to previously converged states.

## Data and Benchmarks

All benchmarks are analytic or semi-analytic synthetic problems.

1. **Quantum harmonic oscillator** (atomic units \(\hbar=m=\omega=1\)): domain [−10, 10], 800 evenly spaced grid points; exact \(E_n=n+\tfrac12\), Hermite–Gaussian eigenfunctions (Eqs. 16–19).
2. **Infinite square well** on [0, L], L=1, \(\hbar=m=1\): exact \(\psi_n=\sqrt{2/L}\sin(n\pi x/L)\), \(E_n=n^2\pi^2\hbar^2/(2mL^2)\); exact levels n=1..4 in Table II.
3. **Finite square well:** half-width a=1, depth V₀=30, \(\hbar=m=1\); even/odd transcendental quantization conditions \(k\tan(ka)=\kappa\), \(k\cot(ka)=-\kappa\) (Eq. 22); analytic reference energies recomputed independently for the paper.

- **Classical reference methods:** matrix Numerov (fourth-order finite-difference generalized eigenproblem), a finite-difference method following Simos, and a shooting method.
- **Metrics:** eigenvalue values/errors in tables; wavefunction overlay plots for n=0..3; no eigenfunction overlap/fidelity metric, no uncertainty/calibration metrics.
- **Seeds/uncertainty:** No error bars, seed counts, or repetitions reported. **Number of random seeds per configuration:** Not reported in the accessible source.
- **Code/data availability:** `[Explicit]` "Data and code will be made available upon reasonable request." No public repository link.
- **Noise/OOD:** Not reported in the accessible source.

## Results (as reported)

### Harmonic oscillator (Table I)

- Exact: 0.500000, 1.500000, 2.500000, 3.500000.
- PINN: 0.500009, 1.500010, 2.500010, 3.500008 (absolute errors ~9 × 10⁻⁶ to 1 × 10⁻⁵).
- PIQNN: 0.500580, 1.500020, 2.500070, 3.500010 (errors ~1 × 10⁻⁵ to 5.8 × 10⁻⁴).
- Shooting: 0.499990, 1.499990, 2.499960, 3.499940; Matrix Numerov: 0.500020 for all four; Finite difference: 0.499980, 1.499902, 2.499745, 3.499510.
- `[Explicit]` The text states all approaches recover exact values to a few parts in 10⁴ or better; the PIQNN n=0 entry (5.8 × 10⁻⁴ absolute) is larger than that statement suggests.

### Infinite square well (Table II)

- Exact: 4.934802, 19.739209, 44.413220, 78.956835.
- PINN: 4.934899, 19.739101, 44.412971, 78.956360.
- PIQNN: 4.934898, 19.739132, 44.413147, **78.460274**.
- Matrix Numerov values match exact to the printed digits; finite difference: 4.934796, 19.739107, 44.412705, 78.955208; shooting matches exact to printed digits.
- **Extraction caveat:** The PIQNN n=4 value 78.460274 differs from exact 78.956835 by ≈0.63%, while the text says every method reproduces the analytic levels to within a few parts in 10⁴ "with the exception of one entry flagged in the note below". The flagged note is **not present in the accessible extracted text**. This table entry and note must be checked against the original PDF page before use.
- Plot caption/Fig. 9 vs text: the text says wavefunctions for "n=0,1,2,3" are compared; the infinite well labeling uses n=1..4 in the table. This is a minor indexing inconsistency to verify in the PDF.

### Finite square well (Table III)

- Exact (from transcendental equations): 0.966506, 3.850797, 8.600376, 15.095361.
- PINN: 0.961574, 3.830323, 8.555466, 15.019185.
- PIQNN: 0.961874, 3.830123, 8.554466, 15.018185.
- Matrix Numerov: 0.961352, 3.830400, 8.555426, 15.018557; Finite difference: 0.961331, 3.830262, 8.554923, 15.017236; Shooting: 0.961433, 3.830705, 8.556034, 15.019426.
- `[Explicit]` The text says the two neural solvers and three classical methods agree with one another to better than one part in 10³ and reproduce the analytic levels to within about half a percent; it says the origin of the small systematic offset is discussed in a note below. In the accessible extracted text, that note is **not present**, and the tabulated values are systematically ≈0.5% below the exact column even for the classical methods. Verify the table and note against the PDF.
- `[Explicit]` Claimed qualitative ranking: PIQNN converges more reliably on higher excited states; the authors state a quantitative landscape analysis (including barren plateaus) would be needed to make this rigorous.
- **Compute time:** Not reported in the accessible source.

## Limitations and Gaps

1. **No uncertainty quantification or calibration.** `[Explicit]` No predictive intervals, ensemble, NLL, coverage, or calibration metrics are reported.
2. **No sparse-parameter sampling.** `[Inferred]` Each potential is solved at fixed parameters; no learning curve over parameter-grid size, no extrapolation test.
3. **No potential perturbations or distribution shift.** `[Inferred]` Only three standard potentials at fixed settings are used.
4. **No multi-seed statistics.** `[Inferred]` Claimed superior PIQNN convergence on excited states is not accompanied by seed counts or success rates in the accessible text.
5. **No eigenfunction quantitative metrics.** `[Explicit]` Wavefunctions are compared visually; no fidelity/L2 table.
6. **Code/data not public.** `[Explicit]` Only "upon reasonable request."
7. **Table/note verification issues.** `[Explicit]` The caveats noted above mean exact numbers should be re-extracted from the PDF before citing.
8. **Not a parametric tracker.** `[Inferred]` The eigenvalue is a scalar per state; there is no continuous parameter λ as a network input and no tracking across parameter values.

## Evidence Assessment

- `[Explicit]` The composite loss is similar in spirit to other PINN eigen-solvers (residual + normalization + boundary + orthogonality) and uses a soft orthogonality penalty.
- `[Inferred]` The trial ansatz embeds substantial problem-specific structure (x factor, Gaussian decay); accuracy on these exactly solvable potentials does not imply generalization to arbitrary potentials without re-deriving the envelope.
- `[Inferred]` The strong claim that PIQNN is more robust for excited states is supported only by the fixed-parameter tables and visual comparisons; without seed statistics, it is a preliminary observation, not a reliability result.
- `[Inferred]` Relative to T5, the paper is useful as an adjacent deterministic benchmark rather than a direct novelty threat.

## T5 Relevance and Actionable Takeaways

- `[Inferred]` Not one of the three closest T5 papers: it has no parametric tracking, no sparse parameter sampling, no perturbations, and no calibrated UQ. It is an adjacent "PINN/PIQNN eigen-solver accuracy" paper.
- `[Recommendation]` Cite it in the broader landscape to show that classical vs quantum physics-informed eigensolvers are an active benchmark area, and to distinguish T5's reliability/calibration question from accuracy comparisons.
- `[Recommendation]` Use its composite loss as a reference for T5's baseline terms (residual, normalization, boundary, orthogonality), but not its ansatz-specific envelope.
- `[Recommendation]` Avoid repeating the paper's unresolved table/note discrepancies in T5 deliverables; if those numbers are ever cited, verify against the PDF first.

## Key Equations Verified in the Extracted PDF Text

- Eqs. (1)–(9) classical trial function, residual, composite loss; Eq. (15) PIQNN loss; Eq. (22) finite-well quantization conditions. `[Explicit]`
- Table values are from the extracted text; see extraction caveats above.

## Open Questions for T5

- Would the PIQNN vs PINN comparison change if both were trained with a parameter-conditioned input and evaluated on held-out λ?
- Is the apparent PIQNN advantage on higher states a seed-dependent optimization effect? (No seed statistics are reported.)
- How would uncertainty be defined for a quantum-circuit surrogate, and could it be calibrated? Not addressed.

## Access Notes

- Full text read from arXiv:2609.22189v1 PDF (20 pages). The paper is a preprint; no journal DOI was found. The title and metadata were verified via arXiv.
- No code was downloaded or run.
