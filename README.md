# Airline Ticket Pricing and Overbooking: A Dynamic Programming Approach

How should an airline price and overbook a single flight to maximize expected profit, and
is the extra complexity of a flexible "stop selling" rule actually worth it? This project
answers both questions with a finite-horizon dynamic program, stress-tests the answer, and
validates it with a forward simulation.

## Problem

A flight has **100 coach seats** and **20 first-class seats** and a **365-day** booking
window. Each day the airline picks a coach price ($300, $325, or $350) and a first-class
price ($425 or $500); the price sets the daily probability of selling one ticket in that
cabin. At departure, passengers show up independently (95% coach, 97% first-class), so the
airline can sell more tickets than seats. If too many coach passengers show up, the airline
pays **$50** to bump someone into an open first-class seat or **$425** to bump them off the
flight entirely. Revenue is discounted at 17% per year.

The goal is the pricing-and-overbooking policy that maximizes expected discounted profit, and
a clear recommendation on how aggressively to overbook.

## Approach

The problem is solved with **backward-induction dynamic programming** over the booking horizon.
The state is `(t, s_c, s_f)`: selling days remaining, coach tickets sold, and first-class
tickets sold. The value function is the maximum expected discounted profit achievable from a
given state, and the Bellman equation balances today's expected revenue against the discounted
value of every possible next state (both cabins sell, only one sells, or neither). The terminal
condition at departure is the expected overbooking cost, computed exactly from the binomial
show-up distributions.

The analysis works through six steps:

1. **Baseline** overbooking policy (+5 coach seats).
2. **Sweep** the overbooking limit from +5 to +20 to find the profit-maximizing cap.
3. A flexible **no-sale** policy that can pause coach sales on any day, compared against the best fixed cap.
4. A **sensitivity analysis** that perturbs each demand probability up and down.
5. A **seasonality** extension where demand grows as departure approaches.
6. A **10,000-run forward simulation** of both policies to measure real operational outcomes (how often the plane is overbooked, how many passengers get bumped, and the volatility of profit).

## Results

| Analysis | Result |
| --- | --- |
| Baseline (+5 seats) | $41,909.75 expected discounted profit |
| **Optimal hard cap** | **+9 seats (sell up to 109) -> $42,171.35** |
| No-sale policy | $42,177.14 (only **+$5.79** over the best hard cap) |
| Most sensitive input | First-class $500 demand ($1,800 profit swing across +/-10pp) |
| With seasonality | optimum stays +9, profit $41,871.01 (about $300 lower) |
| Simulation, fixed-cap +9 | mean profit $41,864.32, std $894.41 |
| Simulation, no-sale | mean profit $41,869.67, std $900.91 |

**Recommendation: overbook coach by +9 seats, open the booking window at $350 coach and $425
first-class, and use the simple fixed-cap policy.** The findings behind it:

- **Overbooking is clearly profitable**, and the profit curve is asymmetric. Moving from +5 to
  the +9 optimum adds about $262, while over-overbooking all the way to +20 only costs about
  $114. Under-overbooking is roughly twice as costly as over-overbooking, so when uncertain the
  airline should lean toward selling slightly more.
- **The flexible no-sale rule wins by a rounding error.** It earns only $5.79 more than the best
  fixed cap, because it almost never activates until coach is already near the +9 level (it is
  never chosen below 109 coach tickets sold). In the 10,000-run simulation that edge shrinks to
  about $5 and comes with *worse* operational outcomes: slightly higher overbooking cost
  ($1,097.64 vs $1,053.61), more passengers bumped off (2.48 vs 2.39 on average), and higher
  profit volatility. The added complexity is not justified.
- **The strategy is robust.** No tested demand perturbation makes overbooking unprofitable.
  First-class demand, especially at the $500 price, has the largest financial impact when
  mis-estimated, so that is where better forecasting pays off most.
- **Operationally, the plane is reliably full.** Both policies sell more than 100 coach tickets
  in 100% of simulations (by design, relying on no-shows), and passengers are actually bumped off
  in about 73% of flights, averaging roughly 2.4 per flight.

A useful internal check: the simulated mean profit lands within about $7 of the dynamic-program
value for both policies, confirming the backward induction and the forward simulation agree.

### Key figures

| | |
| --- | --- |
| Profit vs. overbooking limit | `output/fig_task2_profit_and_value.png` |
| Hard-cap vs. no-sale | `output/fig_task3_hardcap_vs_nosale.png` |
| No-sale policy maps | `output/fig_task3_nosale_policy_maps.png` |
| Sensitivity analysis | `output/fig_task4_sensitivity.png` |
| Seasonality results | `output/fig_task5_seasonality.png` |
| Simulated profit / cost / outcome distributions | `output/fig_task6_*.png` |
| Animated optimal pricing maps | `output/anim_coach_pricing.gif`, `output/anim_fc_pricing.gif` |

## Repository structure

```
.
|- code/
|   |- airline_pricing_dp.ipynb     # full analysis: DP solver, all six tasks, figures
|- output/
|   |- fig_task*.png                # all figures generated by the notebook
|   |- anim_*.gif                   # animated coach and first-class pricing policy maps
|   |- results_summary.txt          # headline numbers in plain text
|- report/
|   |- Airline_Overbooking_Report.pdf
|   |- Airline_Overbooking_Report.docx
|   |- project_2_overview.pdf       # original assignment prompt
|- README.md
|- requirements.txt
|- .gitignore
```

There is no `data/` folder: this is a fully parametric model. Every input (seat counts, prices,
demand probabilities, show-up rates, costs, and the discount rate) is defined in the notebook,
so the analysis is self-contained and needs no external dataset.

## How to reproduce

```bash
pip install -r requirements.txt

cd code
# Option 1: open and run all cells interactively
jupyter notebook airline_pricing_dp.ipynb

# Option 2: run headless and regenerate every figure in ../output
jupyter nbconvert --to notebook --execute --inplace airline_pricing_dp.ipynb
```

Running the full notebook takes a few minutes (the overbooking and sensitivity sweeps each solve
the dynamic program many times). All figures and `results_summary.txt` are written to `output/`.

## Notes and limitations

- The demand probabilities are given by the problem rather than estimated from booking data. The
  sensitivity analysis exists precisely to show how the conclusions hold up if those numbers are
  off.
- Coach and first-class sales are assumed independent, and at most one ticket per cabin sells per
  day, both per the problem setup.
- The seasonality factor (`0.75 + selling_day/730`) is a stylized way to make demand grow toward
  departure, not a fitted seasonal curve.
- The forward simulation uses a fixed random seed (42) so results are reproducible; with 10,000
  runs the Monte Carlo error is small (about $7 against the exact dynamic-program value).
