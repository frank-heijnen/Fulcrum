# CLAUDE.md — Project Fulcrum

Context file for Claude Code and for me (Frank). It holds the problem, the research direction and
the base-case specification the code implements. Read it in full before writing or changing code.
Mathematics uses GitHub LaTeX (`$…$`).

> **Loading note.** Claude Code only picks up this file automatically when it works on files inside
> `Docs/`. To load it in every session, put a one-line `CLAUDE.md` in the repo root containing
> `@Docs/CLAUDE.md`.

---

## 1. The project in one paragraph

Under the Dutch *Wet toekomst pensioenen* (Wtp), a pension fund credits each cohort with a
**beschermingsrendement** (protection return): a *theoretical* return, computed from changes in the
DNB interest rate term structure (RTS), that shields the cohort's expected benefit from rate moves.
The fund has to **earn** that return with real instruments (bonds, swaps, cash/MMF, repo, later
swaptions) in its interest rate overlay. What the overlay actually earns never equals the theoretical
return exactly. The gap, the **mismatch return**, comes from concrete frictions: cash drag, bond
spread risk, collateral and margin needs, curve and duration mismatches, and rebalancing. Fulcrum
treats overlay construction as a **portfolio optimisation problem over hedging instruments**, with
the mismatch return as the object being optimised. The deliverable is an **efficient frontier**:
expected mismatch against tracking error versus the theoretical protection return, under realistic
constraints.

## 2. People and setting

- **Frank Heijnen**: MSc QFAS (Quantitative Finance and Actuarial Science), Tilburg University.
  Thesis internship at **Cardano Risk Management** (Rotterdam). Also a working student in Cardano's
  collateral management team (margin-call settlement), which is a natural source for realistic
  collateral parameters.
- **Roel Mehlkopf**: company supervisor, Pension Fund Advisor, Client Advisory.
- **Marco Teunissen**: Lead Portfolio Manager LDI at Cardano. Co-author of Ernsting, Teunissen &
  Vereijken (2025), which is the practitioner statement of exactly this problem (see §3.4).
- Roel's steer, which is binding: **the method follows the problem, never the reverse.** His notes
  contain the main question: *"Optimalisatie van LDI-portefeuille voor risk-return (hoofdvraag!!!)"*,
  *"Rente overlay → theoretisch beschermingsrendement Wtp, hoe kunnen we dit het beste doen"*, and
  *"Markowitz MPT, kunnen wij hetzelfde doen voor een LDI portfolio met een set aan instrumenten
  waarmee renterisico afgedekt kan worden?"*

## 3. Institutional background

### 3.1 From FTK to Wtp

Under the old FTK regime, any deviation in realised hedging hit the fund's funding ratio
(*dekkingsgraad*) and was shared by all participants. Under the Wtp **solidaire premieregeling
(SPR)**, each cohort's capital earns two return components according to its own allocation:

- **Beschermingsrendement (BR, protection return)**: compensates for rate-driven changes in the cost
  of the cohort's pension. Protection share per cohort $\pi_c \in [0,1]$; typically low for young
  cohorts and up to 100% for retirees.
- **Overrendement (OR, excess return)**: whatever remains of the fund's total return after BR has
  been credited. Allocated by age-dependent shares, which can exceed 100% for the young (the
  *leenrestrictie*, or borrowing restriction, is lifted).

Aggregating the protection shares over cohorts gives the LDI manager a **fund-level hedging
mandate**. The LDI manager's task is unchanged from the FTK era (hedge expected cash flows) and so is
the instrument set.

### 3.2 Two ways to deliver BR

- **Praktisch / direct method**: a separate protection portfolio (bonds, swaps). Its *realised*
  return is what cohorts receive as BR.
- **Theoretisch / indirect method** (the method most funds choose): BR is **computed** from the RTS
  and credited pro rata. There is one integrated portfolio, and
  $\text{OR} = \text{total return} - \text{theoretical BR}$.

**Consequence of the indirect method.** Whatever the overlay fails to deliver (or over-delivers)
relative to the theoretical BR flows into the **OR**. Young cohorts carry the largest OR shares, so
they absorb the mismatch disproportionately. The effect is stronger in an older fund, where the
spread risk created by hedging many retirees lands on a small group of young participants
(Ernsting et al. 2025). DNB expects funds to **set, monitor and limit** this mismatch ex ante and ex
post. Tracking error against the theoretical BR is therefore a *supervised* quantity, not an
invented metric.

### 3.3 How theoretical BR is computed

BR is the percentage change in the cohort's **annuity factor** (*tarief*), i.e. the capital needed per
€1 of benefit, driven by changes in the DNB RTS. The benchmark RTS is built from the **6-month Euribor
swap curve** (Ernsting et al. 2025). It is not directly investable.

Worked monthly update (Potter van Loon & Alserda 2025, Table 1). Keep it as a unit test for the
liability module:

| Step                                  | Tariff | Return component                              |
| ------------------------------------- | ------ | --------------------------------------------- |
| Previous month                        | 10.09  |                                               |
| Accrue required interest (short rate) | 10.12  | 0.30%                                         |
| Age one month (micro-longevity)       | 10.13  | 0.10%                                         |
| New RTS                               | 10.35  | **2.17% = financial protection return** |

At protection share $\pi_c = 60\%$, the cohort is credited $0.6 \times 2.17\% = 1.30\%$ financial BR.

**Duration shortcut** (Memorie van Toelichting Wtp, pp. 36–37), with annual step, $d$ the benefit's
duration and $R_{t,\tau}$ the RTS zero rate for maturity $\tau$ at time $t$:

$$
\text{BR}_t \approx \frac{(1+R_{t,d-1})^{-(d-1)}}{(1+R_{t-1,d})^{-d}} - 1 ,
$$

which is the one-period return on a zero-coupon bond of maturity $d$. It ignores curve shape. For a
70-year-old in 2022 the tariff moved −17.99% while the shortcut gave −19.28%, so a participant who was
"100% protected" by the shortcut would still have seen the benefit fall
$(1-0.1928)/(1-0.1799)-1 = -1.57\%$. **Curve risk is material. The base case uses this shortcut and
the key-rate extension removes it.**

### 3.4 Where the mismatch comes from (Cardano's view)

Ernsting, Teunissen & Vereijken (2025) list the sources: spread results on long bonds, **cash drag**,
investment costs, curve and duration mismatches, and implementation gap.

- **Cash + swaps** tracks the RTS benchmark most closely over short horizons but earns a structural
  **cash drag**: cash, MMFs and short bonds historically yield about **25 bp/yr** below 6m Euribor.
  Roel's figure is about 20 bp below the short rate.
- **Long bonds** earn a spread over swaps that can offset the drag, but the spread fluctuates.
  Example: a 20y high-quality basket at +40 bp over swaps gives about **+8%** over 20 years, against
  about **−5%** for swaps + cash.
- The 30y FR/NL/DE government-vs-swap spread ranged from about −50 bp (around 2000) to about +90 bp
  (January 2025) and was **negative 2015–2022**, so the trade-off is state-dependent.
- Three spread policies are discussed: *no spread risk*, *spread risk sized to offset cash drag*,
  and *adaptive spread policy* (their preference). **Pull-to-par** makes spread risk less severe over
  long horizons.
- Stylised stress in the article: with 50% of the hedge in bonds (duration 15, +50 bp over swaps), a
  +50 bp spread shock gives the young cohort an OR of −2.0% in a young fund and −4.7% in an old fund.

### 3.5 Collateral and liquidity: the empirical motivation

Jansen, Klingler, Ranaldo & Duijm (2026, *RFS*), on DNB data:

- About **60%** of Dutch pension portfolio duration comes from swaps.
- Realised margin calls average **3% of AUM** in rate-surge periods and exceed **6%** for 10% of
  the sample.
- Margin calls exceed available cash buffers for **62%** of funds, and outweigh the funding-ratio
  gain from higher rates in **72%** of cases.
- Funds do **not** appear to size ex-ante cash for margin needs.
- Calls are met by selling 1–7y safe government bonds. Margin-call selling contributed **10.4 bp**
  (12%) of the 87 bp rise in the 3y euro yield in August 2022.

## 4. Research question and scope

**Main question (working version).**

> How should a pension fund construct and dynamically manage its interest rate overlay so as to
> deliver the theoretical Wtp protection return at the lowest cost and risk to participants, and
> what is the efficient frontier of that implementation problem?

**The Markowitz analogue, with different axes.**

|                 | Markowitz       | Fulcrum                                                                  |
| --------------- | --------------- | ------------------------------------------------------------------------ |
| Choice variable | Asset weights   | Instrument mix: cash / bonds / swaps (later swaptions, repo)             |
| Return axis     | Expected return | Expected **mismatch return** (spread earned − cash drag − costs) |
| Risk axis       | Variance        | **Tracking error** of the mismatch vs theoretical BR (later CVaR)  |
| Constraints     | Budget          | Budget, hedge-ratio band, collateral/margin, spread limit, no shorting   |

**Contribution: state it precisely.** Surplus optimisation (mean–variance on assets minus
liabilities) is Sharpe & Tint (1990), and later Hoevenaars et al. (2008) and Ang–Chen–Sundaresan.
**Do not claim "Markowitz with liabilities" as new.** That literature optimises over *asset classes*
and treats the hedge as a frictionless duration constraint. The gap is **one level down**: optimising
over *hedging instruments* with collateral, margin, cash drag and spread risk as first-class
frictions, measured against the **Wtp theoretical protection return**. Potter van Loon & Alserda
(2025) come closest but stop at the allocation method. Ernsting et al. (2025) state the trade-off
without optimising it.

**Candidate sub-questions** (prune to one or two pillars; the rest become robustness or further
research):

1. *Instrument choice*: optimal cash/bond/swap split for a required rate exposure; how it shifts with
   the asset-swap spread, cash drag and repo.
2. *Collateral buffer*: optimal cash held against margin calls (an inventory problem: too little
   risks forced sales, too much is drag).
3. *Convexity vs liquidity*: swaptions (premium, no margin, rising delta) versus swaps (no premium,
   margin-heavy).
4. *Rebalancing*: when correcting hedge drift pays for itself after transaction and collateral
   costs.
5. *Regimes and stress*: does the optimal overlay survive a 2022-style shock?

**Out of scope for the core:**

- Life-cycle optimisation across heterogeneous cohorts. The cohort protection requirement is an
  **exogenous input**.
- Inflation protection. Wtp BR is nominal by law.
- The return portfolio, beyond a premium on capital freed by swaps.

## 5. Staged plan (build in this order)

1. **Stage 1 — static base case (must work; this is the guaranteed thesis).** One period, one cohort,
   parallel rates plus one spread factor, a convex QP, and an analytic frontier. See §6.
2. **Stage 2 — richer static model.**
   - Key-rate exposures (vector hedge ratio).
   - Scenario-based CVaR, as an LP (Rockafellar–Uryasev).
   - A collateral-exhaustion chance constraint.
   - Transaction costs.
   - Capital freed by swaps earning a return-portfolio premium.
3. **Stage 3 — multi-period.** Monthly rebalancing with bands, partial adjustment toward an aim
   portfolio (Gârleanu–Pedersen 2013), and time-consistency (Basak–Chabakauri 2010). Stochastic
   programming or ADP.
4. **Stage 4 — optional.** RL or deep-hedging policy (Murray et al. 2022 featurisation), **only if
   stages 1–3 land**.

**Nesting rule.** Every extension must collapse exactly to the previous stage when its new feature
is switched off. Write that as a test.

## 6. Base-case specification (what to code first)

### 6.1 Notation

All quantities are **per unit of protected capital** $K = 1$, where $K = \sum_c \pi_c V_c$ is the
capital whose return must equal BR. Relative to $K$ the target hedge ratio is 100% by construction.
The familiar 50–80% hedge ratios are *fund-level* numbers relative to total liabilities.

| Symbol                       | Meaning                                                                                 | Unit              |
| ---------------------------- | --------------------------------------------------------------------------------------- | ----------------- |
| $\Delta$                   | period length, $1/12$ (monthly)                                                       | years             |
| $w_c$                      | cash / MMF holding (market value)                                                       | fraction of $K$ |
| $w_b$                      | bond holding (market value), e.g. DSL/Bund basket                                       | fraction of $K$ |
| $n_s$                      | receiver-swap notional (unfunded)                                                       | multiple of $K$ |
| $r^f$                      | floating rate paid on the swap (6m Euribor)                                             | p.a., decimal     |
| $c$                        | cash drag: MMF yield $= r^f - c$                                                      | p.a., decimal     |
| $y(\tau)$                  | swap / RTS rate for maturity $\tau$                                                   | p.a., decimal     |
| $s$                        | asset-swap spread = bond yield − matched-maturity swap rate ($>0$: bond yields more) | p.a., decimal     |
| $D_b, D_s, D_L$            | modified durations of bond, swap (per unit notional), protection liability              | years             |
| $\Delta y$                 | parallel shift of swap curve / RTS over the period                                      | decimal           |
| $\Delta s$                 | change in asset-swap spread over the period                                             | decimal           |
| $\sigma_y, \sigma_s, \rho$ | vols of $\Delta y$, $\Delta s$ and their correlation                                | per period        |
| $G$                        | duration gap $= w_b D_b + n_s D_s - D_L$                                              | years             |
| $h$                        | hedge ratio $= (w_b D_b + n_s D_s)/D_L = 1 + G/D_L$                                   | —                |

### 6.2 Instrument returns (first order: duration, no convexity, no roll-down)

$$
R_c = (r^f - c)\,\Delta, \qquad
R_b = \big(y(T_b) + s\big)\Delta - D_b\,(\Delta y + \Delta s), \qquad
R_s = \big(y(T_s) - r^f\big)\Delta - D_s\,\Delta y .
$$

$R_s$ is P&L per unit notional; a swap uses no capital. Overlay return:
$R_P = w_c R_c + w_b R_b + n_s R_s$. Note that cash plus a receiver swap is a synthetic bond earning
the fixed rate minus the cash drag.

### 6.3 Protection return (liability side)

General definition: the cohort's projected cash flows $CF_k$ at times $\tau_k$, valued on the DNB RTS:
$L_t = \sum_k CF_k\,(1+R_{t,\tau_k})^{-\tau_k}$, and $R_L = L_{t+\Delta}/L_t - 1$ with cash flows held
fixed. **Base case:** the zero-coupon shortcut of §3.3 with $d$ = liability duration, whose first-order
form is

$$
R_L \approx y_L\,\Delta - D_L\,\Delta y, \qquad y_L = y(T_L).
$$

### 6.4 Mismatch return and its moments

$$
m = R_P - R_L = \mu\,\Delta \;-\; G\,\Delta y \;-\; w_b D_b\,\Delta s .
$$

Take $E[\Delta y] = E[\Delta s] = 0$. **History gives the risk; today's curve gives the expected
return.** Using the budget $w_c + w_b = 1$, the annualised expected mismatch splits into two parts:

$$
\mu = \underbrace{w_b\,s - w_c\,c}_{\text{spread income} - \text{cash drag}}
\;+\; \underbrace{w_b\big(y(T_b)-r^f\big) + n_s\big(y(T_s)-r^f\big) - \big(y_L - r^f\big)}_{\kappa\,:\ \text{curve-carry mismatch (0 on a flat curve)}} .
$$

The variance uses factor exposures, not a raw instrument correlation matrix:

$$
\operatorname{Var}(m) = \beta^\top \Sigma_f\, \beta, \qquad
\beta = -\big(B^\top x - b_L\big), \quad
x = \begin{pmatrix} w_c \\ w_b \\ n_s \end{pmatrix}, \quad
B = \begin{pmatrix} 0 & 0 \\ D_b & D_b \\ D_s & 0 \end{pmatrix}, \quad
b_L = \begin{pmatrix} D_L \\ 0 \end{pmatrix}, \quad
\Sigma_f = \begin{pmatrix} \sigma_y^2 & \rho\sigma_y\sigma_s \\ \rho\sigma_y\sigma_s & \sigma_s^2 \end{pmatrix}.
$$

Rows of $B$ are instruments and columns are risk factors ($\Delta y$, $\Delta s$). This form extends
to key rates by adding columns. The protection return sits inside the covariance through $b_L$.
Report annualised values: $\mu_{\text{ann}} = 12\,\mu_{\text{month}}$ and
$\sigma_{\text{ann}} = \sqrt{12}\,\sigma_{\text{month}}$. The $\sqrt{12}$ scaling assumes i.i.d.
changes. Spreads mean-revert (pull-to-par), so long-horizon spread risk is overstated; that is a
stage-3 insight, not a bug.

### 6.5 Optimisation problem

For a target $\bar\mu$, solve

$$
\min_{x}\; \operatorname{Var}(m) \quad \text{s.t.}
$$

1. $\mu(x) \ge \bar\mu$ (return target; sweep $\bar\mu$ to trace the frontier).
2. $w_c + w_b = 1$ (budget on funded instruments; relaxed to $\le 1$ in stage 2).
3. $h_{lo} D_L \le w_b D_b + n_s D_s \le h_{hi} D_L$ (hedge ratio as a **band**, not an equality).
4. $w_c \ge n_s D_s\,\Delta y^{\text{str}} + \text{im}\cdot n_s$ (cash covers variation margin on the
   receivers under a stress rise $\Delta y^{\text{str}}$, plus initial margin). Base-case assumption:
   swaps are CCP-cleared and VM is paid in cash.
5. $w_b D_b \le SD_{\max}$ (**spread limit**, expressed as spread duration; confirm Cardano's form).
6. $w_c \ge 0,\; w_b \ge 0,\; n_s \ge 0$.

This is a convex QP. Solve with `cvxpy`. The equivalent penalty form is
$\max_x \mu - \tfrac{\lambda}{2}\operatorname{Var}(m)$ with a sweep over $\lambda$.

### 6.6 Closed-form results (implement as tests)

Assume a flat curve ($r^f = y$), constraint 2 binding, and the collateral constraint off unless
stated.

- **Frictionless collapse.** If $c = s = \sigma_s = 0$, then $\mu \equiv 0$ and $\sigma = |G|\sigma_y$.
  The optimum is $G = 0$, i.e. perfect replication with $m \equiv 0$ to first order.
- **Exact hedge ($G=0$).** $\mu = w_b(s + c) - c$ and $\sigma = w_b D_b \sigma_s$. The frontier is a
  **straight line**, $\mu = -c + \dfrac{s + c}{D_b\,\sigma_s}\,\sigma$. The single degree of freedom
  is the bond share $w_b$.
- **Endpoints reproduce Ernsting et al.** At $w_b = 0$, $\mu = -c$ (−25 bp/yr, −5% over 20y). At
  $w_b = 1$, $\mu = s$ (+40 bp/yr, +8% over 20y).
- **Minimum-variance duration gap** for given $w_b$: $G^* = -\,w_b D_b\,\rho\,\sigma_s/\sigma_y$. Then
  $\sigma_{\min} = w_b D_b \sigma_s \sqrt{1-\rho^2}$ and $h^* = 1 + G^*/D_L$. A non-zero rate–spread
  correlation implies a deliberate over- or under-hedge.
- **Collateral cap** (exact hedge, im = 0):
  $w_b \le \dfrac{1 - D_L\,\Delta y^{\text{str}}}{1 - D_b\,\Delta y^{\text{str}}}$. With
  $D_L = 20$, $D_b = 15$ and $\Delta y^{\text{str}} = 1\%$, this gives $w_b \le 0.941$.
- **Liability module.** Reproduce Potter van Loon & Alserda Table 1 (10.09 → 10.35; 60% × 2.17% =
  1.30%). Also reproduce the Table 2 benefit adjustments via $(1+\text{BR}_{\text{approx}})/(1+\text{BR}_{\text{tariff}})-1$:
  2022 gives −1.57% and 2023 gives +0.62%.
- **Swap sizing.** $n_s = (h D_L - w_b D_b)/D_s$.

### 6.7 Placeholder parameters (illustrative only, never report as estimates)

Use these to run the pipeline before data arrive. Every parameter object carries a
`source ∈ {"placeholder", "calibrated"}` field.

| Parameter                             | Value               | Origin                                   |
| ------------------------------------- | ------------------- | ---------------------------------------- |
| $D_L$                               | 20                  | handoff worked example                   |
| $D_b$                               | 15                  | Ernsting et al. example                  |
| $D_s$                               | 20 (≈30y receiver) | stylised                                 |
| $s$                                 | 40 bp               | Ernsting et al. example                  |
| $c$                                 | 25 bp (20 bp alt.)  | Ernsting et al.; Roel                    |
| $\sigma_y, \sigma_s, \rho$ (annual) | 0.8%, 0.3%, 0       | arbitrary test values                    |
| $\Delta y^{\text{str}}$             | +100 bp             | replace with Cardano's collateral stress |
| im                                    | 0                   | replace with Cardano's IM model          |
| $[h_{lo}, h_{hi}]$                  | [0.95, 1.05]        | placeholder                              |
| $SD_{\max}$                         | 5                   | placeholder                              |

## 7. Data (monthly, end-of-month)

| Series                                       | Used for                                    | Source                                         | Notes                                                                                 |
| -------------------------------------------- | ------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------- |
| DNB RTS (full curve)                         | $R_L$, liability durations                | DNB website                                    | Methodology changes over time (LLP, UFR / extrapolation). Store the version per date. |
| EUR swap curve vs 6m Euribor, 1–50y         | $y(\tau)$, $\Delta y$, swap revaluation | Bloomberg                                      | Candidate tickers `EUSA<n> Curncy` (verify).                                        |
| €STR OIS curve                              | discounting, robustness                     | Bloomberg                                      | €STR exists only from Oct 2019.                                                      |
| 6m Euribor, €STR fixings                    | $r^f$, cash return                        | Bloomberg                                      | e.g. `EUR006M Index`, `ESTRON Index` (verify).                                    |
| DSL / Bund yields or ASW spreads by maturity | $s$, $\Delta s$, bond revaluation       | Bloomberg                                      | e.g. `GTNLG<n>Y Govt`, `GTDEM<n>Y Govt` (verify).                                 |
| MMF yield vs €STR / Euribor                 | cash drag $c$                             | Bloomberg / Cardano                            |                                                                                       |
| Cohort cash flows                            | $D_L$, later key-rate profile             | Cardano, or stylised with the AG Prognosetafel | Confidential if from Cardano.                                                         |
| Collateral stress move, IM                   | constraint 4                                | Cardano collateral management                  |                                                                                       |
| Swaption implied vols                        | stage 2+ only                               | Bloomberg                                      |                                                                                       |

**Estimation.**

- $\sigma_y$, $\sigma_s$, $\rho$ come from monthly changes: full sample, rolling 5y, and EWMA as
  robustness.
- Expected returns come from today's curve and spreads.
- **Monte Carlo** with a calibrated rate model (Hull-White / AFNS) is needed only once swaptions,
  CVaR, exhaustion probabilities or multi-period rebalancing enter. Scenarios need real-world ($P$)
  dynamics; pricing options on those paths needs risk-neutral ($Q$) calibration.

## 8. Validation and attribution (build in from day one)

- **Historical backtest by full revaluation.** Price the actual bonds and swaps off the curves each
  month, not with duration approximations, over a sample that **includes 2022**. Compare realised
  mismatch with the model's $\mu$ and $\sigma$.
- **Ex-post mismatch attribution**, aligned with the deviation sources DNB and Cardano name:

  $$
  m_t = \underbrace{(w_b s - w_c c)\Delta}_{\text{spread income, cash drag}}
  + \underbrace{\kappa\,\Delta}_{\text{curve carry}} \;
  \underbrace{-\,G\,\Delta y_t}_{\text{duration gap}} \;
  \underbrace{-\,w_b D_b\,\Delta s_t}_{\text{spread}}
  + \underbrace{\varepsilon^{\text{curve}}_t}_{\text{non-parallel}}
  + \underbrace{\varepsilon^{\text{conv}}_t}_{\text{convexity, residual}} .
  $$

  Here $\kappa$ is the curve-carry mismatch term of §6.4. The components must sum to the total;
  test that the residual is small.
- **Out-of-model evaluation, not only out-of-sample.** Frontiers fitted on calm periods get tested on
  2022; later, policies trained under one rate model get tested under another.

## 9. Code conventions

**Repo layout** (proposed; `Data/`, `Model/` and `Docs/` already exist):

```
Fulcrum/
├── Data/
│   ├── raw/            # untouched Bloomberg / DNB exports — NEVER committed
│   ├── processed/      # cleaned monthly panels (parquet) — not committed
│   └── README.md       # per file: source, ticker/field, pull date
├── Docs/CLAUDE.md
├── Model/              # importable package: logic lives here, not in notebooks
│   ├── params.py       # dataclasses: MarketState, Instruments, Constraints (+ source field)
│   ├── instruments.py  # cash, bond, receiver swap: carry, durations, rows of B
│   ├── liability.py    # BR: zero-coupon shortcut, tariff-based, cash-flow PV on RTS
│   ├── factors.py      # Δy, Δs panels; Σ_f estimation (sample, rolling, EWMA)
│   ├── optimise.py     # μ(x), Var(x), QP frontier (cvxpy)
│   ├── backtest.py     # monthly full revaluation, realised mismatch
│   └── attribution.py  # carry/drag, duration gap, curve, spread, residual
├── notebooks/          # exploration and figures only
├── tests/              # pytest: every item in §6.6 plus nesting tests
├── requirements.txt
└── .gitignore
```

**Environment.** `.venv`, Python 3.13. It currently has numpy, pandas and ipykernel. The base case
also needs `scipy cvxpy matplotlib pytest openpyxl pyarrow`. Pin versions in `requirements.txt`.

**Units and signs.**

- Store all rates, spreads and returns as **decimals p.a.** internally (40 bp = `0.0040`). Convert to
  bp only in reporting and plots.
- Durations are in years. Shocks are decimals (+100 bp = `0.01`).
- Rate exposure is $-\frac{1}{V}\frac{\partial V}{\partial y}$, which is **positive** for long bonds,
  receiver swaps and the liability.
- $m > 0$ means the overlay beat the protection return.
- $s$ = bond yield − swap rate (note that the US "swap spread" has the opposite sign).

**Style.**

- Variable names mirror the symbols in §6 (`w_b`, `n_s`, `D_L`, `sigma_s`, `rho`).
- Every function docstring states the formula it implements and its units.
- Pure functions for the maths; I/O kept separate.
- Seeds fixed for any simulation.
- Code and comments in English. Dutch terms only as defined in §12.

**Data hygiene.**

- Bloomberg data is licensed and must not be redistributed.
- Cardano client data is confidential.
- Neither goes into git. Add `Data/raw/` and `Data/processed/` to `.gitignore`, and check the GitHub
  repo's visibility.

## 10. Open questions for Cardano (they change the model, so ask early)

1. Does Cardano measure the gap between theoretical and realised BR? How large is it in bp? That
   number is the motivation in one line.
2. Is the required rate-exposure profile handed down (exogenous), or part of the advice?
3. Which BR method do the client funds use (indirect is most common), and what are the exact
   tariff / annuity-factor conventions?
4. Which DNB RTS variant is used for BR? How does it behave beyond the last liquid point (an
   unhedgeable mismatch component)? Is any Euribor → €STR transition planned?
5. How is the **spread limit** expressed: spread duration, % of hedge, or a TE budget?
6. Collateral: which stress scenario sizes the liquidity buffer? Is VM cash-only (CCP) or are bonds
   eligible? What IM model and repo haircuts apply?
7. Hedge-ratio band and rebalancing trigger policy.
8. How is cohort-level protection aggregated into the fund-level hedge?
9. Is there a realistic cohort cash-flow / key-rate profile for a representative client?
10. Is the linear vs convex (swaption) split modelled, or client preference?

## 11. Literature (full annotated list in the claude.ai project: `literature-shortlist-LDI-overlay-wtp.md`)

**Closest and practitioner:**

- Ernsting, Teunissen & Vereijken (2025), "Is er nog ruimte voor obligaties binnen de
  beschermingsportefeuille?", *VBA Journaal* 160, 39–43.
- Potter van Loon & Alserda (2025), "Beschermingsrendement: Theoretisch of praktisch?",
  *VBA Journaal* 160, 30–36.

**Positioning:**

- Sharpe & Tint (1990), "Liabilities—A New Approach", *JPM* 16.
- Hoevenaars, Molenaar, Schotman & Steenkamp (2008), *JEDC* 32.
- Ang, Chen & Sundaresan, "LDI with downside risk".
- Redington (1952).

**Wtp:**

- Werker (2022), Netspar Board Brief.
- DNB Open Boek Toezicht on managing interest rate protection in the SPR.
- van Gastel, Kortleve, Nijman & Schotman (2024).
- Bovenberg & Mehlkopf (2014).

**Frictions:**

- Jansen, Klingler, Ranaldo & Duijm (2026), "Pension Liquidity Risk", *RFS*.
- Brunnermeier & Pedersen (2009).
- Gârleanu & Pedersen (2011).
- Klingler & Sundaresan (2019).
- Pinter, Siriwardane & Walker (2025).
- BoE (2023) on the 2022 gilt crisis.

**Method:**

- Ho (1992), key rate durations.
- Rockafellar & Uryasev (2000), CVaR.
- Gârleanu & Pedersen (2013).
- Basak & Chabakauri (2010).
- Murray et al. (2022) and Buehler et al. (2019), stage 4 only.

**Background only:** Ahmadi & Godin (2025), swaption hedging (see §13).

Local PDFs: `Cardano/Thesis/Papers/Overlay portfolio management optimization`.

## 12. Glossary (NL → EN, as used in code and text)

| Dutch                                                   | English / meaning                                     |
| ------------------------------------------------------- | ----------------------------------------------------- |
| Wet toekomst pensioenen (Wtp)                           | Future Pensions Act                                   |
| Solidaire / flexibele premieregeling (SPR / FPR)        | solidarity / flexible contribution scheme             |
| Beschermingsrendement (BR)                              | protection return                                     |
| Overrendement (OR)                                      | excess return                                         |
| Mismatchrendement                                       | mismatch return = realised − intended BR             |
| Projectierendement                                      | projection return                                     |
| Rentetermijnstructuur (RTS)                             | DNB term structure of interest rates                  |
| Theoretische (indirecte) / praktische (directe) methode | theoretical (indirect) / practical (direct) BR method |
| Annuïteitsfactor / tarief                              | annuity factor (capital per €1 of benefit)           |
| Beschermingsportefeuille / rendementsportefeuille       | protection (matching) / return portfolio              |
| Renteafdekking, afdekkingspercentage                    | interest rate hedge, hedge ratio                      |
| Toedelingsregels                                        | allocation rules                                      |
| Leenrestrictie                                          | borrowing restriction                                 |
| Dekkingsgraad                                           | funding ratio (FTK)                                   |
| Zekerheidsequivalent                                    | certainty equivalent                                  |

## 13. Lessons already learned (do not repeat)

- **A pension fund's receiver swaption is a hedging instrument, not a liability to hedge.**
  Delta-hedging it removes the protection it was bought for. The dealer framing of Ahmadi & Godin
  (2025) does not transfer to buy-side LDI.
- Payer vs receiver is a sign flip (swaption put–call parity) and **not** a contribution.
- Do not start from a method (RL) and look for a problem.
- Mean–variance objectives are time-inconsistent over multiple periods. Use CVaR or exponential
  utility when going multi-period.
- Call myopic hedging "myopic", not "static".

## 14. How Claude should work on this project

- **Problem first.** Tie every modelling choice to the frictions in §3.4–3.5.
- **Build up from the general formula.** State the general definition, then derive the specific
  case. Define **every symbol** (meaning and unit) the first time it appears. Keep explanations brief
  but clear.
- **Stage 1 before anything else.** No extension until the base case passes all §6.6 tests. Each
  extension ships with its nesting test.
- **Closed forms first.** Where one exists, test numerics against it.
- **Never invent market data or estimates.** If a series is missing, say so and use a labelled
  placeholder.
- Mathematics in LaTeX. Figures reproducible from code in `Model/`.
- Do not commit data. Do not push without asking.

## 15. Status (29 Sep 2026)

- Repo initialised; no model code yet.
- Base-case formulation agreed in discussion (Sept 2026) and recorded in §6.
- Thesis proposal in progress; working title (provisional): *Risk–return optimisation of LDI overlay
  strategies under collateral and liquidity constraints*.
- **Next step:** implement `instruments.py`, `liability.py` and `optimise.py` with placeholder
  parameters and the §6.6 tests. Then pull the §7 data and calibrate.

---

## 16. Weekly log (auto-updated every Friday)

Appended automatically from Frank's Claude app chats; newest entry last. Where an entry conflicts with anything above (including §15 Status), the entry takes precedence.

<!-- weekly-log:start -->

### Week ending 2026-10-02

_Source: Claude memory only (chat-history search tools were not available in this run); dates of some items are uncertain._

- **Decisions**
  - Changes §5 (Stage 3) and thesis structure: thesis agreed as **two chapters** — (1) the one-period mean–tracking-error base case (Markowitz, §6); (2) a dynamic extension as a **Merton-type multi-period stochastic optimisation**. Prompted by Roel's suggestion to add the mismatch as a second, *rewarded* Brownian motion next to equity risk, solved numerically (cf. his paper "Optimal design of pension fund schemes"). Frank has not used Merton before.
  - Adds to §4 risk axis / §6.5 (under consideration, not decided): replace the variance of $m$ by a **downside risk measure**, since falling short of BR harms the fund while exceeding it benefits the OR.
- **Progress**
  - Writing: Overleaf base-case draft (date uncertain, possibly before this window) — hypothetical cohort of 100 participants aged 40, contributing from 25 to 68, benefits until 100; objective $\mathbb{E}[R_{\text{mismatch}}(x)] - \lambda\,\operatorname{Var}[R_{\text{mismatch}}(x)]$ with $R_{\text{mismatch}} = R_{\text{overlay}} - R^L$, under the §6.5 constraints.
  - Overleaf notation (differs from §6.1; reconcile before coding): $V^L_t$ liability value, $V^O_t$ overlay value, $CF_{t\to t+1}$ cash flows, $A_t$ protected capital ($= K$ in §6.1). Liability = one survival-weighted cash-flow vector of benefits on accrued entitlements only (zero before 68); contributions change $A_t$ and the cash flows *between* periods, not the within-period return. With a fully funded overlay $V^O_t = A_t$ at the start of each period.
  - Supervisors: adds to §2 — **Johan van Leeuwaarden** is the university supervisor (stochastic optimisation / OR).
  - Code: no model code reported yet beyond §15.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Write an initial mathematical model (both chapters) on paper and discuss with Roel and Johan.
  - Then implement `instruments.py`, `liability.py`, `optimise.py` with the §6.6 tests (unchanged from §15).

### Week ending 2026-10-09

_Source: Claude memory only (chat-history search tools were not available in this run); only one thesis memory file changed in this window, so other work this week may be missing._

- **Decisions**
  - Adds to §4 / §6.5 and the chapter-2 (Merton) extension — leaning towards, not decided: treat the protection return (BR) as the **risk-free rate / numéraire** of the model, motivated by Sharpe & Tint (1990).
- **Progress**
  - Literature (adds to §11): read **Sharpe & Tint (1990), "Liabilities — A New Approach", JPM 16(2)**. Key points from Frank's notes: asset–liability comovement is a utility benefit (i.e. a hedge); the *liability hedging credit* (LHC) measures how much an asset provides utility to an investor with given liabilities; surplus optimisation accepts lower expected return and/or more asset risk to better hedge liability increases; drop terms in the objective that are constant w.r.t. the decision. Verdict: very elegant; the risk / return / hedging-credit decomposition is a candidate framing for the mismatch objective.
  - Thesis quotes saved in Frank's reading notes (Sharpe & Tint on surplus optimisation and on the LHC as the one extra component).
  - Code / writing / meetings: nothing new found in memory this week.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Open questions from the reading: can the risk / return / LHC formulation be carried into the Merton model? Why does Sharpe–Tint use mean–variance utility and Merton CRRA, and which utility functions are candidates (links to the downside-risk question from last week)?
  - Continue the literature review (Merton 1969 is listed in the reading notes but has no notes yet).
  - Initial mathematical model for both chapters to discuss with Roel and Johan; then `instruments.py`, `liability.py`, `optimise.py` with the §6.6 tests (unchanged).

### Week ending 2026-10-16

_Source: Claude memory only (chat-history search tools were not available in this run); the two thesis memory files updated this week carry no per-item dates, so attribution to this week is likely but not certain._

- **Decisions**
  - Changes §5 / §15 (sequencing): Frank submitted an initial LaTeX report (Merton model extended with mismatch risk) to Roel and Johan; **both agreed to build an initial "Merton" model first**.
  - Supersedes §15 "Next step" — plan: (1) code the base case with $\theta_E = 0$, $\beta = \omega = 1$ (symbols as defined in Frank's LaTeX report, not yet in §6; reconcile) under Ernsting et al.'s **policy 1 (no spread risk)** and **policy 2 (zero carry)** (§3.4), over ~two weeks, to show the supervisors; (2) derive the HJB equation and the optimal bond-share policy $x_B$; (3) the full model.
- **Progress**
  - Writing: initial LaTeX report on the Merton-with-mismatch model sent to both supervisors (see above).
  - Literature (adds to §11): read **Merton (1969)**, "Lifetime Portfolio Selection under Uncertainty: The Continuous-Time Case", *REStat* 51(3). Frank's notes: Merton is the continuous-time version of the mean–variance tangency logic; CRRA or CARA utility is needed to solve the Bellman system analytically; infinite-horizon conditions are easier, so examine the infinite-horizon problem first; admissible processes must be Markovian with first two moments $O(\Delta t)$ and higher moments $o(\Delta t)$.
  - Working rule (adds to §14): LLM use is allowed but output must not be adopted blindly; Frank must be able to derive and defend every modelling choice to his supervisors (duration was not part of his curriculum, so explain it from first principles).
  - Code: no model code reported yet; base-case coding (VS Code + Claude Code) is the next step.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Implement the base case ($\theta_E = 0$, $\beta = \omega = 1$; policies 1 and 2) for the supervisors in ~two weeks; then HJB / optimal $x_B$.
  - Open questions from the reading: when do KKT conditions apply (and are they only analytical)? What do "Markovian" and "class of probability distributions" mean in Merton (1969)? Why mean–variance (Sharpe–Tint) vs CRRA (Merton), and which utilities are candidates?

### Week ending 2026-10-24

_Source: Claude memory only (chat-history search tools were not available in this run); no thesis memory file was updated after 2026-10-16, so work done this week may be missing._

- Modeled the base case in Model/Lifecycle_mismatchrisk_scrap.ipynb where the lifecycle of a fully protected stylistic cohort is evaluated who carries all mismatch return and does not have exposure to risky asset. Hence, pension entitlement depends only on the mismatch return. This is actually the base base case, since it evaluates two policies of spread risk. Next step is obtaining analytical solution.

### Week ending 2026-10-27

_Sources: memory inbox (3 items), thesis memory files changed in the window (proposal notes, literature reading notes); weekly_notes.md not present; chat-history tools unavailable in this run._

- **Decisions**
  - Supersedes §5 Stage 1 and §6 (one-period mean–tracking-error QP / Markowitz frontier): this chapter is **dropped and will not be implemented**. The thesis goes directly to the dynamic Merton lifecycle optimisation with mismatch as a second, rewarded risk source (previously Stage 3 / chapter 2). §6 remains useful only as background on instruments, BR and data.
  - Adds to §6.1 (date uncertain, recorded in memory this week): pension entitlement is measured in annuity-factor units, $P_t = F_t / a_t$; Frank sees the protection return / annuity factor as the **numéraire** of the model.
- **Progress**
  - Literature (adds to §11): finished **Mehlkopf & Van Bilsen (2020)**, "Renterisico, lifecycle en pensioencontract", Netspar Brief 19, plus appendix (Occasional Paper 1): Vasicek short rate with an SDF-derived bond SDE. Notes: the term premium creates extra hedging demand; human capital with known, age-independent premiums acts as a bond; higher AOW, low risk aversion and (under flexible premium) young cohorts need less rate hedging; the paper assumes equity and rates uncorrelated, which Frank flags as unrealistic (model the correlation).
  - Literature: started **Heijmans (2025)**, EUR MSc QF thesis (numerical Merton lifecycle under Wtp with inflation), as a template for an eventual numerical approach.
  - Code: no new code progress logged since the notebook entry of last week.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Obtain the analytical (HJB) solution for the base case and the optimal $x_B$ policy (carried over).
  - Open question from the reading: what is "halfwaardetijd" (half-life) in Mehlkopf & Van Bilsen?  Answer: In an Ornstein Uhlenbeck-process, the half-life is the time it takes for an expected deviation from the long-run level to halve.

### Week ending 2026-10-30

_Sources: memory inbox (3 items in window), literature reading notes (updated 2026-10-28); weekly_notes.md not present; chat-history tools unavailable in this run._

- **Decisions**
  - Adds to §11 and §14 (thesis writing): notation and terminology follow **Schumacher (2020)**, stated at the start of the literature review. Cite `Schumacher2020` for notation and standard results; cite the VRM course notes (Hambel & Schweizer, key `VRM`) only for slide-specific material.
- **Progress**
  - Writing: `Refs.bib` entries added for Brennan & Xia (2002, *JF*), Mehlkopf & Van Bilsen (2020, Netspar Brief 19) plus its background document, and the VRM course notes (key `VRM`).
  - Literature (adds to §11): continued **Heijmans (2025)**, §3.2 (numerical optimisation). It cites Cocco et al. (2005), Carroll (2006) and Koijen et al. (2010) for backward induction, a state-space grid with interpolation, and Gauss–Hermite quadrature. Frank's angle vs Heijmans: he models only the pension entitlement and adds mismatch risk, where Heijmans adds inflation risk.
  - Code / meetings: nothing new logged this week.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Before the numerical derivation, check Cocco et al. (2005), Carroll (2006) and Koijen et al. (2010).
  - Open questions on Heijmans §3.2: intuition of backward induction / grid + interpolation / Gauss–Hermite quadrature; whether the Brownian motions are standard after the Cholesky step; proof of eq. 3.19 (App. A.1), i.e. where the $\sqrt{2}$ goes and how the weights are set.
  - Carried over: analytical (HJB) solution for the base case and the optimal $x_B$ policy.

### Week ending 2026-11-06

_Sources: memory inbox (24 items in window), literature reading notes (updated 2026-11-03); weekly_notes.md not present; chat-history tools unavailable in this run._

- **Decisions**
  - Thesis structure (supersedes the chapter-5 numbering used in earlier entries): the model is now **chapter 2**. §2.2 is the full model build-out (general $\beta$, $\theta_E$, $\omega_t$). Base and general case definitions and their solution methods go in separate subsections after it.
  - Objective (adds to the HJB step in §5): a utility integral over the payout phase $[68, 88]$ of the benefit $B_t = P_t$, with time-preference weights. $\mathbb{E}$ in the problem statement is conditional on the known initial state (no $t=0$ subscript); $\mathbb{E}_t$ is kept for the value function. With $x_B = 0$ after retirement, the integral reduces exactly to terminal utility at 68, so the closed form still applies.
  - Deterministic death at age 88 (survival probabilities 1, no mortality credits).
  - **Special case** = no spread risk after 68 and constant entitlement $P_T$ from 68 to 88, solved in closed form ($\omega_t = \mathbb{1}\{t<T\}$). **General case** = spread risk and variable benefit after 68, solved numerically.
  - Term structure (adds to §6.3): stated directly as **Ho–Lee** (parallel level factor), not Vasicek. $Q$ for bond pricing, Girsanov to $P$; $dR^L = -D_a \sigma_\ell(\lambda_\ell\,dt + dW^\ell)$. The Sharpe-ratio, no-arbitrage and sign-of-$\lambda$ remarks are dropped. The variance of the integrated Brownian increments, $\sigma_r^2(u-t)^3/3$, is derived in a footnote and used in $A(t,u)$.
- **Progress**
  - Code: the base base case notebook covers policies 1 and 2, with the certainty equivalent and a CE-equivalent mismatch; allocation timing is now non-anticipative. The CE cell uses the benefit-stream objective (horizon to age 88, payout ages 68–87, CE normalised by the sum of the weights). The IndexError came from the simulation horizon still ending at 68.
  - Writing: §2.2.1 (term structure, Ho–Lee bond and annuity-factor dynamics, protection return) is considered complete in thesis v9. It contains the full Itô derivation on $Z_t(u) = f(t, r_t)$, and the annuity return is a value-weighted average of bond returns plus a payout term.
  - Literature (adds to §11): finished **Heijmans (2025)**. It adopts the DC framing and follows the tactic Merton → add risk → Wtp interpretation → numerical DP → validate against the analytical solution. Started **Bonenkamp et al. (2026)**, "Macro-economische aspecten van de Wtp" (Netspar Industry Paper 2026-21, ch. 11), and added it to `Refs.bib`.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Fix §2.2.2–2.2.10: time-dependent $\beta_t$, $\theta_{E,t}$, $\omega_t$; the benefit rule and payout cancellation; explicit Itô covariation terms; $\rho_{Er}$, $\rho_{sr}$, $\rho_{Es}$; $\mu_B$ and $\sigma_B$; the integral objective with the benefit CE; the admissible set; a model summary including the spread SDE. Frank writes the state-space and durations subsections himself (PV-weighted time to payment, continuous compounding).
  - Base-case calibration from Bonenkamp et al. (2026): a protection-return schedule of 20% up to age 40, rising linearly to 100% at 68. The excess-return schedule goes from 125% up to 40 to 40% at 68 (legal cap 150%).
  - Ask Heijmans how he implemented "projected return = DNB RTS". Later: add contribution dynamics and vary the correlations (e.g. equity–mismatch).

### Week ending 2026-11-13

_Sources: memory inbox (8 items in window), literature reading notes (updated 2026-11-10); weekly_notes.md not present; chat-history tools unavailable. Run late on 2026-11-17 because the scheduled Friday run did not happen (laptop closed); covers 2026-11-07 to 2026-11-13._

- **Decisions**
  - Objective (corrects the 2026-11-06 entry): the integrand is the benefit stream $P_t$, not $P_T$. Report eqs. (20)–(21) still show $P_T$ and need correcting.
  - Control set: the objective is maximised over $\{x_{B,t}\}_{t\in[0,D)}$ within an admissible set $\mathcal{A}$, so the overlay is also controlled during the payout phase.
  - Numbering: in thesis v11 the state-space section is §3.2.8, so the model chapter is now numbered 3 (was 2 in v9).
- **Progress**
  - Slides: slide 6 (model) of the Thesis_update deck updated to thesis v10. It shows the integral objective from $T$ to $D$ with time preference $\rho$, the $dR^L$ SDE, time-varying $\beta_t$, $\theta_{E,t}$, $\omega_t$ in the entitlement SDE, an extended symbol legend and "$D_a$: TBD" under modelling choices. It was later updated for the new control set.
  - Writing: motivation passage on overlay design, giving three reasons why a negative mismatch is problematic.
  - Model / state space (§3.2.8): the switch-trade derivation of $\mu_B$ and $\sigma_B$ is unchanged under Ho–Lee. The full model has $n = 2$ state variables $(P_t, s_t)$ and $k = 3$ sources of risk $(W^r, W^E, W^s)$, reducing to $k = 1$ in the base case. This requires $D_a$ on a reference curve.
  - Literature (adds to §11): finished **Bonenkamp et al. (2026)**. Intro material: the three-pillar framing, the World Bank and Mercer criteria, and the welfare effects of Wtp. Chart idea: life-cycle entitlement on the left, normalised welfare on the right. Open: whether to model partner pension and the solidarity reserve (leaning towards leaving the reserve out), and whether DNB's P-scenario set is useful.
  - Paper reading is paused; the focus is on model development in Overleaf.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Write §3.2.8 (state space) from the switch-trade derivation, in the course's state-space form.
  - Fix eqs. (20)–(21) ($P_T \to P_t$) and decide $D_a$ (reference curve).
  - Carried over: the remaining model subsections and asking Heijmans how he implemented "projected return = DNB RTS".

### Week ending 2026-11-21

_Sources: memory inbox (21 items in window), literature-review notes (updated 2026-11-19); weekly_notes.md not present; chat-history tools unavailable in this run. Covers 2026-11-14 to 2026-11-21 (scheduled Friday run executed on Saturday)._

- **Decisions**
  - Literature review (adds to §11 and §14): written as a reference work (naslagwerk). The Wtp section focuses on the SPR contract and the indirect method of the protection return; the QF theory follows Hambel & Schweizer (Ho–Lee from Ho & Lee 1986 and Hull 2022); the Merton section follows Heijmans (2025).
  - QF theory subsection: 16 definitions, placed before financial instruments, in four subsubsections (Modelling uncertainty, Describing the financial market, Pricing, Preferences). It includes the self-financing portfolio, which allows explicit benefit outflows and underpins the $F_t$ and $P_t$ return SDEs.
  - Financial instruments get general definitions only (MMF and constant-maturity bond with general SDEs; receiver swap high-level). Whether the overlay-hedging section is dropped and duration moved to instruments is still open; the HJB and numerical-theory sections stay open.
- **Progress**
  - State space (adds to §6.4–6.5): complete model drafted. $\mu_P$ and $\sigma_P$ are read off from $dP_t/P_t$ and stacked with the spread SDE into $\mu_X$ ($2\times1$) and $\sigma_X$ ($2\times3$); correlations sit in a separate matrix $\Sigma$ of $(W^r, W^E, W^s)$; Itô terms are kept as one term $\iota_t\,dt$. The rate term $(1-\beta_t)D_a\sigma_r\lambda_r$ in $\mu_P$ is interpreted as unhedged rate exposure times the market price of rate risk.
  - Durations (adds to §6.2): section drafted. It gives the first-order Taylor definition, a general fixed-cash-flow instrument on the RTS plus z-spread, $D_a$, $D_B = D_s$, $D_{sw}$, and a closed form for constant-maturity par instruments on a flat reference curve, $D = (1-e^{-ny})/(1-e^{-y})$. Footnote and citations (Brooks & Livingston 1992; Tuckman & Serrat 2022; Hull; Luenberger) prepared. The receiver swap is treated as a fixed-coupon bond minus an FRN, giving $dR^{sw} = (D_{sw}/D_a)\,dR^L$.
  - Writing: first full LaTeX draft of the QF theory subsection (16 labelled definitions with linking text; Milstein mentioned but not used).
  - Literature (adds to §11): read the Achmea IM series "Dynamische renteafdekking" (parts 1–3): mean reversion as a precondition, AR(1) $\phi$ test, cohort bands, collateral as the binding constraint.
- **Cardano input**
  - No answers to §10 questions found this week.
- **Next steps**
  - Notebook: use continuous-compounding durations ($D_s$, $D_B$, $D_{sw}$ constant on the reference curve; $D_a$ per age), with $\sigma_s$ in the same spread convention.
  - Check bib keys and placeholder labels in the QF draft; write the remaining literature-review sections; then trim the model chapter and refer back to the definitions.
  - Possible extensions: rate-level-dependent hedging per cohort within a band; pension contributions (inflows) in a later version.

### Week ending 2026-12-02

_Sources: memory inbox (33 items in window), thesis-proposal and literature-review notes (updated 2026-11-25, overlapping the inbox); weekly_notes.md not present; chat-history tools unavailable in this run. Covers 2026-11-22 to 2026-12-02 (run on a Wednesday)._

- **Decisions**
  - Thesis structure (supersedes the 2026-11-13 numbering note): the model is now Chapter 4. It only builds the model, defines the two cases and holds the data/case studies; the analytical base-case derivation moves to the Results chapter. The switch-return derivation stays in the state-space section and the duration derivation stays in 4.1.8. Section 3.2 (history of life-cycle modelling) is left out for now.
  - Model assumptions (adds to §6.2): the UFR assumption (iii) in 4.1.3 is dropped and replaced by a footnote to (ii) (DNB RTS beyond 50y is extrapolated from market 30y/50y rates, so it moves with parallel shifts). $D_B = D_s$ and $D_{sw}$ are constants on the reference curve (par-bond closed form); $D_{a,t}$ is a deterministic path.
  - Proposed, not yet final (adds to §6.1): $R^M = R^O - (r + R^L)$, consistent with $dR^M = dR^O - (r\,dt + dR^L)$; notation changes in Ch. 4: death time $D \to \bar T$ ($D$ reserved for duration), $m_t$ removed, CE written $P^{CE}$, new assumption that durations are deterministic on a reference curve.
  - Introduction: at most 1.25 pages, high level, few references, no Wtp/FTK terminology (left to Chapters 2 and 3).
- **Progress**
  - Writing: QF theory subsection finalised; financial instruments subsection drafted (stock as GBM, MMF, duration, constant-maturity bond, receiver swap, Euribor); 3.1 (setting under Wtp: FTK vs Wtp table, LDI, $R^L$, $R^O$, $R^M$); 3.2 drafted (later parked); literature overview table updated; introduction drafted and polished; 2.1 opening polished; 2.5 (research question) rewritten in the structure of the BAOR thesis; a spread-risk footnote added to 2.4. The thesis spread $s_t$ = bond yield − swap rate has the opposite sign of the market "swap spread" convention.
  - Per-section review of Ch. 4 against Chs. 1–3: duplicated definitions are replaced by references, and $\mu_B$, $\sigma_B$ and the switch trade move into the spread-dynamics section.
  - Thesis v19 (Chs. 1–4) got a final consistency, grammar and reference check. Citations sourced (CRRA choice; Mehlkopf & Van Bilsen 2020 checked for the intro claims and the term premium); refs.bib cross-checked (missing §3.2 entries; Hull key case mismatch found).
  - Meetings/contact: update email to Johan (first since early October) with thesis v14 and the updated Thesis_update deck.
- **Cardano input**
  - No answers to §10 questions found this window.
- **Next steps**
  - Apply the v19 fixes (compile error, typo, $m_t$ / $\omega_t$ in 4.1.2, the convexity sentence in 4.1.8, the RQ wording, intro figure and outline), then send v19 to Johan and Roel.
  - Add the missing bib entries, labels and cross-references; decide $\theta_E$ in the overlay budget constraint, the $\beta_t D_a$ duration target and $\omega$ in the base case.
  - Build the intro chart from Bloomberg/DNB data (stylised cohort under 0/50/100% protection, or rate-shock loss by protection level and age).

### Week ending 2026-12-11

_Sources: memory inbox (23 items in window, plus 6 items dated 2026-12-02 that were logged after the previous run), thesis-proposal and literature-review notes (updated 2026-12-09, overlapping the inbox); weekly_notes.md not present; chat-history tools unavailable in this run. Covers 2026-12-03 to 2026-12-11._

- **Decisions**
  - Fund budget (adds to §6.5; logged 2026-12-02 after the previous run and resolves its open $\theta_E$ point): the fund holds a fraction $\bar\theta$ in the risky portfolio (value set in the data section), the rest in the overlay, so $\bar\theta + x_C + x_B = 1$; the cohort's excess-return allocation is $\omega_t$ and its equity exposure $\theta_{E,t} = \omega_t\bar\theta$. This gives cash drag $-\delta(1-\bar\theta)$ in the mismatch, $x_B \le 1-\bar\theta$ in the admissible set and policy 2 $= \delta(1-\bar\theta)/(s+\delta)$; $\mu_B$, $\sigma_B$ unchanged; base case ($\bar\theta = 0$) unaffected. The $\beta_t D_a$ duration-target point is parked.
  - Numerical method (adds to §5): $P_t$ scales out by CRRA homotheticity, $V = \frac{P^{1-\gamma}}{1-\gamma}G_t(s)$, so $s_t$ is the only (exogenous) state and LSMC is unnecessary. Method: backward induction on a 1-D $s$-grid with Gauss–Hermite quadrature (exact OU transition, same shock in $s'$ and the mismatch return), grid search over $x_B$ within the admissible set, CE-scaled linear interpolation of $G$.
  - No pension contributions for now (they would need a 2-D $(P, s)$ grid). Theory backbone for HJB and numerics: Tilburg QFAS ALM course (Schweizer, based on Munk), cited as `schweizerALM`; the student summary is not cited.
  - Notation in 3.5/3.6: $V_t$ wealth, $J$ value function, $\rho$ time preference, $\Psi_j$ continuation value; HJB in the form $\rho J = \sup\{\dots\}$; the hedging-demand definition moves to 3.5.
  - Frank codes the numerical procedure himself; coding help only on request, in a separate chat.
- **Progress**
  - Writing: Ch. 4 updated for $\bar\theta$ (new eq:budgetfund; the overlay return must carry $r\,dt$ on all fund capital); $dR^O$ written per instrument; duration matching in eq. (41) clarified as per risk factor (rate duration matched to $D_a$, spread duration $x_B D_s$ left as mismatch risk). Literature sections 3.5 (Bellman, HJB, Merton fraction, myopic + intertemporal hedging demand, $(n+2)$-fund separation) and 3.6 (backward induction, grid + interpolation, Gauss–Hermite, LSMC described but not used, final algorithm) drafted in LaTeX, about 4 pages each.
  - Supervisors: review version of the thesis sent on 2026-12-03, with a high-level Excalidraw storyline overview. Rationale for assumption (iii) prepared for their questions (durations on a fixed reference curve keep $r_t$ out of the state space; Ho–Lee supplies the factor loading, so duration = Macaulay).
  - Literature: finished the ALM course summary; HJB source shortlist (Kim & Omberg 1996 closed form; Korn & Kraft 2004, Honda & Kamimura 2011; Wachter 2002, Liu 2007; Pham 2009 / Björk 2020; Denault et al. 2017). Bib entries prepared for van Bilsen & Mantilla Garcia (2026) and the annuity-factor definition (Potter van Loon & Alserda 2025, p. 31); refs.bib reformatted to one house style.
- **Cardano input**
  - No answers to §10 questions found this week; supervisor feedback on the review version is pending.
- **Next steps**
  - Implement the backward induction; validate the unconstrained run against the Kim–Omberg closed form, then run an out-of-sample forward simulation.
  - Add `schweizerALM` (verify details) and optional `judd1998` to refs.bib, add `\label{sec:basecaseanalytical}`, delete the commented hedging-demand definition in 3.3.4, validate the kim1996/judd1998 keys, check which Munk edition the course uses.

---

## 17. Heijmans (2025) code review and numerical handover (17 Dec 2026)

_Source: Frank's review of the local Heijmans repository `MasterThesis`, the Heijmans (2025) thesis,
Frank's thesis draft v24, and the discussion of 15–17 Dec 2026. This is a coding and learning
handover; it does not replace the current model specification or the weekly-log decisions above._

**Purpose.** Understand and adapt the numerical ideas, not copy the repository wholesale. Frank
wants to understand and be able to explain each step before implementing his own model. He intends to
code the procedure himself; provide implementation help when requested. A `main()` function will act
as the control room that calls initialization, the backward solver, forward simulation, validation and
plotting functions. Keep the economic model, numerical routines and plotting logically separate.

### 17.1 Relationship to Fulcrum

Heijmans solves a life-cycle consumption and stock-investment problem, extending it with inflation and
pension-related restrictions. The current numerical code uses financial wealth and expected inflation
as state variables, consumption and the amount invested in stocks as decisions, and CRRA utility.
Its basic computational sequence is:

1. Set parameters, state grids, shock nodes and weights; initialize the terminal condition.
2. Work backward over time. At each state, maximize current utility plus expected continuation value.
3. Store the resulting value and decision rules.
4. Simulate fresh paths forward and apply the decision rules by interpolation.
5. Calculate summary statistics and make figures; validate against an analytical benchmark.

Fulcrum's general model instead controls the overlay bond allocation $x_{B,t}$. Its entitlement is
$P_t$, its spread state is $s_t$, and its objective is utility of the **benefit stream** over the
payout phase. Under the draft's CRRA homotheticity assumptions, the value can be written
$J(t,P,s)=P^{1-\gamma}G(t,s)/(1-\gamma)$, so only a one-dimensional spread grid is needed in the
backward recursion. The draft also writes the scale factor as $g(t,s)^\gamma$; these conventions agree
when $G=g^\gamma$. The scaling depends on the specified homogeneous dynamics and objective; revisit
it if, for example, additive contributions are introduced. The three correlated rate, equity and
spread shocks still enter the expectation even when $P$ scales out.

**Model-specific terminal condition.** In Fulcrum's general case, benefits generate utility during
retirement and there is no bequest motive. Set up the last payout and terminal condition consistently
with the chosen time convention; do not copy Heijmans' assumption that remaining wealth is consumed at
the final grid date. With no terminal utility, a terminal value of zero is natural after the last
payout. For CRRA with $\gamma>1$, converting zero terminal utility to a finite consumption equivalent
is problematic; treat the terminal boundary explicitly. Frank's retirement time $T$ and death time
$\bar T$ must remain distinct.

### 17.2 Files and execution flow in the Heijmans repository

| File                                       | Role                                                                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `initialization.py`                      | Parameters; asset and expected-inflation grids; Gauss–Hermite nodes and weights; initial and terminal arrays.                 |
| `utility.py`                             | Abstract utility interface and CRRA utility / inverse utility.                                                                 |
| `merton_numerical_improved.py`           | Numba-accelerated backward solver, forward simulation, output and plots.                                                       |
| `merton_numerical_improved_non_numba.py` | Similar solver with decorators commented out; useful for inspection but not behaviorally identical to the accelerated version. |
| `merton_analytical.py`                   | Analytical Merton benchmark, simulated paths and standalone plots.                                                             |
| `requirements.txt`                       | Lists dependencies, without pinned versions.                                                                                   |

Main call chain in `merton_numerical_improved.py`:

```text
main()
  initialize_all_parameters()       # parameters + grids + terminal condition
  loops()                           # backward through time
    inner_loop_numba()              # each wealth and expected-inflation state
      optimize()                    # search over decisions at one state
        make_better_decisions()     # evaluate nearby decision pairs
          compute_value()           # current utility + expected continuation
            interpolate_2d()        # continuation at off-grid next states
  simulate_lifecycle()              # apply stored policies to fresh paths
  save arrays, plot_grids(), calculate welfare
```

The `if __name__ == "__main__": main()` guard executes the control room when the script is run
directly, while allowing its functions to be imported without starting the entire calculation.
`@njit` compiles supported numerical functions with Numba on first use; `@njit(parallel=True)` and
`prange` can parallelize independent work. First get a correct, understandable small model; profile
it and apply acceleration to bottlenecks. Compilation has an initial cost, and parallel loops must be
checked for independence. The non-Numba file disables decorators but still imports Numba and differs
in consumption-search logic; it is not a clean speed-only switch.

### 17.3 Backward induction: what happens at one state

For current state $x$ and candidate decision $a$, the Bellman step is conceptually

$$
J_t(x)=\max_{a\in\mathcal A_t(x)}
\left\{u_t(x,a)+\beta_t\,\mathbb E\left[J_{t+1}(X_{t+1})\mid X_t=x,a_t=a\right]\right\}.
$$

The **continuation value** is the value of arriving in a possible next state and acting optimally
thereafter. At the final period it comes from the terminal condition; at earlier periods it is the
value computed and stored in the previous backward step. It is not a realized future return.

Small deterministic example: $u(c)=\sqrt c$, final utility $J_2(w)=\sqrt w$, current wealth $w=4$,
next wealth $w'=4-c$, no discounting, and candidate $c\in\{0,1,2,3,4\}$.

| $c$ now | $u(c)$ | $w'$ | Continuation $J_2(w')$ |           Total |
| --------: | -------: | -----: | -----------------------: | --------------: |
|         0 |        0 |      4 |                        2 |               2 |
|         1 |        1 |      3 |                    1.732 |           2.732 |
|         2 |    1.414 |      2 |                    1.414 | **2.828** |
|         3 |    1.732 |      1 |                        1 |           2.732 |
|         4 |        2 |      0 |                        0 |               2 |

Store both the best decision $c^*_1(4)=2$ and the value $J_1(4)\approx2.828$. Repeat for every
state-grid point, then move backward to $t=0$ and use the stored $J_1$ values. With uncertainty, the
continuation values at the different possible next states are averaged with their shock weights before
comparing decisions.

**Where in Heijmans.** `initialize_grids()` sets terminal consumption to remaining nonnegative assets
and initializes value and consumption-equivalent arrays. `loops()` iterates backward and takes the
next-period consumption-equivalent grid. `inner_loop_numba()` visits the current wealth and inflation
states and stores the optimized result. `make_better_decisions()` evaluates nine local candidate
consumption/stock combinations, and `optimize()` repeats this local search with smaller step sizes.
This is not an exhaustive global search; validate its results and do not assume convergence to the
global optimum. During the working phase in the current DC configuration, consumption is fixed at
zero and current utility is zero in the solver; `main()` later constructs consumption for welfare
calculation. Those conventions are model-specific.

### 17.4 State grids, interpolation and quadrature

**Three different sets should not be confused:**

- **State grid:** where value and policy arrays are stored (Heijmans: wealth and expected inflation;
  Fulcrum's scaled general case: spread $s$).
- **Decision candidates:** controls compared at one current state (Heijmans: consumption and stock
  amount; Fulcrum: admissible bond allocation). A finite grid search is a transparent first method;
  refine its spacing and test the result.
- **Shock nodes and weights:** inputs for approximating expectations for each candidate decision.
  The number of shock dimensions need not equal the number of stored state dimensions.

For each candidate control and quadrature node: compute the next state; interpolate the already
computed next-period value representation there; take the weighted sum across shocks; add any current
utility; compare candidate totals. Heijmans uses bilinear interpolation in wealth and expected
inflation on a **consumption-equivalent** representation, then converts it back to utility and applies
the remaining discount-weight sum. This is not interpolation of raw $J$. Its `interpolate_2d()` can
extrapolate outside its grid despite the comment about clamping indices. Forward simulation uses
SciPy's `LinearNDInterpolator`, which can return `NaN` outside the convex hull. Check boundary hits,
extrapolation policy, `NaN`s and grid convergence explicitly.

**Gauss–Hermite rule.** For $Z\sim N(0,1)$, `numpy.polynomial.hermite.hermgauss(n)` provides raw
nodes $x_i$ and weights $w_i$ for the weight function $e^{-x^2}$. Convert them as

$$
z_i=\sqrt2\,x_i,\qquad p_i=w_i/\sqrt\pi,\qquad
\mathbb E[f(Z)]\approx\sum_{i=1}^{n}p_i f(z_i).
$$

The nodes are roots of the degree-$n$ Hermite polynomial; the weights are selected so the quadrature
rule integrates polynomials through degree $2n-1$ exactly under its weight function. For two standard
normal nodes, $z_i=(-1,1)$ and $p_i=(1/2,1/2)$. These are quadrature weights, not probabilities
that the continuous normal takes exactly those values; general nonlinear value functions are only
approximated. Heijmans constructs the tensor product of 12 nodes in each of three dimensions,
normalizes by $\pi^{3/2}$, and applies a Cholesky transform to produce correlated nodes. This gives
$12^3=1,728$ combinations per candidate evaluation. `compute_value()` accumulates `value * gauss_weights[...]`. Forward Monte Carlo is separate from this quadrature-based backward expectation.

Fulcrum's exact OU spread transition and entitlement-return discretization must have the **correct
joint law**, including covariances. In particular, an exact finite-step OU innovation and the plain
Brownian increment over that same step are generally correlated but not identical: using one identical
standard normal for both is not automatically exact. Derive and test the joint construction for the
chosen transition scheme. Ensure the same shock structure is used consistently across state and
entitlement transitions; do not silently substitute independent shocks where dependence is required.

### 17.5 First validation: an equity-only entitlement Merton model

**Frank's intended initial check, following supervisor advice:** simplify pension entitlement to an
equity-only model; solve the simplified control problem numerically; compare the numerical optimal
equity exposure with the analytical Merton fraction. This is analogous to Heijmans validating the
numerical solver against an analytical Merton case. It is a benchmark case, not a change to the
ultimate overlay-control problem. The Kim–Omberg/base-case comparison in the 11 Dec weekly entry
remains a later, more specific validation step.

A possible benchmark, subject to confirming all assumptions in the implemented objective, is

$$
\frac{dP_t}{P_t}=\theta_t\mu_E\,dt+\theta_t\sigma_E\,dW_t^E,
\qquad
\theta^*=\frac{\mu_E}{\gamma\sigma_E^2}
          =\frac{\lambda_E}{\gamma\sigma_E},\quad
\lambda_E=\frac{\mu_E}{\sigma_E}.
$$

Here $\mu_E$ is the **expected excess return**, $\sigma_E$ the equity volatility and $\gamma$ CRRA
risk aversion. The formula requires the matching constant-opportunity, unconstrained benchmark and a
compatible homogeneous objective; derive it for the actual simplified formulation before asserting
it. With $\mu_E=0.03$, $\sigma_E=0.20$, $\gamma=5$, the illustrative fraction is $0.15$. These are
illustrative values, not empirical calibration.

- In the general model $\theta_{E,t}$ is prescribed by fund policy and $x_{B,t}$ is the control.
  For this test, **make equity exposure a decision variable** and remove the other risks / terms as
  required by the benchmark; simply fixing equity exposure would leave nothing to optimize.
- Match continuous vs discrete time, horizon, objective, utility, constraints and return definitions.
  If using the retirement benefit-stream objective, implement the payout timing consistently; do not
  silently replace it with terminal utility. A terminal-utility benchmark is also possible as a
  separately labelled simpler test.
- Compare policy values across times and relevant states, not only simulated path plots. Check
  refinement of time step, decision search, quadrature and any state grid. A discrete-time numerical
  optimum need not equal the continuous-time formula exactly at finite step size.
- Check the entitlement transition remains meaningful for CRRA utility. For example, an Euler step
  with normal shocks may produce nonpositive entitlement, whereas the exact solution for a constant
  control over a step is positive. Specify and test the chosen discretization rather than hide this.
- Passing the equity check validates only the components exercised by that simplified problem. Add
  targeted checks for spread dynamics, interpolation, correlation, constraints, payout utility and
  the analytical Kim–Omberg base case before relying on the full overlay solution.

### 17.6 Tracing Heijmans Figures 5.1 and 5.2

The current checkout no longer contains the combined analytical-versus-numerical plot. Git history
contains a strong lead: commit `c0dedd9`, described as settings used for paper images. Inspect without
changing the checkout:

```bash
git show c0dedd9:merton_numerical_improved.py
```

In that version, `plot_grids()` loads a saved analytical consumption array, sorts analytical and
numerical paths, overlays their 5th, 50th and 95th percentiles and saves `Consumption_Comparison.png`
—a close match to Figure 5.1. The analytical script generates the consumption array. The same historic
function plots $100\,X/(F+H-C)$, where $X$ is the stock amount, $F$ financial wealth, $H$ human
capital and $C$ consumption, corresponding to the quantity discussed for Figure 5.2. The paper
compares its numerical level with the analytical 15% Merton fraction. The commit alone does not prove
that these exact blocks produced the final embedded figures.

**Reproducibility caveats.** The current settings include inflation and a DC setup, unlike the
no-inflation analytical validation case; old scripts use absolute Windows paths. The plot line
labelled `Expectation` is in fact the 50th percentile (median). The current analytical and numerical
scripts also use different path counts / horizon settings, so do not assume their outputs can be
combined directly or correspond path by path. Align model assumptions, time grids and scenario design
before drawing a comparison. The input values and comments in an old commit are evidence of a past
configuration, not proof of a verified result.

<!-- weekly-log:end -->
