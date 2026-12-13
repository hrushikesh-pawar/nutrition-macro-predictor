# Nutrition Tracker

[![CI](https://github.com/hrushikesh-pawar/nutrition-macro-predictor/actions/workflows/ci.yml/badge.svg)](https://github.com/hrushikesh-pawar/nutrition-macro-predictor/actions/workflows/ci.yml)

A phone-friendly web app for logging meals in everyday Indian units (rotis, katoris, plates) and tracking daily totals against personal nutrition targets.

**Status:** in development. v1 target: 10 January 2027. Nothing below the setup section works yet.

## Why

Tracking calories and protein means working out the nutrition of every food by quantity, which is slow. Most apps measure in grams and miss Indian home, mess and street food. This app logs meals the way people actually eat them.

## v1 scope

- Log a meal in everyday units, from anywhere, on a phone browser
- Daily totals for calories, protein, fat, carbs and fibre
- Each total shown against a daily target range (under / on track / over)
- A small, verified food table: every value per 100 g, with its source

Later versions: meal recommendations from logging history, a grocery list, micronutrients.

## Setup (Windows)

```powershell
git clone https://github.com/hrushikesh-pawar/nutrition-macro-predictor.git
cd nutrition-macro-predictor
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
copy config\targets.example.yaml config\targets.yaml
```

Edit `config/targets.yaml` with your own daily targets. It is gitignored, so your numbers stay private.

## Tests

```powershell
python -m ruff check .
python -m pytest
```

CI runs both on every pull request.

## Project structure

```
config/        example targets (copy to targets.yaml)
src/           nutrition_tracker package
tests/         pytest tests
.github/       CI workflow
```

## Earlier version

v0 was a Pandas and SQLite analysis of Indian and Western foods. It is preserved at the tag [`v0-legacy`](https://github.com/hrushikesh-pawar/nutrition-macro-predictor/tree/v0-legacy).

## Licence

[MIT](LICENSE)