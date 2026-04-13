# VC Introduction Pathfinder — CPSC4420 Term Project

## Project Purpose

A\* search with a learned heuristic to find optimal introduction paths
through the VC co-investment network. Helps startup founders identify
the warmest path to a target fund through shared investor relationships.

## Technical Stack

- Python 3.11+
- pandas, networkx, scikit-learn, matplotlib
- No external APIs required

## Data

Crunchbase 2019 Kaggle snapshot (local files):

- data/organizations.csv
- data/funding_rounds.csv
- data/investors.csv

Training: Series A/B rounds 2013-2017
Evaluation: Series A/B rounds 2018

## Project Structure

vc_pathfinder/
├── CLAUDE.md
├── data/
├── data_loader.py # Load + clean 3 CSVs
├── graph_builder.py # Build networkx co-investment graph with edge features
├── heuristic_model.py # Train logistic regression to predict relationship strength
├── search.py # BFS, manual A*, learned A* implementations
├── evaluate.py # Compare 3 algorithms, generate charts
└── main.py # CLI: input start fund + target fund, output ranked paths

## Algorithms to Implement

1. BFS — unweighted baseline
2. A\* with manual heuristic (co_investment_count normalized)
3. A\* with learned heuristic (logistic regression score)

## Evaluation Metrics

- Path found rate
- Hop count
- Path quality score (sum of edge weights)
- Runtime (ms)

## Output

- Comparison table printed to console
- 3 matplotlib charts exported as PNG
- NetworkX subgraph visualization of best path

## Academic Context

CPSC4420 Clemson University — connects to informed search,
learned heuristics, and graph-based AI literature.
