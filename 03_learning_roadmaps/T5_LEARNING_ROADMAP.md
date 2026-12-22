# T5 বাংলা লার্নিং রোডম্যাপ

**T5 শিরোনাম:** *Uncertainty-Calibrated Reliability Assessment of Physics-Informed Eigenstate Tracking under Sparse Parameter Sampling and Potential Perturbations*

**সহজ ভাষায় T5:** একটি physics-informed neural network (PINN) যখন এক-মাত্রিক Schrödinger Hamiltonian-এর eigenvalue ও eigenstate শিখছে, তখন হাতেগোনা কয়েকটি parameter value দিয়ে প্রশিক্ষণ দিলে এবং পরে সম্ভাব্য (potential) সামান্য বদলে দিলে সেই ভবিষ্যদ্বাণী কতটা বিশ্বাসযোগ্য? বিশেষ করে, নেটওয়ার্কের "আমি কতটা নিশ্চিত" — এই দাবি কি সত্যিই ক্যালিব্রেটেড (calibrated), অর্থাৎ ৯০% আত্মবিশ্বাসের ব্যবধান দিলে বাস্তবে প্রায় ৯০% ক্ষেত্রে সত্য মান কি তার ভিতরে পড়ে? এবং eigenstate-এর identity (কোন state-টি follow করা হচ্ছে) ভুল হলে uncertainty কি তা আগে থেকে সংকেত দেয়?

> **গুরুত্বপূর্ণ সততা:** এই রোডম্যাপ একটি শেখার ও গবেষণা-পরিকল্পনার নথি। এটি কোনো পরীক্ষার ফল নয়, কোনো নতুন পদ্ধতির কার্যকারিতার প্রমাণ নয়, এবং novelty-এর দাবি নয়। T5-এর সাহিত্য-অডিট দেখায় যে parametric PINN eigenvalue surface, excited-state PINN, এবং symmetry breaking-এর মধ্যে eigenstate tracking ইতিমধ্যেই আছে; তাই T5-কে "প্রথম" বা "সম্পূর্ণ নতুন" বলে দাবি করা যাবে না।

---

## A. যাত্রা শুরু: T5-এর প্রশ্ন, সীমা ও এই রোডম্যাপের ব্যবহার

### A1. T5 আসলে কী চায়

T5 তিনটি জিনিস একসঙ্গে দেখতে চায়:

1. **Eigenstate tracking:** parameter \(\lambda\) বদলালে ground/excited eigenstate ও eigenvalue কীভাবে বদলায়, এবং নেটওয়ার্ক কি সঠিক state-টিকে ধরে রাখতে পারে (বিশেষত avoided crossing বা near-degeneracy-র কাছে)।
2. **Sparse parameter sampling:** পুরো \(\lambda\)-range জুড়ে অনেকগুলো point না দিয়ে মাত্র \(N_{\text{train}} = 5, 9, 17\) ইত্যাদি অল্প সংখ্যক \(\lambda\)-তে প্রশিক্ষণ দিলে মাঝের ও বাইরের point-এ ভবিষ্যদ্বাণী কতটা ভালো এবং uncertainty কতটা সৎ।
3. **Potential perturbation ও calibration:** প্রশিক্ষণের potential-family-এর বাইরে সামান্য perturbation (Gaussian bump, off-center bump, low-frequency cosine modulation) দিলে accuracy ও uncertainty calibration কীভাবে ভাঙে; ensemble-ভিত্তিক uncertainty কি failure আগে থেকে ধরতে পারে।

**T5-সংযোগ:** এই তিনটি প্রশ্নই এই রোডম্যাপের প্রতিটি section-এর শেষে "T5-সংযোগ" অংশে গেঁথে দেওয়া আছে; কোনো concept শুধু পরীক্ষার জন্য নয়, প্রতিটি concept T5-এর কোনো decision বা metric-এর সঙ্গে যুক্ত।

### A2. T5 যা *নয়*

- এটি নতুন deterministic 1D Schrödinger solver বানানোর প্রতিযোগিতা নয়। Wu et al. (2025), Mahmood et al. (2026a), Mattheakis et al. (2022) ইতিমধ্যেই উচ্চ-নির্ভুলতার deterministic সমাধান দেখিয়েছে।
- এটি "PINN-এ UQ প্রথমবার" এমন দাবি নয়। Raissi et al. (2017) UQ-র অভাব স্বীকার করলেও পরবর্তীতে অনেক PINN-UQ কাজ হয়েছে; T5-এর লক্ষ্য নির্দিষ্ট: **eigenstate tracking-এর reliability ও calibration**।
- এটি বাস্তব quantum dot, nuclear, বা quarkonium-এর উপরে সরাসরি দাবি নয়; T5-এর প্রস্তাবিত ডেটা synthetic 1D benchmark।

**T5-সংযোগ:** এই সীমাগুলো মনে রেখে T5-এর contribution হবে একটি পরিমিত reliability/calibration evaluation—নতুন architecture বা "first" দাবি নয়।

**সাধারণ ভুল ধারণা:** "T5-এর novelty মানে নতুন architecture।" — না; T5-এর সম্ভাব্য অবদান একটি পরিমাপযোগ্য reliability/calibration protocol ও empirical benchmark হতে পারে, যা novelty-অডিট পাশ করার পরেই দাবি করা যাবে।

**অনুশীলন:** নিজের ভাষায় ৩ বাক্যে T5-এর research question লেখো, যেখানে "calibration", "sparse sampling", এবং "perturbation" শব্দ তিনটি থাকবে।

**সম্পর্কিত পেপার:** Vitoria et al. (2026); Mattheakis et al. (2022); Wu et al. (2025); Mahmood et al. (2026b); Lakshminarayanan et al. (2017); Raissi et al. (2017)।

### A3. রোডম্যাপের মানচিত্র

| Section | বিষয় | T5-এ কেন দরকার |
|---|---|---|
| B | কোয়ান্টাম ও স্পেকট্রাল ভিত্তি | eigenstate, eigenvalue, gap, perturbation-এর ভাষা |
| C | নিউমেরিক্যাল রেফারেন্স ও ডেটা | ground truth, convergence, sparse split |
| D | PINN ও নিউরাল সলভার | residual loss, hard constraint, optimization |
| E | ভ্যারিয়েশনাল ও ট্র্যাকিং পদ্ধতি | Rayleigh–Ritz, projection, overlap diagnostic |
| F | Sparse sampling ও generalization | interpolation/extrapolation, OOD |
| G | Uncertainty ও calibration | ensemble, NLL, coverage, ECE, conformal |
| H | T5 পরীক্ষা-নকশা | baseline, ablation, metric, go/no-go |
| I | মাস্টারি যাচাই | ১০ conceptual + ৫ practical প্রশ্ন ও রুব্রিক |

---

## B. কোয়ান্টাম মেকানিক্স ও স্পেকট্রাল ভিত্তি

### B1. Time-independent Schrödinger equation ও Hamiltonian

**ধারণা:** এক-মাত্রিক, এক-কণা ব্যবস্থার stationary state \(\psi(x)\) ও শক্তি \(E\) নিচের সমীকরণ মেনে চলে:

\[
\hat H \psi_n(x)=E_n\psi_n(x),\qquad
\hat H=-\frac{\hbar^2}{2m}\frac{d^2}{dx^2}+V(x;\lambda).
\]

এখানে \(\lambda\) হলো Hamiltonian-এর একটি বাহ্যিক parameter (যেমন well-এর tilt, double-well-এর asymmetry, বা perturbation strength)। T5-এর synthetic baseline-এ \(\hbar=m=1\) ধরা যেতে পারে, যাতে সমীকরণটি দাঁড়ায়

\[
\left[-\frac12\frac{d^2}{dx^2}+V(x;\lambda)\right]\psi_n=E_n\psi_n.
\]

**উদাহরণ:** সসীম ব্যবধানে (\(-L\le x\le L\)) Dirichlet boundary \(\psi(\pm L)=0\) এবং double-well potential

\[
V(x;\lambda)=A\left[\left(\frac{x}{a}\right)^2-1\right]^2+\lambda\frac{x}{a}
\]

নিলে \(\lambda=0\)-তে দুটি নিচু state একটি **small-gap tunneling doublet** হয়: Phase-1 numerical check অনুযায়ী \(E_1-E_0\approx0.0686\) (exact degeneracy নয়; পরবর্তী gap \(E_2-E_1\approx2.404\)), এবং \(|\lambda|\) বাড়লে তাদের character মিশে যায়। T5-এর prototype-এ এমন family ব্যবহার করা যেতে পারে, তবে চূড়ান্ত design-এ reference-validated হতে হবে।

**T5-সংযোগ:** T5-এর প্রতিটি prediction-এ \(\psi_\theta(x;\lambda)\) ও \(E_\theta(\lambda)\) (অথবা \(E_\theta\) head) এই সমীকরণেরই approximate সমাধান; boundary condition ও normalization না মিললে uncertainty-এর অর্থই থাকে না।

**সাধারণ ভুল ধারণা:**
- "Schrödinger equation শুধু ground state-এর জন্য।" — না; excited state ও continuum-ও একই operator-এর eigenproblem।
- "\(\lambda\) শুধু একটি ইনপুট; এর ভৌত অর্থ দরকার নেই।" — T5-এ \(\lambda\)-এর ভৌত অর্থ (tilt, defect strength, coupling) থাকা দরকার, নইলে perturbation-এর ব্যাখ্যা অস্পষ্ট হয়।
- "Atomic units মানে ধ্রুবকগুলো অপ্রাসঙ্গিক।" — একক বদলালে numerical scale ও loss weight বদলায়; documenting করা জরুরি।

**অনুশীলন:** একটি 1D infinite well-এর \(V(x;\lambda)\) লিখে দেখাও \(\lambda\) কীভাবে spectrum বদলায় (যেমন \(V(x;\lambda)=V_0(1+\lambda\cos(\pi x/L))\))।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Sec. 2; Raissi et al. (2017), Sec. 2; Wu et al. (2025), Sec. II।

### B2. Inner product, normalization, phase ও overlap

**ধারণা:** দুইটি wavefunction-এর overlap

\[
\langle \phi\mid\psi\rangle=\int \phi^*(x)\psi(x)\,dx,
\]

Normalization \(\langle\psi|\psi\rangle=1\)। Real eigenfunction-এর ক্ষেত্রে \(\psi\to -\psi\) একই ভৌত অবস্থা বোঝায়; complex ক্ষেত্রে global phase \(e^{i\theta}\) অপরিবর্তিত থাকে। তাই direct sign-sensitive L2 distance-এর বদলে **fidelity** ব্যবহার করা ভালো:

\[
F(\psi,\psi_{\rm ref})=|\langle\psi|\psi_{\rm ref}\rangle|^2,\qquad
1-F=\text{infidelity}.
\]

**উদাহরণ:** যদি \(\psi_\theta=-\psi_{\rm ref}\), তবে \(\|\psi_\theta-\psi_{\rm ref}\|_2\) বড়, কিন্তু \(F=1\)। তাই sign convention না মিলিয়ে L2 error রিপোর্ট করলে ভুল সিদ্ধান্ত আসতে পারে।

**T5-সংযোগ:** T5-এর "eigenstate tracking সঠিক কি না" মাপার মূল metric হলো \(1-F\) এবং branch identity (নিচের B4/E4 দেখো)। Energy error কম কিন্তু \(F\) খারাপ — এমন case T5-এর একটি failure mode।

**সাধারণ ভুল ধারণা:** "Energy মিলে গেলেই wavefunction মিলে গেছে।" — না; degeneracy বা avoided crossing-এর কাছে ভুল combination-ও একই energy দিতে পারে।
- "Phase convention গুরুত্বপূর্ণ নয়, তাই L2 error ব্যবহার করলে সমস্যা নেই।" — gauge-invariant evaluation-এ phase-aware comparison বা \(F\) দরকার।

**অনুশীলন:** দেখাও যে \(F\in[0,1]\) এবং normalization \(\langle\psi|\psi\rangle=1\) হলে Cauchy–Schwarz inequality থেকে \(F\le1\)।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Eqs. (34), (36), (37); Wu et al. (2025), Eq. (26)।

### B3. Rayleigh quotient ও variational principle

**ধারণা:** যেকোনো normalizable trial function \(\psi\)-এর জন্য

\[
E[\psi]=\frac{\langle\psi|\hat H|\psi\rangle}{\langle\psi|\psi\rangle}
=\frac{\int\left[\frac{\hbar^2}{2m}|\psi'|^2+V|\psi|^2\right]dx}{\int|\psi|^2dx}.
\]

Variational principle বলে \(E[\psi]\ge E_0\) (ground-state energy), এবং সমতা কেবল তখনই যখন \(\psi\) প্রকৃত ground state। Excited state \(\psi_n\)-এর জন্য Rayleigh quotient minimize করতে হলে নিচের state-গুলোর সঙ্গে orthogonality আরোপ করতে হয়।

**উদাহরণ:** infinite well-এ \(\psi(x)=\sin(\pi(x+L)/(2L))\) দিলে \(E=\pi^2/(8L^2)\) (units \(\hbar=m=1\), interval length \(2L\)) — সঠিক ground energy। একই ভঙ্গিতে ভুল node সংখ্যা হলে energy বেশি আসে।

**T5-সংযোগ:** T5-এর baseline-এ energy head \(E_\theta(\lambda)\) ও Rayleigh-quotient estimate \(\langle\hat H\rangle_\theta\) দুটোই রাখা যেতে পারে; Mattheakis et al.-এর মতো energy head কখনো reference-এর নিচে চলে যেতে পারে, যা variational diagnostic-এর প্রয়োজন বোঝায়।

**সাধারণ ভুল ধারণা:** "Rayleigh quotient সবসময় সঠিক eigenvalue দেয়।" — না, এটি upper bound দেয়; excited state-এ lower-state contamination থাকলে ভুল state-এর energy-ও দিতে পারে।
- "Rayleigh quotient minimize করলেই excited state পাওয়া যায়।" — না; projection বা orthogonality ছাড়া ground state-এ collapse করে (Vitoria et al.-এর 1D n=5 baseline দেখো)।

**অনুশীলন:** প্রমাণ করো যে scaling \(\psi\to c\psi\) করলে Rayleigh quotient অপরিবর্তিত থাকে; এতে normalization-এর ভূমিকা ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Eqs. (5), (11)–(13); Mattheakis et al. (2022), Sec. 2; Wu et al. (2025), Eq. (26)।

### B4. Spectrum, gap, degeneracy ও avoided crossing

**ধারণা:** সাজানো eigenvalue \(E_0<E_1<E_2<\cdots\)-এর মধ্যে \(E_1-E_0\) হলো gap। **Degeneracy** তখনই যখন দুইটি independent eigenstate-এর energy সমান (যেমন square well-এ (1,2) ও (2,1) mode)। **Avoided crossing** তখনই যখন একটি parameter \(\lambda\) বদলালে দুইটি branch কাছাকাছি আসে, কিন্তু same symmetry-এর কারণে মিশে যায় এবং gap শূন্য না হয়ে minimum-এর কাছে গিয়ে আবার দূরে সরে যায়; branch-এর character (modal weight) বিনিময় হতে পারে।

**উদাহরণ:** two-level toy model

\[
H(\lambda)=\begin{pmatrix}\epsilon_1(\lambda)&v\\ v&\epsilon_2(\lambda)\end{pmatrix},\qquad
E_\pm(\lambda)=\frac{\epsilon_1+\epsilon_2}{2}\pm\sqrt{\left(\frac{\epsilon_1-\epsilon_2}{2}\right)^2+v^2}.
\]

\(\epsilon_1=\epsilon_2\) হলে gap \(2|v|\); \(\lambda\) বদলে \(\epsilon_1-\epsilon_2\) শূন্য পার হলে branch character বদলায়, যদিও ordered index একই থাকে। Vitoria et al.-এর (1,2)/(2,1) avoided crossing ঠিক এই ধারণার multidimensional সংস্করণ।

**T5-সংযোগ:** T5-এর hardest test region হলো avoided crossing/minimum-gap region, কারণ সেখানে energy error ছোট হলেও eigenstate character ভুল হতে পারে এবং ensemble uncertainty-ও সঠিকভাবে failure signal দেয় কি না তা পরীক্ষা করা দরকার।

**সাধারণ ভুল ধারণা:** "Eigenvalue index ধরে রাখলেই state track করা হয়।" — না; avoided crossing-এ index একই থাকলেও modal character বদলায়। এটিই Vitoria et al.-এর মূল বার্তা।
- "সব degeneracy symmetry ভাঙলেই lift হয়।" — amplitude/perturbation-এর উপর নির্ভর করে; symmetry-adapted basis না মিললে generic subspace method unstable হতে পারে।

**অনুশীলন:** উপরের two-level model-এ \(v=0.1\), \(\epsilon_1(\lambda)=-\lambda\), \(\epsilon_2(\lambda)=\lambda\) নিয়ে minimum gap ও corresponding eigenvector-এর character plot করো।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Sec. 3.2–3.6; Mattheakis et al. (2022), Sec. 1।

### B5. Potential perturbation ও parameter family

**ধারণা:** Potential-কে দুইভাবে বদলানো যায়: (i) একটি নিয়ন্ত্রিত parameter \(\lambda\) দিয়ে family \(V(x;\lambda)\), (ii) প্রশিক্ষণের family-এর বাইরে একটি perturbing field \(\delta W(x)\):

\[
V_{\rm test}(x;\lambda,\delta)=V(x;\lambda)+\delta W(x).
\]

Perturbation-এর উদাহরণ: localized Gaussian bump (T5-এর P1/P2-এর ভিত্তি)

\[
W(x)=\exp\left[-\frac{(x-x_0)^2}{2s^2}\right],
\]

অথবা low-frequency even modulation \(W(x)=\cos(\pi x/L)\) (T5-এর P3)। Linear tilt \(W(x)=x/L\)-ও সাধারণ উদাহরণ, তবে T5-এর training family-তে tilt ইতিমধ্যে \(\lambda\)-এর মাধ্যমে আছে; তাই T5-এর test perturbations-এ সেটি আলাদা করে নেওয়া হয়নি। First-order perturbation theory বলে

\[
\Delta E_n\approx \delta\,\langle n|W|n\rangle,
\]

কিন্তু avoided crossing-এর কাছে degenerate perturbation theory দরকার; তখন eigenstate-ও মিশে যায়।

**উদাহরণ:** double well-এর কেন্দ্রে একটি ছোট Gaussian bump দিলে দুটি নিচু state-এর gap বাড়তে পারে; off-center bump দিলে asymmetry বেড়ে localized character তৈরি হয়।

**T5-সংযোগ:** T5-এর "potential perturbation" কেবল noise নয় — এটি Hamiltonian-এর distribution shift। Training-এ শুধু clean \(V(x;\lambda)\) দিলে test-এ \(\delta W(x)\) এলে uncertainty কি বাড়ে ও calibrated থাকে, সেটাই T5-এর মূল প্রশ্ন।

**সাধারণ ভুল ধারণা:** "Perturbation মানে ডেটাতে noise।" — না; এখানে physics-ই বদলাচ্ছে, ডেটা নয়। Uncertainty-এর behavior আলাদা হতে পারে।
- "ছোট \(\delta\) মানে ছোট error।" — avoided crossing বা degeneracy-র কাছে ছোট perturbation ও বড় পরিবর্তন আনতে পারে।

**অনুশীলন:** Gaussian bump-এর জন্য first-order energy shift \(\langle n|W|n\rangle\)-এর integral লিখে qualitatively বলো \(\delta\) বাড়লে gap বাড়বে না কমবে।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Eqs. (19), (38); Mahmood et al. (2026b) (potential-model তুলনা); T5-এর প্রস্তাবিত synthetic design।

---

## C. নিউমেরিক্যাল রেফারেন্স ও ডেটা তৈরি

### C1. Finite-difference discretization ও matrix eigenvalue problem

**ধারণা:** \([-L,L]\)-কে \(N\)টি interior grid point \(x_i=-L+i\Delta x\), \(i=1,\ldots,N\), এবং দুই প্রান্ত \(x_0=-L\), \(x_{N+1}=L\) দিয়ে ভাগ করো; \(\Delta x=2L/(N+1)\)। Dirichlet BC \(\psi_0=\psi_{N+1}=0\) ধরে interior point \(i=1,\ldots,N\)-এর জন্য central difference:

\[
\psi''(x_i)\approx\frac{\psi_{i+1}-2\psi_i+\psi_{i-1}}{\Delta x^2}.
\]

তাহলে \(\hat H\psi=E\psi\) দাঁড়ায় \(N\times N\) matrix equation \(A\mathbf\psi=E\mathbf\psi\), যেখানে

\[
A_{ii}=\frac{\hbar^2}{m\Delta x^2}+V(x_i;\lambda),\qquad
A_{i,i\pm1}=-\frac{\hbar^2}{2m\Delta x^2}.
\]

`scipy.linalg.eigh` (dense) বা `scipy.sparse.linalg.eigsh` (sparse) দিয়ে eigenvalue/vector বের করা যায়। T5-এর reference-এ \(N=2400\) interior point ও dense `scipy.linalg.eigh` প্রস্তাবিত (Phase-1 check: \(N=1200\) vs \(2400\)-এর median energy difference \(1.5\times10^{-5}\), যা G1-এর \(<10^{-5}\) শর্ত পূরণ করে না; \(N=2400\) vs \(4800\)-এ median \(3.76\times10^{-6}\), pass)। higher-order বা sine-basis spectral method ব্যবহার করলে লেবেল করতে হবে।

**উদাহরণ:** \(\hbar=m=1\), \(L=6\), \(N=2400\) interior point হলে \(\Delta x=12/2401\approx0.005\) (\(N=1200\)-এ প্রায় 0.01, \(N=600\)-এ প্রায় 0.02); infinite well-এর ground energy \(E_0=\pi^2/(2(2L)^2)\)-এর সঙ্গে তুলনা করে discretization error মাপা যায়।

**T5-সংযোগ:** T5-এর সব error metric, calibration label ও failure threshold এই reference solver-এর accuracy-র উপর দাঁড়িয়ে; reference-ই যদি ভুল হয়, uncertainty-র মূল্যায়ন অর্থহীন।

**সাধারণ ভুল ধারণা:** "Grid যত সূক্ষ্ম তত ভালো, convergence check দরকার নেই।" — না; numerical error আর floating-point roundoff-এর মধ্যে trade-off আছে, এবং \(N\) বদলালে eigenvalue কত বদলায় তা রিপোর্ট করা দরকার।
- "Boundary condition স্বয়ংক্রিয়ভাবে প্রয়োগ হবে।" — না; matrix-এ \(\psi_0=\psi_N=0\) স্পষ্টভাবে বসাতে হয়।

**অনুশীলন:** একটি 1D harmonic oscillator-এর জন্য \(N=100,200,400\)-এর ground energy হিসাব করে relative error-এর convergence order \((\propto \Delta x^2)\) যাচাই করো।

**সম্পর্কিত পেপার:** Mahmood et al. (2026a), Sec. II.A ও Eq. (20); Wu et al. (2025), Eqs. (2)–(6); Mahmood et al. (2026b), Appendix A।

### C2. Convergence, reference error budget ও validation

**ধারণা:** Define

\[
\epsilon_{\rm grid}(N)=\frac{|E^{(N)}-E^{(N_{\rm ref})}|}{|E^{(N_{\rm ref})}|},
\qquad
1-F^{(N,N_{\rm ref})}=1-|\langle \psi^{(N)}|\psi^{(N_{\rm ref})}\rangle|^2.
\]

দুইটি ভিন্ন \(N\)-এর eigenvectors-এর overlap তুলনা করার সময় sign ambiguity যাতে না আসে সেজন্য \(F\) ব্যবহার করো। Domain size (\(L\)) এবং grid spacing (\(\Delta x\)) দুটোই আলাদাভাবে যাচাই করা উচিত; continuum-এর কাছাকাছি যেতে \(\Delta x\to0\) এবং \(L\to\infty\) উভয়ই দরকার (bound state-এর decay অনুযায়ী)।

**উদাহরণ:** Vitoria et al. তাদের ellipse reference-এ 101×101 থেকে 151×151/201×201 grid-এ eigenvalue-এর পরিবর্তন 0.37%/0.19% পর্যন্ত রিপোর্ট করেছে; Mahmood et al. (2026b) N=3000→6000-এ 0.01 MeV-এর কম পরিবর্তন দেখেছে। T5-এর Phase-1 check-এ \(N=1200\) vs \(2400\)-এর median relative energy difference \(1.5\times10^{-5}\) (\(<10^{-5}\) fail), আর \(N=2400\) vs \(4800\)-এ median \(3.76\times10^{-6}\) ও max \(7.17\times10^{-6}\) (pass)। এর মানে reference-এর নিজের error budget রিপোর্ট করা বাধ্যতামূলক।

**T5-সংযোগ:** T5-এর synthetic dataset তৈরির প্রথম ধাপ হলো reference convergence certificate: dense \(\lambda\)-grid ও প্রতিটি perturbation family-তে median/worst-case grid error নির্দিষ্ট tolerance-এর নিচে আছে বলে দেখানো। এই tolerance-এর চেয়ে ছোট error-কে T5 আলাদা করে ব্যাখ্যা করতে পারবে না।

**সাধারণ ভুল ধারণা:** "একবার accuracy দেখালেই reference ঠিক।" — না; reference-এর convergence না দেখালে calibration-এর residual systematic bias হতে পারে।
- "Eigenvalue convergence দেখলেই eigenfunction convergence প্রমাণিত।" — না; বিশেষত degeneracy-র কাছে square well-এর eigenfunction convergence যাচাই করা কঠিন; eigenfunction-এর overlap/derivative convergence আলাদা করে দেখা উচিত।

**অনুশীলন:** দুটি ভিন্ন \(N\)-এ reference solver চালিয়ে energy error ও \(1-F\) একই সাথে রিপোর্ট করো; দেখো energy error ছোট হলেও eigenfunction error বড় হতে পারে কি না (বিশেষত degeneracy-র কাছে)।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Sec. 2.4, 3.5, 3.6; Mahmood et al. (2026b), Appendix A; Mahmood et al. (2026a), Sec. II.A।

### C3. Synthetic data splits: sparse train, calibration, test, OOD

**ধারণা:** T5-এর মূল design premise হলো physics-only training-এ কোনো labeled target লাগে না, কিন্তু UQ calibrate করতে reference-এর দরকার। তাই ডেটাকে চার ভাগে ভাগ করতে হবে:

| Split | কী থাকে | উদ্দেশ্য | নিয়ম |
|---|---|---|---|
| **Train λ** | অল্প কয়েকটি \(\lambda\) মান (যেমন \(N_{\text{train}}=5,9,17\)), physics loss only | PINN ensemble প্রশিক্ষণ | test/calibration \(\lambda\) এখানে নয় |
| **Calibration λ** | train-এর বাইরে আলাদা \(\lambda\) (প্রস্তাব: 16টি, spacing 0.1); reference energy/eigenfunction | variance scaling বা split-conformal quantile | test-এ ব্যবহার নিষিদ্ধ |
| **In-distribution test λ** | train range \([-0.8,0.8]\)-এ spacing 0.01-এর ঘন grid; train/cal \(\lambda\) বাদে | interpolation accuracy/calibration | calibration-এর জন্য নয় |
| **OOD / perturbation test** | extrapolation \(\lambda\in[-1.0,-0.9]\cup[0.9,1.0]\) এবং perturbation \(V(x;\lambda)+\delta W(x)\), \(\delta\in\{0.05,0.10,0.20\}\) | shift robustness | training-এ কখনো নয় |

**উদাহরণ:** train \(\lambda\in\{-0.8,-0.4,0,0.4,0.8\}\) (\(N_{\rm train}=5\)); calibration \(\lambda\in\{-0.75,-0.65,\ldots,0.75\}\) (16 point); in-distribution test \([-0.8,0.8]\)-এ spacing 0.01 (train/cal বাদে); OOD test \(\lambda\in[-1.0,-0.9]\cup[0.9,1.0]\); perturbation base \(\lambda\in\{-0.775,-0.725,\ldots,0.775\}\) (32 point) × P1/P2/P3 × \(\delta\in\{0.05,0.10,0.20\}\)। সংখ্যাগুলো প্রস্তাবিত design; চূড়ান্ত মান reference/validation দেখে freeze হবে।

**T5-সংযোগ:** leakage-মুক্ত এই split ছাড়া calibration metric (coverage/ECE) অর্থহীন। বিশেষত calibration-এ ব্যবহৃত reference eigenvalue test-এ ব্যবহার করলে "calibrated" ফল কৃত্রিমভাবে ভালো আসবে।

**সাধারণ ভুল ধারণা:** "Train-এ physics loss, তাই reference data ব্যবহার করলেই leakage হয় না।" — calibration/test reference সম্পূর্ণভাবে আলাদা হতে হবে; training loss-এ reference ব্যবহার না করলেও calibration set test-এর সঙ্গে share করা যাবে না।
- "Randomly splitting \(\lambda\)-grid ঠিক আছে।" — না; spatial/spacing correlation থাকায় random split-এ কাছাকাছি \(\lambda\) train ও test-এ পড়তে পারে; T5-এ block/interpolation design ভালো।

**অনুশীলন:** একটি 2D টেবিল বানাও যেখানে row = \(\lambda\) value, column = split (train/cal/test/OOD), এবং দেখাও কোনো cell দ্বৈতভাবে ব্যবহৃত হয়নি।

**সম্পর্কিত পেপার:** Vitoria et al. (2026) seed protocol; T5-এর প্রস্তাবিত ডেটা সেকশন; Lakshminarayanan et al. (2017) train/test/OOD distinction।

---

## D. PINN ও নিউরাল সলভার

### D1. MLP, activation, Fourier features ও automatic differentiation

**ধারণা:** একটি multilayer perceptron (MLP) ইনপুট \(z=(x,\lambda)\)-কে কয়েকটি affine + nonlinear layer দিয়ে output \(u_\theta(z)\)-তে ম্যাপ করে:

\[
h^{(0)}=z,\quad h^{(\ell)}=\sigma(W^{(\ell)}h^{(\ell-1)}+b^{(\ell)}),\quad
u_\theta=W^{(L)}h^{(L-1)}+b^{(L)}.
\]

Activation হিসেবে tanh সাধারণ, কারণ এর প্রথম ও দ্বিতীয় derivative সর্বত্র সংজ্ঞায়িত (ReLU-র দ্বিতীয় derivative প্রায় সব জায়গায় zero, যা Schrödinger residual-এর জন্য অনুপযোগী)। উচ্চ frequency/oscillatory eigenstate শিখতে Fourier features \([\sin(2\pi k x),\cos(2\pi k x)]\) ইনপুটে যোগ করা যায় (Vitoria et al.-ও Fourier features ব্যবহার করেন; T5 baseline-এ এটি একটি optional ablation)।

**Automatic differentiation:** \(\psi_\theta\), \(\partial_x\psi_\theta\), \(\partial_{xx}\psi_\theta\) নেটওয়ার্কেরই computational graph থেকে exact (up to floating point) বের করা যায়; finite difference লাগে না। T5-এ energy prediction-এর ক্ষেত্রেও \(\partial_\lambda E_\theta\) দরকার হতে পারে (যেমন force বা sensitivity)।

**উদাহরণ:** এক-স্তরের tanh unit \(u(x)=\tanh(wx+b)\)-এর জন্য \(\partial_x u=w(1-u^2)\) এবং \(\partial_{xx}u=-2w^2u(1-u^2)\); autograd এই দুই derivative analytical form-এর সঙ্গে মিলিয়ে দেয়, কিন্তু network finite width হলে true eigenfunction থেকে approximation error থেকে যায়।

**T5-সংযোগ:** T5-এর PINN baseline-এ MLP input অবশ্যই \((x,\lambda)\) হবে যাতে একটি model একসঙ্গে সব \(\lambda\) শেখে; শুধু \(x\) নিলে প্রতিটি \(\lambda\)-তে আলাদা model লাগবে, যা sparse tracking প্রশ্নটাকেই বদলে দেবে।

**সাধারণ ভুল ধারণা:** "Fourier features যত বেশি তত ভালো।" — না; বেশি frequency noise/ill-conditioning বাড়াতে পারে; ablation দরকার।
- "Autograd exact derivative দেয়, তাই numerical error নেই।" — network approximation error থেকে যায়; autograd শুধু differentiation error কমায়।

**অনুশীলন:** একটি 1-hidden-layer tanh network-এ \(\partial_{xx}u_\theta\)-এর analytical expression (chain rule) লিখে দেখাও autograd কীভাবে সেটি compute করে।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Sec. 2.4; Raissi et al. (2017), Sec. 2; Mattheakis et al. (2022), Sec. 2; Wu et al. (2025), Sec. II.B।

### D2. Residual loss, collocation, boundary, normalization ও orthogonality

**ধারণা:** একটি physics-informed loss-এর সাধারণ উপাদান:

\[
\mathcal L=
\lambda_{\rm PDE}\frac1{N_f}\sum_{i=1}^{N_f}
\left|\hat H_\lambda\psi_\theta(x_i;\lambda_i)-E_\theta(\lambda_i)\psi_\theta(x_i;\lambda_i)\right|^2
+\lambda_{\rm norm}\mathcal L_{\rm norm}
+\lambda_{\rm bc}\mathcal L_{\rm bc}
+\lambda_{\rm orth}\mathcal L_{\rm orth}.
\]

Collocation point \(x_i\)-তে residual শূন্য হলে PDE সন্তুষ্ট; কিন্তু normalization ও orthogonality ছাড়া trivial \(\psi=0\) বা lower-state collapse হতে পারে। \(N_f\) বাড়ালে residual estimate ভালো হয়, কিন্তু compute বাড়ে।

**উদাহরণ:** infinite well-এ hard Dirichlet \(\psi_\theta=B(x)u_\theta\), \(B(x)=1-(x/L)^2\), দিলে \(\mathcal L_{\rm bc}\) লাগে না; normalization \(\left(\int|\psi_\theta|^2dx-1\right)^2\) এবং excited state-এর জন্য \(\sum_{j<n}|\langle\psi_\theta|\psi_j\rangle|^2\) লাগে। Vitoria et al.-এর soft-orthogonality baseline Eq. (14) ঠিক এই গঠন।

**T5-সংযোগ:** T5-এর baseline loss-এ residual + normalization + hard boundary থাকবে; excited state track করতে চাইলে orthogonality/projection দরকার; loss weights-এর sensitivity একটি planned ablation।

**সাধারণ ভুল ধারণা:** "Residual শূন্য হলেই eigenstate সঠিক।" — না; residual-এর অনেক local minimum ও শূন্য-নয় এমন solution থাকতে পারে; Vitoria et al.-এর residual PINN শুধু informed initialization-এ n=5 পেয়েছে (20/20), wide-এ 1/20, misleading-এ 0/20।
- "Normalization loss সবসময় সহজে সন্তুষ্ট হয়।" — না; amplitude scaling residual-এর সঙ্গে সংঘর্ষে যেতে পারে; hard constraint বা পর্যাপ্ত weight দরকার।

**অনুশীলন:** hard Dirichlet \(B(x)=1-(x/L)^2\) ব্যবহার করে একটি 1D infinite well-এর জন্য normalization-error ও energy-error-এর মধ্যে সম্পর্ক qualitative ভাবে আঁকো।

**সম্পর্কিত পেপার:** Raissi et al. (2017), Eq. (4); Vitoria et al. (2026), Eqs. (7)–(14); Mahmood et al. (2026a), Eqs. (5)–(9); Wu et al. (2025), Eqs. (18)–(22)।

### D3. Hard vs soft constraints; trial function-এর structure

**ধারণা:** Soft constraint মানে boundary/BC/orthogonality loss penalty হিসেবে যোগ করা; hard constraint মানে ansatz-এর ভিতরেই শর্তটি বসিয়ে দেওয়া, যেমন \(\psi_\theta=B_\Omega(x)u_\theta(x)\) যেখানে \(B_\Omega|_{\partial\Omega}=0\)। Hard constraint optimization সহজ করে, কিন্তু ভুল boundary form/problem-specific template দিলে generalization নষ্ট হতে পারে। Mattheakis et al.-এর LCAO embedding ও inversion symmetry hard prior-এর উদাহরণ; Vitoria et al.-এর \(B_\Omega\) hard Dirichlet-এর উদাহরণ।

**উদাহরণ:** 1D infinite well-এ \(\psi_\theta(x)=B(x)u_\theta(x)\), \(B(x)=1-(x/L)^2\) hard BC; একই সমস্যায় শুধু boundary penalty \(\lambda_{\rm bc}|\psi_\theta(\pm L)|^2\) soft BC-র তুলনায় hard form boundary residual শূন্য রাখে, কিন্তু MLP-কে শুধু interior shape শিখতে হয়।

**T5-সংযোগ:** T5-এর simplest baseline-এ hard Dirichlet use করা যুক্তিযুক্ত (known boundary, কম hyperparameter)। কিন্তু T5-এর conclusion-এ বলতে হবে ফলাফলগুলো এই boundary choice-এর উপর নির্ভরশীল; ভিন্ন BC/periodic/radial ক্ষেত্রে সরাসরি দাবি করা যাবে না।

**সাধারণ ভুল ধারণা:** "Hard constraint থাকলে physics শেখার দরকার নেই।" — না; hard constraint শুধু boundary মেনে চলে, PDE residual ও excited-state character এখনও শিখতে হয়।

**অনুশীলন:** periodic BC-তে hard trial function কীভাবে বানানো যায় (যেমন \(\psi_\theta(x)=\sum_{k=0}^{K}[a_k\cos(2\pi kx/L)+b_k\sin(2\pi kx/L)]\)) ভাবো এবং তার সীমা লেখো।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Eqs. (7)–(10), (23)–(25); Mattheakis et al. (2022), Eq. (2); Mahmood et al. (2026a), Eq. (1)।

### D4. Optimization: Adam, L-BFGS, spectral bias, local minima, seeds

**ধারণা:** PINN loss nonconvex; Adam (stochastic/adaptive) প্রাথমিক training-এ ভালো, L-BFGS (full-batch quasi-Newton) পরের refinement-এ ভালো। Learning rate schedule, epochs, restarts, gradient clipping, loss weighting ফলাফল বদলায়। Neural network-এর spectral bias-এর কারণে উচ্চ frequency mode শিখতে দেরি হয়; Fourier features বা curriculum সাহায্য করতে পারে। Local minima-তে excited state ভুল node/branch-এ আটকে যেতে পারে (Mahmood et al. 2026b-তে 2/5 charmonium 2S runs 4.3–5.2 MeV উপরে আটকে গেছে)। Fixed-budget ensemble-এ update নিয়ম:

\[
\theta_{t+1}=\theta_t-\eta_t\,\widehat{\nabla}_\theta\mathcal L(\theta_t),
\qquad
\mathcal L=\mathcal L_{\rm res}+\lambda_{\rm norm}\mathcal L_{\rm norm}+\lambda_{\rm orth}\mathcal L_{\rm orth}.
\]

**T5-সংযোগ:** T5-এর ensemble-এর সদস্যগুলোকে শুধু ভিন্ন seed দিয়ে train করলেও variance-এর একটি বড় অংশ optimization/local-minimum variability থেকে আসবে; তাই T5-কে training budget, restarts, learning-rate schedule, early stopping সব সদস্যের জন্য একই রাখতে হবে (fair ensemble) এবং seed variability-কে আলাদা করে report করতে হবে।

**উদাহরণ:** একই architecture ও budget-এ দুইটি seed-এর একটি charmonium 2S run 4.3 MeV উপরে displacement-এ আটকে গেলে সদস্য-দুটি energy-তে ভিন্ন হবে; ensemble variance সেই optimization-বিচ্যুতি ধরে, কিন্তু calibration ছাড়া বলা যাবে না যে সেটি সঠিক predictive uncertainty।

**সাধারণ ভুল ধারণা:** "একটি ভালো seed পাওয়া গেলে method কাজ করে।" — না; multi-seed success rate ও failure mode দরকার; Vitoria et al.-এর 20/50 seeds এবং Mahmood et al. (2026b)-এর 5 seeds-এর সীমা দেখো।
- "Ensemble variance মানেই uncertainty।" — না; variance অংশত optimization noise; calibration ছাড়া ব্যাখ্যা করা যায় না (Section G দেখো)।

**অনুশীলন:** একই architecture-এ ৫টি ভিন্ন seed-এ train করে energy error-এর distribution আঁকো; দেখো কোনো seed local minimum-এ আটকে যায় কি না।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Tables 3–5; Mahmood et al. (2026b), Sec. 6.3; Raissi et al. (2017), Sec. 2 (L-BFGS); Lakshminarayanan et al. (2017) (independent initialization)।

### D5. Parameter-conditioned PINN: energy head বনাম Rayleigh quotient

**ধারণা:** Parametric surrogate শিখতে ইনপুটে \(\lambda\) যোগ করো: \(\psi_\theta(x,\lambda)\), এবং eigenvalue দুইভাবে output করা যায়:

1. **Separate energy head:** \(E_\theta(\lambda)\) (শুধু \(\lambda\)-এর function, যেমন Mattheakis et al.-এর Energy Unit)।
2. **Rayleigh quotient:** \(E_{\rm R}[\psi_\theta(\cdot,\lambda)]=\langle\psi_\theta|\hat H_\lambda|\psi_\theta\rangle/\langle\psi_\theta|\psi_\theta\rangle\); derivative থাকলেও \(\lambda\) ভেদে differentiable।

Energy head residual loss-এ দ্রুত শিখতে পারে, কিন্তু variational bound মানে না; Mattheakis et al.-এ E(R) কখনো reference-এর নিচে নেমে গেছে, যদিও ⟨Ĥ⟩ নামেনি। Rayleigh quotient স্বাভাবিকভাবে variational upper bound দেয়, কিন্তু excited state-এ projection ছাড়া ground-এ collapse করতে পারে।

**T5-সংযোগ:** T5-এ primary prediction energy head নাকি Rayleigh quotient — এই সিদ্ধান্তটি uncertainty-র definition-কেও প্রভাবিত করে। Energy head-এর ensemble variance ও Rayleigh quotient-এর variance আলাদা হতে পারে; T5-এর protocol-এ দুটোই report করা যেতে পারে, এবং reference-এর সঙ্গে তুলনা করে "variational violation" rate একটি diagnostic হওয়া উচিত।

**উদাহরণ:** ground state-এর জন্য trial \(\psi=\phi_0+\epsilon\phi_1\) নিলে Rayleigh quotient \(E_{\rm R}=E_0+\epsilon^2(E_1-E_0)/(1+\epsilon^2)\ge E_0\), কিন্তু energy head কোনো variational constraint ছাড়া \(E_0\)-এর নিচেও যেতে পারে।

**সাধারণ ভুল ধারণা:** "Energy head আর Rayleigh quotient একই জিনিস।" — না; approximation error ও variational guarantee আলাদা।
- "\(E_\theta(\lambda)\) continuous বলে derivative সব জায়গায় ভালো।" — না; near-degeneracy/avoided crossing-এ derivative বড় বা discontinuous হতে পারে (non-crossing behavior)।

**অনুশীলন:** Mattheakis et al.-এর energy error plot-এর অন্তত একটি qualitative pattern (E(R) কখনো reference-এর নিচে) ব্যাখ্যা করো variational ও non-variational prediction-এর ভাষায়।

**সম্পর্কিত পেপার:** Mattheakis et al. (2022), Sec. 3; Vitoria et al. (2026), Eqs. (11)–(17); Wu et al. (2025), Sec. II.A; Mahmood et al. (2026b), Eq. (10)।

---

## E. ভ্যারিয়েশনাল ও ট্র্যাকিং পদ্ধতি

### E1. Rayleigh–Ritz ও generalized eigenvalue problem

**ধারণা:** K-টি basis function \(\phi_1,\ldots,\phi_K\)-এর span-এ \(\psi=\sum_i c_i\phi_i\) ধরো। তাহলে Rayleigh quotient stationary condition দেয়

\[
K\mathbf c=\epsilon M\mathbf c,\qquad
K_{ij}=\int_\Omega \nabla\phi_i\cdot\nabla\phi_j\,d\Omega,\quad
M_{ij}=\int_\Omega \phi_i\phi_j\,d\Omega.
\]

K-টি eigenvalue \(\epsilon_i\) হলো সেই subspace-এ best Ritz estimates; নিচের q-টি eigenvalue minimize করলে subspace target eigenspace-এর দিকে যায়। Mass matrix \(M\) ill-conditioned হলে Ritz value অস্থির হয়; condition number monitor করা ও ছোট jitter যোগ করা দরকার (Vitoria et al.)।

**উদাহরণ:** 1D infinite well-এ \(\phi_k(x)=\sin(k\pi(x+L)/(2L))\) নিলে matrix diagonal হয় এবং eigenvalue exact analytically মেলে; neural basis নিলে Ritz values variationally upper bound দেয়।

**T5-সংযোগ:** T5-এর baseline যদি residual PINN হয়, তবুও Rayleigh–Ritz একটি শক্তিশালী variational baseline/competitor; T5-এর calibration যাচাই করতে হবে দুটো family-তেই (residual vs variational/Ritz) uncertainty-র আচরণ আলাদা কি না।

**সাধারণ ভুল ধারণা:** "Ritz value সবসময় exact eigenvalue-এর সমান।" — না; finite basis-এ upper bound, basis বাড়ালে কমে।
- "K যত বড় তত ভালো।" — না; basis linear dependence → ill-conditioned M; subspace collapse হতে পারে।

**অনুশীলন:** 1D infinite well-এ প্রথম দুটি sine basis নিয়ে \(K,M\) matrix হাতে বের করো এবং generalized eigenproblem সমাধান করো।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Eqs. (15)–(17); Rowan et al. (2025) (abstract-only candidate; Rayleigh quotient neural eigenanalysis)।

### E2. Projected Rayleigh, orthogonality ও soft penalty

**ধারণা:** Excited state \(\psi_n\)-এর জন্য candidate-কে নিচের state-গুলোর প্রতি orthogonality enforce করা:

\[
\widetilde\psi_n=\psi_\theta-\sum_{j<n}\langle\psi_\theta,\psi_j\rangle\psi_j,
\qquad \mathcal L_{\rm proj}=E[\widetilde\psi_n].
\]

এটি **hard projection**: lower-state component loss-এ ঢোকার আগেই বাদ পড়ে। Soft penalty-তে বদলে \(\beta_{\rm orth}\sum_{j<n}|\langle\psi_n,\psi_j\rangle|^2\) যোগ করা হয়; weight ছোট হলে collapse, বড় হলে residual-এর সঙ্গে সংঘর্ষ।

**উদাহরণ:** Vitoria et al.-এর 1D n=5-এ projected Rayleigh 20/20 success; residual+soft orthogonality 17/20 strict (3-টি ক্ষেত্রে trainable eigenvalue 45% পর্যন্ত ভুল), যদিও modal shape 20/20-ই ঠিক ছিল। এটি দেখায় hard projection-ই বেশি নির্ভরযোগ্য।

**T5-সংযোগ:** T5-এর eigenstate tracking metric-এ "wrong state" failure একটি প্রধান failure mode; baseline construction-এ projection ব্যবহার করলে residual-only PINN-এর চেয়ে কম failure হবে, কিন্তু uncertainty কি সেই failure-গুলোকে আরও ভালোভাবে সংকেত দেয় তা এখনও প্রশ্ন।

**সাধারণ ভুল ধারণা:** "Soft orthogonality weight বাড়ালেই সমস্যা সমাধান।" — না; Vitoria et al.-এ weight \(10^3\) দিয়েও trainable eigenvalue 3/20 failures রয়েছে; penalty residual-এর সঙ্গে trade-off করে।
- "Projection করলে uncertainty লাগে না।" — না; projection ভুল lower state ব্যবহার করলে error ছড়ায়।

**অনুশীলন:** দুইটি state-এর জন্য projection formula ব্যবহার করে দেখাও \(\widetilde\psi_2\perp\psi_1\) এবং energy \(\ge E_1\) (variational চিন্তা)।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Eqs. (12)–(14), Tables 3–5; Mahmood et al. (2026a), Eqs. (8)–(9)।

### E3. Subspace Ritz, degeneracy ও symmetry sectors

**ধারণা:** Exact degeneracy থাকলে একটির নির্দিষ্ট eigenfunction নয়, একটি invariant subspace গুরুত্বপূর্ণ; K-টি neural basis দিয়ে \(Kc=\epsilon Mc\) solve করে q-টি lowest Ritz value minimize করলে গোটা subspace শেখা যায়, ভেতরের basis orientation যাই হোক। Symmetry ভাঙলে (যেমন square→rectangle, disk→ellipse) degeneracy lift হয়; তখন generic subspace Ritz unstable হতে পারে, আর parity/symmetry-adapted sector-এ independent Rayleigh quotient minimize করা দরকার।

**উদাহরণ:** Vitoria et al.-এ square doublet-এ subspace Ritz 20/20 success (mean error 4.4×10⁻²%), disk m=1 doublet 20/20 (4.3×10⁻⁴%); কিন্তু ellipse-এ generic subspace 0/20 (mean error 7.1×10²%), symmetry-sector method 20/20 (mean error 1.6%, finite-difference reference limit)।

**T5-সংযোগ:** T5-এর synthetic 1D family-তে exact degeneracy নেই, তবে avoided crossing/near-degeneracy থাকবে; তাই T5-এর "branch identity" ধারণা E3-এর subspace/parity logic থেকে শেখা দরকার—specific 2D geometry replicate না করলেও diagnostic equivalence আছে।

**সাধারণ ভুল ধারণা:** "Degenerate state মানে যেকোনো একটি eigenfunction খুঁজলেই হবে।" — না; basis-invariant subspace metric দরকার, নইলে arbitrary rotation-কে ভুলভাবে discrepancy মনে হবে।
- "Symmetry ভাঙার পরও subspace method কাজ করবে।" — না; lifted degeneracy-তে target আর single eigenspace নয়, দুইটি আলাদা branch।

**অনুশীলন:** square-এ (1,2) ও (2,1) mode-এর degenerate subspace-এ arbitrary \(45^\circ\) rotation নিলে energy unchanged কিন্তু individual eigenfunction বদলে যায়; subspace weight কেন invariant তা ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Sec. 2.3, 3.2, Table 3; Mahmood et al. (2026a) (soft orthogonality)।

### E4. Modal overlap, subspace weight, principal angles ও branch tracking

**ধারণা:** Branch identity মাপার diagnostics:

- Modal weight: \(w_{12}=|\langle\psi,\psi_{1,2}\rangle|^2\), \(w_{21}=|\langle\psi,\psi_{2,1}\rangle|^2\) — avoided crossing-এ character exchange দেখায়।
- Subspace weight: \(w_S(\psi)=\sum_{j\in S}|\langle\psi,\psi_j^{\rm ref}\rangle|^2\) — degenerate eigenspace-এ learned function কতটা target subspace-এ আছে।
- Neighbor overlap: \(O_{ij}(\eta,\eta+\Delta\eta)=|\langle\psi_i(\eta),\psi_j(\eta+\Delta\eta)\rangle|^2\) — analytical label ছাড়া branch continuation-এর জন্য।
- Principal angles — দুটি subspace-এর মধ্যে কোণ; basis-invariant তুলনা।

**উদাহরণ:** Vitoria et al.-এর avoided crossing-এ lower branch η<1-এ predominantly (2,1), η=1-এ প্রায় সমান mixture, η>1-এ predominantly (1,2); defected dot-এ initial E₂-এর character η=1.18-এ E₃-তে squared overlap 0.983, সর্বনিম্ন neighbor overlap 0.801।

**T5-সংযোগ:** T5-এর uncertainty শুধু energy-র উপর নয়; eigenstate-এর identity-র উপরও হতে হবে। এই diagnostics-গুলো T5-এর failure detection-এর candidate feature: ensemble overlap spread, overlap with nearest reference state, neighbor-state overlap drop, ইত্যাদি। T5-র জন্য প্রশ্ন: এই feature-গুলো কি true failure-এর সঙ্গে calibrated way-তে সম্পর্কিত?

**সাধারণ ভুল ধারণা:** "Energy error ছোট মানে branch সঠিক।" — না; avoided crossing-এ two branches-এর energy close, তাই energy-ই বিভ্রান্তিকর; overlap দরকার।
- "Neighbor overlap সবসময় 1 হওয়া উচিত।" — না; avoided crossing-এর কাছে character দ্রুত ঘোরে, তাই overlap কমে; এটা failure নয়, physics।

**অনুশীলন:** two-level avoided-crossing model-এর eigenvector-এর overlap হিসাব করো \(\lambda=-1,0,+1\)-এ এবং দেখাও η=0-তে overlap matrix কেমন হয়।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Eqs. (34), (36), (37), Sec. 3.4–3.6; T5-এর প্রস্তাবিত metric design।

### E5. Energy embedding, parametric PINN ও তাদের সীমা

**ধারণা:** দুইটি গুরুত্বপূর্ণ deterministic উদাহরণ:

- **Wu et al. (2025):** finite-difference recurrence দিয়ে একটি energy \(e\)-এর জন্য wavefunction vector generate করে embedding layer বানায়; generator (dense+residual) সেটিকে refine করে; loss-এ max residual, boundary/orthogonality, energy, consistency থাকে। Fixed potential-এ high accuracy দেয়, কিন্তু parameter-conditioned tracking বা UQ নেই।
- **Mattheakis et al. (2022):** LCAO template + gated neural correction + separate energy network \(E(R)\) দিয়ে H₂⁺-এর ground-state parametric surface শেখে; continuous ও differentiable, কিন্তু single state, deterministic, UQ নেই।

**উদাহরণ:** Wu et al.-এর energy-embedded generator একটি fixed Woods–Saxon potential-এর ground/excited state দেয়, কিন্তু \(\lambda\) বদলালে নতুন করে train করতে হয়; Mattheakis et al.-এর \(E(R)\) network একবার train করলে \(R\in[0.2,3]\)-এ continuous energy surface দেয়, তবু uncertainty বা sparse-\(R\) study নেই।

**T5-সংযোগ:** এই দুই work T5-এর "parametric eigenvalue/eigenstate tracking" ধারণার পূর্বসূরি; T5-এর প্রশ্ন এই কাজগুলোর accuracy নিয়ে প্রতিযোগিতা নয়, বরং "এই ধরনের surrogate কখন বিশ্বাসযোগ্য এবং তার uncertainty ক্যালিব্রেটেড কি না"।

**সাধারণ ভুল ধারণা:** "Energy embedding + PINN = parametric model।" — না; Wu et al.-এর পদ্ধতি fixed potential-এর জন্য, single \(E\) trainable; \(\lambda\)-কে ইনপুট বানানো আলাদা design সিদ্ধান্ত।
- "LCAO template-এর accuracy সাধারণ PINN-এর accuracy প্রমাণ করে।" — না; problem-specific prior-এর কারণে accuracy বেশি হতে পারে।

**অনুশীলন:** Wu et al.-এর embedding পদ্ধতি ও T5-এর residual-only baseline-এর মধ্যে তিনটি পার্থক্য লেখো (loss, ansatz, parameter handling)।

**সম্পর্কিত পেপার:** Wu et al. (2025), Sec. II; Mattheakis et al. (2022), Sec. 3; Vitoria et al. (2026) (counterpoint: hard boundary/Rayleigh–Ritz)।

---

## F. Sparse sampling ও generalization

### F1. Parameter grid, interpolation/extrapolation ও sample budget

**ধারণা:** Training \(\lambda\)-grid \(G_{\rm train}=\{\lambda_1,\ldots,\lambda_{N_{\rm train}}\}\) । Evaluation \(\lambda^*\) যদি train range-এর মধ্যে দুটি train point-এর মাঝে পড়ে, সেটি **interpolation**; train range-এর বাইরে হলে **extrapolation**। \(N_{\rm train}\) বাড়ালে error সাধারণত কমে, কিন্তু T5-এর প্রশ্ন হলো uncertainty-ও কি সেই সঙ্গে সৎ হয়, লক্ষ্য সেটিই।

**উদাহরণ:** train \(\lambda\in\{-0.8,-0.4,0,0.4,0.8\}\) (5 point) হলে test \(\lambda=0.1\) interpolation, \(\lambda=0.95\) OOD extrapolation (কারণ training range \([-0.8,0.8]\)-এর বাইরে)। Avoided crossing \(\lambda=0\)-এর কাছে train point না থাকলে interpolation error-ও বড় হতে পারে। Gap-aware/clustered sampling বনাম uniform grid-এর তুলনা T5-এর planned ablation।

**T5-সংযোগ:** T5-এর "sparse" মানে শুধু কম সংখ্যা নয়; placement গুরুত্বপূর্ণ। Learning curve \(N_{\rm train}\in\{5,9,17\}\) এবং gap-aware vs uniform sampling তুলনা করতে হবে; worst-case error ও calibration ও report করতে হবে, শুধু mean নয়।

**সাধারণ ভুল ধারণা:** "Train point বেশি হলেই calibration ঠিক হবে।" — না; data volume accuracy বাড়াতে পারে কিন্তু miscalibration/systematic bias দীর্ঘ সময় থাকতে পারে।
- "Interpolation সবসময় সহজ।" — না; near-degeneracy/avoided crossing-এ function দ্রুত বদলায়, interpolation কঠিন হতে পারে।

**অনুশীলন:** একটি ফাংশন \(f(\lambda)=\sqrt{\lambda^2+0.01}\) নিয়ে 5-point uniform grid-এ cubic interpolation error বের করো; \(\lambda=0\)-এর কাছে কেন কঠিন তা ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** Mattheakis et al. (2022) (R-grid), Wu et al. (2025) (fixed potentials), Vitoria et al. (2026) (deformation path sampling), T5-এর প্রস্তাবিত ডিজাইন।

### F2. Distribution shift: potential perturbation ও OOD

**ধারণা:** Training distribution \(p_{\rm train}(V)\) আর test distribution \(p_{\rm test}(V)\) আলাদা হলে distribution shift। T5-তে shift-এর দুটি রূপ: (i) \(\lambda\)-extrapolation (covariate/parameter shift), (ii) Hamiltonian perturbation \(V\to V+\delta W\) (model/mechanism shift)। Calibration-এর সমস্যা: exchangeability ভেঙে গেলে conformal guarantee ও standard calibration metric-এর ব্যাখ্যা দুর্বল হয়।

**উদাহরণ:** train শুধু \(W=0\)-তে; test-এ \(\delta=0.1\)-এর Gaussian bump। ছোট \(\delta\)-তে energy error মাঝারি হতে পারে, কিন্তু ensemble সাধারণত overconfident হতে পারে; T5-এর hypothesis হলো shift-এর সঙ্গে uncertainty বাড়বে কিন্তু calibration loss হবে (coverage কমবে)।

**T5-সংযোগ:** T5-এর শিরোনামেই "potential perturbations" আছে; তাই experiment design-এ perturbation type, amplitude, position, width আলাদা করতে হবে এবং in-distribution vs OOD calibration আলাদাভাবে report করতে হবে। ফিজিক্স-ভিত্তিক diagnostics (residual, overlap) কি ensemble uncertainty-এর চেয়ে ভালো failure signal দেয়—তা তুলনা করতে হবে।

**সাধারণ ভুল ধারণা:** "Ensemble variance OOD-তে সর্বদা বেড়ে যায়।" — না; সব ensemble সদস্য একই ভুল শিখলে variance বাড়ে না (overconfidence); empirical test দরকার (Lakshminarayanan et al.-ও formal guarantee দাবি করেনি)।
- "OOD detection মানেই calibration।" — না; OOD score ভালো হলেও in-distribution calibration খারাপ হতে পারে, এবং vice versa।

**অনুশীলন:** Gaussian bump-এর position \(x_0\) ও width \(s\) বদলালে energy shift first-order formula দিয়ে qualitatively আঁকো; কোন region-এ perturbation প্রভাব সবচেয়ে বেশি তা বলো।

**সম্পর্কিত পেপার:** Lakshminarayanan et al. (2017), Sec. 1 (dataset shift/OOD); Vitoria et al. (2026), Eq. (38) (defect); Mahmood et al. (2026b) (model misspecification তুলনা); T5-এর প্রস্তাবিত ডিজাইন।

### F3. Active sampling ও leakage-free evaluation

**ধারণা:** **Active learning/adaptive sampling:** বর্তমান ensemble-এর variance বা residual সবচেয়ে বেশি যেখানে, সেখানে নতুন \(\lambda\) point বেছে নিয়ে reference সমাধান করা ও retrain করা। খরচ: প্রতিটি নতুন labeled point reference solver চালাতে হয়; T5-এ physics-only training-এর ক্ষেত্রে "label" মানে শুধু calibration/evaluation reference, training-এ physics loss। **Leakage:** test \(\lambda\) বা test perturbation-এর reference কোনোভাবেই calibration/training/model selection-এ ব্যবহার করা যাবে না; hyperparameter নির্বাচনও validation set-এ করতে হবে।

**উদাহরণ:** uniform 5-point grid vs uncertainty-guided 5-point grid (প্রথমে 2 point, তারপর সবচেয়ে বেশি ensemble variance-এর জায়গায় 3 point যোগ) তুলনা; কিন্তু T5-এর মূল focus calibration, তাই active sampling exploratory রাখা যেতে পারে।

**T5-সংযোগ:** T5-এর protocol-এ leakage-free split ও pre-registered metric Section C3/G4-এর সঙ্গে সরাসরি যুক্ত। Active sampling থাকলে সেটি আলাদা experiment হিসেবে চিহ্নিত করতে হবে, নইলে "sparse sampling" দাবি দুর্বল হবে।

**সাধারণ ভুল ধারণা:** "Calibration set-এ hyperparameter tune করলে ক্ষতি নেই।" — না; calibration set test থেকে আলাদা হলেও ভিন্ন validation set থাকা উচিত; নইলে calibration overfit হবে।
- "Active sampling সবসময় কম data-তে ভালো।" — না; noisy uncertainty estimate ভুল জায়গায় sample করতে পারে; baseline comparison দরকার।

**অনুশীলন:** একটি leakage-free 3-way split ডায়াগ্রাম আঁকো (train/val/cal/test + OOD test) এবং প্রতিটি set-এর ব্যবহার একটি বাক্যে লেখো।

**সম্পর্কিত পেপার:** Vitoria et al. (2026) (path sampling); T5-এর প্রস্তাবিত protocol; Lakshminarayanan et al. (2017) (train/test separation), Mahmood et al. (2026b) (LOO cross-validation ধারণা)।

---

## G. Uncertainty ও Calibration

### G1. Aleatoric vs epistemic uncertainty এবং PINN-এ উৎস

**ধারণা:** **Aleatoric uncertainty** হলো ডেটার অন্তর্নিহিত randomness/ambiguity (measurement noise, unresolved fine details); **epistemic uncertainty** হলো মডেল/প্যারামিটার সম্পর্কে আমাদের অজ্ঞতা, যা বেশি ডেটা/ভালো মডেলে কমতে পারে। T5-এর synthetic physics-only setting-এ observation noise নেই (reference deterministic), তাই প্রধান uncertainty হবে epistemic: initialization/optimization, finite ensemble, architecture/loss choice, sparse \(\lambda\) coverage, এবং potential family misspecification (perturbation)। এছাড়া discretization/reference error-ও একটি systematic uncertainty source (Section C2)।

**T5-সংযোগ:** T5-কে স্পষ্ট করতে হবে কোন uncertainty quantify করছে: ensemble spread মূলত optimization/model epistemic uncertainty; reference numerical error আলাদা; perturbation-induced shift একটি distribution-shift uncertainty (কোনো single-scalar "aleatoric" tag নয়)। এই বিভাজন ভুল হলে calibration metric misinterpreted হবে।

**উদাহরণ:** দশটি সদস্যই একই ভুল branch-এ আটকে থাকলে তাদের energy spread প্রায় শূন্য হতে পারে, যদিও reference error বড়; তাই ছোট spread-কে "নিশ্চিত" বলা যাবে না।

**সাধারণ ভুল ধারণা:** "PINN-এর residual যত ছোট, uncertainty তত কম।" — না; residual local সর্বনিম্ন বিন্দুতে ছোট হলেও wrong branch হতে পারে; residual uncertainty-র একমাত্র proxy নয়।
- "Aleatoric ও epistemic আলাদা করা যায় সবসময়।" — না; practical data-তে decomposition model-dependent; T5-এ সতর্ক ভাষা দরকার।

**অনুশীলন:** T5-এর একটি failure case (যেমন avoided crossing-এর কাছে wrong node) তালিকা করো এবং বলো এর উৎস কোন uncertainty category-তে পড়ে।

**সম্পর্কিত পেপার:** Lakshminarayanan et al. (2017), Sec. 2.1, 4; Raissi et al. (2017), Sec. 4; T5-এর প্রস্তাবিত ডিজাইন।

### G2. Deep Ensembles, mixture mean/variance ও NLL

**ধারণা:** M-টি ভিন্ন seed-এ প্রশিক্ষিত network \(p_{\theta_m}(y\mid x)\)-কে uniform mixture ধরা হয়:

\[
p(y\mid x)=\frac1M\sum_{m=1}^M p_{\theta_m}(y\mid x).
\]

প্রতিটি network যদি Gaussian (\(\mu_m,\sigma_m^2\)) output করে, তবে mixture-কে Gaussian দিয়ে approximate করলে

\[
\mu_*(x)=\frac1M\sum_{m=1}^M\mu_m(x),
\]

\[
\sigma_*^2(x)=\frac1M\sum_{m=1}^M\left[\sigma_m^2(x)+\mu_m^2(x)\right]-\mu_*^2(x).
\]

প্রথম অংশ member-দের নিজস্ব variance, দ্বিতীয় অংশ member-দের mean-এর disagreement। Supervised regression-এ training loss Gaussian NLL:

\[
\ell(\theta)=-\log p_\theta(y\mid x)
=\frac12\log\sigma_\theta^2(x)+\frac{(y-\mu_\theta(x))^2}{2\sigma_\theta^2(x)}+\text{const}.
\]

Lakshminarayanan et al. default \(M=5\); adversarial training optional; UCI regression ও classification-এ strong NLL results দেখায়। T5-এ physics-only training-এ NLL train করার label নেই; তাই simplest path হলো deterministic PINN ensemble-এর prediction spread নেওয়া এবং তারপর validation \(\lambda\)-এ post-hoc calibration করা (G4)।

**উদাহরণ:** তিনটি সদস্যের energy prediction \(\{1.00,1.02,1.04\}\); \(\mu_*=1.02\), sample variance \(\approx 4\times10^{-4}\) (std 0.02)। যদি reference \(1.03\) হয়, error 0.01 std 0.02-এর কম, তাই interval ভিতরে; কিন্তু অন্য জায়গায় std খুব ছোট হলে coverage ভেঙে যাবে।

**T5-সংযোগ:** T5-এর primary uncertainty method হতে পারে M-member PINN ensemble। T5-কে অবশ্যই report করতে হবে: M কত, সদস্যরা কীভাবে ভিন্ন (seed only? architecture? loss weighting?), mixture variance formula ব্যবহার করেছে কি না, এবং NLL head থাকলে সেটি কীসের উপর train হয়েছে।

**সাধারণ ভুল ধারণা:** "Ensemble variance সবসময় সঠিক uncertainty।" — না; সদস্যরা পরস্পর সম্পর্কিত হলে variance কমে যায়; calibration ছাড়া interpretation নেই।
- "Physics-only training-এ NLL training সম্ভব।" — না; NLL-এর জন্য target দরকার; physics-only setting-এ NLL calibration-এর জন্য validation reference লাগবে, যা আলাদা supervision regime।

**অনুশীলন:** উপরের mixture variance formula ব্যবহার করে দেখাও \(\sigma_*^2\) কখন \(\sigma_m^2\)-এর সর্বনিম্ন মানের চেয়েও ছোট হতে পারে না (যদি সব \(\sigma_m^2\) সমান হয় এবং \(\mu_m\) ভিন্ন হয়)।

**সম্পর্কিত পেপার:** Lakshminarayanan et al. (2017), Sec. 2.2–2.4, 3; T5-এর প্রস্তাবিত method।

### G3. Calibration metrics: coverage, ECE, NLL, sharpness, reliability diagram

**ধারণা:** একটি predictive distribution \(p(y\mid x)\) well-calibrated যদি nominal \(100(1-\alpha)\%\) interval বাস্তবে প্রায় \(100(1-\alpha)\%\) ক্ষেত্রে \(y\)-কে ধারণ করে। T5-এর scalar energy \([E_{\rm L},E_{\rm U}]\)-এর জন্য:

- **PICP / empirical coverage:** \(\frac1N\sum_i\mathbf 1[E_i^{\rm ref}\in[E_{i,\rm L},E_{i,\rm U}]]\); nominal 90%-এ 0.90-এর কাছাকাছি হওয়া উচিত।
- **ECE (regression):** binned confidence level বনাম empirical coverage-এর গড় পার্থক্য; একে miscalibration area-ও বলা হয়; বিন সংখ্যা রিপোর্ট করা দরকার।
- **NLL:** \(-\frac1N\sum_i\log p_\theta(y_i\mid x_i)\); proper scoring rule; distributionের accuracy ও sharpness উভয়কে শাস্তি দেয়।
- **CRPS:** continuous ranked probability score; quantile/ensemble distribution-এর জন্য উপযোগী।
- **Sharpness:** average interval width; coverage ঠিক রেখে ছোট width ভালো।
- **Interval score:** coverage ও width-কে একসঙ্গে মূল্যায়ন করে: \(\text{IS}_\alpha=(U-L)+\frac{2}{\alpha}(L-y)\mathbf1[y<L]+\frac{2}{\alpha}(y-U)\mathbf1[y>U]\)।
- **Reliability diagram:** nominal coverage বনাম observed coverage plot; 45° রেখার কাছাকাছি হলে ভালো। **Rank histogram:** ensemble forecast-এর spread calibration দেখার আরেকটি উপায়।

**উদাহরণ:** 90% interval-এ 100 test point-এর মধ্যে 70-টি reference inside হলে coverage 0.70 → overconfident (too narrow); 99 inside হলে underconfident (too wide)। শুধু "95% accuracy" বললে calibration বোঝা যায় না।

**T5-সংযোগ:** T5-এর মূল ফলাফল এই metric-গুলোর মাধ্যমে report হবে: in-distribution coverage/ECE, OOD perturbation coverage/ECE, NLL, width/sharpness, এবং failure threshold-এ interval score। T5-এর "calibrated reliability" দাবি এই metric ছাড়া করা যাবে না।

**সাধারণ ভুল ধারণা:** "Coverage 90% মানে calibration perfect।" — না; expected coverage একটি মাত্র মাপ; conditional coverage (e.g. near avoided crossing-এ আলাদাভাবে) খারাপ হতে পারে; widthও দেখতে হবে।
- "ECE কম মানেই uncertainty ভালো।" — না; সব interval অসীম চওড়া হলে coverage বেশি ও ECE কম হতে পারে কিন্তু sharpness খারাপ; NLL/width একসঙ্গে দেখতে হবে।

**অনুশীলন:** 6-টি synthetic \((\mu_i,\sigma_i,y_i)\) নিয়ে 50% ও 90% central intervals বের করো, coverage ও average width হিসাব করো, এবং reliability diagram sketch করো।

**সম্পর্কিত পেপার:** Lakshminarayanan et al. (2017), Sec. 1, 3.1, Appendix A.2; T5-এর প্রস্তাবিত metric plan; Gneiting & Raftery (2007) (proper scoring rules; general reference, এই pilot-এ সরাসরি পড়া হয়নি)।

### G4. Post-hoc calibration: variance scaling, temperature scaling ও conformal prediction

**ধারণা:** Ensemble spread প্রায়ই ভুল scaled হয়; post-hoc calibration দিয়ে ঠিক করা যায়:

- **Variance scaling:** calibrated std \(\sigma_{\rm cal}(x)=s\cdot\sigma_*(x)\) (বা variance \(s^2\sigma_*^2(x)\)); \(s>0\) calibration set-এ Gaussian NLL minimize করে নির্বাচন করা হয়। Physics constraint নেই; এটি শুধু uncertainty-র scale ঠিক করে।
- **Split-conformal prediction:** calibration set \(\{(x_i,y_i)\}_{i=1}^n\)-এর residual \(r_i=|y_i-\mu_*(x_i)|\)-এর \((1-\alpha)\) quantile \(q\) (finite-sample সংশোধন optional) নিয়ে interval \([\mu_*(x)-q,\mu_*(x)+q]\)। Marginal coverage guarantee পেতে exchangeability দরকার; T5-এর OOD perturbation-এ exchangeability ভেঙে যেতে পারে, তাই conformal coverage guarantee OOD-তে দাবি করা যাবে না, কেবল পরীক্ষামূলকভাবে যাচাই করতে হবে।
- **Quantile regression/CRPS training:** ভিন্ন ablation; T5-এর simplest baseline-এ দরকার নেই।

**উদাহরণ:** T5-এর 16টি calibration \(\lambda\) × ২টি state = 32টি scalar calibration target-এ \(s=1.8\) পেলে calibrated std 1.8× বড় হয়; target 90% coverage এবং exchangeable calibration-এ conformal \(q\) প্রায় 1.645σ-এর কাছাকাছি হতে পারে, কিন্তু finite-sample ও non-Gaussian আচরণে ভিন্ন।

**T5-সংযোগ:** T5-এর protocol-এ calibration methods তুলনা করা উচিত: (i) raw ensemble, (ii) variance scaling, (iii) conformal/quantile; সবই calibration \(\lambda\)-এ fit করে test \(\lambda\)/OOD-তে evaluate। T5-এর অবশ্যই বলা উচিত calibration reference data physics loss-এ ব্যবহৃত হয় না, শুধু post-hoc calibration-এ, এবং এটি supervised calibration step।

**সাধারণ ভুল ধারণা:** "Conformal prediction সব distribution shift-এ coverage guarantee দেয়।" — না; exchangeability ভাঙলে guarantee প্রযোজ্য নয়; empirical coverage report করতে হবে।
- "Test set-এ temperature tune করা যাবে।" — না; leakage; calibration/validation আলাদা হতে হবে।

**অনুশীলন:** 20টি calibration point থেকে 90% conformal quantile বের করো এবং 10টি test point-এ coverage হিসাব করো; যদি test distribution বদলানো হয় তবে coverage কীভাবে ভাঙে লেখো।

**সম্পর্কিত পেপার:** Lakshminarayanan et al. (2017), Sec. 2.2.1; T5-এর প্রস্তাবিত protocol; conformal prediction-এর সাধারণ তত্ত্ব (এই pilot-এ আলাদা পেপার পড়া হয়নি); Vitoria et al. (2026)-এ calibrated predictive UQ নেই—এটি T5-এর সংযোজন।

### G5. Shift-aware reliability: risk–coverage, selective prediction, failure detection

**ধারণা:** Uncertainty-কে decision-making-এ ব্যবহার করা যায়: uncertainty threshold \(\tau\)-এর বেশি হলে prediction "reject" করা। **Risk–coverage curve:** accept করা fraction (coverage) বনাম accepted prediction-এর error (risk) plot; ভালো uncertainty signature দ্রুত coverage কমার সঙ্গে risk কমায়; AURC (area under risk–coverage curve) একটি সারসংক্ষেপ। **Failure detection:** একটি binary failure label \(f_i=\mathbf1[\text{error}_i>\epsilon\text{ or wrong state}]\) define করো; uncertainty/diagnostic score \(s_i\)-এর AUROC/AUPRC দিয়ে \(f_i\) predict করার ক্ষমতা মাপো। **Correlation:** uncertainty ও absolute error-এর মধ্যে Spearman ρ; তবে correlation মানেই calibration নয়—দুটো আলাদা report করতে হবে।

**উদাহরণ:** T5-এর in-distribution test grid-এ (যেমন \(N_{\rm train}=5\)-এ 140টি held-out \(\lambda\), প্রতিটিতে ২টি state) 15টি \(\lambda\)-state জোড়া failure (energy error >1% বা infidelity >10⁻² বা wrong nodal count); ensemble std-এর AUROC 0.85 হলে ভালো failure signal, কিন্তু coverage 60% হলে calibrated নয়।

**T5-সংযোগ:** T5-এর "reliability" শুধু calibration নয়; কোন prediction বিশ্বাস করা যাবে সেই সিদ্ধান্তও। তাই metric plan-এ risk–coverage/AURC ও failure detection metric রাখা দরকার; শুধু average energy error বা NLL দিয়ে reliability-র পূর্ণ ছবি আসে না।

**সাধারণ ভুল ধারণা:** "High AUROC মানে calibrated uncertainty।" — না; ranking ভালো হতে পারে কিন্তু scale ভুল (over/underconfident) হতে পারে; দুটোই report করো।
- "Failure threshold যেকোনোভাবে ঠিক করা যায়।" — না; threshold আগে থেকে define করতে হবে (pre-registration), নইলে test-এই threshold বাছে নিলে result inflated হবে।

**অনুশীলন:** 10টি point-এর জন্য error ও uncertainty score টেবিল বানিয়ে risk–coverage curve হাতে আঁকো; দেখাও threshold বদলালে risk ও coverage কীভাবে বদলায়।

**সম্পর্কিত পেপার:** Lakshminarayanan et al. (2017), Sec. 1, 3.1; Vitoria et al. (2026), Table 3–5 (success/failure definitions); T5-এর প্রস্তাবিত protocol।

---

## H. T5 পরীক্ষা-নকশা ও বিশ্লেষণ

### H1. Baseline, ablation ও metric যুক্তি

**ধারণা:** T5-এর simplest baseline (বিস্তারিত brief Section 10):

- **B0 (energy-head residual PINN):** input \((x/L,\lambda,n)\), যেখানে \(n\in\{0,1\}\) state index; hard Dirichlet \(\psi_\theta(x,\lambda,n)=B(x)u_\theta(x/L,\lambda,n)\), \(B(x)=1-(x/L)^2\) on \([-L,L]\); tanh MLP; separate energy head \(E_\theta(\lambda,n)\); physics-only loss = residual + normalization + orthogonality (soft); sparse \(\lambda\) grid; fixed Adam/L-BFGS budget.
- **B0-R (Rayleigh-quotient readout):** একই network, কিন্তু energy \(E_{\rm R}[\psi_\theta]=\langle\psi_\theta|\hat H|\psi_\theta\rangle/\langle\psi_\theta|\psi_\theta\rangle\); B0 বনাম B0-R তুলনা variational-violation diagnostic দেয়।
- **Ensemble:** \(S=10\) স্বতন্ত্র seed-এ B0/B0-R; report \(M\in\{1,3,5,10\}\); energy mean ও unbiased across-member variance।
- **Post-hoc calibration:** calibration \(\lambda\)-এ fitted variance scaling ও split conformal; test/OOD-তে evaluate।
- **Optional comparators:** residual PINN + soft orthogonality (Vitoria-style), Rayleigh–Ritz/PINN, independent-per-\(\lambda\) PINN, soft-boundary baseline।

Ablation variables: sparse \(N_{\rm train}\in\{5,9,17\}\) ও placement; perturbation type/amplitude; state (ground only vs ground+excited); ansatz (hard vs soft BC; residual vs Rayleigh–Ritz); loss weights; ensemble size M; calibration method; architecture width/depth/Fourier features (সীমিত scope)। প্রতিটি ablation-এর আগে hypothesized effect ও metric pre-register করা উচিত।

**উদাহরণ:** \(N_{\rm train}=5\)-এ uniform grid বনাম gap-aware placement তুলনা করলে error কমতে পারে, কিন্তু calibration সহজে ঠিক নাও হতে পারে; তাই accuracy (Experiment E2) ও calibration (E4) একসঙ্গে দেখতে হবে।

**T5-সংযোগ:** এই baseline/ablation design-ই T5-কে একটি পরিমাপযোগ্য গবেষণায় পরিণত করে; কোনো "বড় model" নয়, বরং control করা comparison দরকার।

**সাধারণ ভুল ধারণা:** "যত বেশি baseline তত ভালো।" — না; scope সীমিত রাখতে হবে যাতে প্রতিটি comparison answers a specific reliability question; অন্যথায় compute ও analysis bloated হবে।
- "Ablation মানে শুধু hyperparameter tuning।" — না; ablation causal question-এর উত্তর দেয় (e.g. hard BC-র অবদান কী)।

**অনুশীলন:** B0-এর জন্য একটি loss equation লিখে প্রতিটি term-এর purpose এক লাইনে ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** Raissi et al. (2017); Vitoria et al. (2026); Wu et al. (2025); Mattheakis et al. (2022); Lakshminarayanan et al. (2017)।

### H2. Go/No-Go, pre-registration ও statistical reporting

**ধারণা:** T5 শুরুর আগেই metric, threshold ও decision rule লিখে রাখা দরকার। Brief Section 13.2-এর প্রস্তাবিত Gates (চূড়ান্ত মান reference validation-এ freeze হবে):

- **G1 Reference:** \(N=2400\) বনাম \(N=4800\)-এ median relative energy difference \(<10^{-5}\), maximum \(<10^{-4}\), এবং eigenfunction infidelity difference \(<10^{-6}\)। এখানে \(e_E^{(2400,4800)}=|E^{(2400)}-E^{(4800)}|/|E^{(4800)}|\) এবং \(F^{(2400,4800)}\) হলো দুই grid-এর eigenfunction fidelity। (Phase-1 check: \(N=1200\) vs \(2400\) median \(1.5\times10^{-5}\) হওয়ায় \(N=1200\) reference নয়, \(N=2400\) reference ব্যবহার করতে হবে; \(N=2400\) vs \(4800\) median \(3.76\times10^{-6}\), max \(7.17\times10^{-6}\), pass।)
- **G2 Baseline sanity:** \(N_{\rm train}=17\)-এ in-distribution test-এ median relative energy error \(<1\%\), median infidelity \(<10^{-2}\), এবং nodal count সঠিক \(\ge90\%\) seed–\(\lambda\) pair-এ।
- **G3 Reliability signal:** অন্তত একটি sparse বা perturbation regime-এ pre-registered failure rate \(\ge10\%\) অথবা \(N_{\rm train}=17\)-এর তুলনায় median error \(\ge2\times\) বাড়ে।
- **G4 Calibration finding:** অন্তত একটি regime-এ raw nominal-90% coverage 0.90 থেকে \(>0.10\) deviation দেখায়; post-hoc calibration in-distribution ECE কমপক্ষে 50% কমায়, width pathological না বাড়িয়ে; failure-detection AUROC exploratory target \(\ge0.7\) (confidence interval সহ)।
- **G0/G5:** literature gate (searched sources-এ direct overlap না থাকা) এবং free/local compute budget-এর মধ্যে feasibility।
- **Leakage:** train/cal/test/OOD split audit pass; কোনো test reference training/calibration/model-selection-এ নয়।

\[
\text{G1 pass}\iff
\operatorname{median} e_E^{(2400,4800)}<10^{-5},\quad
\max e_E^{(2400,4800)}<10^{-4},\quad
\max\!\left(1-F^{(2400,4800)}\right)<10^{-6}.
\]

**উদাহরণ:** যদি \(N=2400\) বনাম \(4800\)-এ G1 pass করে, কিন্তু \(N_{\rm train}=17\)-এ median energy error 1.2% হয়, তাহলে G2 fail—তখন UQ metric interpret না করে architecture/optimization debug করতে হবে।

**T5-সংযোগ:** এই rules T5-এর "proceed/reframe/pause" সিদ্ধান্তকে subjective নয়, pre-specified ও স্বচ্ছ করে। T5-এর brief-এ এগুলো tentative বলা হয়েছে, ফলাফল নয়।

**সাধারণ ভুল ধারণা:** "Threshold result দেখে ঠিক করা যায়।" — না; threshold আগে fix না করলে p-hacking হয়।
- "Median error যথেষ্ট; worst-case দরকার নেই।" — না; reliability-তে worst-case ও tail behavior গুরুত্বপূর্ণ।

**অনুশীলন:** নিজের প্রস্তাবিত ৩টি Go/No-Go criterion লেখো এবং প্রতিটির জন্য কীভাবে পরিমাপ করবে তা এক লাইনে লেখো।

**সম্পর্কিত পেপার:** T5-এর প্রস্তাবিত Go/No-Go section; Vitoria et al. (2026), Tables 3–5 (success definitions); Mahmood et al. (2026b), Sec. 6.3 (5-seed সীমা)।

### H3. Novelty, ethics, reproducibility ও scope সীমা

**ধারণা:** Novelty যাচাই ছাড়া দাবি নয়। T5-এর search-এ Mattheakis (2022), Wu (2025), Vitoria (2026), Mahmood (2026a,b) এবং অন্যান্য abstract-only কাজ পাওয়া গেছে; "calibrated UQ + sparse sampling + perturbation-এর সমন্বয়ে eigenstate tracking" সরাসরি কোনো পেপারে পাওয়া যায়নি — কিন্তু এটি "absence of evidence" মাত্র, "evidence of absence" নয়। তাই T5-এর ভাষা হবে "we study / we evaluate / we test whether", "first" নয়। Calibration-এর দাবি সীমিত থাকে:

\[
\Pr\!\left(E^{\rm ref}(\lambda)\in C_\alpha(\lambda)\right)\ge 1-\alpha
\quad\text{(exchangeable calibration/test হলে; perturbation shift-এ নয়).}
\]

Ethics: synthetic data, no personal data; open-source license respect; computation cost ও energy; AI-assist disclosure যদি প্রযোজ্য হয়। Reproducibility: fixed seeds, config files, dependency versions, saved reference arrays, script to regenerate tables/figures; negative results-ও report করা।

**T5-সংযোগ:** T5-এর final report-এ novelty status "provisional/combination only" এবং limitations (1D synthetic, idealized finite well, no real quantum dot/nuclear validation) স্পষ্ট থাকতে হবে।

**উদাহরণ:** সৎ contribution sentence হতে পারে—"We empirically evaluate whether ensemble uncertainty for a parameter-conditioned PINN eigenstate tracker is calibrated under sparse \(\lambda\) sampling and potential perturbations"; "We are the first to calibrate PINN eigenstates" নয়।

**সাধারণ ভুল ধারণা:** "Search-এ না পাওয়া মানে নতুন।" — না; search coverage সীমিত; "provisional gap" বলাই সৎ।
- "Synthetic benchmark-এর ফল বাস্তবেও প্রযোজ্য।" — না; external validity দাবি করা যাবে না।

**অনুশীলন:** T5-এর জন্য একটি ৫-বাক্যের "claims we can make / claims we cannot make" তালিকা লেখো।

**সম্পর্কিত পেপার:** Vitoria et al. (2026), Sec. 4 (limitations); Mattheakis et al. (2022), Conclusions; Wu et al. (2025), Summary; Mahmood et al. (2026b), Sec. 6–8; T5 novelty audit।

---

## I. মাস্টারি যাচাই, সময়সূচি ও পরবর্তী ধাপ

### I1. ১০টি Conceptual Self-Assessment প্রশ্ন

প্রতিটি প্রশ্নের উত্তর নিজে লেখো, তারপর নিচের সংক্ষিপ্ত answer hint-এর সঙ্গে মেলাও।

1. Rayleigh quotient কেন ground-state energy-এর upper bound দেয়? Excited state-এর জন্য অতিরিক্ত কী শর্ত লাগে?
2. \(E_\theta(\lambda)\) energy head ও Rayleigh quotient \(\langle\hat H\rangle_\theta\)-এর মধ্যে variational পার্থক্য কী? Mattheakis et al.-এ কোনটি reference-এর নিচে নামতে পারে?
3. Eigenvalue error ছোট কিন্তু eigenstate fidelity কম — এমন পরিস্থিতি কীভাবে সম্ভব? একটি ভৌত উদাহরণ দাও।
4. Avoided crossing-এ eigenvalue index ধরে tracking করলে কী ভুল হয়? Modal weight \(w_{12},w_{21}\) কীভাবে সাহায্য করে?
5. Vitoria et al.-এর residual PINN initialization test (informed/wide/misleading) থেকে T5 কী শিক্ষা নেবে?
6. T5-এ "sparse parameter sampling" বলতে কী বোঝায়? Interpolation ও extrapolation-এর মধ্যে পার্থক্য কী?
7. Ensemble variance কেন সবসময় calibrated uncertainty নয়? Deep Ensembles-এর mixture variance formula-র দুইটি উপাদান কী কী?
8. Nominal 90% interval-এর empirical coverage 0.70 হলে uncertainty-র মূল সমস্যা কী? Coverage ঠিক রেখে width কম হলে কোন metric সেটা ধরবে?
9. Conformal prediction-এর coverage guarantee কোন assumption-এর উপর নির্ভর করে? T5-এর perturbation shift-এ সেই assumption প্রযোজ্য কি না ব্যাখ্যা করো।
10. T5-এর নবীনতা (novelty) দাবি কী হতে পারে এবং কী হতে পারে না? "প্রথম" শব্দ ব্যবহার না করে একটি সৎ Contribution sentence লেখো।

**Answer hints (সংক্ষিপ্ত):**

1. \(E[\psi]=\sum_n |c_n|^2E_n/\sum_n|c_n|^2\ge E_0\); excited state-এ lower-state orthogonality/projection দরকার।
2. Energy head non-variational, reference-এর নিচে যেতে পারে; Rayleigh quotient variational upper bound (ground state-এ)। Mattheakis-এ E(R) reference-এর নিচে নামে, ⟨Ĥ⟩ নামে না।
3. Near-degeneracy/avoided crossing-এ ভুল linear combination বা ভুল branch-এর energy কাছাকাছি হতে পারে; nodal count ভুল হলেও energy error ছোট হতে পারে।
4. Index একই থাকলেও character (modal overlap) বদলায়; avoided crossing-এ two branches কাছাকাছি আসে এবং state identity overlap দিয়ে মাপা উচিত।
5. Residual PINN শুধু informed initialization-এ সফল (20/20), wide-এ 1/20, misleading-এ 0/20; তাই T5 baseline-এ projection/variational structure এবং uncertainty diagnostic দরকার, initialization-নির্ভরতা একটি failure mode।
6. অল্প কয়েকটি \(\lambda\) মানে প্রশিক্ষণ; interpolation মানে test \(\lambda\) train range-এর মধ্যে, extrapolation মানে বাইরে।
7. সব সদস্য একই systematic ভুল করলে variance কমে; mixture variance = member variance + mean disagreement; calibration validation দরকার।
8. Overconfident interval (undercoverage); width/sharpness বা interval score ধরবে।
9. Exchangeability (calibration ও test data একই distribution থেকে বিনিময়যোগ্য); perturbation OOD-তে এটি ভঙ্গ হতে পারে, তাই guarantee নয়, empirical coverage দেখতে হবে।
10. সম্ভাব্য দাবি: "We empirically evaluate whether ensemble-based uncertainty signals are calibrated and predictive of eigenstate-tracking failures under sparse parameter sampling and potential perturbations in a 1D synthetic benchmark"; এবং নতুন PINN architecture বা PINNs-এ প্রথম UQ—এমন দাবি নয়।

### I2. ৫টি Practical Self-Assessment কাজ

প্রতিটি কাজের একটি সংক্ষিপ্ত deliverable (লেখা/plot/টেবিল) তৈরি করো; এটি পোর্টফোলিওর অংশ হতে পারে।

1. **Reference solver validation:** 1D double-well potential \(V(x;\lambda)\)-এর জন্য finite-difference matrix বানাও; \(N=600,1200,2400,4800\)-এ ground ও first excited energy বের করো; energy convergence ও eigenfunction infidelity টেবিল/গ্রাফে দেখাও। \(L\) ও \(N\) বদলের প্রভাব আলাদা করো, এবং \(\lambda=0\)-তে \(E_1-E_0\approx0.0686\) (small-gap doublet, exact degeneracy নয়) যাচাই করো।
2. **Rayleigh quotient vs energy head toy experiment:** একটি 1-hidden-layer tanh network দিয়ে 1D infinite well-এর ground state শেখাও; energy head ও Rayleigh quotient দুইভাবে prediction বের করো; ৫টি seed-এ energy error ও variational violation rate রিপোর্ট করো। (T5-এর পূর্ণ implementation নয়—শুধু conceptual validation।)
3. **Ensemble variance ও coverage:** উপরের toy experiment-এ ৫টি seed-এর ensemble বানাও; 50%, 90% interval-এর empirical coverage ও average width হিসাব করো; reference \(\lambda\) না বদলে calibration-এর প্রভাব দেখাও।
4. **Leakage-free split design:** T5-এর proposed synthetic dataset-এর জন্য একটি YAML/table config লেখো যেখানে train/cal/test/OOD \(\lambda\)-মান, perturbation type, amplitude, seeds, \(N_{\rm train}\) স্পষ্ট; audit করো কোনো test \(\lambda\) train/cal-এ নেই।
5. **Failure analysis memo:** Vitoria et al. (2026) Tables 3–5 এবং Mahmood et al. (2026b) Table 8 পড়ে ৩টি failure mode (wrong state/branch, trainable eigenvalue failure, displaced-node local minimum) চিহ্নিত করো; প্রতিটির জন্য T5-এ কী metric ও কী uncertainty diagnostic ব্যবহার করবে লিখো; প্রতিটির জন্য একটি করে testable hypothesis লেখো।

### I3. প্রস্তাবিত ৮-সপ্তাহের সময়সূচি (T5 পাইলটের পরের বাস্তবায়ন-পরিকল্পনা)

| সপ্তাহ | কাজ | Deliverable | Gate |
|---|---|---|---|
| 1 | Literature refresh (2026-12 পর্যন্ত), novelty audit আপডেট, metric/threshold freeze | Updated novelty memo; pre-registration note | Direct overlap পেলে reframe/pause |
| 2 | Reference solver, convergence, dataset splits | Synthetic reference arrays + convergence table | Reference tolerance pass |
| 3 | Baseline B0 deterministic PINN (dense → sparse) | Code + in-distribution error table | Baseline sanity pass |
| 4 | Ensemble M ∈ {1,3,5,10}, raw calibration metrics | Coverage/ECE/NLL/width plots | Ensemble stable |
| 5 | Perturbation family + OOD evaluation | In-distribution vs OOD reliability report | Failure variability pass |
| 6 | Post-hoc calibration (variance scaling/conformal) | Calibrated vs raw comparison | Improvement over raw? |
| 7 | Ablations: sampling, loss, ansatz, architecture; failure detection | Ablation table + risk–coverage/AUROC | Go/No-Go review |
| 8 | Analysis, limitations, reproducibility package, report | Final report + code/data release plan | Scope/claims audit |

**T5-সংযোগ:** এই সূচিতে প্রতিটি সপ্তাহ T5-এর একটি module-এর সঙ্গে যুক্ত; G ভিত্তি (reference/baseline) ছাড়া F/G-এর কোনো দাবি করা যাবে না। Compute: 1D grid ও ছোট MLP-র জন্য CPU/একক GPU যথেষ্ট হওয়ার কথা; তবু ensemble × অনেক \(\lambda\) × perturbation-এর budget আগে estimate করা দরকার।

### I4. পরিভাষা (সংক্ষিপ্ত Glossary)

- **Eigenstate / eigenvalue:** Hamiltonian-এর eigenfunction ও energy।
- **Fidelity:** \(F=|\langle\psi|\psi_{\rm ref}\rangle|^2\); **infidelity** \(=1-F\)।
- **Rayleigh quotient:** \(E[\psi]=\langle\psi|\hat H|\psi\rangle/\langle\psi|\psi\rangle\)।
- **Rayleigh–Ritz:** finite basis-এ generalized eigenproblem \(Kc=\epsilon Mc\)।
- **Avoided crossing:** parameter বদলে two branches কাছাকাছি এসে পুনরায় দূরে সরে যাওয়া, character বিনিময়সহ।
- **Sparse parameter sampling:** অল্প সংখ্যক parameter value-তে প্রশিক্ষণ।
- **Epistemic / aleatoric uncertainty:** model ignorance vs data-inherent randomness।
- **Calibration:** predicted uncertainty ও empirical frequencies-এর সামঞ্জস্য; **coverage**, **ECE**, **NLL**, **sharpness**।
- **Conformal prediction:** exchangeable calibration residual-এর quantile দিয়ে interval, marginal coverage guarantee।
- **OOD / distribution shift:** test distribution training distribution থেকে আলাদা।
- **Risk–coverage / selective prediction:** uncertainty threshold দিয়ে কিছু prediction reject করে error vs accept-fraction বিশ্লেষণ।
- **AUROC / AUPRC:** failure detection score-এর ranking ক্ষমতা।

### I5. পড়ার তালিকা (কোন section-এর সাথে কোন পেপার)

| Paper | প্রাথমিক section | কেন পড়বে |
|---|---|---|
| Raissi et al. (2017), Part I | D1–D2, G1 | PINN residual loss, autograd, UQ gap |
| Mattheakis et al. (2022) | B3, D5, E5 | Parametric PINN eigenvalue surface, non-variational energy head |
| Lakshminarayanan et al. (2017) | G1–G5 | Deep Ensembles, NLL, mixture variance, calibration/OOD |
| Wu et al. (2025) | B1, C1, D2, E5 | Energy-embedded excited-state PINN, deterministic accuracy limits |
| Vitoria et al. (2026) | B2–B5, E1–E4 | Rayleigh–Ritz eigenspace tracking, projection, symmetry breaking, avoided crossing, seeds |
| Mahmood et al. (2026a) | D2, C1 | PINN/PIQNN eigenvalue benchmark; table/extraction caveats |
| Mahmood et al. (2026b) | B5, D4, G1 | Physics-informed calibration of potential vs NN uncertainty; seed failures |

**পড়ার ক্রম (প্রস্তাব):** Raissi → Mattheakis → Wu → Vitoria → Lakshminarayanan → Mahmood 2026a → Mahmood 2026b → T5 brief/novelty audit। প্রতিটি পেপারের জন্য Section D–G-এর সংশ্লিষ্ট concept-টা পড়ার আগে/পরে মেলাও।

### I6. শেষ কথা: T5-এর মানসিক মডেল

T5-এর মূল প্রশ্নপত্র এক বাক্যে:

> **আমি যদি physics-informed eigenstate tracker-কে অল্প কয়েকটি \(\lambda\)-তে train করি, তবে সে কি এমন একটি uncertainty দিতে পারে যা (ক) তার প্রকৃত ভুলের সঙ্গে সম্পর্কিত, (খ) nominal coverage মেনে চলে, এবং (গ) potential perturbation-এর মতো distribution shift-এও failure-কে সৎভাবে সংকেত দেয়?**

এই প্রশ্নের উত্তর "হ্যাঁ" হলে T5 একটি empirical reliability protocol ও সম্ভবত calibration পদ্ধতির অবদান রাখতে পারে; "না" হলেও সৎভাবে REPORT করলে তা একটি গুরুত্বপূর্ণ negative result, যা future robust PINN eigen-solvers-এর জন্য দরকারি। যেকোনো ফলেই, দাবি হবে পরিমিত ও প্রমাণ-ভিত্তিক — "novel architecture" বা "first ever" নয়।

---

*এই রোডম্যাপটি পড়ার পর ব্যবহারকারীর উচিত T5 research brief, novelty/overlap audit এবং reading notes-এর সঙ্গে ক্রস-চেক করা; কোনো সূত্র, সংখ্যা বা দাবি সন্দেহ হলে মূল পেপার/PDF দেখে যাচাই করতে হবে।*
