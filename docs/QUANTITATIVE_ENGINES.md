# Quantitative & Financial Engines Specification — Kairos Financial HS

## 1. Auto TCO 2.0 & Opportunity-Cost Modeling

Most automotive calculators compare nominal monthly installments while ignoring residual balloon liabilities (*maxi-rata finale*), insurance differentials (*RCA* vs. *Kasko*), and the **opportunity cost** of capital tied up in down payments or outright cash purchases.

For horizon $T$ (in months) and monthly opportunity rate $r_m = (1 + r_{\text{annual}})^{1/12} - 1$, **Kairos Auto TCO 2.0** computes the Economic Net Cost of regime $k \in \{\text{Cash}, \text{Balloon}, \text{Leasing}, \text{NLT}\}$ as:

$$\text{TCO}_k(T) = C_{k,0}(1 + r_m)^T + \sum_{t=1}^{T} \Big(P_{k,t} + O_{k,t}\Big)(1 + r_m)^{T-t} + B_{k,T} - V_{\text{res},k}(T)$$

where:
- $C_{k,0}$ is upfront capital deployed at $t=0$ (purchase price or initial down payment / *anticipo*),
- $P_{k,t}$ is the periodic financing, lease, or NLT installment,
- $O_{k,t}$ aggregates unbundled operating costs (fuel/energy per km, tire cycles, scheduled maintenance, *bollo*, and *RCA/Kasko* delta when not bundled in NLT),
- $B_{k,T}$ is the terminal buyout / *maxi-rata* (if exercised) or excess-mileage penalty,
- $V_{\text{res},k}(T)$ is the realistic depreciated market value retained by the owner at month $T$ ($0$ for pure NLT).

---

## 2. Mortgage Feasibility & Effective TAEG Solver

Given principal $L$, nominal annual rate $\text{TAN}$, periodicity $m = 12$, upfront fees $F_0$ (origination, appraisal, *imposta sostitutiva*), and recurring per-installment collection/insurance costs $f_t$:

1. **Constant Installment ($R$):**
   $$R = L \cdot \frac{i (1 + i)^N}{(1 + i)^N - 1}, \qquad i = \frac{\text{TAN}}{12}$$
2. **Effective Annual Percentage Rate ($\text{TAEG}$):** Solved numerically via Newton-Raphson / Brent root-finding for internal rate $r^*$ satisfying:
   $$L - F_0 = \sum_{t=1}^{N} \frac{R + f_t}{(1 + r^*)^{t / 12}}$$
3. **Household & Employee Sustainability Gate:** Evaluates $\text{DTI} = (R + f_t + D_{\text{existing}}) / Y_{\text{net,monthly}}$ against banking underwriting thresholds ($\le 30\%\text{–}35\%$) and post-installment subsistence floors.

---

## 3. SML / APT Portfolio Diagnostics & Safe-Harbor Design

For each portfolio position $j$ with estimated beta $\beta_j$ relative to benchmark $M$:

$$E[R_j]_{\text{SML}} = R_f + \beta_j \big(E[R_M] - R_f\big)$$

Kairos plots empirical vs. equilibrium expected return across the **Security Market Line** and multi-factor **APT** decomposition, flagging concentration risks, fee drag (TER compounding), and liquidity mismatches while enforcing strict **educational non-advisory Safe-Harbor** disclosures compliant with European MiFID II / CONSOB boundaries.
