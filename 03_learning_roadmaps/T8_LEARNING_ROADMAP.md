# T8 বাংলা লার্নিং রোডম্যাপ — SINDy-এর Reliability under Irregular Sampling ও Correlated Noise

**T8 শিরোনাম:** *Reliability Assessment of Sparse Dynamical System Discovery under Irregular Sampling and Correlated Measurement Noise*

**সহজ ভাষায় T8:** SINDy (Sparse Identification of Nonlinear Dynamics) ডেটা থেকে সমীকরণের একটি ছোট, interpretable সেট বের করে। কিন্তু বাস্তব ডেটায় মাপা মানে noise থাকে, আর সেই noise যদি সময়ের সঙ্গে সম্পর্কিত (correlated) হয় এবং sample-গুলো যদি সমান ব্যবধানে না আসে (irregular sampling), তবে SINDy যে model বেছে নেয় বা যে confidence interval দেয় তা কি সত্যিই বিশ্বাসযোগ্য? T8 ঠিক এই প্রশ্নটির একটি ছোট, নিয়ন্ত্রিত, CPU-বান্ধব benchmark তৈরি করতে চায়।

> **সততা:** এই রোডম্যাপ শেখা ও গবেষণা-পরিকল্পনার নথি, কোনো পরীক্ষার ফল নয়। T8-এর novelty সীমিত ও শর্তসাপেক্ষ: PSI-SINDy, Conformal SINDy, E-SINDy, Weak SINDy ইতিমধ্যেই আছে; T8-কে "প্রথম SINDy UQ" বলা যাবে না।

---

## A. যাত্রা শুরু: T8-এর প্রশ্ন, সীমা ও ব্যবহার

### A1. T8 আসলে কী চায়

T8 তিনটি জিনিস একসঙ্গে দেখে:

1. **Support recovery:** SINDy কোন পদগুলো (terms) সমীকরণে রাখবে তা ঠিক করে। correlated noise ও irregular sampling-এ ভুল পদ বাছাই বা সঠিক পদ বাদ পড়া কতটা বাড়ে?
2. **Calibration:** coefficient-এর confidence interval এবং future trajectory-র prediction interval কি nominal coverage (যেমন 95%) ধরে রাখে? না ধরলে কোথায় ভাঙে?
3. **Failure detection:** uncertainty বা diagnostic score কি বলে দিতে পারে যে এই particular fit/forecast বিশ্বাসযোগ্য নয়?

**T8-সংযোগ:** প্রতিটি section-এর শেষে "T8-সংযোগ" অংশে দেখানো আছে এই ধারণা T8-এর কোন metric বা decision-এর সঙ্গে যুক্ত।

### A2. T8 যা নয়

- এটি নতুন SINDy solver বা নতুন sparse regression algorithm বানানোর প্রতিযোগিতা নয়।
- এটি "correlated noise প্রথমবার দেখা হয়েছে" এমন দাবি নয়; PSI-SINDy-এর নিজের পরীক্ষাতেই correlated noise-এ coverage কমে যায়।
- এটি বড় PDE, turbulence, বা real-world dataset-এর প্রতিশ্রুতি নয়; T8-এর প্রস্তাবিত পরিসর ছোট ODE (Lorenz, Duffing, Van der Pol, Lotka–Volterra)।

**T8-সংযোগ:** এই সীমা মেনে T8-এর contribution হবে একটি diagnostic/calibration benchmark, যা negative result হলেও মূল্যবান।

**সাধারণ ভুল ধারণা:** "Benchmark মানে novelty নেই।" — না; একটি ভালো benchmark নতুন question-এর উত্তর দিতে পারে, যদি metric ও protocol আগে থেকে স্পষ্ট হয়।

**অনুশীলন:** নিজের ভাষায় ৩ বাক্যে T8-এর research question লেখো, যেখানে "correlated noise", "irregular sampling", এবং "calibration" থাকবে।

**সম্পর্কিত পেপার:** Islam et al. (2026, PSI-SINDy); Fasel (2025, Conformal SINDy); Fasel et al. (2021, E-SINDy); Messenger & Bortz (2020, Weak SINDy)।

### A3. রোডম্যাপের মানচিত্র

| Section | বিষয় | T8-এ কেন দরকার |
|---|---|---|
| B | SINDy ও sparse regression ভিত্তি | model, support, coefficient-এর ভাষা |
| C | Noise, correlation ও sampling | AR(1) noise, irregular grid, confounding |
| D | Weak form ও UQ পদ্ধতি | baseline ও dependence-aware variant |
| E | Reliability metric | support, coverage, width, failure detection |
| F | পরীক্ষা-নকশা | factorial sweep, seeds, pre-registration |
| G | ঝুঁকি ও fallback | PSI reimplementation, negative result |
| H | বিশ্লেষণ ও লেখা | ablation, calibration curve, paper structure |
| I | মাস্টারি যাচাই | ১০ conceptual + ৫ practical প্রশ্ন |

---

## B. SINDy ও sparse regression-এর ভিত্তি

### B1. Governing equation ও library matrix

**ধারণা:** একটি autonomous ODE system:
\[
\dot{\mathbf{x}} = \mathbf{f}(\mathbf{x}), \qquad \mathbf{x}(t)\in\mathbb{R}^d.
\]
SINDy ধরে নেয় \(\mathbf{f}\) একটি library \(\Theta(\mathbf{x})\)-এর sparse linear combination:
\[
\dot{\mathbf{x}} \approx \Theta(\mathbf{x})\,\Xi,
\]
যেখানে \(\Theta(\mathbf{x})\)-এর columns হলো candidate terms (যেমন \(1, x_1, x_2, x_1^2, x_1x_2, \sin x_1\)), আর \(\Xi\)-এর একটি column-এ প্রতিটি state-এর coefficient থাকে।

**উদাহরণ:** Van der Pol oscillator:
\[
\dot x = y,\qquad \dot y = \mu(1-x^2)y - x.
\]
Library \(\{1,x,y,x^2,xy,y^2,x^3,x^2y,xy^2,y^3\}\)-এ সঠিক support-এ \(y\), \(y\), \(x\), \(x^2y\) পদগুলো থাকবে।

**T8-সংযোগ:** T8-এর "support recovery" মানে \(\Xi\)-এর কোন entry গুলো non-zero হবে তা সঠিকভাবে চিহ্নিত করা; coefficient-এর মান আলাদা metric।

**সাধারণ ভুল ধারণা:** "Library-তে সঠিক term না থাকলে SINDy সেটি আবিষ্কার করতে পারবে।" — না; library-তে না থাকা term কখনোই আসবে না।

**অনুশীলন:** Harmonic oscillator \(\dot x=y,\ \dot y=-x\)-এর জন্য একটি library লিখে সঠিক support চিহ্নিত করো।

**সম্পর্কিত পেপার:** Brunton et al. (2016); Messenger & Bortz (2020), Sec. 2।

### B2. Derivative estimation ও weak form

**ধারণা:** Strong-form SINDy-তে \(\dot{\mathbf{x}}\) numerical differentiation দিয়ে approximations করা হয়। Noise থাকলে finite difference noise amplify করে। Weak form এড়িয়ে যায়:
\[
\int \phi(t)\,\dot{\mathbf{x}}(t)\,dt = -\int \dot\phi(t)\,\mathbf{x}(t)\,dt,
\]
যেখানে \(\phi(t)\) smooth, compactly supported test function। ফলে derivative-এর বদলে integral নেওয়া হয়, যা noise-এর প্রতি কম সংবেদনশীল।

**উদাহরণ:** সাদা (white) measurement noise-এ weak form coefficient error ভালো scaling দেয়; কিন্তু correlated noise-এ residual-এর covariance বদলে যায়, তাই white-noise theory সরাসরি খাটে না।

**T8-সংযোগ:** T8-এর একটি main factor হলো derivative method: finite difference vs weak form। Irregular sampling-এ weak-form quadrature কীভাবে প্রভাবিত হয় তা পরীক্ষা করা দরকার।

**সাধারণ ভুল ধারণা:** "Weak form সব noise-এ সমান ভালো।" — না; correlated noise ও non-uniform grid-এ test function ও quadrature-এর choice গুরুত্বপূর্ণ।

**অনুশীলন:** একটি Gaussian test function \(\phi(t)=\exp[-(t-t_0)^2/(2s^2)]\) নিয়ে integration by parts-এর identity যাচাই করো।

**সম্পর্কিত পেপার:** Messenger & Bortz (2020); Khilchuk et al. (2025)।

### B3. Sparsity, thresholding ও model selection

**ধারণা:** \(\Xi\)-এর sparse solution পেতে STLS (Sequential Thresholded Least Squares) বা STRidge ব্যবহার করা হয়: প্রথমে ridge/least squares, তারপর ছোট coefficient threshold করে বাদ দেওয়া, তারপর পুনরায় fit। Threshold \(\lambda\) বা \(\alpha\) support-কে নিয়ন্ত্রণ করে।

**উদাহরণ:** \(\lambda\) খুব ছোট হলে noise-জনিত term-ও থাকবে (false positive); খুব বড় হলে সঠিক term বাদ পড়বে (false negative)।

**T8-সংযোগ:** T8-এ threshold নির্বাচনকে tuned hyperparameter হিসেবে রিপোর্ট করতে হবে; শুধু একটি "ভালো" threshold-এ ফল দেখানো যাবে না।

**সাধারণ ভুল ধারণা:** "SINDy সবসময় সঠিক sparse model দেয়।" — না; noise, library collinearity, ও threshold-এর উপর নির্ভর করে support বদলায়।

**অনুশীলন:** ছোট synthetic 2D system-এ তিনটি threshold নিয়ে support F1 মাপো।

**সম্পর্কিত পেপার:** Brunton et al. (2016); Fasel et al. (2021), Sec. 2।

---

## C. Noise, temporal correlation ও irregular sampling

### C1. Additive measurement noise ও marginal variance

**ধারণা:** Observed state:
\[
\tilde{\mathbf{x}}(t_i)=\mathbf{x}_{\rm true}(t_i)+\boldsymbol{\varepsilon}_i.
\]
T8-তে \(\boldsymbol{\varepsilon}_i\) zero-mean Gaussian, marginal variance \(\sigma^2\)। গুরুত্বপূর্ণ: noise level তুলনা করার সময় marginal variance ধরে রাখতে হবে, নইলে correlation বাড়ালে effective variance-ও বদলে যায় এবং তুলনা অস্পষ্ট হয়।

**উদাহরণ:** AR(1) noise:
\[
\varepsilon_i=\rho\,\varepsilon_{i-1}+\sqrt{1-\rho^2}\,u_i,\qquad u_i\sim\mathcal{N}(0,\sigma^2),
\]
তাহলে marginal variance \(\sigma^2\), কিন্তু lag-1 covariance \(\rho\sigma^2\)।

**T8-সংযোগ:** T8-এর sweep-এ \(\rho\in\{0,0.3,0.6,0.9\}\) রাখা যায়; \(\rho=0\) হলে i.i.d. noise baseline।

**সাধারণ ভুল ধারণা:** "\(\rho\) বাড়ালে noise কমে।" — না; marginal variance একই থাকে, শুধু temporal dependence বদলায়।

**অনুশীলন:** উপরের AR(1) process থেকে \(10^4\) sample generate করে sample autocorrelation lag 1 ও 2 মাপো।

**সম্পর্কিত পেপার:** PSI-SINDy (2026), correlated-noise sensitivity analysis; Conformal SINDy (2025), exchangeability discussion।

### C2. Irregular sampling ও missing blocks

**ধারণা:** Sample times \(t_i\) সমান ব্যবধানে না হয়ে jittered বা missing-block হতে পারে। Finite difference-এর step size \(\Delta t_i\) অসম হলে derivative estimate-এর variance বাড়ে; weak-form quadrature-ও অসম grid-এ প্রভাবিত হয়।

**উদাহরণ:** uniform grid থেকে ২০% sample বাদ দিলে বা block-এ ৫টি sample missing হলে derivative-এর local error বাড়তে পারে, বিশেষত chaotic system-এ।

**T8-সংযোগ:** T8-এর sampling factor: uniform, jittered (e.g. \(\Delta t_i\sim\text{Uniform}[0.5,1.5]\Delta t\)), missing-block। প্রতিটিতে same total time span রাখা দরকার।

**সাধারণ ভুল ধারণা:** "Irregular sampling মানে শুধু কম ডেটা।" — না; grid-এর অসমতা নিজেই derivative/quadrature error বাড়ায়, এমনকি sample সংখ্যা একই থাকলেও।

**অনুশীলন:** একটি sinusoidal signal-এ uniform vs jittered grid-এ finite-difference derivative error তুলনা করো।

**সম্পর্কিত পেপার:** Gao et al. (2025, mesh-free SINDy); Khilchuk et al. (2025)।

### C3. Confounding ও effective sample size

**ধারণা:** Correlated noise হলে effective independent sample সংখ্যা কমে যায়। \(\rho=0.9\) হলে noise প্রায় ধীর drift-এর মতো দেখায়, যা derivative estimate-কে systematic bias দিতে পারে। এছাড়া trajectory length, sampling rate, ও noise correlation একসঙ্গে বদলালে ফল interpret করা কঠিন।

**উদাহরণ:** একই marginal variance-এ \(\rho=0.9\)-এ ১০০ sample-এর effective information i.i.d. ১০০ sample-এর চেয়ে অনেক কম।

**T8-সংযোগ:** T8-এর report-এ marginal variance, \(\rho\), effective sample size (আনুমানিক \(N_{\rm eff}\approx N(1-\rho)/(1+\rho)\)), এবং total time span সবই দিতে হবে।

**সাধারণ ভুল ধারণা:** "Sample সংখ্যা একই মানে তথ্য একই।" — না; dependence থাকলে effective information কমে।

**অনুশীলন:** AR(1)-এর জন্য উপরের \(N_{\rm eff}\) সূত্রটি \(\rho=0,0.5,0.9\)-এ হিসাব করো।

**সম্পর্কিত পেপার:** Fasel (2025), time-series conformal discussion; PSI-SINDy (2026)।

---

## D. Baseline ও dependence-aware পদ্ধতি

### D1. Standard SINDy, Weak SINDy, E-SINDy

**ধারণা:** Standard SINDy finite-difference derivative + STLS ব্যবহার করে। Weak SINDy integral form ব্যবহার করে। E-SINDy bootstrap (row resampling) করে অনেকগুলো SINDy model fit করে; coefficient-এর mean/median, inclusion probability, এবং forecast spread দেয়।

**উদাহরণ:** E-SINDy-তে একটি term-এর inclusion probability 0.95 হলে সেটি প্রায় সব bootstrap sample-এ selected হয়েছে; কিন্তু এটি confidence interval-এর coverage guarantee নয়।

**T8-সংযোগ:** এই তিনটি T8-এর foundational baseline; এদের সাথে dependence-aware variant তুলনা করা হবে।

**সাধারণ ভুল ধারণা:** "E-SINDy-র inclusion probability = p-value।" — না; এটি bootstrap selection frequency, hypothesis test নয়।

**অনুশীলন:** E-SINDy-র bootstrap-এ row resampling কেন correlated noise-এ overconfident হতে পারে তা ৩ বাক্যে ব্যাখ্যা করো।

**সম্পর্কিত পেপার:** Fasel et al. (2021); Messenger & Bortz (2020); Brunton et al. (2016)।

### D2. Conformal SINDy ও PSI-SINDy

**ধারণা:** Conformal prediction nonconformity score-এর empirical quantile দিয়ে prediction interval বানায়; এর marginal coverage guarantee exchangeability ধরে। Time series-এ exchangeability ভাঙে, তাই EnbPI-র মতো variant দরকার। PSI-SINDy data thinning দিয়ে four independent views বানিয়ে selection bias ও measurement-error correction করে selected coefficient-এর test/CI দেয়।

**উদাহরণ:** PSI-SINDy-এর correlated-noise পরীক্ষায় selected-coefficient BLA coverage 95%-এর অনেক নিচে (supplied scale-এ গড়ে ~81.86%) নামে; estimated scale-এ আরও কম।

**T8-সংযোগ:** T8-এর gap এই যে correlated noise + irregular sampling-এ এই interval-গুলো কীভাবে ভাঙে এবং dependence-aware resampling/weighting তা ঠিক করে কি না।

**সাধারণ ভুল ধারণা:** "Conformal prediction সব distribution-এ valid।" — না; exchangeability ভাঙলে nominal coverage নাও থাকতে পারে।

**অনুশীলন:** একটি time-series-এ block bootstrap vs row bootstrap-এর coverage পার্থক্য ছোট synthetic experiment-এ দেখাও।

**সম্পর্কিত পেপার:** Fasel (2025); Islam et al. (2026); Fasel et al. (2021)।

### D3. Dependence-aware resampling ও weighting

**ধারণা:** Block bootstrap সময়ের ক্রম ধরে রাখে: length \(L\)-এর contiguous block নিয়ে resample করা হয়, যাতে local correlation রক্ষা পায়। HAC (heteroskedasticity and autocorrelation consistent) weighting covariance estimate-এ lag correlation যোগ করে। Weighted conformal সময়-নির্ভর score-কে importance weight দিয়ে corrected coverage চেষ্টা করে।

**উদাহরণ:** \(\rho=0.6\) হলে block length \(L\approx 1/(1-\rho)\approx 2.5\) বা তার বেশি নেওয়া যেতে পারে; খুব ছোট block-এ dependence ভাঙে, খুব বড় block-এ effective sample কমে।

**T8-সংযোগ:** T8-এর proposed variants: block bootstrap E-SINDy, HAC-style weighted regression/interval, block/weighted conformal। এগুলো "নতুন solver" নয়, calibration procedure।

**সাধারণ ভুল ধারণা:** "Block bootstrap সবসময় nominal coverage দেয়।" — না; block length ভুল হলে বা dependence দীর্ঘ-range হলে coverage কমতে পারে।

**অনুশীলন:** AR(1) noise-এ block bootstrap coverage বনাম row bootstrap coverage একটি ছোট regression-এ তুলনা করো।

**সম্পর্কিত পেপার:** Fasel (2025), limitations; PSI-SINDy (2026), future work।

---

## E. Reliability metric-এর ভাষা

### E1. Support recovery metric

**ধারণা:** True support \(S^\star\), estimated support \(\hat S\)। Precision \(=|S^\star\cap\hat S|/|\hat S|\), recall \(=|S^\star\cap\hat S|/|S^\star|\), F1 \(=2PR/(P+R)\)। False-discovery rate \(=1-P\), false-negative rate \(=1-R\)।

**উদাহরণ:** ৪টি true term-এর মধ্যে ৩টি ঠিক, ১টি ভুল term যোগ হলে precision \(=3/4\), recall \(=3/4\), F1 \(=0.75\)।

**T8-সংযোগ:** Support F1, FDR, FNR T8-এর primary metric; coefficient error থেকে আলাদা রাখতে হবে।

**সাধারণ ভুল ধারণা:** "Coefficient error কম মানে support সঠিক।" — না; ভুল support-ও ছোট coefficient error দিতে পারে।

**অনুশীলন:** একটি confusion matrix থেকে precision, recall, F1 হিসাব করো।

**সম্পর্কিত পেপার:** Brunton et al. (2016); Fasel et al. (2021)।

### E2. Interval coverage, width ও calibration

**ধারণা:** Coefficient \(j\)-এর \(1-\alpha\) interval \(CI_j\)। Empirical coverage:
\[
\widehat{\rm Cov}=\frac{1}{M}\sum_{m=1}^M \mathbf{1}\{\xi_j^\star\in CI_j^{(m)}\}.
\]
Interval width (average) accuracy-এর সঙ্গে trade-off দেখায়; খুব চওড়া interval সহজে coverage দেয় কিন্তু উপযোগী নয়।

**উদাহরণ:** nominal 95% interval-এর empirical coverage 82% হলে method undercover করছে; 99% হলে conservative।

**T8-সংযোগ:** T8-এ coefficient coverage ও forecast coverage আলাদা রিপোর্ট করতে হবে; interval width না দেখিয়ে শুধু coverage দেখানো চলবে না।

**সাধারণ ভুল ধারণা:** "95% coverage মানে 95% probability সত্য মান interval-এ।" — না; frequentist coverage হলো repeated experiments-এ \(\xi^\star\) covered হওয়ার long-run proportion।

**অনুশীলন:** ১০০টি synthetic fit থেকে coverage ও average width হিসাব করো।

**সম্পর্কিত পেপার:** PSI-SINDy (2026); Fasel (2025); Lakshminarayanan et al. (2017)।

### E3. Failure detection ও risk–coverage

**ধারণা:** একটি diagnostic score \(s\) (ensemble uncertainty, interval width, residual, inclusion probability) থেকে failure label \(Y\) (support ভুল বা forecast error বড়) predict করা যায় কি না, মাপা যায় AUROC/AUPRC দিয়ে। Risk–coverage curve দেখায় কতটা data reject করলে remaining error কমে।

**উদাহরণ:** যদি সবচেয়ে অনিশ্চিত ২০% fit বাদ দিলে error অর্ধেক হয়, তাহলে uncertainty score failure detection-এ কাজ করছে।

**T8-সংযোগ:** T8-এর RQ3; T8-এর contribution-এর একটি অংশ হলো uncertainty score-এর failure-detection ক্ষমতা মাপা।

**সাধারণ ভুল ধারণা:** "AUROC ০.৭ মানে model ভালো।" — না; এটি নির্দিষ্ট failure definition ও class balance-এর উপর নির্ভর করে।

**অনুশীলন:** একটি ছোট synthetic score থেকে AUROC হাতে হিসাব করো।

**সম্পর্কিত পেপার:** Fasel et al. (2021); Fasel (2025)।

---

## F. T8 পরীক্ষা-নকশা

### F1. Factor ও system

**ধারণা:** প্রস্তাবিত sweep: system (Lorenz, Duffing, Van der Pol, Lotka–Volterra) × noise correlation \(\rho\in\{0,0.3,0.6,0.9\}\) × sampling (uniform, jittered, missing-block) × noise level \(\sigma\) × method।

**উদাহরণ:** Lorenz-এ chaos-এর কারণে long-horizon forecast error বাড়ে; Duffing/Van der Pol-এ limit cycle/periodic behavior সহজে interpret করা যায়।

**T8-সংযোগ:** এই design T8-এর hypothesis H1–H4 পরীক্ষা করে।

**সাধারণ ভুল ধারণা:** "শুধু Lorenz দিলেই যথেষ্ট।" — না; একটি chaotic ও একটি non-chaotic system অন্তত দরকার।

**অনুশীলন:** ২টি system ও ২টি \(\rho\)-এর একটি ছোট pilot grid লিখো।

**সম্পর্কিত পেপার:** Brunton et al. (2016); Fasel et al. (2021)।

### F2. Seed, trial ও reporting

**ধারণা:** প্রতিটি regime-এ \(M\approx 20\)–\(50\) independent noise/sampling realization নেওয়া উচিত; সব trial-এর mean/median/worst-case এবং distribution দেখানো উচিত। Seed ও code version সংরক্ষণ করতে হবে।

**উদাহরণ:** একবারের ভালো ফল দাবি করা যাবে না; coverage estimate-এর Monte Carlo error \(\sqrt{p(1-p)/M}\) রিপোর্ট করা যায়।

**T8-সংযোগ:** T8-এর validation quality-র মূল ভিত্তি হলো repeated trials ও honest reporting।

**সাধারণ ভুল ধারণা:** "একটি seed-এ ভালো ফল = পদ্ধতি ভালো।" — না; randomness-এ ফল বদলায়।

**অনুশীলন:** \(M=30\), \(p=0.95\) হলে coverage estimate-এর approximate standard error হিসাব করো।

**সম্পর্কিত পেপার:** Fasel et al. (2021); PSI-SINDy (2026)।

### F3. Pre-registration ও gate

**ধারণা:** Primary metric (support F1, coefficient coverage, forecast coverage, failure AUROC) ও success/failure criterion আগে থেকে লিখে রাখা উচিত। Gate: reference ODE solver convergence, baseline sanity checks (noise-free recovery), তারপর main sweep।

**উদাহরণ:** Noise-free Lorenz-এ SINDy সঠিক support পায় কি না—এটি sanity check; না পেলে library/threshold ঠিক করতে হবে।

**T8-সংযোগ:** T8-এর timeline ও credibility-র জন্য gate অপরিহার্য।

**সাধারণ ভুল ধারণা:** "Pre-registration মানে ফল বদলানো যাবে না।" — না; exploratory analysis আলাদা করে চিহ্নিত করা যায়, কিন্তু primary conclusion আগে ঠিক করা ভালো।

**অনুশীলন:** T8-এর ৪টি primary metric ও ২টি failure criterion লিখে ফেলো।

**সম্পর্কিত পেপার:** PSI-SINDy (2026); Conformal SINDy (2025)।

---

## G. ঝুঁকি, সীমা ও fallback

### G1. PSI-SINDy reimplementation risk

**ধারণা:** PSI-SINDy-র four-view data thinning ও exact conditional inference জটিল; official code না থাকলে সঠিক reimplementation কঠিন।

**T8-সংযোগ:** T8-এর baseline plan-এ PSI-SINDy-কে "hard baseline" হিসেবে চিহ্নিত করা হয়েছে; week 4-এ progress না হলে documented deviation দরকার।

**সাধারণ ভুল ধারণা:** "পেপার-এর formula থাকলে code সহজ।" — না; data thinning, variance estimation, finite-sample calibration-এ অনেক detail থাকে।

**অনুশীলন:** PSI-SINDy-র চারটি view-এর role এক প্যারাগ্রাফে লেখো।

**সম্পর্কিত পেপার:** Islam et al. (2026)।

### G2. Negative result ও scope

**ধারণা:** হতে পারে correlated noise-এও calibration ঠিক থাকে, বা dependence-aware methods nominal coverage-এ পৌঁছায় না। এটি ব্যর্থতা নয়; honest negative benchmark-ও contribution।

**T8-সংযোগ:** T8-এর fallback: "negative benchmark quantifying failure of exchangeability-based UQ"।

**সাধারণ ভুল ধারণা:** "Negative result publish করা যায় না।" — না; স্পষ্ট protocol ও rigorous analysis থাকলে যায়, যদিও venue fit ভিন্ন হতে পারে।

**অনুশীলন:** একটি negative result-এর জন্য ৩টি figure/table plan করো।

**সম্পর্কিত পেপার:** Khilchuk et al. (2025); Fasel (2025)।

### G3. External validity

**ধারণা:** T8-এর ফল ছোট synthetic ODE-র জন্য; বড় PDE, real data, বা non-Gaussian noise-এ সরাসরি সাধারণীকরণ করা যাবে না।

**T8-সংযোগ:** T8-এর limitations section-এ scope স্পষ্ট করতে হবে।

**সাধারণ ভুল ধারণা:** "Small ODE-র ফল real world-এও একই।" — না; scope সীমিত।

**অনুশীলন:** T8-এর ৩টি scope limitation লেখো।

**সম্পর্কিত পেপার:** Fasel et al. (2021); Messenger & Bortz (2020)।

---

## H. বিশ্লেষণ, ablation ও লেখা

### H1. Ablation

**ধারণা:** Ablation দেখাতে পারে কোন factor দায়ী: শুধু \(\rho\), শুধু irregular sampling, derivative method, threshold, block length। Interaction plot (\(\rho\) × sampling) বিশেষভাবে গুরুত্বপূর্ণ।

**উদাহরণ:** Support F1 যদি শুধু \(\rho\) বাড়লে কমে, কিন্তু irregular sampling-এর প্রভাব না থাকে, তবে conclusion ভিন্ন হবে।

**T8-সংযোগ:** T8-এর contribution-এর scientific value ablation-এর উপর নির্ভর করে।

**সাধারণ ভুল ধারণা:** "সব factor একসঙ্গে বদলালেই হয়।" — না; factorial design interaction দেখায়।

**অনুশীলন:** একটি 2×2 interaction table-এর জন্য example numbers বানাও।

**সম্পর্কিত পেপার:** PSI-SINDy (2026); Fasel (2025)।

### H2. Paper structure

**ধারণা:** সম্ভাব্য structure: (1) Introduction ও gap; (2) SINDy/weak-form background; (3) noise ও sampling generators; (4) methods/baselines; (5) metrics; (6) results (support, coefficient, forecast, failure); (7) limitations; (8) conclusion।

**T8-সংযোগ:** এই structure T8-এর brief-এর 23 section-এর সঙ্গে মিলিয়ে লেখা যাবে।

**সাধারণ ভুল ধারণা:** "Result ছাড়া paper লেখা যায় না।" — না; protocol paper-ও সম্ভব, তবে T8-এর লক্ষ্য empirical benchmark।

**অনুশীলন:** নিজের paper-এর জন্য একটি figure list লেখো।

**সম্পর্কিত পেপার:** Fasel et al. (2021); Islam et al. (2026)।

---

## I. মাস্টারি যাচাই

### I1. Conceptual প্রশ্ন (১০টি)

1. SINDy-তে \(\Theta(\mathbf{x})\) ও \(\Xi\)-এর মাত্রা কী?
2. Strong-form ও weak-form SINDy-র মূল পার্থক্য কী?
3. AR(1) noise-এ marginal variance কীভাবে ধরে রাখা হয়?
4. Irregular sampling কেন derivative error বাড়ায়?
5. Support precision, recall, F1-এর সংজ্ঞা লেখো।
6. Coefficient-interval coverage-এর frequentist অর্থ কী?
7. Conformal prediction-এর exchangeability assumption কী?
8. PSI-SINDy কোন তিনটি statistical challenge সমাধান করে?
9. Block bootstrap-এ block length ভুল হলে কী হয়?
10. Failure AUROC ও risk–coverage curve কী দেখায়?

### I2. Practical প্রশ্ন (৫টি)

1. Van der Pol-এর library ও true support লেখো।
2. AR(1) noise generator-এর ১০ লাইন pseudo-code লেখো।
3. ৪টি true term, ৩টি detected, ১টি false positive হলে precision/recall/F1 হিসাব করো।
4. \(\rho=0.6\), \(N=200\) হলে approximate \(N_{\rm eff}\) হিসাব করো।
5. T8-এর জন্য ২টি system × ২টি \(\rho\) × ২টি sampling-এর একটি pilot grid ও metric list লেখো।

**রুব্রিক:** প্রতিটি conceptual প্রশ্নের সংজ্ঞা + উদাহরণ + T8-সংযোগ থাকলে পূর্ণ; practical প্রশ্নে সঠিক হিসাব ও ব্যাখ্যা থাকলে পূর্ণ।
