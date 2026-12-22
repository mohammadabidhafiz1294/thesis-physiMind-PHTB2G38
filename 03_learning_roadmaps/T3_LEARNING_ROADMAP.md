# T3 বাংলা লার্নিং রোডম্যাপ — Hamiltonian Neural Networks-এর Reliability under Partial Observation, Correlated Noise ও Irregular Sampling

**T3 শিরোনাম:** *Reliability-Calibrated Hamiltonian Neural Networks under Partial Observation, Correlated Noise, and Irregular Sampling*

**সহজ ভাষায় T3:** Hamiltonian neural network (HNN) একটি Hamiltonian \(H_\theta(q,p)\) শেখে এবং Hamilton's equations ব্যবহার করে ভবিষ্যৎ prediction করে। এর বড় সুবিধা হলো এটি energy-consistent dynamics দিতে পারে। কিন্তু বাস্তব measurement-এ পুরো state \((q,p)\) মাপা যায় না—শুধু position বা state-এর একটি অংশ দেখা যায় (partial observation); noise সময়ের সঙ্গে correlated হতে পারে; আর sample সময়গুলোও সমান ব্যবধানে না হতে পারে (irregular sampling)। T3 প্রশ্ন করে: এই পরিস্থিতিতে HNN-এর prediction accuracy, latent-state recovery, এবং uncertainty calibration কি বিশ্বাসযোগ্য থাকে? Uncertainty বা diagnostic score কি rollout/latent failure আগে থেকে চিহ্নিত করতে পারে?

> **সততা:** এই রোডম্যাপ শেখা ও গবেষণা-পরিকল্পনার নথি, পরীক্ষার ফল নয়। T3-এর novelty সীমিত ও শর্তসাপেক্ষ: ASRNN, NHODE, BHNN, trajectory-consistent dropout, GP Hamiltonian methods আগেই আছে। T3-কে "প্রথম partial-observation HNN", "প্রথম Bayesian HNN", বা "প্রথম HNN uncertainty" বলা যাবে না। T3 বর্তমানে **DEFERRED**; এই রোডম্যাপ শেখার প্রস্তুতি, priority পরিবর্তন নয়।

---

## A. যাত্রা শুরু: T3-এর প্রশ্ন, সীমা ও ব্যবহার

### A1. T3 আসলে কী চায়

**Prioritization:** Essential

T3 চারটি প্রশ্ন করে:

1. **Accuracy ও stability:** partial observation, correlated noise ও irregular sampling একসঙ্গে থাকলে long-horizon rollout ও latent-state recovery কতটা ভাঙে?
2. **Calibration:** Bayesian, ensemble/dropout, GP—বিভিন্ন uncertainty পদ্ধতির interval কি nominal coverage ধরে রাখে?
3. **Identifiability:** latent state বা energy কখন recover করা যায়, আর non-identifiable/unreliable rollout diagnostic দিয়ে ধরা যায় কি না?
4. **Method ranking:** accuracy, calibration ও identifiability-এর ranking কি একই, নাকি method-গুলো trade-off করে?

**T3-সংযোগ:** প্রতিটি section-এর শেষে "T3-সংযোগ" অংশে দেখানো আছে এই ধারণা T3-এর কোন metric বা decision-এর সঙ্গে যুক্ত।

### A2. T3 যা নয়

**Prioritization:** Essential

- এটি নতুন HNN architecture বানানোর প্রতিযোগিতা নয়; T3-এর contribution একটি reliability/calibration benchmark ও diagnostic comparison।
- এটি "partial observation প্রথমবার" দাবি নয়; NHODE (Meltzer et al., 2026) latent encoder দিয়ে partial observation বিবেচনা করে এবং latent non-identifiability নোট করে।
- এটি "correlated noise-এ Hamiltonian learning প্রথমবার" দাবি নয়; ASRNN (Thapar & Gupta, 2026) sparse/irregular/correlated-noise data বিবেচনা করে।
- এটি "প্রথম Bayesian HNN" বা "প্রথম HNN uncertainty decomposition" দাবি নয়; BHNN ও trajectory-consistent dropout আগেই আছে।
- এটি বড় many-body, high-dimensional, বা real-world dynamics-এর প্রতিশ্রুতি নয়; T3-এর পরিসর ছোট 2–6 dimensional Hamiltonian system।
- T3-এর কোনো external experimental dataset প্রয়োজন নেই; সব benchmark synthetic।

**T3-সংযোগ:** এই সীমা মেনে T3-এর contribution হবে calibrated failure detection ও identifiability diagnostic-এর একটি ছোট, reproducible benchmark।

**সাধারণ ভুল ধারণা:** "HNN energy conserve করে, তাই uncertainty লাগে না।" — না; structure preservation accuracy/stability-এ সাহায্য করে, কিন্তু latent non-identifiability ও calibration সমস্যা সমাধান করে না।

**অনুশীলন:** নিজের ভাষায় ৩ বাক্যে T3-এর research question লেখো, যেখানে "partial observation", "correlated noise", এবং "calibration" থাকবে।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); Meltzer et al. (2026); Vosberg et al. (2026); Tachibana & Roberts (2026); McLennan et al. (2025)।

### A3. Prerequisite order ও রোডম্যাপের মানচিত্র

**Prioritization:** Essential

| ধাপ | Section | বিষয় | Prioritization | আগে দরকার |
|---:|---|---|---|---|
| 1 | B | Hamiltonian mechanics, symplectic integration, HNN, partial observation, noise | Essential | calculus, ODE, basic linear algebra, PyTorch basics |
| 2 | C | Benchmark systems, exact references, observation/noise/sampling generator | Essential | Section B |
| 3 | D | HNN, NHODE, ASRNN, BHNN, dropout, ensemble, GP baselines | Essential/Important | Section B–C |
| 4 | E | Rollout, latent recovery, calibration, failure metrics | Essential | Section C–D |
| 5 | F | Factorial sweep, seeds, pre-registration, gates, compute | Essential | Section C–E |
| 6 | G | Risks, overlap boundary, fallback | Essential | Section A–F |
| 7 | H | Ablation, figures, paper structure, staged schedule | Important | Section D–G |
| 8 | I | Mastery check ও readiness checklist | Essential | সব section |

**T3-সংযোগ:** T3 deferred থাকলেও এই ক্রমটি activation-এর আগে self-study plan; কোনো step experiment চালানো বোঝায় না।

**সাধারণ ভুল ধারণা:** "আগে বড় neural network train করলে দ্রুত ফল পাওয়া যাবে।" — না; exact reference, observation operator ও noise generator যাচাই না করে accuracy/calibration বোঝা যাবে না।

**অনুশীলন:** ৮টি ধাপের জন্য নিজের দক্ষতা 1–5 স্কেলে রেট করো এবং দুর্বল ধাপ চিহ্নিত করো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Meltzer et al. (2026)।

### A4. Prioritization label-এর অর্থ

**Prioritization:** Essential

- **Essential:** T3-এর minimum credible benchmark-এর জন্য অবশ্যই দরকার।
- **Important:** ভালো result ও paper quality-র জন্য দরকার; সময় কম হলে ছোট করা যায়, কিন্তু limitation লিখতে হবে।
- **Optional:** সময়/সম্পদ থাকলে করণীয়; না করলে feasibility নষ্ট হয় না।

**T3-সংযোগ:** T3 deferred হওয়ায় প্রথম pass-এ Essential-গুলোই যথেষ্ট; Important/Optional পরে।

**সাধারণ ভুল ধারণা:** "Optional মানে অপ্রয়োজনীয়।" — না; Optional মানে scope-এর বাইরে রাখা যায়, তবে limitation-এ লিখতে হবে।

**অনুশীলন:** Section B–I থেকে শুধু Essential subsection নিয়ে ২ সপ্তাহের পড়ার তালিকা বানাও।

**সম্পর্কিত পেপার:** T3 research brief; `T3_NOVELTY_OVERLAP_AUDIT.md`।

---

## B. Hamiltonian mechanics, symplectic integration ও HNN-এর ভিত্তি

### B1. Hamilton's equations ও phase space

**Prioritization:** Essential

**ধারণা:** State \(x=(q,p)\), \(q\in\mathbb R^d\) position/generalized coordinate, \(p\in\mathbb R^d\) momentum। Hamiltonian \(H(q,p)\) হলে:
\[
\dot q=\frac{\partial H}{\partial p},\qquad
\dot p=-\frac{\partial H}{\partial q},
\]
সংক্ষেপে \(\dot x=J\nabla H(x)\), যেখানে
\[
J=\begin{pmatrix}0&I\\-I&0\end{pmatrix},\qquad J^\top=-J.
\]
\(J\) symplectic; এর ফলে phase-space volume সংরক্ষিত থাকে (Liouville)।

**উদাহরণ:** Harmonic oscillator \(H(q,p)=\frac12(q^2+p^2)\) হলে \(\dot q=p\), \(\dot p=-q\); সমাধান \(q(t)=q_0\cos t+p_0\sin t\), \(p(t)=p_0\cos t-q_0\sin t\)।

**T3-সংযোগ:** HNN এই \(J\) structure ব্যবহার করে; T3-এর সব system Hamiltonian form-এ লেখা হবে।

**সাধারণ ভুল ধারণা:** "Hamiltonian মানে শুধু energy conservation।" — না; Hamiltonian structure symplectic geometry ও momentum/position coupling-ও নির্ধারণ করে।

**অনুশীলন:** \(q_0=1,p_0=0\) নিয়ে \(t=\pi/2\)-এ harmonic oscillator-এর \((q,p)\) হিসাব করো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Thapar & Gupta (2026)।

### B2. Symplectic integration ও energy drift

**Prioritization:** Essential

**ধারণা:** Ordinary Euler method symplectic নয়; দীর্ঘ rollout-এ energy drift করতে পারে। Symplectic Euler:
\[
p_{k+1}=p_k-\Delta t\,\nabla_q H(q_k,p_k),
\qquad
q_{k+1}=q_k+\Delta t\,\nabla_p H(q_k,p_{k+1}),
\]
অথবা leapfrog/Störmer–Verlet:
\[
p_{k+1/2}=p_k-\frac{\Delta t}{2}\nabla_q H(q_k),
\]
\[
q_{k+1}=q_k+\Delta t\,\nabla_p H(q_k,p_{k+1/2}),
\]
\[
p_{k+1}=p_{k+1/2}-\frac{\Delta t}{2}\nabla_q H(q_{k+1}).
\]
Symplectic integrator energy-কে হুবহু conserve করে না, কিন্তু bounded oscillation-এ রাখে; \(\Delta t\) কমালে energy error কমে।

**উদাহরণ:** Harmonic oscillator-এ leapfrog \(N=1000\) ধাপে energy drift oscillatory; অ-symplectic Euler-এ systematic drift বাড়তে পারে।

**T3-সংযোগ:** T3-এর HNN rollout symplectic scheme দিয়ে করতে হবে; energy drift metric E2।

**সাধারণ ভুল ধারণা:** "Symplectic integrator energy হুবহু conserve করে।" — না; এটি modified Hamiltonian conserve করে, energy bounded oscillation করে।

**অনুশীলন:** Harmonic oscillator-এ \(H=0.5\), \(\Delta t=0.1\) নিয়ে leapfrog-এর প্রথম ৩টি ধাপ হিসাব করো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Chen et al. (2019)।

### B3. HNN learning objective

**Prioritization:** Essential

**ধারণা:** HNN \(H_\theta(x)\) শেখে যাতে predicted vector field:
\[
\hat{\dot x}=J\nabla_x H_\theta(x)
\]
সত্য vector field-এর কাছাকাছি হয়। Derivative-based loss:
\[
\mathcal L_{\rm deriv}=\frac{1}{N}\sum_i
\left\|\hat{\dot x}(x_i)-\dot x_i\right\|^2.
\]
Rollout loss:
\[
\mathcal L_{\rm rollout}=\frac{1}{N}\sum_i
\left\|\hat x(t_i)-x(t_i)\right\|^2,
\]
যেখানে \(\hat x\) symplectic integration দিয়ে Euler/leapfrog ধাপে এগোয়। Partial observation-এ latent state encoder যোগ হতে পারে (NHODE-style)।

**উদাহরণ:** Harmonic oscillator-এ \(H_\theta=\frac12(a_\theta q^2+2b_\theta qp+c_\theta p^2)\) হলে gradient linear; noise-free data-তে \(a,b,c\to1\) শেখা উচিত। বাস্তবে partial observation-এ \(p\) না দেখে \(H_\theta\) ও latent \(p_0\) একসঙ্গে শেখাতে হবে।

**T3-সংযোগ:** T3-এর baseline HNN ও NHODE-style variant-এর ভিত্তি।

**সাধারণ ভুল ধারণা:** "HNN শুধু derivative loss দিয়েই সব latent state শিখে ফেলবে।" — না; partial observation-এ latent state observable না হলে derivative loss একা identifiability দেয় না।

**অনুশীলন:** Harmonic oscillator-এর quadratic \(H_\theta\)-এর জন্য \(\nabla_x H_\theta\) ও \(J\nabla_x H_\theta\) লিখে দেখাও।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Meltzer et al. (2026); Thapar & Gupta (2026)।

### B4. Partial observation ও latent state

**Prioritization:** Essential

**ধারণা:** Observation model:
\[
y(t_i)=C x(t_i)+\varepsilon_i,
\]
যেখানে \(C\) selects observed components। যেমন positions-only হলে \(C=[I\;0]\), তাই \(y=q\); \(p\) latent। Partial observation-এ HNN-কে latent initial state \(x_0\) বা encoder \(q(y)\mapsto x\) শিখতে হয়। NHODE-style model latent state encoder + HNN + neural ODE/rollout ব্যবহার করে।

**উদাহরণ:** Harmonic oscillator-এ যদি শুধু \(q(t)\) দেখা যায়, known frequency \(\omega=1\) হলে \(p=\dot q\) theoretically infer করা যায়; কিন্তু unknown \(H_\theta\)-এর সঙ্গে \(p\) ও \(H_\theta\) একসঙ্গে অনেক solution হতে পারে—এটি identifiability সমস্যা।

**T3-সংযোগ:** T3-এর RQ1 ও E3 latent recovery metric-এর ভিত্তি।

**সাধারণ ভুল ধারণা:** "Partial observation মানে শুধু কম data।" — না; এটি state-এর কিছু অংশ সম্পূর্ণ অদৃশ্য করে, যা latent ambiguity তৈরি করে।

**অনুশীলন:** Harmonic oscillator-এ positions-only observation \(q(t)\) থেকে \(p(t)\) বের করার একটি উপায় লেখো; unknown \(H\)-এর ক্ষেত্রে কেন কঠিন তা ২ বাক্যে লেখো।

**সম্পর্কিত পেপার:** Meltzer et al. (2026), Sec. 1–3।

### B5. Correlated noise ও irregular sampling

**Prioritization:** Essential

**ধারণা:** Observation noise zero-mean Gaussian, marginal variance \(\sigma^2\), temporal covariance:
\[
\operatorname{Cov}(\varepsilon_i,\varepsilon_j)=\sigma^2\rho^{|i-j|}.
\]
AR(1) generator:
\[
\varepsilon_i=\rho\varepsilon_{i-1}+\sqrt{1-\rho^2}\,u_i,\qquad u_i\sim\mathcal N(0,\sigma^2),
\]
তাহলে marginal variance \(\sigma^2\) একই থাকে, lag-1 covariance \(\rho\sigma^2\)। Irregular sampling: \(t_i\) uniform নয়, jittered বা missing-block; \(\Delta t_i\) অসম। Correlated noise + irregular grid একসঙ্গে derivative/rollout estimation-এ confounding তৈরি করে।

**উদাহরণ:** \(\sigma=0.1,\rho=0.6\) হলে lag-1 covariance \(0.006\); \(\rho=0.9,N=100\) হলে approximate \(N_{\rm eff}=N(1-\rho)/(1+\rho)\approx5.26\)—তাই 100 sample থাকলেও effective independent information অনেক কম।

**T3-সংযোগ:** T3-এর main factor: noise correlation \(\rho\) ও sampling regularity; H2 ও F1।

**সাধারণ ভুল ধারণা:** "\(\rho\) বাড়ালে noise কমে।" — না; marginal variance একই থাকে, temporal dependence বাড়ে।

**অনুশীলন:** \(\sigma=0.1,\rho=0.6\) হলে lag-1 ও lag-2 covariance হিসাব করো; \(N=200,\rho=0.9\) হলে \(N_{\rm eff}\) হিসাব করো।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); Tachibana & Roberts (2026)।

### B6. Observability, identifiability ও failure

**Prioritization:** Important

**ধারণা:** Observability প্রশ্ন: observed output \(y(t)\) থেকে latent state \(x(t)\) ও parameter \(H_\theta\) কতটা নির্ধারণ করা যায়? Non-identifiability মানে একাধিক latent trajectory/model একই observed output দিতে পারে। Partial observation + unknown Hamiltonian-এ latent state-এর scaling/shift ambiguity হতে পারে; ফলে rollout error কম হলেও latent recovery ভুল হতে পারে। Diagnostic: uncertainty spread, latent-state variance, residual, energy drift, pairwise ensemble disagreement।

**উদাহরণ:** যদি \(C\) শুধু \(q\) দেখায় এবং model \(p\)-কে একটি unobserved scale-এ শিখে, observed \(q\) rollout ঠিক থাকতে পারে কিন্তু latent \(p\) ভুল scale-এ থাকতে পারে; latent recovery error ধরা পড়বে শুধু latent ground truth থাকলে।

**T3-সংযোগ:** T3-এর RQ3 ও E3/E6; H3 বলে HNN structure latent non-identifiability ঠিক করে না।

**সাধারণ ভুল ধারণা:** "Observed rollout accurate হলে latent state অবশ্যই সঠিক।" — না; observed prediction latent-এর ভুল representation-এর প্রতি insensitive হতে পারে।

**অনুশীলন:** একটি 2D linear system-এ \(C=[1\;0]\) হলে observability matrix \([C;CA]\) লিখে rank দেখাও।

**সম্পর্কিত পেপার:** Meltzer et al. (2026); Vosberg et al. (2026)।

---

## C. Benchmark system, reference data ও generator

### C1. System নির্বাচন

**Prioritization:** Essential

**ধারণা:** T3-এর প্রস্তাবিত ছোট system:
- Harmonic oscillator (\(d=1\), analytical reference);
- Simple pendulum \(H=p^2/2+1-\cos q\) (\(d=1\));
- Duffing/Hénon–Heiles বা coupled oscillators (\(d=2\), \(2\)–\(4\) state dims);
- Optional: damped/forced extension শুধু তখনই যখন PHNN baseline যোগ করা হবে।

**উদাহরণ:** Pendulum-এর small-angle limit harmonic oscillator-এর সঙ্গে মেলে; large angle-এ nonlinear period বদলায়—HNN-এর long-horizon rollout-এ এটি ভালো test।

**T3-সংযোগ:** T3-এর synthetic ground truth ও system × observation × noise design।

**সাধারণ ভুল ধারণা:** "শুধু harmonic oscillator-এ test করলেই HNN-এর reliability বোঝা যায়।" — না; linear system-এ latent inference অনেক সহজ; nonlinear system দরকার।

**অনুশীলন:** Harmonic oscillator ও pendulum-এর \(H(q,p)\), \(\dot q,\dot p\) লেখো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Meltzer et al. (2026); Thapar & Gupta (2026)।

### C2. Reference integration ও convergence

**Prioritization:** Essential

**ধারণা:** Ground truth: known \(H\) ও initial condition থেকে high-accuracy reference integration (ছোট \(\Delta t\)-সহ symplectic, অথবা high-order adaptive integrator with tight tolerance)। Convergence check: \(\Delta t\) অর্ধেক করলে observed trajectory difference স্থির হওয়া; energy drift bounded থাকা; analytical case-এর সঙ্গে মিল।

**উদাহরণ:** Harmonic oscillator-এ leapfrog \(\Delta t=0.01,0.005,0.0025\) নিয়ে \(t=20\)-এ position difference তুলনা; analytical solution-এর সঙ্গে error \(\mathcal O(\Delta t^2)\) আশা করা যায়।

**T3-সংযোগ:** T3-এর ground truth reliability; reference error uncertainty calibration-কে দূষিত করতে পারে।

**সাধারণ ভুল ধারণা:** "ছোট \(\Delta t\) দিলেই reference সঠিক।" — না; integrator order, floating-point error ও rollout length বিবেচনা করতে হবে।

**অনুশীলন:** Harmonic oscillator-এ leapfrog-এর global error order ব্যাখ্যা করো এবং \(\Delta t\) অর্ধেক করলে error কত ভাগে কমবে লেখো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Chen et al. (2019)।

### C3. Observation operator, noise ও sampling generator

**Prioritization:** Essential

**ধারণা:** T3-এর factor:
- Observed fraction: full state, positions-only (\(C=[I\;0]\)), subset (e.g. one coordinate);
- Noise correlation \(\rho\in\{0,0.3,0.6,0.9\}\);
- Sampling: uniform, jittered (\(\Delta t_i\sim\mathrm{Uniform}[0.5,1.5]\Delta t\)), missing-block;
- Noise level \(\sigma\) (marginal variance fixed across \(\rho\))।

**উদাহরণ:** Positions-only harmonic oscillator-এ \(q(t_i)\) noisy measurement; \(p(t_i)\) latent। \(\rho=0\) হলে i.i.d. baseline; \(\rho=0.9\) হলে noise slow drift-এর মতো দেখায়।

**T3-সংযোগ:** T3-এর RQ1–RQ3 ও F1 factorial design।

**সাধারণ ভুল ধারণা:** "Correlated noise আর irregular sampling আলাদা factor, তাই একসঙ্গে দেখার দরকার নেই।" — না; T3-এর মূল প্রশ্ন তাদের interaction।

**অনুশীলন:** \(N=100\) sample-এর একটি jittered grid ও একটি missing-block grid generate করার pseudo-code লেখো।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); Meltzer et al. (2026)।

### C4. Splits, seeds ও leakage

**Prioritization:** Important

**ধারণা:** Train/validation/test আলাদা trajectory, initial condition ও noise realization দিয়ে; hyperparameter tuning validation-এ; final test একবার। Calibration-এর জন্য আলাদা held-out set। প্রতিটি trial-এর seed, system parameter, observation operator, noise seed, sampling seed সংরক্ষণ।

**উদাহরণ:** একই noise realization দিয়ে model select ও evaluate করলে coverage optimistic হবে; তাই seed আলাদা।

**T3-সংযোগ:** T3-এর calibration ও failure metric বিশ্বাসযোগ্য হতে leakage-free split দরকার।

**সাধারণ ভুল ধারণা:** "Synthetic data-তে leakage হয় না।" — না; একই trajectory/noise reuse করলে leakage হয়।

**অনুশীলন:** T3-এর জন্য train/validation/calibration/test split diagram আঁকো, যেখানে initial condition ও noise seed আলাদা।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); Vosberg et al. (2026)।

---

## D. Method ও baseline

### D1. Standard HNN

**Prioritization:** Essential

**ধারণা:** Fully observed state-এ \(H_\theta\) শিখে \(J\nabla H_\theta\) দিয়ে vector field predict করা; symplectic integrator দিয়ে rollout। Standard HNN T3-এর simplest baseline, কিন্তু partial observation-এ সরাসরি প্রযোজ্য নয়—latent state বা encoder দরকার।

**উদাহরণ:** Harmonic oscillator full-state data-তে HNN \(H_\theta\) শিখে rollout করলে energy drift কম হওয়া উচিত; positions-only-তে standard HNN-কে latent \(p\) অনুমান করতে হয়।

**T3-সংযোগ:** T3-এর baseline D1; partial observation-এর প্রভাব isolate করতে full-state vs partial-state তুলনা।

**সাধারণ ভুল ধারণা:** "Standard HNN partial observation-এও একইভাবে কাজ করে।" — না; unobserved state initialization/learning আলাদা সমস্যা।

**অনুশীলন:** Standard HNN-এর loss ও rollout step লিখে ফেলো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Meltzer et al. (2026)।

### D2. NHODE-style latent encoder

**Prioritization:** Important

**ধারণা:** Partial observation-এ NHODE-style model:
\[
z_0 = E_\phi(y_{\rm obs}),\qquad
\dot z = J\nabla H_\theta(z),
\]
যেখানে \(z=(q,p)\) latent state, \(E_\phi\) encoder; observed \(y=Cz\) দিয়ে loss। Encoder + HNN + rollout একসঙ্গে train করা হয়।

**উদাহরণ:** Positions-only pendulum-এ encoder initial latent \(p_0\) অনুমান করে; তারপর HNN rollout করে future \(q(t)\) predict করে।

**T3-সংযোগ:** T3-এর partial-observation baseline; latent non-identifiability-এর প্রধান উৎস।

**সাধারণ ভুল ধারণা:** "Encoder থাকলেই latent state identifiable।" — না; encoder multiple latent solution দিতে পারে; identifiability diagnostic দরকার।

**অনুশীলন:** NHODE-style encoder+HNN-এর training loss-এর ৩টি term লেখো (observed rollout, latent regularization/energy, initial condition)।

**সম্পর্কিত পেপার:** Meltzer et al. (2026)।

### D3. ASRNN-style sparse/irregular/correlated-noise baseline

**Prioritization:** Important

**ধারণা:** ASRNN (Thapar & Gupta, 2026) sparse, irregular, correlated-noise Hamiltonian data থেকে symbolic/parameterized dynamics শেখে; দুটি irregular time point per trajectory ব্যবহার করে। T3-তে এটি baseline: partial observation-এর সঙ্গে এর performance তুলনা করা হবে।

**উদাহরণ:** Irregular sparse data-তে ASRNN-style model trajectory reconstruction করে; T3-তে এটিকে positions-only + correlated noise-এর সঙ্গে চালিয়ে দেখানো যায় কোথায় ভাঙে।

**T3-সংযোগ:** T3-এর closest competitor baseline; ASRNN-এর সঙ্গে T3-এর পার্থক্য হলো partial observation + calibrated UQ comparison।

**সাধারণ ভুল ধারণা:** "ASRNN correlated noise বিবেচনা করে, তাই T3-এর প্রশ্নের উত্তর দিয়ে দিয়েছে।" — না; ASRNN partial observation ও calibrated UQ jointly বিবেচনা করে না।

**অনুশীলন:** ASRNN-এর input setting (sparse/irregular/correlated noise) ও T3-এর input setting-এর ২টি পার্থক্য লেখো।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026)।

### D4. Bayesian HNN (BHNN)

**Prioritization:** Important

**ধারণা:** BHNN (Vosberg et al., 2026) energy-consistent dynamics-এর জন্য closed-form Bayesian last-layer uncertainty দেয়। T3-তে BHNN-এর interval coverage partial observation, correlated noise ও irregular sampling-এ পরীক্ষা করা হবে।

**উদাহরণ:** BHNN posterior predictive interval \(q(t)\)-এর জন্য বের করে empirical coverage মাপা যায়; কিন্তু BHNN-এর Bayesian last-layer uncertainty latent encoder-এর uncertainty আলাদাভাবে model করে না।

**T3-সংযোগ:** T3-এর uncertainty baseline; H2 calibration test।

**সাধারণ ভুল ধারণা:** "Bayesian last-layer মানে পুরো model uncertainty সঠিক।" — না; এটি শুধু last layer-এর uncertainty; latent encoder/model misspecification আলাদা।

**অনুশীলন:** BHNN-এর posterior predictive mean/variance বের করার conceptual ধাপ লেখো।

**সম্পর্কিত পেপার:** Vosberg et al. (2026)।

### D5. Trajectory-consistent dropout

**Prioritization:** Important

**ধারণা:** Tachibana & Roberts (2026) HNN-এ trajectory-consistent dropout দিয়ে epistemic ও aleatoric uncertainty আলাদা করে। T3-তে partial observation + correlated noise-এ এই decomposition কতটা calibrate থাকে তা পরীক্ষা।

**উদাহরণ:** Correlated noise-কে dropout aleatoric uncertainty ভুলভাবে interpret করতে পারে; trajectory-consistent dropout-এর coverage test দরকার।

**T3-সংযোগ:** T3-এর uncertainty decomposition baseline; H2 ও E5।

**সাধারণ ভুল ধারণা:** "Epistemic/aleatoric decomposition সবসময় সঠিক।" — না; misspecified noise model হলে decomposition ভুল হতে পারে।

**অনুশীলন:** Epistemic ও aleatoric uncertainty-এর সংজ্ঞা ও একটি উদাহরণ লেখো।

**সম্পর্কিত পেপার:** Tachibana & Roberts (2026)।

### D6. Deep ensemble ও GP Hamiltonian baseline

**Prioritization:** Important

**ধারণা:** Deep ensemble: একই architecture-এর multiple seed/model train করে prediction spread বের করা; GP Hamiltonian (McLennan et al., 2025) probabilistic dynamics শেখে। T3-তে ensemble/GP baseline হিসেবে coverage ও failure detection তুলনা করা হবে।

**উদাহরণ:** Deep ensemble-এর সদস্যদের disagreement uncertainty; correlated noise-এ row-wise bootstrap/independent seeds overconfident হতে পারে। GP small trajectories-এ ভালো, কিন্তু data বাড়লে scale খারাপ হয়।

**T3-সংযোগ:** T3-এর uncertainty baseline comparison; E4/E6।

**সাধারণ ভুল ধারণা:** "Ensemble spread = Bayesian posterior।" — না; ensemble spread calibration guarantee দেয় না।

**অনুশীলন:** Deep ensemble-এর ৫ সদস্যের mean/variance হিসাব করার formula লেখো।

**সম্পর্কিত পেপার:** McLennan et al. (2025); Tachibana & Roberts (2026)।

### D7. Output-error PHNN (optional)

**Prioritization:** Optional

**ধারণা:** Moradi et al. (2025) output-error noise model সহ port-Hamiltonian NN প্রস্তাব করে; T3-এর মূল scope conservative Hamiltonian, কিন্তু dissipation/forcing যোগ করলে output-error baseline প্রাসঙ্গিক। এটি optional extension।

**উদাহরণ:** Damped pendulum-এ energy কমে; conservative HNN ভুল করবে; PHNN output-error model noise ও dissipation আলাদা করতে পারে।

**T3-সংযোগ:** T3-এর optional extension; মূল scope ছোট রাখতে হবে।

**সাধারণ ভুল ধারণা:** "PHNN যোগ করলে T3-এর সব প্রশ্নের উত্তর মিলবে।" — না; এটি ভিন্ন model class ও বাড়তি scope।

**অনুশীলন:** Conservative HNN ও PHNN-এর একটি পার্থক্য লেখো।

**সম্পর্কিত পেপার:** Moradi et al. (2025)।

---

## E. Reliability, identifiability ও calibration metric

### E1. Rollout error (observed ও latent)

**Prioritization:** Essential

**ধারণা:** Observed rollout error:
\[
e_{\rm obs}=\frac{\|\hat y-y\|_2}{\|y\|_2},
\]
latent recovery error:
\[
e_{\rm lat}=\frac{\|\hat x_{\rm lat}-x_{\rm lat}\|_2}{\|x_{\rm lat}\|_2}.
\]
Long-horizon error আলাদা horizon-এ রিপোর্ট; observed error ভালো হলেও latent error খারাপ হতে পারে।

**উদাহরণ:** Positions-only pendulum-এ future \(q(t)\) predicted error 0.05 হলেও latent \(p(t)\) error 0.30 হতে পারে; latent error শুধু ground-truth latent থাকলে মাপা যায়।

**T3-সংযোগ:** T3-এর RQ1 ও E1; calibration-এর থেকে accuracy আলাদা।

**সাধারণ ভুল ধারণা:** "Observed rollout error কম মানে model state সঠিক।" — না; latent ambiguity observed output-এ ধরা নাও পড়তে পারে।

**অনুশীলন:** একটি toy trajectory-তে observed ও latent relative error হিসাব করো।

**সম্পর্কিত পেপার:** Meltzer et al. (2026); Thapar & Gupta (2026)।

### E2. Energy drift

**Prioritization:** Essential

**ধারণা:** Predicted rollout-এ energy:
\[
H_\theta(\hat x(t_k))-H_\theta(\hat x(t_0)),
\]
এবং true Hamiltonian \(H(\hat x)\) দিয়ে energy error। Symplectic HNN-এ energy bounded oscillation থাকা উচিত; non-symplectic বা noisy latent rollout-এ drift বাড়তে পারে।

**উদাহরণ:** Leapfrog harmonic oscillator-এ energy error \(10^{-3}\) bounded থাকলে ভালো; time-এর সঙ্গে monotonic drift বাড়লে integrator/model সমস্যা।

**T3-সংযোগ:** T3-এর stability metric; H1 ও E2।

**সাধারণ ভুল ধারণা:** "Energy drift শূন্য হলেই dynamics সঠিক।" — না; ভুল phase/amplitude থাকলেও energy conserve হতে পারে।

**অনুশীলন:** Harmonic oscillator-এ leapfrog-এর energy error formula approximate লেখো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Chen et al. (2019)।

### E3. Latent-state recovery ও identifiability diagnostic

**Prioritization:** Essential

**ধারণা:** Latent recovery error \(e_{\rm lat}\); identifiability diagnostic: latent posterior/ensemble variance, observed-output sensitivity to latent, pairwise ensemble latent disagreement। Non-identifiable হলে latent variance বড় হওয়া উচিত, কিন্তু misspecified model-এ তা overconfident-ও হতে পারে।

**উদাহরণ:** Multiple ensemble members observed \(q(t)\)-তে একই রকম prediction দিলেও latent \(p(t)\)-তে ভিন্ন হতে পারে; pairwise latent disagreement এটি ধরতে পারে।

**T3-সংযোগ:** T3-এর RQ3; H3 ও E3/E6।

**সাধারণ ভুল ধারণা:** "Latent recovery error শুধু optimization সমস্যা।" — না; এটি fundamental identifiability সমস্যাও হতে পারে।

**অনুশীলন:** Ensemble-এর latent disagreement ও observed disagreement-এর পার্থক্য ২ বাক্যে লেখো।

**সম্পর্কিত পেপার:** Meltzer et al. (2026); Vosberg et al. (2026)।

### E4. Interval coverage ও calibration

**Prioritization:** Essential

**ধারণা:** Nominal \(1-\alpha\) interval \(CI\) হলে empirical coverage:
\[
\widehat{\mathrm{Cov}}(\alpha)=\frac1N\sum_{i=1}^N
\mathbf 1\{y_i\in CI_i\}.
\]
Calibration error \(| \widehat{\mathrm{Cov}}(\alpha)-(1-\alpha)|\), ECE (confidence bins), interval width, NLL (যদি probabilistic model)। Calibration curve/reliability diagram আঁকতে হবে।

**উদাহরণ:** 90% interval 100 trial-এ 72 বার true value ধরলে coverage 0.72, gap \(-0.18\)—strong undercoverage।

**T3-সংযোগ:** T3-এর RQ2; H2 ও E4।

**সাধারণ ভুল ধারণা:** "Average error কম মানে interval calibrated।" — না; accuracy ও calibration আলাদা।

**অনুশীলন:** \(N=50\), nominal 90%, observed coverage 0.78 হলে gap ও approximate SE হিসাব করো।

**সম্পর্কিত পেপার:** Tachibana & Roberts (2026); Vosberg et al. (2026)।

### E5. Interval width, epistemic–aleatoric decomposition

**Prioritization:** Important

**ধারণা:** Coverage-এর সঙ্গে width ও sharpness; epistemic uncertainty (model/data knowledge) ও aleatoric uncertainty (observation noise) আলাদা করলে দেখা যায় correlated noise-এ কোন অংশ ভুল interpret হচ্ছে। Width অতিরিক্ত বড় হলে utility কমে; interval score coverage ও width একসঙ্গে মাপে।

**উদাহরণ:** \(\rho=0.9\)-এ aleatoric component ছোট দেখালেও actual correlated residual বড় হতে পারে; decomposition ভুল calibrated হলে failure detection বিভ্রান্ত হবে।

**T3-সংযোগ:** T3-এর RQ2 ও H2; E5।

**সাধারণ ভুল ধারণা:** "Aleatoric uncertainty data থেকে সরাসরি অনুমান করা যায়।" — না; noise model misspecified হলে decomposition identifiable নয়।

**অনুশীলন:** Epistemic vs aleatoric uncertainty-এর ২টি example লেখো (একটি model knowledge, একটি measurement noise)।

**সম্পর্কিত পেপার:** Tachibana & Roberts (2026)।

### E6. Failure detection, AUROC ও risk–coverage

**Prioritization:** Important

**ধারণা:** Failure label: rollout error \(>\) threshold বা latent recovery error \(>\) threshold। Score: uncertainty spread, energy drift, latent disagreement, residual। AUROC/AUPRC এবং risk–coverage curve দিয়ে failure detection মাপা।

**উদাহরণ:** Uncertainty score উচ্চ failure-এর trial-গুলোকে ভালোভাবে rank করলে AUROC 0.7+ হতে পারে; তবে calibration আলাদা metric।

**T3-সংযোগ:** T3-এর RQ3 ও H4।

**সাধারণ ভুল ধারণা:** "Uncertainty score failure detect করলে interval calibrated।" — না; ranking ও calibration আলাদা।

**অনুশীলন:** ১০টি trial-এর toy score/label দিয়ে AUROC-এর ধারণা ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** T3 research brief; Tachibana & Roberts (2026)।

### E7. Runtime ও compute

**Prioritization:** Optional

**ধারণা:** Training time, rollout time, ensemble size, GP scaling রিপোর্ট করা ভালো; T3-এর primary contribution scientific reliability, speed নয়।

**T3-সংযোগ:** T3 deferred ও CPU feasibility।

**সাধারণ ভুল ধারণা:** "দ্রুত model সবসময় ভালো।" — না; accuracy, calibration ও runtime আলাদা axis।

**অনুশীলন:** 2D system-এ 5-member ensemble-এর approximate training budget লেখো।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); McLennan et al. (2025)।

---

## F. T3 পরীক্ষা-নকশা

### F1. Factor ও level

**Prioritization:** Essential

**ধারণা:** Factorial sweep:
- System: harmonic oscillator, pendulum, Duffing/Hénon–Heiles, coupled oscillators;
- Observed fraction: full, positions-only, subset;
- Noise correlation: \(\rho\in\{0,0.3,0.6,0.9\}\);
- Sampling: uniform, jittered, missing-block;
- Noise level \(\sigma\);
- Method: HNN, NHODE, ASRNN-style, BHNN, dropout, ensemble, GP।

**উদাহরণ:** একটি pilot grid: 2 systems × 2 observed fractions × 2 \(\rho\) × 2 sampling × 2 methods = 32 cells; full grid larger but small state dims CPU-feasible।

**T3-সংযোগ:** T3-এর RQ1–RQ4 design।

**সাধারণ ভুল ধারণা:** "সব factor একসঙ্গে না বদলালে interaction বোঝা যাবে না।" — না; factorial design interaction estimate করে, তবে pilot-এ resource সীমিত রাখতে হয়।

**অনুশীলন:** T3-এর 2×2×2 pilot grid লিখে মোট cell হিসাব করো।

**সম্পর্কিত পেপার:** T3 research brief; Thapar & Gupta (2026)।

### F2. Seed, trial ও reporting

**Prioritization:** Essential

**ধারণা:** প্রতিটি cell-এ multiple independent initial conditions/noise/sampling realization (e.g. 10–20 seeds); mean/median/worst-case, coverage-এর Monte Carlo error, সব failure trial রিপোর্ট। Seed, system parameter, observation operator, noise seed, sampling seed, optimizer config সংরক্ষণ।

**উদাহরণ:** \(M=20\), nominal 95% coverage estimate-এর SE \(\sqrt{0.95\cdot0.05/20}\approx0.049\); তাই ছোট পার্থক্য নির্ভরযোগ্যভাবে বোঝা কঠিন।

**T3-সংযোগ:** T3-এর validation quality ও honest reporting।

**সাধারণ ভুল ধারণা:** "একটি seed-এ ভালো rollout দেখালেই model ভালো।" — না; randomness distribution দরকার।

**অনুশীলন:** \(M=10,20\) এবং \(p=0.90\) হলে coverage estimate-এর approximate SE হিসাব করো।

**সম্পর্কিত পেপার:** Vosberg et al. (2026); T3 research brief।

### F3. Pre-registration ও gate

**Prioritization:** Essential

**ধারণা:** Primary metrics আগে ঠিক: rollout error, latent recovery error, coverage at nominal 90%, failure AUROC। Gate:
- G1: reference integrator convergence/analytical check;
- G2: noise/sampling generator empirical marginal variance ও lag-1 correlation match target;
- G3: full-state baseline sanity (HNN recovers harmonic oscillator);
- G4: partial-observation pilot shows measurable latent/calibration issue before full sweep।

**উদাহরণ:** G2 না পেরিয়ে calibration চালালে noise generator-এর ভুলই coverage পরিবর্তন করবে।

**T3-সংযোগ:** T3-এর timeline ও credibility।

**সাধারণ ভুল ধারণা:** "Gate মানে ফল পছন্দমতো বদলানো যাবে না।" — না; exploratory analysis আলাদা চিহ্নিত করা যায়, তবে primary conclusion আগে ঠিক করা উচিত।

**অনুশীলন:** T3-এর ৪টি primary metric ও ২টি stop/go criterion লেখো।

**সম্পর্কিত পেপার:** T3 research brief; Thapar & Gupta (2026)।

### F4. Compute budget

**Prioritization:** Important

**ধারণা:** Small state dimension (2–6), short-to-medium rollout, CPU-only PyTorch/NumPy/SciPy; ensemble/dropout feasible on laptop; GP small data-তে feasible but data বাড়লে scale খারাপ। T3-এর NHODE/ASRNN reimplementation time main cost, compute নয়।

**উদাহরণ:** 2D system-এ 100–500 trajectories, 3–5 member ensemble, 1000 epoch—CPU-তে minutes-to-hours; GP \(N>1000\)-এ ব্যয়বহুল হতে পারে।

**T3-সংযোগ:** T3 deferred-এর একটি কারণ crowded baseline reimplementation; activation-এর আগে budget দরকার।

**সাধারণ ভুল ধারণা:** "Small system মানে implementation সহজ।" — না; NHODE encoder, ASRNN symbolic part, GP baseline আলাদা engineering।

**অনুশীলন:** 3টি baseline-এর approximate training time ও memory লেখো।

**সম্পর্কিত পেপার:** T3 research brief; `FINAL_12_16_WEEK_RESEARCH_PLAN.md`।

### F5. Optional extension: dissipation/forcing

**Prioritization:** Optional

**ধারণা:** Conservative Hamiltonian scope-এর বাইরে damped/forced system যোগ করলে PHNN/output-error baseline প্রাসঙ্গিক। এটি T3-এর মূল প্রশ্ন বদলে দিতে পারে; তাই আলাদা exploratory section-এ রাখতে হবে।

**উদাহরণ:** Damped pendulum-এ energy কমে; conservative HNN ভুল করবে; PHNN output-error noise model সাহায্য করতে পারে।

**T3-সংযোগ:** T3-এর scope control; optional extension।

**সাধারণ ভুল ধারণা:** "Dissipation যোগ করলে T3 আরও general।" — না; এটি নতুন research question ও বাড়তি scope।

**অনুশীলন:** Conservative vs dissipative system-এর energy behaviour ২ বাক্যে লেখো।

**সম্পর্কিত পেপার:** Moradi et al. (2025)।

---

## G. ঝুঁকি, সীমা ও fallback

### G1. Latent non-identifiability

**Prioritization:** Essential

**ধারণা:** Partial observation + unknown Hamiltonian-এ latent state genuinely non-identifiable হতে পারে; ফলে accuracy/calibration ফলাফল negative হতে পারে। এটি ব্যর্থতা নয়—T3-এর একটি প্রত্যাশিত ফল হতে পারে: non-identifiability diagnostic ও calibrated failure detection দেখানো।

**T3-সংযোগ:** T3-এর RQ3; H3।

**সাধারণ ভুল ধারণা:** "Non-identifiable মানে experiment ব্যর্থ।" — না; non-identifiability-এর শর্ত ও diagnostic দেখানোই বৈজ্ঞানিক অবদান।

**অনুশীলন:** কোন observation operator-এ pendulum-এর latent \(p\) identifiable হতে পারে তার ২টি শর্ত লেখো।

**সম্পর্কিত পেপার:** Meltzer et al. (2026)।

### G2. Baseline reimplementation risk

**Prioritization:** Essential

**ধারণা:** ASRNN, NHODE, BHNN, trajectory-consistent dropout—সবই recent; public code না থাকলে reimplementation কঠিন। T3-এর baseline plan-এ reduced baseline set (HNN, NHODE-style, ensemble, GP) fallback রাখতে হবে।

**T3-সংযোগ:** T3 deferred-এর প্রধান কারণ crowded 2026 baseline field; F3/G2।

**সাধারণ ভুল ধারণা:** "Paper-এর formula থাকলে code সহজ।" — না; encoder training, latent loss weighting, symbolic component-এ অনেক detail থাকে।

**অনুশীলন:** T3-এর ৪টি baseline-এর মধ্যে কোন ২টি reduced set-এ রাখবে এবং কেন লেখো।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); Meltzer et al. (2026); Vosberg et al. (2026); Tachibana & Roberts (2026)।

### G3. Correlated noise confounding

**Prioritization:** Essential

**ধারণা:** Correlated noise marginal variance একই রাখলেও effective sample size কমায়; \(\rho\) বাড়লে uncertainty spread বাড়তে পারে বা model overconfident হতে পারে। Noise correlation-কে sampling irregularity-র সঙ্গে confound করা যাবে না; report marginal variance, \(\rho\), correlation length, \(N_{\rm eff}\)।

**T3-সংযোগ:** T3-এর H2 ও F1।

**সাধারণ ভুল ধারণা:** "\(\rho\) বদলালে noise level একই থাকে, তাই তুলনা সহজ।" — না; dependence বদলায়, effective information কমে।

**অনুশীলন:** \(\rho=0,0.3,0.6,0.9\)-এ \(N=200\)-এর \(N_{\rm eff}\) হিসাব করো।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); Tachibana & Roberts (2026)।

### G4. Optimization ও symplectic rollout

**Prioritization:** Important

**ধারণা:** HNN training unstable হতে পারে; symplectic integrator step size ভুল হলে rollout error বাড়ে; latent encoder-এর gradient imbalance হতে পারে। Fixed optimizer budget, gradient clipping, multiple seeds, rollout loss weighting verify করতে হবে।

**T3-সংযোগ:** T3-এর implementation risk; G1/G2 gate।

**সাধারণ ভুল ধারণা:** "HNN সবসময় ভালো converge করে।" — না; optimization landscape ও loss weighting গুরুত্বপূর্ণ।

**অনুশীলন:** Derivative loss vs rollout loss weighting-এর trade-off ২ বাক্যে লেখো।

**সম্পর্কিত পেপার:** Greydanus et al. (2019); Meltzer et al. (2026)।

### G5. Small-system scope

**Prioritization:** Essential

**ধারণা:** T3-এর ফল 2–6 dimensional synthetic Hamiltonian system-এর জন্য; high-dimensional, chaotic many-body, real-world data-তে সরাসরি সাধারণীকরণ করা যাবে না। Small system-এ exact reference শক্তিশালী, কিন্তু external validity সীমিত।

**T3-সংযোগ:** T3-এর limitations section।

**সাধারণ ভুল ধারণা:** "Small Hamiltonian system-এর ফল বড় system-এ সরাসরি খাটে।" — না।

**অনুশীলন:** T3-এর ৩টি scope limitation লেখো।

**সম্পর্কিত পেপার:** Meltzer et al. (2026); T3 research brief।

### G6. Fallback plan

**Prioritization:** Important

**ধারণা:** Latent recovery non-identifiable হলে scope-কে calibrated failure detection ও identifiability diagnostic-এ reframe; baseline reproduce না হলে reduced baseline set (HNN, NHODE-style, ensemble, GP) ব্যবহার করে deviation document; direct overlap পেলে targeted refresh করে scope সংকুচিত।

**T3-সংযোগ:** T3 deferred activation-এর শর্ত।

**সাধারণ ভুল ধারণা:** "Fallback নিলে contribution থাকে না।" — না; honest diagnostic benchmark ও negative result-ও contribution হতে পারে।

**অনুশীলন:** T3-এর ৩টি fallback trigger লেখো।

**সম্পর্কিত পেপার:** T3 research brief; `T3_NOVELTY_OVERLAP_AUDIT.md`।

---

## H. বিশ্লেষণ, লেখা ও staged schedule

### H1. Ablation ও interaction

**Prioritization:** Important

**ধারণা:** Ablation: শুধু partial observation, শুধু correlated noise, শুধু irregular sampling, এদের interaction; noise model (i.i.d. vs correlated), symplectic vs non-symplectic rollout, ensemble size, latent regularization। Interaction plot: observed fraction × \(\rho\); sampling × \(\rho\); method × regime।

**উদাহরণ:** Correlated noise-এর প্রভাব \(\rho=0.9\)-এ strong হলেও \(\rho=0.3\)-এ দুর্বল হতে পারে; sampling irregularity-র সঙ্গে interaction থাকতে পারে।

**T3-সংযোগ:** T3-এর scientific value ablation-এর উপর নির্ভর করে।

**সাধারণ ভুল ধারণা:** "Average error দিয়ে interaction বোঝা যায়।" — না; regime-wise plot দরকার।

**অনুশীলন:** observed fraction × \(\rho\)-এর একটি 2×2 interaction table-এর example labels বানাও।

**সম্পর্কিত পেপার:** Thapar & Gupta (2026); Meltzer et al. (2026)।

### H2. Figures ও tables

**Prioritization:** Important

**ধারণা:** প্রস্তাবিত figures:
1. Reference convergence/energy check;
2. Example observed vs latent rollout for full/partial;
3. Coverage/calibration curves by method and \(\rho\);
4. Latent recovery vs observed rollout error scatter;
5. Failure-detection ROC/risk–coverage;
6. Ablation/interaction heatmaps।

**T3-সংযোগ:** T3-এর reliability message ভিজ্যুয়ালি দেখাতে হবে।

**সাধারণ ভুল ধারণা:** "শুধু একটি example trajectory দেখালেই হয়।" — না; distribution ও worst-case দরকার।

**অনুশীলন:** প্রতিটি figure-এর জন্য ১টি message বাক্যে লেখো।

**সম্পর্কিত পেপার:** T3 research brief; Vosberg et al. (2026)।

### H3. Paper structure

**Prioritization:** Important

**ধারণা:** সম্ভাব্য structure: (1) Introduction/gap; (2) Hamiltonian/HNN background; (3) partial observation/noise/sampling benchmark; (4) baselines; (5) metrics; (6) rollout/latent results; (7) calibration/failure results; (8) limitations; (9) conclusion। Contribution "reliability benchmark/diagnostic", নতুন architecture নয়।

**T3-সংযোগ:** T3 brief-এর 23 section-এর সঙ্গে মিলিয়ে লেখা যাবে।

**সাধারণ ভুল ধারণা:** "Paper-এ শুধু positive calibration result দরকার।" — না; negative/mixed result-ও honest contribution।

**অনুশীলন:** নিজের paper-এর জন্য section-by-section outline লেখো।

**সম্পর্কিত পেপার:** T3 research brief; T3 novelty audit।

### H4. Staged schedule (T3 deferred; activation হলে)

**Prioritization:** Essential

T3 বর্তমানে deferred; নিচের schedule activation-এর পরের প্রস্তুতি, এখন কোনো কাজ সম্পন্ন নয়।

| Stage | সময় | কাজ | Deliverable / gate |
|---|---:|---|---|
| S0 | 1–2 দিন | System, observation operator, noise/sampling convention freeze | Protocol note |
| S1 | Week 1 | Reference integrators, analytical harmonic oscillator/pendulum checks, convergence | G1: reference report |
| S2 | Week 2 | Noise/sampling generator; empirical variance/autocorrelation checks | G2: generator validation |
| S3 | Week 3 | Standard HNN full-state sanity; symplectic rollout | G3: baseline sanity |
| S4 | Week 4–5 | NHODE-style partial-observation baseline; BHNN/dropout/ensemble/GP reduced set | Baseline implementations |
| S5 | Week 6 | Pilot sweep: observed fraction × \(\rho\) × sampling | Pilot report; metric freeze |
| S6 | Week 7–8 | Main sweep (reduced grid if CPU-bound); seeds; calibration/latent analysis | Main results + figures |
| S7 | Week 9 | Ablation, robustness, negative results, limitations | Ablation report |
| S8 | Week 10–12 | Manuscript draft/QA (if activated); reproducibility appendix | Draft + appendix |

**T3-সংযোগ:** T3 deferred থাকায় S0–S2 শুধু শেখা/পরিকল্পনা; experiment চালানো এই build-mode-এর অনুমতি নয়।

**সাধারণ ভুল ধারণা:** "Deferred মানে রোডম্যাপ বাতিল।" — না; deferred মানে priority কম, শেখার প্রস্তুতি সংরক্ষিত।

**অনুশীলন:** S1-এর convergence gate-এর ৩টি quantitative criterion লেখো।

**সম্পর্কিত পেপার:** T3 research brief; `FINAL_RESEARCH_RECOMMENDATION.md`।

---

## I. মাস্টারি যাচাই ও readiness checklist

### I1. Conceptual প্রশ্ন (১০টি)

**Prioritization:** Essential

1. Hamilton's equations \(\dot x=J\nabla H(x)\)-এ \(J\)-এর role কী?
2. Symplectic integrator energy হুবহু conserve না করলেও কেন দীর্ঘ rollout-এ ভালো?
3. HNN-এর derivative loss ও rollout loss-এর পার্থক্য কী?
4. Partial observation-এ latent state learning কেন identifiability সমস্যা তৈরি করে?
5. AR(1) noise-এ marginal variance কীভাবে ধরে রাখা হয়?
6. Correlated noise-এ \(N_{\rm eff}\) কেন কমে, আর এটি calibration-কে কীভাবে প্রভাবিত করে?
7. Interval coverage, width ও ECE-এর সংজ্ঞা দাও।
8. Epistemic ও aleatoric uncertainty-এর পার্থক্য কী?
9. Latent recovery error ও observed rollout error কেন আলাদা হতে পারে?
10. Failure detection-এ AUROC ও risk–coverage curve কী দেখায়?

### I2. Practical প্রশ্ন (৫টি, CPU-friendly)

**Prioritization:** Essential

1. Harmonic oscillator \(q_0=1,p_0=0\)-এ \(t=\pi/2\)-এ \((q,p)\) হিসাব করো।
2. Harmonic oscillator-এ leapfrog-এর প্রথম ৩টি ধাপ \(\Delta t=0.1\)-এ হিসাব করো এবং energy error মাপো।
3. \(\sigma=0.1,\rho=0.6\)-এ lag-1 ও lag-2 covariance; \(N=200,\rho=0.9\)-এ approximate \(N_{\rm eff}\) হিসাব করো।
4. \(M=20\), nominal 90% interval-এ observed coverage 0.82 হলে gap ও approximate SE হিসাব করো।
5. T3-এর জন্য 2 systems × 2 observed fractions × 2 \(\rho\) × 2 sampling × 2 methods-এর একটি pilot grid ও metric list লেখো।

### I3. Final readiness checklist (T3 activation-এর আগে)

**Prioritization:** Essential

- [ ] Hamilton's equations, symplectic integrator (leapfrog/Euler) ও energy drift ব্যাখ্যা করতে পারি।
- [ ] HNN derivative loss ও rollout loss লিখতে ও symplectic rollout implement করার পরিকল্পনা করতে পারি।
- [ ] Partial observation-এর observation operator \(C\), latent state ও NHODE-style encoder ব্যাখ্যা করতে পারি।
- [ ] AR(1) correlated noise generator ও irregular sampling generator ডিজাইন করতে পারি; marginal variance ও autocorrelation যাচাই করতে পারি।
- [ ] HNN, NHODE, ASRNN, BHNN, dropout, ensemble ও GP baseline-এর ভূমিকা ও limitation লিখতে পারি।
- [ ] Observed/latent rollout error, energy drift, coverage, width, ECE, failure AUROC/AUPRC-এর সংজ্ঞা দিতে পারি।
- [ ] Identifiability diagnostic ও latent non-identifiability-এর কারণ ব্যাখ্যা করতে পারি।
- [ ] T3-এর must-not-claim list ও novelty refresh requirement জানি।
- [ ] CPU budget, baseline reimplementation risk ও reduced baseline fallback লিখতে পারি।
- [ ] Staged schedule-এর S1–S4 gate কীভাবে যাচাই করব তা জানি।

### I4. Rubric

**Prioritization:** Important

Conceptual প্রশ্নে সংজ্ঞা + কারণ + T3-সংযোগ থাকলে পূর্ণ; practical প্রশ্নে সঠিক হিসাব, unit/interpretation ও limitation থাকলে পূর্ণ। Readiness checklist-এর প্রতিটি box নিজে যাচাই না করে T3 activation-এর প্রস্তুত দাবি করা যাবে না।

---

## References (T3-সংক্রান্ত)

1. Thapar, V., & Gupta, A. (2026). *Machine Learning Hamiltonian Dynamical Systems with Sparse and Noisy Data*. arXiv:2604.17470v1.
2. Meltzer, S., Eidnes, S., & Stasik, A. J. (2026). *Learning partially observed systems with neural Hamiltonian ordinary differential equations*. arXiv:2605.23510v1.
3. Vosberg, M. R., Wahlström, N., Schön, T. B., Müller, M. A., Seel, T., & Ewering, J.-H. (2026). *Bayesian Hamiltonian Neural Networks for Scalable Probabilistic Dynamics Learning*. arXiv:2612.18115v1.
4. Tachibana, Y., & Roberts, S. J. (2026). *Trajectory-Consistent Dropout for Uncertainty Decomposition in Hamiltonian Neural Networks*. arXiv:2612.19956v1.
5. McLennan, L., Wang, Y., Farell, R., Nguyen, M., & Bajaj, C. (2025). *Learning Generalized Hamiltonian Dynamics with Stability from Noisy Trajectory Data*. arXiv:2509.07280v1.
6. Greydanus, S., Dzamba, M., & Yosinski, J. (2019). *Hamiltonian Neural Networks*. NeurIPS 2019 (local PDF available).
7. Moradi, S., Beintema, G. I., Jaensson, N., Tóth, R., & Schoukens, M. (2025). *Port-Hamiltonian Neural Networks with Output Error Noise Models*. arXiv:2502.14432v1.
8. Chen, Z., et al. (2019). *Symplectic Recurrent Neural Networks*. arXiv:1909.13334v2 (metadata only).
9. T3 research brief: `01_research_topics/T3_Hamiltonian_Neural_Networks.md`.
10. T3 novelty audit: `00_project_management/T3_NOVELTY_OVERLAP_AUDIT.md`.

**সম্পর্কিত পাঠ্যক্রম:** Hamiltonian ও symplectic ভিত্তির জন্য Greydanus et al. (2019), Chen et al. (2019); partial observation-এর জন্য Meltzer et al. (2026); sparse/irregular/noisy data-র জন্য Thapar & Gupta (2026); uncertainty-র জন্য Vosberg et al. (2026), Tachibana & Roberts (2026), McLennan et al. (2025); optional dissipation extension-এর জন্য Moradi et al. (2025)।
