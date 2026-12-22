# T1 বাংলা লার্নিং রোডম্যাপ — Sparse-Electrode EIT-এর Reliability under Model Mismatch

**T1 শিরোনাম:** *Spatially Varying Reliability and Identifiability of Sparse-Electrode Electrical Impedance Tomography under Contact-Impedance and Electrode-Position Mismatch*

**সহজ ভাষায় T1:** Electrical impedance tomography (EIT) শরীর বা কোনো tank-এর ভেতরের conductivity বের করে বাইরে লাগানো ইলেকট্রোড দিয়ে current দেওয়া ও voltage মাপার মাধ্যমে। বাস্তব measurement model হলো complete electrode model (CEM), যেখানে contact impedance ও electrode position গুরুত্বপূর্ণ। কিন্তু সব ইলেকট্রোড ব্যবহার না করে যদি কম ইলেকট্রোড (sparse array) ব্যবহার করি, আর contact impedance বা electrode position-এ সামান্য mismatch থাকে, তবে ছবির কোন অংশ বিশ্বাসযোগ্য হবে আর কোন অংশ নয়? T1 এই spatially varying reliability ও identifiability প্রশ্নটির একটি ছোট 2D synthetic benchmark তৈরি করতে চায়।

> **সততা:** এই রোডম্যাপ শেখা ও গবেষণা-পরিকল্পনার নথি, পরীক্ষার ফল নয়। T1-এর novelty সীমিত ও শর্তসাপেক্ষ: EIT-তে Bayesian UQ, CEM, contact-impedance reconstruction, PINN/neural reconstruction আগেই আছে। T1-কে "প্রথম EIT UQ" বা "প্রথম PINN EIT" বলা যাবে না। T1 বর্তমানে **DEFERRED**; এই রোডম্যাপ শেখার প্রস্তুতি, priority পরিবর্তন নয়।

---

## A. যাত্রা শুরু: T1-এর প্রশ্ন, সীমা ও ব্যবহার

### A1. T1 আসলে কী চায়

**Prioritization:** Essential

T1 চারটি জিনিস একসঙ্গে দেখে:

1. **Identifiability:** ইলেকট্রোড সংখ্যা কমলে কোন অঞ্চলের sensitivity বা identifiability কমে, আর সেটি কি spatially non-uniform?
2. **Mismatch:** contact impedance-এর error আর electrode position-এর error আলাদা ও একসঙ্গে reconstruction ও uncertainty-কে কীভাবে বিঘ্নিত করে?
3. **Calibration:** Bayesian posterior interval আর physics-informed neural reconstruction-এর uncertainty কি mismatch-এর মধ্যেও nominal coverage ধরে রাখে? না ধরলে কোন অঞ্চলে ভাঙে?
4. **Failure diagnostics:** residual, posterior contraction, sensitivity বা uncertainty score কি unreliable অঞ্চল বা reconstruction আগে থেকে চিহ্নিত করতে পারে?

**T1-সংযোগ:** প্রতিটি section-এর শেষে "T1-সংযোগ" অংশে দেখানো আছে এই ধারণা T1-এর কোন metric বা decision-এর সঙ্গে যুক্ত।

### A2. T1 যা নয়

**Prioritization:** Essential

- এটি নতুন EIT forward solver বা নতুন CEM discretization বানানোর প্রতিযোগিতা নয়; যাচাই করা standard CEM ব্যবহার করতে হবে।
- এটি "EIT-তে Bayesian UQ প্রথমবার" দাবি নয়; Bazahica et al. (2025) CEM ও parametric CEM দিয়ে QMC posterior UQ করেছেন।
- এটি "contact impedance প্রথমবার দেখা হয়েছে" দাবি নয়; Dardé & Staboulis (2013) ও Agnelli et al. (2021) আগেই বিশ্লেষণ করেছেন।
- এটি clinical diagnosis, real patient data, বা 3D imaging-এর প্রতিশ্রুতি নয়; T1-এর প্রস্তাবিত পরিসর 2D synthetic circular phantom।
- KTC23 একটি **public experimental phantom dataset**, কিন্তু এটি T1-এর জন্য optional; ব্যবহার করলে আগে license/access যাচাই করতে হবে।

**T1-সংযোগ:** এই সীমা মেনে T1-এর contribution হবে একটি controlled synthetic reliability benchmark, যা negative result হলেও মূল্যবান।

**সাধারণ ভুল ধারণা:** "Synthetic benchmark মানে বাস্তবিক মূল্য নেই।" — না; controlled ground truth ছাড়া coverage ও identifiability-এর কারণ আলাদা করা যায় না। বাস্তব ডেটা পরে external-validity check হিসেবে যোগ করা যায়।

**অনুশীলন:** নিজের ভাষায় ৩ বাক্যে T1-এর research question লেখো, যেখানে "sparse electrode", "contact-impedance mismatch", এবং "spatially varying reliability" থাকবে।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Yang et al. (2026); Agnelli et al. (2021); Dardé & Staboulis (2013); Pragliola et al. (2024)।

### A3. Prerequisite order ও রোডম্যাপের মানচিত্র

**Prioritization:** Essential

নিচের ক্রমে শেখা উচিত; পরের section আগের section-এর ভাষা ধরে নেয়।

| ধাপ | Section | বিষয় | Prioritization | আগে দরকার |
|---:|---|---|---|---|
| 1 | B | EIT, CEM, sensitivity ও ill-posedness | Essential | vector calculus, PDE, basic linear algebra |
| 2 | C | 2D FEM forward model, phantom, mismatch, reference | Essential | Section B |
| 3 | D | Linearized, regularized, Bayesian ও neural baselines | Essential/Important | Section B–C |
| 4 | E | Regional error, identifiability, coverage, failure metric | Essential | Section C–D |
| 5 | F | Factorial sweep, seeds, pre-registration, gates | Essential | Section C–E |
| 6 | G | Risks, overlap boundary, fallback | Essential | Section A–F |
| 7 | H | Ablation, figures, paper structure, staged schedule | Important | Section D–G |
| 8 | I | Mastery check ও readiness checklist | Essential | সব section |

**T1-সংযোগ:** T1 deferred থাকলেও এই ক্রমটি activation-এর আগে self-study plan হিসেবে ব্যবহার করা যায়; কোনো step experiment চালানো বোঝায় না।

**সাধারণ ভুল ধারণা:** "আগে neural network দিয়ে শুরু করলে দ্রুত ফল পাওয়া যাবে।" — না; CEM forward model ও ground truth যাচাই না করে neural baseline চালালে error-এর উৎস বোঝা যাবে না।

**অনুশীলন:** উপরের ৮টি ধাপের জন্য নিজের বর্তমান দক্ষতা 1–5 স্কেলে রেট করো এবং দুর্বল ধাপ চিহ্নিত করো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Bazahica et al. (2025)।

### A4. Prioritization label-এর অর্থ

**Prioritization:** Essential

- **Essential:** T1-এর minimum credible benchmark-এর জন্য অবশ্যই দরকার।
- **Important:** ভালো result ও paper quality-র জন্য দরকার; সময় কম হলে ছোট করে করা যায়, কিন্তু limitation লিখতে হবে।
- **Optional:** সময়/ডেটা/access থাকলে করণীয়; না করলে novelty বা feasibility নষ্ট হয় না।

**T1-সংযোগ:** T1 deferred হওয়ায় প্রথম pass-এ Essential-গুলোই suficiente; Important/Optional পরে।

**সাধারণ ভুল ধারণা:** "Optional মানে অপ্রয়োজনীয়।" — না; Optional মানে scope-এর বাইরে রাখা যায়, কিন্তু সেটি স্পষ্টভাবে limitation-এ লিখতে হবে।

**অনুশীলন:** Section B–I-এর প্রতিটি subsection-এর label দেখে নিজের ২ সপ্তাহের পড়ার তালিকা বানাও, যেখানে শুধু Essential রাখবে।

**সম্পর্কিত পেপার:** T1 research brief; `T1_NOVELTY_OVERLAP_AUDIT.md`।

---

## B. EIT, CEM, sensitivity ও ill-posedness-এর ভিত্তি

### B1. EIT forward ও inverse problem

**Prioritization:** Essential

**ধারণা:** একটি domain \(\Omega\)-তে conductivity \(\sigma(x)\) থাকলে current injection-এর response voltage \(V\) মাপা যায়:
\[
V = F(\sigma, z, \mathbf{p}) + \varepsilon,
\]
যেখানে \(z\) হলো contact impedance vector, \(\mathbf{p}\) electrode position, আর \(\varepsilon\) measurement noise। Forward problem হলো \(\sigma,z,\mathbf{p}\) থেকে \(V\) বের করা; inverse problem হলো \(V\) থেকে \(\sigma\) (এবং প্রয়োজনে \(z,\mathbf{p}\)) বের করা।

**উদাহরণ:** একটি circular tank-এ ভেতরে একটি high-conductivity inclusion থাকলে boundary voltage pattern বদলায়। Inverse problem সেই pattern থেকে inclusion-এর অবস্থান ও আকার অনুমান করে।

**T1-সংযোগ:** T1-এর প্রতিটি reconstruction error ও coverage metric এই forward map \(F\)-এর উপর নির্ভর করে; তাই \(F\)-এর CEM approximation যাচাই করা জরুরি।

**সাধারণ ভুল ধারণা:** "EIT inverse problem শুধু একটি matrix inversion।" — না; \(F\) nonlinear, ill-posed, এবং boundary data সীমিত।

**অনুশীলন:** একটি 2D circular domain-এ ৩টি ভিন্ন inclusion placement-এর জন্য boundary voltage qualitatively কীভাবে বদলাবে তা ৩ বাক্যে লেখো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Bazahica et al. (2025), Sec. 1–2।

### B2. Complete electrode model (CEM)

**Prioritization:** Essential

**ধারণা:** CEM-এ domain \(\Omega\)-তে:
\[
\nabla\cdot(\sigma\nabla u)=0 \quad\text{in }\Omega,
\]
electrode \(e_l\)-এ:
\[
u + z_l\,\sigma\frac{\partial u}{\partial n}=U_l,
\qquad
\int_{e_l}\sigma\frac{\partial u}{\partial n}\,ds = I_l,
\]
এবং বাকি boundary-তে:
\[
\sigma\frac{\partial u}{\partial n}=0.
\]
Current conservation \(\sum_l I_l=0\) এবং voltage gauge (যেমন \(\sum_l U_l=0\)) দরকার।

**উদাহরণ:** দুটি electrode দিয়ে current \(I\) দিলে bulk resistance \(R\) ও two contact impedances \(z_1,z_2\)-এর জন্য একটি simplified 1D relation:
\[
\Delta U = I(R+z_1+z_2).
\]
যদি \(z_1=z_2=z\) এবং reconstruction model \(z\)-কে ২০% কম ধরে, তবে predicted voltage drop \(0.4\,I z\) কমে যাবে। এই error inverse problem-এ boundary-adjacent conductivity-কে ভুল দিকে ঠেলে দিতে পারে।

**T1-সংযোগ:** T1-এর mismatch factor হলো \(z\)-এর scale error এবং electrode position-এর jitter; CEM boundary conditions না বুঝে এগুলো মাপা যাবে না।

**সাধারণ ভুল ধারণা:** "Contact impedance শুধু একটি additive voltage offset, তাই সব অঞ্চলে সমান প্রভাব ফেলে।" — না; current distribution ও electrode geometry-র কারণে এর প্রভাব spatially non-uniform হতে পারে।

**অনুশীলন:** উপরের 1D relation ব্যবহার করে \(I=1\), \(R=2\), \(z=0.2\), এবং \(z\)-এর 10%, 20% underestimate-এর জন্য \(\Delta U\)-এর error হিসাব করো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Agnelli et al. (2021), Sec. 2।

### B3. Weak form ও FEM-এর সঙ্গে সংযোগ

**Prioritization:** Important

**ধারণা:** CEM-এর weak form-এ test function \(v\) নিয়ে:
\[
\int_\Omega \sigma\nabla u\cdot\nabla v\,dx
+\sum_l \frac{1}{z_l}\int_{e_l}(u-U_l)(v-V_l)\,ds
=\sum_l I_l V_l.
\]
FEM এই weak form-কে element-ভিত্তিক sparse linear system-এ রূপান্তর করে। Electrode contact term আলাদা boundary integral হিসেবে যোগ হয়।

**উদাহরণ:** Triangular mesh-এ প্রতিটি electrode-এর boundary edge-গুলোতে contact term যোগ না করলে CEM ভুলভাবে shunt/point electrode-এর মতো আচরণ করবে।

**T1-সংযোগ:** T1-এর forward solver যাচাই করার জন্য weak form ও contact term সঠিকভাবে implement করা হয়েছে কি না দেখা দরকার।

**সাধারণ ভুল ধারণা:** "FEM mesh fine করলেই CEM সঠিক হবে।" — না; electrode boundary condition ও contact integral ভুল থাকলে mesh refinement ভুল solution-কে converge করাবে।

**অনুশীলন:** 1D simplified weak form লিখে দেখাও contact term কোথায় যোগ হয়।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Pragliola et al. (2024)।

### B4. Sensitivity map ও Jacobian

**Prioritization:** Essential

**ধারণা:** Linearized forward model:
\[
V(\sigma+\delta\sigma) \approx V(\sigma) + J\,\delta\sigma,
\]
যেখানে
\[
J_{m,r}=\frac{\partial V_m}{\partial \sigma_r}
\approx \frac{V_m(\sigma+\delta e_r)-V_m(\sigma)}{\delta}.
\]
একটি pixel/region-এর sensitivity হলো সেই column-এর norm বা weighted norm; sensitivity কম হলে সেই region-এর পরিবর্তন boundary voltage-এ কম দেখা যায়।

**উদাহরণ:** ৩×৩ coarse grid-এ মাত্র একটি pixel-এর conductivity \(\delta=10^{-3}\) বাড়িয়ে forward solve করে \(J\)-এর একটি column approximate করা যায়। Interior pixel-এর norm boundary pixel-এর norm-এর চেয়ে অনেক কম হলে interior identifiability দুর্বল।

**T1-সংযোগ:** T1-এর RQ1 ও E2 metric এই sensitivity/identifiability map-এর উপর ভিত্তি করে।

**সাধারণ ভুল ধারণা:** "Sensitivity সব pixel-এ প্রায় সমান।" — না; EIT sensitivity electrode-এর কাছে বেশি, interior-এ কম, এবং sparse array-তে আরও non-uniform।

**অনুশীলন:** ১৬, ৮, ৪ electrode-এর জন্য possible unordered electrode-pair সংখ্যা \(L(L-1)/2\) হিসাব করো এবং sensitivity coverage-এ কী পার্থক্য আশা করবে তা লেখো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Agnelli et al. (2021)।

### B5. Ill-posedness, regularization ও uncertainty

**Prioritization:** Essential

**ধারণা:** EIT inverse problem ill-posed; noise ও model mismatch ছোট হলে reconstruction বড়ভাবে বদলাতে পারে। Tikhonov-regularized linearized solution:
\[
\hat{\sigma}
= \arg\min_\sigma \frac12\|W(J\sigma-y)\|_2^2+\frac{\alpha}{2}\|L(\sigma-\sigma_0)\|_2^2
= (J^\top W^\top WJ+\alpha L^\top L)^{-1}J^\top W^\top y.
\]
\(\alpha\) বাড়লে variance কমে কিন্তু bias বাড়ে; TV regularization edge-preserving হতে পারে কিন্তু optimization কঠিন।

**উদাহরণ:** একটি scalar toy-তে \(J=1\), \(y=\sigma_{\rm true}+\varepsilon\), prior \(\sigma_0=0\), penalty \(\alpha\sigma^2\) হলে \(\hat\sigma=y/(1+\alpha)\)। \(\alpha\) বাড়লে noise attenuation বাড়ে, কিন্তু true signal-ও ছোট হয়।

**T1-সংযোগ:** T1-এর baseline regularized reconstruction ও Bayesian posterior-এর prior/regularization তুলনায় এই bias–variance সম্পর্কে সচেতন থাকতে হবে।

**সাধারণ ভুল ধারণা:** "Regularization শুধু noise কমায়, bias যোগ করে না।" — না; regularization ইচ্ছাকৃত bias যোগ করে।

**অনুশীলন:** উপরের scalar toy-তে \(y=1.2\), \(\alpha=0,0.2,1\) হলে \(\hat\sigma\) হিসাব করো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Agnelli et al. (2021)।

---

## C. 2D forward model, phantom, mismatch ও reference data

### C1. Domain, mesh ও electrode geometry

**Prioritization:** Essential

**ধারণা:** T1-এর প্রস্তাবিত domain: unit circle বা circular tank, boundary-তে \(L\)টি equispaced electrode। Mesh-এ triangular elements, electrode edges boundary-এর অংশ হিসেবে চিহ্নিত। Mesh resolution \(h\) কমালে forward solution converge করা উচিত।

**উদাহরণ:** 16 electrode-এর জন্য প্রতি electrode-এ ২–৩টি boundary edge রাখলে contact integral reasonably resolved হয়; খুব মোটা mesh-এ electrode length ভুলভাবে approximate হয়।

**T1-সংযোগ:** Mesh ও electrode discretization T1-এর forward-model convergence gate-এর অংশ।

**সাধারণ ভুল ধারণা:** "Electrode-কে একটি point হিসেবে model করলেই CEM-এর কাজ শেষ।" — না; CEM-এ electrode-এর finite length ও contact impedance integral দরকার।

**অনুশীলন:** ৮ electrode-এর circular boundary-তে electrode arc length ও gap হিসাব করো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Pragliola et al. (2024)।

### C2. CEM solve, gauge ও current conservation

**Prioritization:** Essential

**ধারণা:** FEM assembly-এর পর voltage gauge fix না করলে system singular হয়; current conservation \(\sum_l I_l=0\) না মানলে solution inconsistent হয়। Injection pattern (যেমন adjacent current injection) এবং voltage measurement pattern আগে থেকে ঠিক করতে হবে।

**উদাহরণ:** Electrode \(1\) ও \(2\)-এর মধ্যে \(I\) Inject করলে \(I_1=+I\), \(I_2=-I\), বাকি \(I_l=0\); measurement-এ voltage difference \(U_l-U_k\) নেওয়া যায়।

**T1-সংযোগ:** T1-এর synthetic measurements এই injection/measurement convention-এর উপর নির্ভর করে; convention না লিখলে reproduction কঠিন।

**সাধারণ ভুল ধারণা:** "Voltage gauge বদলালে voltage difference-ও বদলায়।" — না; gauge shift constant হলে difference অপরিবর্তিত থাকে, কিন্তু absolute \(U_l\) বদলায়।

**অনুশীলন:** \(L=4\)-এ adjacent injection pattern ও possible adjacent voltage differences list করো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Bazahica et al. (2025)।

### C3. Reference convergence ও sanity checks

**Prioritization:** Essential

**ধারণা:** Inverse experiment-এর আগে forward solver যাচাই:
1. Homogeneous tank-এ symmetry ও current conservation;
2. Mesh refinement \(h, h/2, h/4\)-এ voltage difference স্থির হওয়া;
3. Small contrast inclusion-এ linearized prediction-এর সঙ্গে nonlinear forward-এর মিল;
4. Electrode contact impedance বদলালে expected direction-এ voltage বদলানো।

**উদাহরণ:** Mesh দ্বিগুণ করলে voltage difference-এর relative change \(<10^{-3}\) হলে forward solver reasonably converged; না হলে inverse result-এর error forward discretization থেকে আসতে পারে।

**T1-সংযোগ:** T1-এর ground-truth strategy-তে forward convergence report বাধ্যতামূলক।

**সাধারণ ভুল ধারণা:** "Forward solver একবার চালালেই converged।" — না; mesh, electrode discretization, এবং quadrature আলাদাভাবে converge করতে হবে।

**অনুশীলন:** একটি homogeneous circular tank-এ voltage solution-এর gauge invariance যাচাই করার জন্য দুটি ভিন্ন gauge fix-এ difference বের করো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Agnelli et al. (2021)।

### C4. Phantom, noise ও mismatch generator

**Prioritization:** Essential

**ধারণা:** Synthetic phantom: known background \(\sigma_0\) ও ১–২টি circular/elliptical inclusion। Measurement:
\[
V_m = F(\sigma_{\rm true}, z_{\rm true}, \mathbf{p}_{\rm true}) + \varepsilon_m.
\]
Mismatch model:
\[
\hat z_l = z_{\rm true,l}(1+\delta_z),\qquad
\hat{\mathbf{p}}_l = \mathbf{p}_{\rm true,l}+\delta\mathbf{p}_l.
\]
Noise \(\varepsilon_m\sim\mathcal N(0,\sigma_\varepsilon^2)\) (বা noise level-এর relative definition)। Sweep: mismatch type none/contact/position/joint এবং magnitude।

**উদাহরণ:** \(z_{\rm true}=0.1\), \(\delta_z=0.2\) হলে \(\hat z=0.12\); reconstruction model \(\hat z\) ব্যবহার করলে boundary voltage-এ systematic discrepancy তৈরি হবে।

**T1-সংযোগ:** T1-এর H2 ও E6 mismatch effect-এর মূল generator।

**সাধারণ ভুল ধারণা:** "Contact mismatch আর position mismatch একই রকম।" — না; একটিতে impedance boundary condition বদলায়, অন্যটিতে sensitivity pattern/electrode location বদলায়; joint effect additive নাও হতে পারে।

**অনুশীলন:** ১৬, ৮, ৪ electrode × mismatch none/contact/position/joint-এর একটি ছোট pilot grid লিখে ফেলো।

**সম্পর্কিত পেপার:** Agnelli et al. (2021); Dardé & Staboulis (2013); Pragliola et al. (2024)।

### C5. KTC23: optional public experimental data

**Prioritization:** Optional

**ধারণা:** Kuopio Tomography Challenge 2023 (KTC23) একটি open experimental phantom EIT dataset: cylindrical water chamber, resistive/conductive inclusions, boundary current injection ও voltage measurements, MATLAB `.mat` format। Zenodo record v3 (2024-04-17), DOI `10.5281/zenodo.10986692`, license CC BY 4.0। T1-এর মূল benchmark synthetic; KTC23 ব্যবহার করলে শুধু external-validity check হিসেবে, আলাদা section-এ।

**উদাহরণ:** KTC23-এর limited-data challenge configurations sparse-electrode ধারণার বাস্তব উদাহরণ দিতে পারে, কিন্তু T1-এর controlled mismatch sweep-এর ground truth সেখানে নেই; তাই KTC23 T1-এর primary experiment নয়।

**T1-সংযোগ:** T1-এর brief-এ KTC23 optional; ব্যবহার করলে dataset version, license attribution, preprocessing ও electrode/measurement convention আলাদাভাবে document করতে হবে।

**সাধারণ ভুল ধারণা:** "KTC23 ডাউনলোড করলেই T1-এর sparse-electrode mismatch experiment হয়ে গেল।" — না; KTC23-এ contact-impedance/position mismatch-এর known controlled ground truth নেই।

**অনুশীলন:** KTC23-এর record page থেকে version, license, file format ও file list লিখে রাখো; T1-এর কোন প্রশ্নে এটি সাহায্য করতে পারে তার ২টি limitation লেখো।

**সম্পর্কিত পেপার:** Pragliola et al. (2024); Räsänen et al. (2024), KTC23 dataset।

### C6. Data splits, seeds ও leakage

**Prioritization:** Important

**ধারণা:** Phantom/generator parameters, noise seeds, mismatch seeds আলাদা রাখতে হবে। Tuning (regularization \(\alpha\), threshold, neural hyperparameter) শুধু validation set-এ; final test একবার evaluate। প্রতিটি trial-এর seed, config hash, solver version সংরক্ষণ।

**উদাহরণ:** একই noise realization দিয়ে hyperparameter tune ও test করলে coverage optimistic হবে; তাই tune/test seed আলাদা।

**T1-সংযোগ:** T1-এর calibration metric বিশ্বাসযোগ্য হতে leakage-free split দরকার।

**সাধারণ ভুল ধারণা:** "Synthetic data-তে leakage হয় না।" — না; একই phantom/noise realization reuse করলে leakage হয়।

**অনুশীলন:** T1-এর জন্য train/validation/test-এর একটি split diagram আঁকো, যেখানে phantom, noise seed, mismatch seed আলাদা থাকে।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Pragliola et al. (2024)।

---

## D. Inverse methods ও baseline

### D1. Linearized/difference EIT

**Prioritization:** Important

**ধারণা:** Difference imaging দুটি measurement set-এর পার্থক্য ব্যবহার করে:
\[
\Delta V \approx J\,\Delta\sigma.
\]
Reference measurement (homogeneous tank) ও target measurement-এর difference নিয়ে linearized reconstruction করা হয়। এটি দ্রুত ও baseline হিসেবে ভালো, কিন্তু contrast বড় হলে nonlinear error বাড়ে।

**উদাহরণ:** Homogeneous tank voltage \(V_0\), inclusion tank voltage \(V_1\); \(\Delta V=V_1-V_0\); regularized linear solve দিয়ে \(\Delta\sigma\) estimate।

**T1-সংযোগ:** T1-এর একটি দ্রুত baseline; Bayesian ও neural-এর তুলনায় কম দামি।

**সাধারণ ভুল ধারণা:** "Difference imaging absolute conductivity দেয়।" — না; এটি primarily change/contrast estimate দেয়।

**অনুশীলন:** \(\Delta V\approx J\Delta\sigma\)-তে \(J\)-এর dimension ও regularized solution-এর formula লেখো।

**সম্পর্কিত পেপার:** Pragliola et al. (2024); Dardé & Staboulis (2013)।

### D2. Regularized Gauss–Newton/TV

**Prioritization:** Essential

**ধারণা:** Nonlinear least squares:
\[
\hat\sigma=\arg\min_\sigma \frac12\|V-F(\sigma,\hat z,\hat{\mathbf{p}})\|_{\Gamma^{-1}}^2+\alpha R(\sigma).
\]
Gauss–Newton update:
\[
\delta\sigma=-(J^\top\Gamma^{-1}J+\alpha\nabla^2R)^{-1}(J^\top\Gamma^{-1}r+\alpha\nabla R).
\]
\(R(\sigma)\) Tikhonov বা TV হতে পারে। Mismatch model \(\hat z,\hat{\mathbf p}\) reconstruction-এ fixed বা estimated।

**উদাহরণ:** Contact mismatch থাকলে residual boundary-adjacent অঞ্চলে structured হতে পারে; residual map দেখে suspicion তৈরি করা যায়, কিন্তুそれが failure detection-এ কতটা useful তা E5-তে মাপতে হবে।

**T1-সংযোগ:** T1-এর deterministic baseline; Bayesian result-এর তুলনার জন্য দরকার।

**সাধারণ ভুল ধারণা:** "Gauss–Newton সবসময় global minimum পায়।" — না; initialization, regularization ও mismatch-এ local minimum/problem হতে পারে।

**অনুশীলন:** Tikhonov \(R(\sigma)=\|L(\sigma-\sigma_0)\|^2\)-এর জন্য Gauss–Newton update লিখে দেখাও।

**সম্পর্কিত পেপার:** Agnelli et al. (2021); Pragliola et al. (2024)।

### D3. Bayesian inversion, posterior ও QMC/MCMC

**Prioritization:** Essential

**ধারণা:** Measurement model \(V=F(\sigma)+\varepsilon\), \(\varepsilon\sim\mathcal N(0,\Gamma)\) হলে posterior:
\[
p(\sigma\mid V)\propto
\exp\left[-\frac12(V-F(\sigma))^\top\Gamma^{-1}(V-F(\sigma))\right]p(\sigma).
\]
Posterior mean/MAP, posterior variance, credible interval ও posterior contraction দিয়ে uncertainty মাপা যায়। Small-dimensional parameterization-এ MCMC বা QMC sampling সম্ভব; full pixel-space-এ ব্যয়বহুল।

**উদাহরণ:** ২–৪টি inclusion parameter (center, radius, contrast) নিয়ে posterior sample করলে spatially resolved coverage মাপা যায়; pixel-wise posterior-এর জন্য Laplace/linearized approximation বা QMC surrogate দরকার হতে পারে।

**T1-সংযোগ:** T1-এর RQ3 ও E3 calibration metric-এর মূল ভিত্তি; Bazahica et al. (2025)-এর QMC UQ-এর সঙ্গে তুলনা করতে হবে।

**সাধারণ ভুল ধারণা:** "Posterior credible interval সবসময় 95% coverage দেয়।" — না; frequentist coverage nominal হয় না যদি prior/model misspecified হয় বা sampling approximation খারাপ হয়।

**অনুশীলন:** Gaussian toy posterior \(p(\sigma\mid y)\propto\exp[-(y-\sigma)^2/(2\sigma_\varepsilon^2)]\exp[-\sigma^2/(2\tau^2)]\)-এর posterior mean ও variance বের করো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Pragliola et al. (2024)।

### D4. Hierarchical Bayesian/MAP with contact-impedance prior

**Prioritization:** Important

**ধারণা:** Contact impedance \(z_l\)-কে unknown হিসেবে model-এ রাখা যায়, prior দিয়ে regularize করা যায়:
\[
p(\sigma,z\mid V)\propto
p(V\mid\sigma,z)\,p(\sigma)\,p(z).
\]
Pragliola et al. (2024)-style hierarchical approach contact impedance-কে jointly estimate করে; T1-তে এটি mismatch-এর একটি baseline, কিন্তু primary question sparse-electrode spatial reliability।

**উদাহরণ:** যদি \(z\) prior-এর কেন্দ্র সত্যের কাছাকাছি হয়, joint estimation mismatch-এর প্রভাব কমাতে পারে; যদি \(z\) prior ভুল হয়, uncertainty miscalibrated হতে পারে।

**T1-সংযোগ:** T1-এর baseline comparison-এ "contact impedance estimate করা যায়" বনাম "fixed wrong \(z\)" গুরুত্বপূর্ণ।

**সাধারণ ভুল ধারণা:** "Contact impedance jointly estimate করলেই mismatch সমস্যা শেষ।" — না; prior misspecification, identifiability ও sparse electrode-এর কারণে সমস্যা থাকতে পারে।

**অনুশীলন:** \(z\)-এর একটি simple Gaussian prior নিয়ে posterior-এর log-expression লেখো।

**সম্পর্কিত পেপার:** Pragliola et al. (2024); Agnelli et al. (2021)।

### D5. Physics-informed neural reconstruction baseline

**Prioritization:** Important

**ধারণা:** Neural baseline হতে পারে:
- direct neural network \(V\mapsto\hat\sigma\) (supervised on synthetic pairs); অথবা
- physics-informed network যেখানে CEM PDE residual, boundary conditions ও data loss একসঙ্গে minimize করা হয়।
T1-এর লক্ষ্য neural architecture বানানো নয়; বরং mismatch-এ neural uncertainty/failure pattern Bayesian-এর সঙ্গে তুলনা করা।

**উদাহরণ:** একটি lightweight CNN/MLP voltage-to-conductivity baseline synthetic training set-এ train করা যায়; uncertainty-এর জন্য deep ensemble বা MC dropout ব্যবহার করা যায়। Yang et al. (2026) ও Smyl et al. (2025) এই ক্ষেত্রের competitor, তাই T1-কে "প্রথম PINN EIT" বলা যাবে না।

**T1-সংযোগ:** T1-এর RQ3 method comparison-এর neural দিক; CPU-তে lightweight রাখতে হবে।

**সাধারণ ভুল ধারণা:** "Neural reconstruction-এর average error কম হলে সব অঞ্চলে reliable।" — না; average error ভালো হলেও poorly identifiable অঞ্চলে spatially structured failure থাকতে পারে।

**অনুশীলন:** একটি small voltage-to-image baseline-এর input/output dimension, loss, validation metric ও uncertainty method লিখে ফেলো।

**সম্পর্কিত পেপার:** Yang et al. (2026); Smyl et al. (2025); Bazahica et al. (2025)।

### D6. Simultaneous reconstruction (optional)

**Prioritization:** Optional

**ধারণা:** Agnelli et al. (2021)-style conductivity, boundary shape ও contact impedance একসঙ্গে estimate করা T1-এর scope-এর বাইরে থাকতে পারে; তবে baseline হিসেবে mismatch-aware joint reconstruction দেখানো যেতে পারে। Boundary shape mismatch T1-এর controlled scope-এ নেই; স্পষ্টভাবে লিখতে হবে।

**উদাহরণ:** যদি boundary shape unknown হয়, conductivity error-কে shape error থেকে আলাদা করা কঠিন; তাই T1 boundary shape fixed রেখে contact/position mismatch-এ মনোযোগ দেয়।

**T1-সংযোগ:** T1-এর scope boundary স্পষ্ট রাখা; "সব mismatch solve করা" দাবি এড়ানো।

**সাধারণ ভুল ধারণা:** "Joint reconstruction সব mismatch একসঙ্গে সমাধান করে।" — না; identifiability ও regularization-এর কারণে সব parameter একসঙ্গে নির্ভরযোগ্যভাবে estimate নাও হতে পারে।

**অনুশীলন:** T1-এর scope-এ কোন mismatch আছে আর কোনটি নেই তা ২-column table-এ লেখো।

**সম্পর্কিত পেপার:** Agnelli et al. (2021); Dardé & Staboulis (2013)।

### D7. Fallback baseline সেট

**Prioritization:** Optional

**ধারণা:** Bayesian sampling ব্যয়বহুল হলে Laplace/linearized posterior বা low-dimensional QMC surrogate ব্যবহার করা যায়; neural baseline অস্থির হলে Bayesian vs regularized Gauss–Newton comparison-এ scope নামানো যায়। Fallback-এও একই primary metrics রিপোর্ট করতে হবে।

**উদাহরণ:** Full pixel-wise MCMC-এর বদলে ৪–৮টি geometric parameter-এ posterior sample করে regional coverage মাপা যায়।

**T1-সংযোগ:** T1 deferred ও moderate feasibility; fallback স্পষ্ট থাকলে activation-এর ঝুঁকি কমে।

**সাধারণ ভুল ধারণা:** "Fallback মানে দুর্বল বিজ্ঞান।" — না; স্পষ্ট scope ও limitation-সহ honest comparison-ও বৈজ্ঞানিক অবদান।

**অনুশীলন:** Bayesian sampling ব্যর্থ হলে কোন ২টি metric বাদ না দিয়ে কীভাবে scope ছোট করবে তা লেখো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Pragliola et al. (2024)।

---

## E. Reliability, identifiability ও calibration metric

### E1. Regional reconstruction error

**Prioritization:** Essential

**ধারণা:** Pixel-wise relative error:
\[
e(\sigma)=\frac{\|\hat\sigma-\sigma_{\rm true}\|_2}{\|\sigma_{\rm true}\|_2},
\]
কিন্তু T1-এর মূল interest regional:
\[
\mathrm{RMSE}_r=\sqrt{\frac{1}{|r|}\sum_{i\in r}(\hat\sigma_i-\sigma_{{\rm true},i})^2}.
\]
Region গুলো: boundary-adjacent, intermediate, interior, inclusion-support, background।

**উদাহরণ:** Overall relative error 0.10 হলেও interior region-এ RMSE 0.25 হতে পারে; তাই overall metric একা T1-এর প্রশ্নের উত্তর দেয় না।

**T1-সংযোগ:** T1-এর spatially varying reliability-এর primary accuracy metric।

**সাধারণ ভুল ধারণা:** "Overall error ভালো মানে সব region ভালো।" — না; average ভালো হওয়া সত্ত্বেও regional failure লুকিয়ে থাকতে পারে।

**অনুশীলন:** একটি 2×2 toy error map থেকে boundary ও interior regional RMSE হিসাব করো।

**সম্পর্কিত পেপার:** Agnelli et al. (2021); Bazahica et al. (2025)।

### E2. Sensitivity/identifiability map

**Prioritization:** Essential

**ধারণা:** Sensitivity score pixel/region-এর জন্য:
\[
s_r=\left(\sum_{m}J_{m,r}^2\right)^{1/2}
\quad\text{or}\quad
s_r=\|J_{:,r}\|_{\Gamma^{-1}}.
\]
Fisher information \(J^\top\Gamma^{-1}J\)-এর diagonal/eigenvalue-ও identifiability-এর measure হতে পারে। Sparse electrode-এ \(s_r\)-এর spatial distribution দেখানো T1-এর core contribution।

**উদাহরণ:** ১৬ electrode-এ ১২০টি unordered pair, ৮-এ ২৮টি, ৪-এ ৬টি; pair কমলে sensitivity map-এর central region দুর্বল হতে পারে। তবে pair সংখ্যা একা সবকিছু নয়—injection/measurement design-ও গুরুত্বপূর্ণ।

**T1-সংযোগ:** T1-এর RQ1 ও RQ4 diagnostics-এর ভিত্তি।

**সাধারণ ভুল ধারণা:** "Sensitivity কম মানে reconstruction অসম্ভব।" — না; prior/regularization তথ্য যোগ করতে পারে, কিন্তু uncertainty বেশি হবে ও bias হতে পারে।

**অনুশীলন:** ১৬, ৮, ৪ electrode-এর pair সংখ্যা হিসাব করো এবং \(s_r\)-এর qualitative map আঁকো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Bazahica et al. (2025)।

### E3. Posterior interval coverage ও calibration

**Prioritization:** Essential

**ধারণা:** Region \(r\)-এর জন্য nominal \(1-\alpha\) credible interval \(CI_r\) হলে empirical coverage:
\[
\widehat{\mathrm{Cov}}_r(\alpha)=\frac{1}{N}\sum_{j=1}^{N}
\mathbf 1\{\sigma_{{\rm true},r}^{(j)}\in CI_r^{(j)}\}.
\]
Calibration error: \(| \widehat{\mathrm{Cov}}_r(\alpha)-(1-\alpha)|\)। Posterior contraction: prior width বনাম posterior width-এর অনুপাত। Coverage কম হলে undercoverage; বেশি হলে overcoverage (অতিরিক্ত প্রশস্ত interval)।

**উদাহরণ:** 90% nominal interval 100টি trial-এ 81 বার true value ধরে থাকলে empirical coverage 0.81, gap \(-0.09\) (9 percentage point undercoverage)।

**T1-সংযোগ:** T1-এর RQ3 ও H3-এর core test; Bayesian posterior ও neural uncertainty দুটোতেই একই metric।

**সাধারণ ভুল ধারণা:** "Interval যত চওড়া তত ভালো calibration।" — না; চওড়া interval coverage বাড়াতে পারে কিন্তু sharpness/utility কমায়; তাই width ও interval score রিপোর্ট করতে হবে।

**অনুশীলন:** \(N=50\), nominal 90%, observed coverage 0.84 হলে gap ও Monte Carlo standard error approximate করো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Pragliola et al. (2024)।

### E4. Interval width, contraction ও sharpness

**Prioritization:** Important

**ধারণা:** Coverage-এর সঙ্গে width:
\[
\mathrm{Width}_r=\mathrm{mean}\big(\text{upper}_r-\text{lower}_r\big),
\qquad
\mathrm{Contraction}_r=\frac{\mathrm{Width}_{r,\mathrm{prior}}}{\mathrm{Width}_{r,\mathrm{post}}}.
\]
Posterior contraction কম হলে data সেই region সম্পর্কে কম শিখেছে; width বেশি হলে uncertainty সতর্ক করছে। Coverage ও width একসঙ্গে দেখতে হবে।

**উদাহরণ:** Region A-তে coverage 0.90, width 0.05; Region B-তে coverage 0.90, width 0.40 হলে B কম informative কিন্তু calibrated হতে পারে।

**T1-সংযোগ:** T1-এর RQ3 calibration-কে sharpness-সহ ব্যাখ্যা করতে হবে।

**সাধারণ ভুল ধারণা:** "Posterior contraction সবসময় সত্যিকারের uncertainty কমানো বোঝায়।" — না; misspecified model-এ contraction ভুল দিকে অতিরিক্ত confident হতে পারে।

**অনুশীলন:** Prior width 0.20, posterior width 0.08 হলে contraction হিসাব করো এবং ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025)।

### E5. Failure detection, AUROC ও AUPRC

**Prioritization:** Important

**ধারণা:** Binary failure label (e.g. regional error \(>\) threshold বা inclusion miss) এবং diagnostic score \(s\) (uncertainty, residual, sensitivity deficit) দিয়ে failure detection মাপা:
\[
\mathrm{AUROC}=P(s_{\rm fail}>s_{\rm success})
\]
(ties-সহ appropriate definition), \(\mathrm{AUPRC}\) class imbalance-এ বেশি informative। Risk–coverage curve দেখায় কত fraction সবচেয়ে confident prediction রাখলে error কত কমে।

**উদাহরণ:** যদি uncertainty score উচ্চ error-এর trial-গুলোকে ভালোভাবে আলাদা করে, AUROC 0.7+ হতে পারে; তবে AUROC একা calibration প্রমাণ করে না।

**T1-সংযোগ:** T1-এর RQ4 diagnostics ও H4।

**সাধারণ ভুল ধারণা:** "AUROC 0.9 মানে uncertainty calibrated।" — না; ranking ভালো হলেও probability/interval calibration আলাদা বিষয়।

**অনুশীলন:** ১০টি trial-এর ছোট toy-তে score ও failure label দিয়ে AUROC-এর ধারণা ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** T1 research brief; Bazahica et al. (2025)।

### E6. Mismatch bias ও residual structure

**Prioritization:** Important

**ধারণা:** Mismatch-এর systematic effect মাপা:
\[
\mathrm{Bias}_r=\mathbb E[\hat\sigma_r-\sigma_{{\rm true},r}],
\]
এবং residual map \(r_m=V_m-F_m(\hat\sigma,\hat z,\hat{\mathbf p})\)-এর spatial/temporal structure। Contact mismatch boundary-এ structured residual তৈরি করতে পারে; position mismatch sensitivity pattern-এ distortion আনতে পারে।

**উদাহরণ:** \(\delta_z=0.2\) হলে boundary-adjacent region-এ positive bias এবং interior-এ negative bias হতে পারে; এটি overall RMSE-তে ধরা নাও পড়তে পারে।

**T1-সংযোগ:** T1-এর RQ2 ও H2-এর core metric।

**সাধারণ ভুল ধারণা:** "Residual ছোট মানে model mismatch নেই।" — না; mismatch inverse problem-এ conductivity-তে শোষিত হয়ে residual কমাতে পারে।

**অনুশীলন:** ২×২ toy residual map থেকে boundary vs interior mean residual হিসাব করো।

**সম্পর্কিত পেপার:** Agnelli et al. (2021); Dardé & Staboulis (2013)।

### E7. Runtime ও operational metric

**Prioritization:** Optional

**ধারণা:** Reconstruction runtime, memory, number of forward solves, sampling iterations রিপোর্ট করা ভালো; তবে T1-এর primary contribution scientific reliability, speed নয়। CPU budget মাপার জন্য wall-clock ও peak memory সংরক্ষণ করা যায়।

**T1-সংযোগ:** T1 deferred ও CPU-feasibility যাচাইয়ে সহায়ক।

**সাধারণ ভুল ধারণা:** "দ্রুত method সবসময় ভালো।" — না; accuracy, calibration ও runtime আলাদা axis।

**অনুশীলন:** একটি small pilot-এর প্রত্যাশিত runtime ও memory budget লেখো।

**সম্পর্কিত পেপার:** Pragliola et al. (2024); Bazahica et al. (2025)।

---

## F. T1 পরীক্ষা-নকশা

### F1. Factor ও level

**Prioritization:** Essential

**ধারণা:** T1-এর প্রস্তাবিত factorial sweep:
- Electrode count \(L\in\{16,8,4\}\) (full/medium/sparse);
- Mismatch type: none, contact-impedance scale, electrode-position jitter, joint;
- Mismatch magnitude: e.g. \(0,0.05,0.10,0.20\);
- Noise level: low/medium (relative to signal);
- Method: linearized/difference, Gauss–Newton/TV, Bayesian/MAP, lightweight neural।

**উদাহরণ:** একটি pilot grid: 3 electrode counts × 2 mismatch types (contact, joint) × 2 magnitudes × 2 noise levels × 2 methods = 48 cells; full grid larger but manageable on small 2D meshes.

**T1-সংযোগ:** T1-এর RQ1–RQ3 একসঙ্গে test করার design।

**সাধারণ ভুল ধারণা:** "সব factor একসঙ্গে বদলালেই interaction বোঝা যায়।" — না; factorial design interaction estimate করে, কিন্তু pilot-এ resource সীমিত রাখতে হয়।

**অনুশীলন:** T1-এর একটি 2×2×2 pilot grid লিখে মোট cell সংখ্যা হিসাব করো।

**সম্পর্কিত পেপার:** T1 research brief; Pragliola et al. (2024)।

### F2. Seed, trial ও reporting

**Prioritization:** Essential

**ধারণা:** প্রতিটি cell-এ একাধিক independent phantom/noise/mismatch realization (e.g. \(M=20\)–\(50\)); সব trial-এর mean/median/worst-case, coverage-এর Monte Carlo error \(\sqrt{p(1-p)/M}\), এবং ব্যর্থ trial রিপোর্ট। Seed, mesh, solver tolerance, hyperparameter সংরক্ষণ।

**উদাহরণ:** \(M=30\), nominal 95% coverage estimate-এর standard error \(\sqrt{0.95\cdot0.05/30}\approx0.040\); তাই ৩০ trial-এ ৯৫% বনাম ৮৫% পার্থক্য নির্ভরযোগ্যভাবে বোঝা কঠিন।

**T1-সংযোগ:** T1-এর validation quality ও honest reporting।

**সাধারণ ভুল ধারণা:** "একটি ভালো seed-এর reconstruction দেখালেই ফল প্রমাণিত।" — না; randomness ও mismatch realization-এর distribution দরকার।

**অনুশীলন:** \(M=20,50\) এবং \(p=0.90\) হলে coverage estimate-এর approximate SE হিসাব করো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); T1 research brief।

### F3. Pre-registration ও decision gate

**Prioritization:** Essential

**ধারণা:** Primary metrics আগে ঠিক করা: regional error (boundary/interior), coverage at nominal 90%, failure AUROC, mismatch bias। Gate:
- G1: CEM forward solver mesh/reference convergence;
- G2: homogeneous/small-contrast sanity check;
- G3: baseline reconstruction noise-free/small-noise sanity;
- G4: pilot calibration/failure signal detectable before full sweep।

**উদাহরণ:** G1 না পেরিয়ে Bayesian sampling চালালে reference error-কে method error ভাবা হতে পারে; তাই gate sequence বাধ্যতামূলক।

**T1-সংযোগ:** T1-এর timeline ও credibility।

**সাধারণ ভুল ধারণা:** "Gate মানে ফল পছন্দমতো বদলানো যাবে না।" — না; exploratory analysis আলাদা চিহ্নিত করা যায়, কিন্তু primary conclusion আগে ঠিক করা উচিত।

**অনুশীলন:** T1-এর ৪টি primary metric ও ২টি stop/go criterion লেখো।

**সম্পর্কিত পেপার:** T1 research brief; Bazahica et al. (2025)।

### F4. Compute budget

**Prioritization:** Important

**ধারণা:** Small 2D mesh (hundreds–few thousand nodes), sparse FEM solve, Bayesian sampling small parameterization বা QMC surrogate, lightweight neural baseline—CPU-only Python (NumPy/SciPy/sparse) সম্ভব। Full pixel-wise MCMC ও large neural training CPU-তে ব্যয়বহুল হতে পারে।

**উদাহরণ:** 16 electrode-এ কয়েকশ node-এর mesh-এ একটি forward solve seconds; 1000 forward solve minutes; Bayesian sampling-এর খরচ আলাদাভাবে estimate করতে হবে।

**T1-সংযোগ:** T1 deferred হওয়ার একটি কারণ high implementation/compute cost; activation-এর আগে budget যাচাই দরকার।

**সাধারণ ভুল ধারণা:** "Small 2D মানে compute সমস্যা নেই।" — না; Bayesian sampling ও neural baseline-এর iteration খরচ বড় হতে পারে।

**অনুশীলন:** 1টি forward solve-এর approximate time ধরে 1000 solve-এর budget লেখো; sampling খরচ আলাদা করো।

**সম্পর্কিত পেপার:** T1 research brief; `FINAL_12_16_WEEK_RESEARCH_PLAN.md`।

### F5. Optional KTC23 extension

**Prioritization:** Optional

**ধারণা:** KTC23 experimental phantom data দিয়ে limited-data reconstruction baseline চালানো যায়, কিন্তু T1-এর primary synthetic mismatch sweep-এর সঙ্গে মেশানো যাবে না। আলাদা section: dataset version, license, preprocessing, electrode/measurement convention, evaluation metric।

**উদাহরণ:** KTC23-এর limited-data challenge configuration-এ sparse electrode-এর প্রভাব দেখা যায়, কিন্তু contact-impedance mismatch-এর controlled ground truth নেই।

**T1-সংযোগ:** T1-এর external validity বাড়াতে পারে, কিন্তু primary claim নয়।

**সাধারণ ভুল ধারণা:** "Experimental data থাকলে synthetic ফল অপ্রয়োজনীয়।" — না; controlled mismatch-এর কারণ বোঝার জন্য synthetic দরকার, আর real data external check।

**অনুশীলন:** KTC23 ব্যবহার করলে কোন preprocessing ও metric লাগবে তার ৫-ধাপের list লেখো।

**সম্পর্কিত পেপার:** Pragliola et al. (2024); Räsänen et al. (2024), KTC23 dataset।

---

## G. ঝুঁকি, সীমা ও fallback

### G1. CEM implementation risk

**Prioritization:** Essential

**ধারণা:** CEM-এর electrode contact integral, gauge, current conservation ও measurement convention ভুল করা সহজ। Homogeneous tank, analytic/simplified cases, mesh refinement ছাড়া forward solver বিশ্বাস করা যাবে না।

**T1-সংযোগ:** T1-এর সবচেয়ে বড় implementation risk; G1 gate।

**সাধারণ ভুল ধারণা:** "FEM library ব্যবহার করলেই CEM সঠিক।" — না; boundary/contact term নিজে assemble ও verify করতে হয়।

**অনুশীলন:** Homogeneous tank-এ current conservation ও gauge invariance-এর ২টি sanity check লেখো।

**সম্পর্কিত পেপার:** Dardé & Staboulis (2013); Agnelli et al. (2021)।

### G2. Bayesian sampling cost

**Prioritization:** Essential

**ধারণা:** Pixel-wise posterior sampling 2D-তেও ব্যয়বহুল; small-dimensional geometric parameterization, Laplace approximation, QMC বা surrogate ব্যবহার করতে হতে পারে। Approximation-এর limitation স্পষ্ট করতে হবে।

**T1-সংযোগ:** T1-এর feasibility risk; D7 fallback।

**সাধারণ ভুল ধারণা:** "Laplace approximation সব posterior-এর জন্য যথেষ্ট।" — না; nonlinear/multimodal posterior-এ এটি ভুল uncertainty দিতে পারে।

**অনুশীলন:** Full pixel MCMC vs low-dimensional parameter posterior-এর trade-off ৩ বাক্যে লেখো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Pragliola et al. (2024)।

### G3. Novelty overlap

**Prioritization:** Essential

**ধারণা:** Bazahica et al. (2025) Bayesian QMC UQ with CEM; Pragliola et al. (2024) hierarchical Bayesian contact-impedance EIT on KTC23; Yang et al. (2026) physics-embedded dual-learning EIT; Smyl et al. (2025) PINN EIT; Agnelli et al. (2021) simultaneous contact/shape reconstruction। T1-এর novelty শুধু sparse-electrode spatially resolved calibration/identifiability comparison-এ সীমিত।

**T1-সংযোগ:** T1-এর must-not-claim list ও novelty refresh।

**সাধারণ ভুল ধারণা:** "CEM + Bayesian একসঙ্গে করলেই novelty।" — না; Bazahica et al. আগেই করেছেন।

**অনুশীলন:** T1-এর ৩টি must-not-claim বাক্য লেখো।

**সম্পর্কিত পেপার:** Bazahica et al. (2025); Pragliola et al. (2024); Yang et al. (2026); Smyl et al. (2025); Agnelli et al. (2021)।

### G4. Neural baseline instability ও CPU খরচ

**Prioritization:** Important

**ধারণা:** PINN/neural EIT baseline CPU-তে slow/unstable হতে পারে; synthetic training data-ও প্রয়োজন হতে পারে। T1-এর neural baseline lightweight রাখতে হবে, নইলে Bayesian comparison অসাম্য হবে।

**T1-সংযোগ:** T1-এর method comparison ও compute budget।

**সাধারণ ভুল ধারণা:** "Neural baseline যত বড় তত ভালো তুলনা।" — না; resource-matched baseline দরকার।

**অনুশীলন:** Bayesian ও neural baseline-এর compute budget কেমন resource-matched হবে তা ২ বাক্যে লেখো।

**সম্পর্কিত পেপার:** Yang et al. (2026); Smyl et al. (2025)।

### G5. Synthetic 2D scope

**Prioritization:** Essential

**ধারণা:** T1-এর ফল 2D circular phantom, fixed boundary shape, limited electrode counts-এর জন্য; clinical 3D, boundary-shape mismatch, real patient data-তে সরাসরি সাধারণীকরণ করা যাবে না।

**T1-সংযোগ:** T1-এর limitations section।

**সাধারণ ভুল ধারণা:** "2D synthetic ফল clinical EIT-তে সরাসরি খাটে।" — না।

**অনুশীলন:** T1-এর ৩টি scope limitation লেখো।

**সম্পর্কিত পেপার:** Agnelli et al. (2021); T1 research brief।

### G6. Fallback plan

**Prioritization:** Important

**ধারণা:** Bayesian sampling অসম্ভব হলে low-dimensional Laplace/QMC posterior; neural baseline ব্যর্থ হলে Bayesian vs regularized Gauss–Newton comparison; direct overlap পাওয়া গেলে mismatch-sensitivity diagnostic benchmark-এ reframe। Fallback-এ primary metric বদলানো যাবে না, শুধু scope/parameterization বদলাবে।

**T1-সংযোগ:** T1 deferred activation-এর শর্ত।

**সাধারণ ভুল ধারণা:** "Fallback নিলে novelty দাবি ছেড়ে দিতে হয় না।" — না; novelty দাবি scope-এর সঙ্গে মিলিয়ে সংকুচিত করতে হবে।

**অনুশীলন:** T1-এর ৩টি fallback trigger লেখো।

**সম্পর্কিত পেপার:** T1 research brief; `T1_NOVELTY_OVERLAP_AUDIT.md`।

---

## H. বিশ্লেষণ, লেখা ও staged schedule

### H1. Ablation ও interaction

**Prioritization:** Important

**ধারণা:** Ablation দেখাতে পারে কোন factor দায়ী: শুধু electrode count, শুধু contact mismatch, শুধু position mismatch, joint effect, regularization strength, noise level। Interaction plot: electrode count × mismatch type; region × mismatch। Contact vs position-এর effect additive নয় কি না তা explicitly test।

**উদাহরণ:** 16 electrode-এ contact mismatch-এর regional error বেশি boundary-এ, কিন্তু 4 electrode-এ interior-এ বেশি হতে পারে; interaction plot এটি দেখাবে।

**T1-সংযোগ:** T1-এর scientific value ablation-এর উপর নির্ভর করে।

**সাধারণ ভুল ধারণা:** "Overall average error দিয়ে interaction বোঝা যায়।" — না; region-wise ও factor-wise plot দরকার।

**অনুশীলন:** electrode count × mismatch type-এর একটি 3×3 interaction table-এর জন্য example labels বানাও।

**সম্পর্কিত পেপার:** Agnelli et al. (2021); Bazahica et al. (2025)।

### H2. Figures ও tables

**Prioritization:** Important

**ধারণা:** প্রস্তাবিত figures:
1. Forward sanity/convergence;
2. Sensitivity/identifiability maps for 16/8/4 electrodes;
3. Regional error vs mismatch magnitude;
4. Coverage/calibration curves by region and method;
5. Failure-detection ROC/risk–coverage;
6. Example reconstructions (best/median/worst)।

**T1-সংযোগ:** T1-এর spatially varying reliability message ভিজ্যুয়ালি দেখাতে হবে।

**সাধারণ ভুল ধারণা:** "শুধু একটি example reconstruction দেখালেই হয়।" — না; distribution ও worst-case দরকার।

**অনুশীলন:** প্রতিটি figure-এর জন্য ১টি message বাক্যে লেখো।

**সম্পর্কিত পেপার:** Pragliola et al. (2024); Bazahica et al. (2025)।

### H3. Paper structure

**Prioritization:** Important

**ধারণা:** সম্ভাব্য structure: (1) Introduction/gap; (2) CEM ও inverse background; (3) synthetic benchmark/mismatch design; (4) baselines; (5) regional metrics/calibration; (6) results (identifiability, mismatch, calibration, failure); (7) limitations; (8) conclusion। T1-এর contribution "benchmark/diagnostic", নতুন solver নয়।

**T1-সংযোগ:** T1 brief-এর 23 section-এর সঙ্গে মিলিয়ে লেখা যাবে।

**সাধারণ ভুল ধারণা:** "Paper-এ শুধু positive coverage result দরকার।" — না; negative/mixed result-ও honest contribution।

**অনুশীলন:** নিজের paper-এর জন্য একটি section-by-section outline লেখো।

**সম্পর্কিত পেপার:** T1 research brief; T1 novelty audit।

### H4. Staged schedule (T1 deferred; activation হলে)

**Prioritization:** Essential

T1 বর্তমানে deferred; নিচের schedule activation-এর পরের প্রস্তুতি, এখন কোনো কাজ সম্পন্ন নয়।

| Stage | সময় | কাজ | Deliverable / gate |
|---|---:|---|---|
| S0 | 1–2 দিন | Scope, CEM convention, electrode/injection design freeze | Protocol note |
| S1 | Week 1–2 | 2D FEM CEM forward solver; homogeneous/small-contrast sanity; mesh convergence | G1/G2: forward convergence report |
| S2 | Week 3 | Phantom generator, noise/mismatch generator, split/seed design | Synthetic pilot dataset + manifest |
| S3 | Week 4 | Linearized/difference ও Gauss–Newton/TV baselines | G3: baseline sanity on small noise |
| S4 | Week 5–6 | Bayesian/MAP baseline (small parameterization) + optional neural baseline | Baseline comparison table |
| S5 | Week 7 | Pilot sweep: electrode count × mismatch × magnitude; regional metrics | Pilot report; metric freeze |
| S6 | Week 8–9 | Main sweep (reduced grid if CPU-bound); seeds; coverage/failure analysis | Main results + figures |
| S7 | Week 10 | Ablation, robustness, negative results, limitations | Ablation report |
| S8 | Week 11–12 | Manuscript draft/QA (if activated); optional KTC23 external check only if license verified | Draft + reproducibility appendix |

**T1-সংযোগ:** T1 deferred থাকায় S0–S2 শুধু শেখা/পরিকল্পনা হিসেবে করা যায়; experiment চালানো এই build-mode-এর অনুমতি নয়।

**সাধারণ ভুল ধারণা:** "Deferred মানে রোডম্যাপ বাতিল।" — না; deferred মানে priority কম, শেখার প্রস্তুতি সংরক্ষিত।

**অনুশীলন:** S1-এর convergence gate-এর ৩টি quantitative criterion লেখো।

**সম্পর্কিত পেপার:** T1 research brief; `FINAL_RESEARCH_RECOMMENDATION.md`।

---

## I. মাস্টারি যাচাই ও readiness checklist

### I1. Conceptual প্রশ্ন (১০টি)

**Prioritization:** Essential

1. EIT forward ও inverse problem-এর পার্থক্য কী?
2. CEM-এর চারটি boundary/interface condition লেখো এবং current conservation/gauge কেন দরকার?
3. Electrode contact impedance \(z_l\) voltage measurement-কে কীভাবে প্রভাবিত করে?
4. Sparse electrode কেন spatially non-uniform identifiability তৈরি করে?
5. Sensitivity map \(s_r=\|J_{:,r}\|\) কী বোঝায়, আর Fisher information কী যোগ করে?
6. EIT ill-posedness ও regularization-এর bias–variance trade-off ব্যাখ্যা করো।
7. Bayesian posterior interval-এর nominal 90% coverage-এর frequentist অর্থ কী?
8. Contact mismatch ও electrode-position mismatch-এর effect আলাদা করার experimental design কী?
9. Posterior contraction বেশি হলেও uncertainty miscalibrated হতে পারে কেন?
10. Failure detection-এ AUROC ও AUPRC-এর পার্থক্য কী, আর calibration থেকে এটি কীভাবে আলাদা?

### I2. Practical প্রশ্ন (৫টি, CPU-friendly)

**Prioritization:** Essential

1. 16, 8, 4 electrode-এর unordered pair সংখ্যা \(L(L-1)/2\) হিসাব করো; sparse electrode-এ measurement count কমার প্রভাব ২ বাক্যে লেখো।
2. 1D toy relation \(\Delta U=I(R+z_1+z_2)\)-এ \(I=1\), \(R=2\), \(z=0.2\); \(z\)-এর 10% ও 20% underestimate-এ voltage error হিসাব করো।
3. \(M=30\), nominal 90% interval-এ observed coverage 0.84 হলে gap ও approximate Monte Carlo SE হিসাব করো।
4. Prior width 0.20, posterior width 0.05 হলে contraction হিসাব করো; একটি region-এ contraction কম হলে কী ব্যাখ্যা করবে?
5. 2D circular tank-এর 8 electrode-এর জন্য একটি small pilot grid লিখো: 2 electrode counts × 2 mismatch types × 2 magnitudes × 2 methods; মোট cell ও প্রতিটি cell-এ seed সংখ্যা লেখো।

### I3. Final readiness checklist (T1 activation-এর আগে)

**Prioritization:** Essential

- [ ] CEM weak form, electrode boundary term, gauge ও current conservation লিখে ও যাচাই করতে পারি।
- [ ] Homogeneous tank ও small-contrast sanity check-এর প্রত্যাশিত ফল ব্যাখ্যা করতে পারি।
- [ ] Mesh refinement ও electrode discretization convergence-এর criterion লিখতে পারি।
- [ ] Sparse electrode-এর sensitivity/identifiability map ও measurement count ব্যাখ্যা করতে পারি।
- [ ] Linearized, Gauss–Newton/TV, Bayesian/MAP ও neural baseline-এর ভূমিকা ও limitation লিখতে পারি।
- [ ] Regional error, coverage, width, contraction, bias ও failure AUROC/AUPRC-এর সংজ্ঞা দিতে পারি।
- [ ] Contact mismatch ও position mismatch-এর generator ও sweep design করতে পারি।
- [ ] KTC23-এর version, DOI, license (CC BY 4.0), format (`.mat`) ও optional status জানি; dataset ব্যবহারের আগে license/access যাচাই করব।
- [ ] T1-এর must-not-claim list ও novelty refresh requirement জানি।
- [ ] CPU budget ও fallback plan (low-dimensional posterior, reduced baseline) লিখতে পারি।

### I4. Rubric

**Prioritization:** Important

Conceptual প্রশ্নে সংজ্ঞা + কারণ + T1-সংযোগ থাকলে পূর্ণ; practical প্রশ্নে সঠিক হিসাব, unit/interpretation ও limitation থাকলে পূর্ণ। Readiness checklist-এর প্রতিটি box নিজে যাচাই না করে T1 activation-এর প্রস্তুত দাবি করা যাবে না।

---

## References (T1-সংক্রান্ত)

1. Bazahica, L., Kaarnioja, V., & Roininen, L. (2025). *Uncertainty quantification for electrical impedance tomography using quasi-Monte Carlo methods*. Inverse Problems, 41(6), 65002. DOI: 10.1088/1361-6420/add6d0. arXiv:2411.11538v2.
2. Yang, X., Zhang, Y., Chen, H., Ma, G., & Wang, X. (2026). *A physics-embedded dual-learning imaging framework for electrical impedance tomography*. Neural Networks, 197, 108464. DOI: 10.1016/j.neunet.2025.108464. arXiv:2412.17827v2.
3. Agnelli, J. P., Kolehmainen, V., Lassas, M., & Ola, P. (2021). *Simultaneous reconstruction of conductivity, boundary shape and contact impedances in electrical impedance tomography*. arXiv:2104.02043v2.
4. Dardé, J., & Staboulis, S. (2013). *Electrode modelling: The effect of contact impedance*. arXiv:1312.4202v2.
5. Pragliola, M., Calvetti, D., Somersalo, E., et al. (2024). *An efficient hierarchical Bayesian method for the Kuopio tomography challenge 2023*. arXiv:2405.03343v1.
6. Smyl, D., Tallman, T. N., Homa, L., Flournoy, C., Hamilton, S. J., & Wertz, J. (2025). *Physics Informed Neural Networks for Electrical Impedance Tomography*. Neural Networks, 188, 107410. DOI: 10.1016/j.neunet.2025.107410 (metadata/abstract only).
7. Räsänen, M., Kuusela, P., Jauhiainen, J., Arif, M., Scheel, K., Savolainen, T., & Seppänen, A. (2024). *Kuopio Tomography Challenge 2023 open electrical impedance tomographic dataset (KTC 2023)*, version v3. Zenodo. DOI: 10.5281/zenodo.10986692. License: CC BY 4.0.
8. T1 research brief: `01_research_topics/T1_Sparse_Electrode_EIT.md`.
9. T1 novelty audit: `00_project_management/T1_NOVELTY_OVERLAP_AUDIT.md`.

**সম্পর্কিত পাঠ্যক্রম:** CEM/Bayesian ভিত্তির জন্য Bazahica et al. (2025), Pragliola et al. (2024), Agnelli et al. (2021), Dardé & Staboulis (2013); neural baseline-এর জন্য Yang et al. (2026) ও Smyl et al. (2025); optional real-data check-এর জন্য KTC23 record page।
