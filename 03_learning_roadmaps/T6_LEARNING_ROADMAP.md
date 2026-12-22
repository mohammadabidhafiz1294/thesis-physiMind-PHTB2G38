# T6 বাংলা লার্নিং রোডম্যাপ — Lindblad Dynamics-এর Physicality-Preserving Neural Surrogate

**T6 শিরোনাম:** *Physicality-Preserving and Reliability-Aware Neural Surrogates for Low-Dimensional Lindblad Dynamics*

**সহজ ভাষায় T6:** Open quantum system-এ environment-এর সঙ্গে interaction-এর কারণে density matrix \(\rho(t)\) সময়ের সঙ্গে বদলায়, আর সেই বিবর্তন Lindblad master equation দিয়ে বর্ণনা করা হয়। এই equation স্বাভাবিকভাবেই physically valid (\(\rho=\rho^\dagger\ge0\), \(\mathrm{Tr}\rho=1\)) এবং CPTP (completely positive trace-preserving) dynamics দেয়। কিন্তু যদি আমরা একটি neural network দিয়ে \(\rho(t)\) বা propagator শিখি, তবে network কি এই physical নিয়মগুলো মেনে চলে? T6 ছোট (১–২ qubit) system-এ different physicality-preserving parameterization তুলনা করে দেখতে চায়: accuracy, long-time physicality drift, parameter-shift robustness, এবং uncertainty/failure detection।

> **সততা:** এই রোডম্যাপ শেখা ও পরিকল্পনার নথি, পরীক্ষার ফল নয়। Neural Lindblad solver, purification-based physicality, এবং positivity violation নিয়ে আগেই কাজ আছে (Florencio Díaz et al. 2026; Ahmed 2026)। T6-কে "প্রথম neural Lindblad solver" বলা যাবে না।

---

## A. যাত্রা শুরু: T6-এর প্রশ্ন, সীমা ও ব্যবহার

### A1. T6 আসলে কী চায়

T6 তিনটি প্রশ্ন করে:

1. **State-level physicality:** predicted \(\rho(t)\)-এর trace, Hermiticity, positive semidefiniteness (\(\lambda_{\min}\ge0\)) কি long rollout ও parameter shift-এও থাকে?
2. **Channel-level physicality:** surrogate যদি একটি parameter-conditioned map \(\mathcal{E}_\theta\) হিসেবে ব্যবহৃত হয়, তবে সেটি কি সব valid input-এর জন্য CPTP? একটি predicted state valid হলেও পুরো map CPTP নাও হতে পারে।
3. **Reliability:** physicality violation ও uncertainty score কি accuracy failure বা physicality failure আগে থেকে সংকেত দেয়?

**T6-সংযোগ:** প্রতিটি section-এর শেষে "T6-সংযোগ" অংশে দেখানো আছে এই ধারণা T6-এর কোন metric বা decision-এর সঙ্গে যুক্ত।

### A2. T6 যা নয়

- এটি "neural network দিয়ে Lindblad solve করা" প্রথম কাজ নয়; Florencio Díaz et al. (2026) hybrid quantum-classical ansatz দিয়ে তা করেছে।
- এটি শুধু positivity violation দেখানো নয়; Ahmed (2026) NODE surrogate-এ \(\lambda_{\min}<0\) দেখিয়েছে এবং fidelity–physicality trade-off রিপোর্ট করেছে।
- এটি বড় many-body open quantum system-এর scalable architecture নয়; T6-এর পরিসর ১–২ qubit, ছোট density matrix (2×2, 4×4), CPU-only।

**T6-সংযোগ:** T6-এর contribution হবে state-level vs channel-level physicality-র তুলনা, long-time/shift reliability protocol, এবং physicality-aware failure detection।

**সাধারণ ভুল ধারণা:** "একটি predicted \(\rho\) positive হলে পুরো learned map CPTP।" — না; একটি input-এ physical output মানে সব input-এ CPTP map নয়।

**অনুশীলন:** নিজের ভাষায় ৩ বাক্যে T6-এর research question লেখো, যেখানে "state-level", "channel-level", এবং "long-time rollout" থাকবে।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Ahmed (2026); de Lima et al. (2025); Qamar et al. (2025)।

### A3. রোডম্যাপের মানচিত্র

| Section | বিষয় | T6-এ কেন দরকার |
|---|---|---|
| B | Open quantum ও CPTP ভিত্তি | density matrix, Lindblad, Kraus/Choi |
| C | ছোট system ও exact reference | ground truth, convergence |
| D | Parameterization | direct, purification, Kraus/Choi, generator |
| E | Physicality ও reliability metric | trace, Hermiticity, \(\lambda_{\min}\), fidelity |
| F | পরীক্ষা-নকশা | rollout, parameter shift, seeds |
| G | ঝুঁকি ও fallback | optimization, expressivity, scope |
| H | বিশ্লেষণ ও লেখা | ablation, channel test, paper |
| I | মাস্টারি যাচাই | ১০ conceptual + ৫ practical |

---

## B. Open quantum system ও CPTP-র ভিত্তি

### B1. Density matrix ও physical state

**ধারণা:** একটি quantum state density matrix \(\rho\) দিয়ে বর্ণিত:
\[
\rho=\rho^\dagger,\qquad \rho\succeq0,\qquad \mathrm{Tr}\,\rho=1.
\]
Pure state-এর ক্ষেত্রে \(\rho=|\psi\rangle\langle\psi|\); mixed state-এ \(\rho=\sum_i p_i|\psi_i\rangle\langle\psi_i|\), \(p_i\ge0\), \(\sum p_i=1\)।

**উদাহরণ:** এক qubit-এর amplitude damping steady state \(\rho=\begin{pmatrix}1&0\\0&0\end{pmatrix}\) valid; কিন্তু \(\begin{pmatrix}1.1&0\\0&-0.1\end{pmatrix}\) trace 1 হলেও positive নয়।

**T6-সংযোগ:** T6-এর প্রতিটি predicted \(\rho\) এই তিনটি শর্ত মাপা হবে: trace error, Hermiticity error, minimum eigenvalue।

**সাধারণ ভুল ধারণা:** "Trace 1 মানেই valid density matrix।" — না; positivity ও Hermiticity দরকার।

**অনুশীলন:** একটি 2×2 Hermitian matrix-এর eigenvalue বের করে দেখাও কখন \(\lambda_{\min}\ge0\)।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026), Sec. II; Ahmed (2026)।

### B2. Lindblad master equation

**ধারণা:** Markovian open quantum dynamics:
\[
\dot\rho=-i[H,\rho]+\sum_k\left(L_k\rho L_k^\dagger-\frac12\{L_k^\dagger L_k,\rho\}\right).
\]
প্রথম term unitary Hamiltonian evolution; দ্বিতীয় term dissipation/dephasing। \(L_k\) হলো jump operators।

**উদাহরণ:** Amplitude damping: \(L=\sqrt{\gamma}\,\sigma_-\), \(\sigma_-=|0\rangle\langle1|\)। Dephasing: \(L=\sqrt{\gamma/2}\,\sigma_z\)।

**T6-সংযোগ:** T6-এর exact reference এই equation solve করে; surrogate-কে learned generator বা direct state map হিসেবে তুলনা করা যায়।

**সাধারণ ভুল ধারণা:** "Lindblad equation শুধু dissipation-এর জন্য, Hamiltonian নয়।" — না; \(H\) term unitary part দেয়।

**অনুশীলন:** Amplitude damping-এর \(L=\sqrt{\gamma}\sigma_-\)-এর জন্য \(\dot\rho_{11}\) ও \(\dot\rho_{00}\) লেখো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Hu et al. (2025)।

### B3. CPTP map, Kraus ও Choi representation

**ধারণা:** Quantum channel \(\mathcal{E}\) completely positive ও trace-preserving:
\[
\mathcal{E}(\rho)=\sum_k K_k\rho K_k^\dagger,\qquad \sum_k K_k^\dagger K_k=I.
\]
Choi matrix \(J(\mathcal{E})=(\mathcal{E}\otimes I)(|\Omega\rangle\langle\Omega|)\) positive semidefinite এবং \(\mathrm{Tr}_{\rm out}J=I\) (trace-preserving condition)।

**উদাহরণ:** Unitary channel \(\mathcal{E}(\rho)=U\rho U^\dagger\)-এ একটি Kraus operator \(K=U\), \(U^\dagger U=I\)।

**T6-সংযোগ:** T6-এর channel-level parameterization Kraus/Choi/unitary dilation ব্যবহার করতে পারে; channel-level CPTP test Choi positivity ও trace condition দিয়ে করা যায়।

**সাধারণ ভুল ধারণা:** "Positive map = completely positive map।" — না; CP stronger condition, এবং entanglement সহ ancilla-র জন্য দরকার।

**অনুশীলন:** Amplitude damping channel-এর একটি Kraus representation লেখো এবং completeness যাচাই করো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Aziz & Faryad (2025); Hu et al. (2025)।

### B4. State-level vs channel-level physicality

**ধারণা:** State-level physicality মানে একটি নির্দিষ্ট input \(\rho_0\)-এর জন্য predicted \(\rho(t)\) valid। Channel-level physicality মানে learned map \(\mathcal{E}_\theta\) সব valid \(\rho\) (এবং ancilla entanglement) জন্য CPTP। Purification \(\rho=|\Psi\rangle\langle\Psi|\) দিয়ে state-level positivity guarantee করা যায়, কিন্তু সেটি map-এর CPTP guarantee নয়।

**উদাহরণ:** একটি network হয়তো training initial state-এ valid output দেয়, কিন্তু ভিন্ন initial state-এ trace violation দেখায়।

**T6-সংযোগ:** T6-এর RQ1 ও RQ2 আলাদা: state-level metric ও channel-level Choi/Kraus test।

**সাধারণ ভুল ধারণা:** "Purification থাকলেই channel CPTP।" — না; purification state construction, map construction নয়।

**অনুশীলন:** একটি 2×2 map-এর Choi matrix বের করে দেখাও positivity কীভাবে test করা যায়।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Ahmed (2026)।

---

## C. ছোট system ও exact ground truth

### C1. System নির্বাচন

**ধারণা:** T6-এর জন্য ১ qubit (2×2) system: amplitude damping, dephasing, damped driven two-level system। ২ qubit (4×4) system: small XYZ spin chain বা two-qubit amplitude damping।

**উদাহরণ:** এক qubit amplitude damping-এ analytical solution:
\[
\rho_{11}(t)=\rho_{11}(0)e^{-\gamma t},\qquad \rho_{01}(t)=\rho_{01}(0)e^{-\gamma t/2}.
\]

**T6-সংযোগ:** Analytical case দিয়ে reference solver ও surrogate-এর sanity check করা যায়।

**সাধারণ ভুল ধারণা:** "ছোট system মানে সহজ নয়।" — না; 4×4-এ positivity ও CPTP test এখনও সতর্কতা দরকার।

**অনুশীলন:** Amplitude damping-এর analytical solution থেকে \(\rho(t)\) লেখো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Ahmed (2026)।

### C2. Reference solver ও convergence

**ধারণা:** Exact reference: matrix exponential \(\rho(t)=e^{\mathcal{L}t}\rho(0)\) (time-independent Lindblad) বা high-accuracy ODE integrator। Time step ও tolerance কমিয়ে convergence check করতে হবে।

**উদাহরণ:** \(dt\) অর্ধেক করলে trace distance error প্রায় স্থির হলে solver converged।

**T6-সংযোগ:** T6-এর ground truth reliability high; তবে reference নিজে CPTP numerical integrator না হলে small trace/positivity error থাকতে পারে, যা report করা দরকার।

**সাধারণ ভুল ধারণা:** "ছোট dt দিলেই সবসময় নির্ভুল।" — না; stiffness ও integrator order গুরুত্বপূর্ণ।

**অনুশীলন:** Amplitude damping-এ দুইটি \(dt\) নিয়ে error তুলনা করো।

**সম্পর্কিত পেপার:** Hu et al. (2025); Florencio Díaz et al. (2026)।

---

## D. Neural surrogate parameterization

### D1. Direct density-matrix output

**ধারণা:** Network সরাসরি \(\hat\rho(t)\) output করে, তারপর Hermitian/trace project করতে পারে। এটি সহজ, কিন্তু positivity guaranteed নয়।

**উদাহরণ:** Ahmed (2026)-এর NODE surrogate-এ predicted state-এ \(\lambda_{\min}<0\) দেখা গেছে।

**T6-সংযোগ:** T6-এর baseline: unconstrained MLP/NODE; physicality violation মাপা হবে।

**সাধারণ ভুল ধারণা:** "Output projection trace 1 করলেই positivity ঠিক।" — না; projection negative eigenvalue রোধ করে না।

**অনুশীলন:** একটি 2×2 Hermitian trace-1 matrix নিয়ে negative eigenvalue-এর উদাহরণ দাও।

**সম্পর্কিত পেপার:** Ahmed (2026); Florencio Díaz et al. (2026)।

### D2. Purification ও PSD state parameterization

**ধারণা:** \(\rho=AA^\dagger/\mathrm{Tr}(AA^\dagger)\) দিয়ে positivity ও trace guarantee করা যায়, যেখানে \(A\) একটি learned matrix; অথবা enlarged Hilbert space purification \(\rho=\mathrm{Tr}_{\rm anc}|\Psi\rangle\langle\Psi|\)।

**উদাহরণ:** 2×2-এর জন্য \(A=\begin{pmatrix}a&b\\c&d\end{pmatrix}\) হলে \(\rho=AA^\dagger/\mathrm{Tr}(AA^\dagger)\) valid।

**T6-সংযোগ:** T6-এর state-level physicality baseline; long-time ও parameter shift-এ এটি guarantee করে কি না পরীক্ষা করতে হবে।

**সাধারণ ভুল ধারণা:** "PSD parameterization channel-level CPTP দেয়।" — না; এটি একটি state-এর জন্য, map-এর জন্য নয়।

**অনুশীলন:** \(A\) থেকে \(\rho\) বের করে trace ও positivity যাচাই করো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026)।

### D3. Kraus/Choi ও unitary-dilation parameterization

**ধারণা:** Channel-level:
\[
\mathcal{E}_\theta(\rho)=\sum_k K_k(\theta)\rho K_k(\theta)^\dagger,\qquad \sum_k K_k^\dagger K_k=I.
\]
Kraus completeness enforce করতে normalization বা unitary dilation (system+ancilla) ব্যবহার করা যায়; Choi matrix positivity enforce করা যায়।

**উদাহরণ:** Single-qubit channel-এর জন্য ২টি Kraus operator যথেষ্ট হতে পারে; completeness constraint optimization-এ enforce করতে হয়।

**T6-সংযোগ:** T6-এর channel-level physicality variant; expressivity ও optimization difficulty বাড়তে পারে।

**সাধারণ ভুল ধারণা:** "Kraus form লিখলেই CPTP।" — না; completeness \(\sum K_k^\dagger K_k=I\) না হলে trace-preserving নয়।

**অনুশীলন:** একটি 2-Kraus ansatz লিখে completeness constraint কীভাবে enforce করবে তা দেখাও।

**সম্পর্কিত পেপার:** Aziz & Faryad (2025); Hu et al. (2025)।

### D4. Generator-based parameterization

**ধারণা:** \(\dot\rho=\mathcal{L}_\theta(\rho)\) শিখে GKSL structure (Hermitian \(H_\theta\), jump operators \(L_{\theta,k}\)) enforce করা যায়; তারপর numerical integrator দিয়ে rollout। এটি long-time CPTP-র জন্য স্বাভাবিক।

**উদাহরণ:** Amplitude damping-এ \(\mathcal{L}_\theta\)-তে \(\gamma_\theta\) শিখে analytical form-এর সঙ্গে তুলনা।

**T6-সংযোগ:** T6-এর generator-based baseline; exact reference-এর সঙ্গে comparison সহজ।

**সাধারণ ভুল ধারণা:** "Generator শিখলেই solution CPTP।" — না; integrator numerical error ও learned generator-এর GKSL form যাচাই করতে হবে।

**অনুশীলন:** একটি single-qubit GKSL generator লিখে \(\dot\rho\) বের করো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Hu et al. (2025)।

---

## E. Physicality ও reliability metric

### E1. State physicality metric

**ধারণা:** Trace error \(|\mathrm{Tr}\hat\rho-1|\); Hermiticity error \(\|\hat\rho-\hat\rho^\dagger\|_F\); minimum eigenvalue \(\lambda_{\min}(\hat\rho)\); positivity violation \(\max(0,-\lambda_{\min})\); purity \(\mathrm{Tr}\hat\rho^2\)।

**উদাহরণ:** \(\hat\rho=\begin{pmatrix}1.01&0\\0&0\end{pmatrix}\)-এ trace error 0.01, \(\lambda_{\min}=0\); \(\begin{pmatrix}0.9&0\\0&0.2\end{pmatrix}\)-এ trace error 0.1, \(\lambda_{\min}=0.2\)।

**T6-সংযোগ:** T6-এর primary physicality metrics; long-time drift আলাদা করে প্লট করতে হবে।

**সাধারণ ভুল ধারণা:** "Trace error ছোট মানে positivity ঠিক।" — না; দুটি আলাদা metric।

**অনুশীলন:** একটি 2×2 matrix-এর trace error, Hermiticity error, \(\lambda_{\min}\) হিসাব করো।

**সম্পর্কিত পেপার:** Ahmed (2026); Florencio Díaz et al. (2026)।

### E2. Accuracy metric: fidelity ও trace distance

**ধারণা:** State fidelity \(F(\rho,\sigma)=\left(\mathrm{Tr}\sqrt{\sqrt\rho\,\sigma\sqrt\rho}\right)^2\); trace distance \(D=\frac12\|\rho-\sigma\|_1\)। Pure state-এর ক্ষেত্রে \(F=|\langle\psi|\phi\rangle|^2\)।

**উদাহরণ:** \(\rho=\sigma\) হলে \(F=1\), \(D=0\); orthogonal pure state-এ \(F=0\), \(D=1\)।

**T6-সংযোগ:** T6-এর accuracy metric; physicality violation-এর সঙ্গে আলাদা রাখতে হবে।

**সাধারণ ভুল ধারণা:** "Fidelity বেশি মানে physicality ঠিক।" — না; unphysical state-ও reference-এর কাছাকাছি হতে পারে।

**অনুশীলন:** দুটি pure state-এর fidelity ও trace distance হিসাব করো।

**সম্পর্কিত পেপার:** Ahmed (2026); Florencio Díaz et al. (2026)।

### E3. Channel-level CPTP test

**ধারণা:** Choi matrix \(J(\mathcal{E}_\theta)\)-এর \(\lambda_{\min}\ge0\) এবং partial trace condition \(\mathrm{Tr}_{\rm out}J=I\) যাচাই; Kraus completeness \(\sum K_k^\dagger K_k=I\) যাচাই।

**উদাহরণ:** একটি predicted channel-এর Choi matrix-এ negative eigenvalue থাকলে map CPTP নয়।

**T6-সংযোগ:** T6-এর RQ2; state-level metric-এর থেকে আলাদা।

**সাধারণ ভুল ধারণা:** "কয়েকটি input state-এ test করলেই CPTP প্রমাণ।" — না; সব valid input/Choi matrix দরকার।

**অনুশীলন:** একটি 2×2 channel-এর Choi matrix বের করে positivity test করো।

**সম্পর্কিত পেপার:** Aziz & Faryad (2025); Hu et al. (2025)।

### E4. Failure detection

**ধারণা:** Physicality violation (\(\max(0,-\lambda_{\min})\), trace error), ensemble uncertainty, residual—এই score গুলো accuracy/physicality failure predict করে কি না AUROC/AUPRC দিয়ে মাপা।

**উদাহরণ:** high uncertainty ও high positivity violation একসঙ্গে থাকলে failure signal শক্তিশালী।

**T6-সংযোগ:** T6-এর RQ3; uncertainty ও physicality diagnostic-এর complementarity।

**সাধারণ ভুল ধারণা:** "Uncertainty বেশি মানে physicality ভাঙবে।" — না; দুটি আলাদা failure mode হতে পারে।

**অনুশীলন:** একটি ছোট score থেকে AUROC হিসাব করো।

**সম্পর্কিত পেপার:** Ahmed (2026); Fasel et al. (2021)।

---

## F. T6 পরীক্ষা-নকশা

### F1. System, rollout ও parameter shift

**ধারণা:** System: 1-qubit amplitude damping/dephasing/driven; 2-qubit small chain। Rollout horizon \(T\) বাড়িয়ে long-time drift মাপা; Hamiltonian/Lindblad parameter grid-এ shift করে generalization মাপা।

**উদাহরণ:** \(\gamma\in[0.1,2.0]\) range-এ training, \(\gamma=0.05,2.5\)-এ test।

**T6-সংযোগ:** T6-এর RQ1 ও RQ2-এর core sweep।

**সাধারণ ভুল ধারণা:** "শুধু training parameter-এ ভালো ফল যথেষ্ট।" — না; shift generalization গুরুত্বপূর্ণ।

**অনুশীলন:** 1-qubit amplitude damping-এর জন্য ৩টি \(\gamma\) ও ৩টি rollout horizon-এর grid লেখো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Ahmed (2026)।

### F2. Training trajectory count ও seed

**ধারণা:** Training trajectory সংখ্যা \(N_{\rm traj}\) কম/মাঝারি/বেশি নিয়ে learning curve; multiple seeds নিয়ে mean/median/worst-case।

**উদাহরণ:** \(N_{\rm traj}=5,20,100\) দিয়ে দেখানো যায় physicality violation কীভাবে কমে।

**T6-সংযোগ:** T6-এর compute feasibility ও validation quality।

**সাধারণ ভুল ধারণা:** "একটি seed-এ ফল চূড়ান্ত।" — না; optimization randomness গুরুত্বপূর্ণ।

**অনুশীলন:** \(N_{\rm traj}\) ও seed সংখ্যা মিলিয়ে একটি experimental table plan করো।

**সম্পর্কিত পেপার:** Ahmed (2026); Florencio Díaz et al. (2026)।

### F3. Pre-registration ও gate

**ধারণা:** Gate: analytical amplitude damping/dephasing sanity check; reference convergence; baseline unconstrained vs purification vs Kraus; তারপর main sweep।

**T6-সংযোগ:** T6-এর timeline ও credibility।

**সাধারণ ভুল ধারণা:** "Channel parameterization কাজ না করলে পুরো project শেষ।" — না; state-level benchmark ও generator baseline fallback আছে।

**অনুশীলন:** T6-এর ৪টি primary metric ও ২টি stop/go criterion লেখো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Ahmed (2026)।

---

## G. ঝুঁকি, সীমা ও fallback

### G1. Channel-level optimization risk

**ধারণা:** Kraus completeness ও Choi positivity constraint optimization কঠিন হতে পারে; expressivity কমে যেতে পারে।

**T6-সংযোগ:** T6-এর সবচেয়ে বড় mathematical risk; week 4-এ gate দরকার।

**সাধারণ ভুল ধারণা:** "Constraint দিলে training সহজ।" — না; constraint optimization ভিন্ন।

**অনুশীলন:** Completeness constraint সহ একটি ছোট optimization problem লিখো।

**সম্পর্কিত পেপার:** Aziz & Faryad (2025); Hu et al. (2025)।

### G2. Existing overlap

**ধারণা:** Florencio Díaz et al. (2026) purification state physicality; Ahmed (2026) positivity violation ও fidelity–physicality trade-off।

**T6-সংযোগ:** T6-এর novelty channel-level comparison, long-time/shift reliability, ও physicality-aware uncertainty-তে সীমিত।

**সাধারণ ভুল ধারণা:** "State physicality novelty মানে channel physicality-ও novelty।" — না; দুটি আলাদা দাবি।

**অনুশীলন:** T6-এর ৩টি must-not-claim বাক্য লেখো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Ahmed (2026)।

### G3. Scope limitation

**ধারণা:** ১–২ qubit synthetic scope; many-body scalability বা experimental data-তে দাবি করা যাবে না।

**T6-সংযোগ:** T6-এর limitations section।

**সাধারণ ভুল ধারণা:** "Small system-এর ফল বড় system-এ সরাসরি খাটে।" — না।

**অনুশীলন:** T6-এর ৩টি limitation লেখো।

**সম্পর্কিত পেপার:** Ahmed (2026); Qamar et al. (2025)।

---

## H. বিশ্লেষণ, ablation ও লেখা

### H1. Ablation

**ধারণা:** Ablation: unconstrained vs purification vs Kraus/Choi vs generator; long-time horizon; parameter shift; trajectory count। Physicality violation vs fidelity trade-off প্লট করা।

**T6-সংযোগ:** T6-এর contribution-এর core।

**সাধারণ ভুল ধারণা:** "শুধু final accuracy দেখলেই হয়।" — না; physicality drift আলাদা দেখতে হবে।

**অনুশীলন:** একটি physicality–accuracy Pareto plot-এর sketch করো।

**সম্পর্কিত পেপার:** Ahmed (2026); Florencio Díaz et al. (2026)।

### H2. Paper structure

**ধারণা:** Structure: (1) Introduction/gap; (2) Lindblad/CPTP background; (3) parameterizations; (4) exact references; (5) metrics; (6) state-level results; (7) channel-level results; (8) reliability/failure detection; (9) limitations।

**T6-সংযোগ:** T6-এর brief-এর 23 section-এর সঙ্গে মিলিয়ে লেখা যাবে।

**সাধারণ ভুল ধারণা:** "State-level ফল channel-level দাবি সমর্থন করে।" — না; আলাদা section দরকার।

**অনুশীলন:** নিজের paper-এর figure list লেখো।

**সম্পর্কিত পেপার:** Florencio Díaz et al. (2026); Ahmed (2026)।

---

## I. মাস্টারি যাচাই

### I1. Conceptual প্রশ্ন (১০টি)

1. Density matrix-এর তিনটি শর্ত কী?
2. Lindblad equation-এর Hamiltonian ও dissipator term কী কাজ করে?
3. CPTP map-এর Kraus representation ও completeness condition লেখো।
4. Choi matrix কীভাবে CPTP test-এ ব্যবহৃত হয়?
5. State-level ও channel-level physicality-র পার্থক্য কী?
6. Purification কী guarantee করে, কী করে না?
7. Amplitude damping-এর analytical solution লেখো।
8. Fidelity ও trace distance-এর সংজ্ঞা দাও।
9. Physicality violation-এর একটি metric ও তার ব্যাখ্যা দাও।
10. Physicality-aware failure detection কীভাবে মাপা যায়?

### I2. Practical প্রশ্ন (৫টি)

1. এক qubit amplitude damping-এ \(\gamma=0.5, t=2\) হলে \(\rho_{11}(t)\) হিসাব করো।
2. একটি 2×2 matrix-এর trace error, Hermiticity error, \(\lambda_{\min}\) হিসাব করো।
3. Kraus completeness \(\sum K_k^\dagger K_k=I\) যাচাই করো একটি উদাহরণে।
4. একটি 2×2 channel-এর Choi matrix বের করো।
5. T6-এর জন্য ২টি system × ৩টি parameterization × ২টি horizon-এর একটি pilot grid লেখো।

**রুব্রিক:** প্রতিটি conceptual প্রশ্নের সংজ্ঞা + উদাহরণ + T6-সংযোগ থাকলে পূর্ণ; practical প্রশ্নে সঠিক হিসাব ও ব্যাখ্যা থাকলে পূর্ণ।
