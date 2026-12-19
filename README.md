# Amusement Park Simulation - Discrete-Event Simulation Project

Team project (3 students), Simulation course, B.Sc. Industrial Engineering & Management, Ben-Gurion University, 2025.

**Goal:** model a busy amusement park from opening to closing, find where visitors lose time, and test whether a low-cost change improves the visitor experience with statistical confidence.

## The model

- **Event-driven simulation** written from scratch in Python: a priority queue of events (arrival, start and end of service at the cashiers, joining a ride queue, ride start and end, food court, leaving the park) moves the clock forward.
- **Simulated day:** 10:00-22:00, time unit = minutes.
- **Visitors:** four types (families, teenage groups, couples, singles), each with its own arrival rate, group size and set of rides it wants.
- **Rides:** 7 rides (roller coasters, Ferris wheel, free fall, river tubing, collision cars, boat), each with its own capacity and ride-time distribution. Rides run on a fixed cycle even when not full; visitors may abandon a long queue.
- **Entrance:** a ticket office with 2 cashiers; a food court with three stalls.

## Input modeling

- Fitted distributions to measured data (`data/park_times.xlsx`) with histograms, Q-Q plots and goodness-of-fit tests:
  - family inter-arrival times: **exponential** (Kolmogorov-Smirnov, p = 0.67, λ ≈ 0.417 per minute)
  - free-fall ride time: **uniform(2, 4)** (Chi-squared, p = 0.52)
- Wrote the samplers by hand: inverse transform, Box-Muller for normal times, and acceptance-rejection for the custom ride-time distributions.

## Measures

1. Average queue length at the entrance cashiers
2. Average queue length at the rides
3. Rides per hour for each visitor (rides taken relative to time spent in the park)

## Experiment

- **Number of runs:** 20 pilot runs, then the relative-precision method (target 0.1, Bonferroni-corrected) set the run count to **112**.
- **Alternative tested** (₪65,000, within budget): replace the 2 cashiers with self-service kiosks (half the service time) and raise River Tubing capacity from 15 to 24, the ride with the longest queue.
- **Comparison:** Welch confidence intervals with a Bonferroni correction, 90% overall confidence.

## Results (112 runs each)

| Measure | Today | Alternative | 90% CI of the difference | Better |
|---|---|---|---|---|
| Avg queue at cashiers (people) | 5.20 | **0.14** | [-5.66, -4.46] | Alternative |
| Rides per hour per visitor | 10.06 | **16.53** | [6.12, 6.81] | Alternative |
| Avg ride queue length (people) | 2.31 | **2.14** | [-0.22, -0.12] | Alternative |

None of the intervals include 0, so the alternative improves all three measures at 90% confidence, and we recommended it.

## Files

- `amusement_park_simulation.ipynb` - input modeling, sampling algorithms, the simulation classes, runs, and the statistical comparison (written explanations are in Hebrew; code and charts are in English)
- `data/park_times.xlsx` - measured ride times and family arrival times used to fit the distributions

The notebook was run in Google Colab.

**Tools:** Python, NumPy, pandas, SciPy, matplotlib, seaborn.
