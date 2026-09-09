# Football World Cup 2026 Prediction Simulator

![Tournament prediction concept](assets/world-cup-prediction-hero.png)

A football analytics pipeline that estimates how far each of 48 teams may progress through a 2026 tournament scenario. It combines historical international results, Elo-style strength features, Poisson goal models, group-stage logic, knockout qualification, and 1,000 Monte Carlo tournament simulations.

This repository is a **saved model scenario**, not an official forecast or tournament record. Inputs, rankings, fixtures, and assumptions reflect the project snapshot and may differ from final real-world participants or outcomes.

## Predicted favorites

![Top tournament winner probabilities](assets/winner-probabilities.png)

The saved simulation output ranks the leading title probabilities as:

| Team | Winner | Reach final | Reach semi-final |
| --- | ---: | ---: | ---: |
| Spain | 26.9% | 38.6% | 50.9% |
| Argentina | 18.2% | 30.2% | 46.6% |
| France | 11.6% | 19.3% | 33.2% |
| England | 6.9% | 15.7% | 27.8% |
| Brazil | 4.9% | 12.3% | 23.8% |
| Colombia | 4.1% | 8.4% | 17.8% |

![Leading predicted team cards](assets/predicted-team-cards.png)

Probabilities are Monte Carlo estimates, so they reflect model and simulation assumptions rather than certainty. The team cards are stylized repository graphics, not official federation crests.

## How the model works

1. Collect and clean historical international match results.
2. construct pre-match Elo ratings without using future results.
3. Add neutral-venue, tournament-weight, form, ranking, and confederation features.
4. Train separate Poisson models for home and away goals.
5. Convert expected goals into scoreline and win/draw/loss probabilities.
6. Simulate group matches, standings, best third-place qualifiers, and the knockout bracket.
7. Repeat the tournament 1,000 times and aggregate stage probabilities.

The final 48-team probability table is stored at `data/processed/wc2026_tournament_probabilities.csv`.

## Interactive app

The Streamlit app provides:

- a precomputed stage-probability dashboard;
- a single live tournament simulation;
- a team-vs-team match probability explorer;
- group and knockout progression views.

Run with `uv`:

```bash
uv sync
uv run streamlit run simulation_app.py
```

Or install from `requirements.txt` in a virtual environment:

```bash
python -m venv .venv
python -m pip install -r requirements.txt
streamlit run simulation_app.py
```

## Repository structure

```text
.
├── assets/                 # README hero, probability chart, team cards
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   ├── reference/
│   └── static/
├── models/                 # Fitted home/away Poisson models
├── notebooks/              # Data, features, training, simulation
├── src/                    # Reusable tournament simulation modules
├── simulation_app.py
├── pyproject.toml
├── requirements.txt
├── uv.lock
└── README.md
```

## Limitations

- Team strength is reduced to historical, ranking, and engineered match features.
- Injuries, squad selection, tactical changes, travel, and late qualification changes are not modeled directly.
- Poisson goal assumptions simplify score dependence and match context.
- The saved probabilities are based on 1,000 runs and therefore contain simulation noise.
- Tournament formats and bracket mappings must match the scenario files for results to remain meaningful.

The original project methodology is credited to **Anas Riad**. This repository retains that attribution while presenting its current saved outputs and structure accurately. Generated imagery is conceptual and is not affiliated with FIFA or any football federation.
