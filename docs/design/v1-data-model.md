# v1 data model

Date: 2026-12-14

## foods (data/foods.csv, loaded into Supabase by a build script)

One row per food. All nutrients per 100 g.

| Column | Example | Meaning |
|---|---|---|
| id | roti | short unique name |
| name | Roti (wheat) | shown in the app |
| kcal | 297 | per 100 g |
| protein_g, fat_g, carbs_g, fibre_g | | per 100 g |
| sodium_mg | | per 100 g; estimate for home/mess dishes |
| source | USDA FDC / estimate | where the numbers come from |

## units (data/units.csv, loaded into Supabase)

| Column | Example | Meaning |
|---|---|---|
| food_id | roti | links to foods.id |
| unit | piece, katori, plate, tsp, g | |
| grams | 40 | grams in one unit |
| is_default | true | the unit pre-filled for that food (one per food) |
| basis | home scale / estimate | how the weight was found |

## log_entries (Supabase only; never in Git)

| Column | Example | Meaning |
|---|---|---|
| id | | |
| logged_at | 2026-12-14 13:05 IST | when the meal was logged |
| meal | lunch | pre-selected by time, changeable |
| food_id | roti | |
| quantity | 2 | |
| unit | piece | |
| grams | 80 | fixed at save time: quantity × unit grams |

Nutrients are computed when shown: grams ÷ 100 × the food's per-100 g value. Fixing a wrong food value corrects past days; recalibrating a unit does not change past logs.

## targets (config/targets.yaml; Streamlit secrets when hosted)

Daily ranges for calories, protein, fat, carbs and fibre (min, max, optional floor), plus sodium_mg with a max only.

## Meal pre-selection (proposed windows, editable)

05:00–11:00 breakfast · 11:00–16:00 lunch · 16:00–19:00 snack · 19:00–05:00 dinner

## Open

- Does "today" end at midnight? A 1 am snack would then count as the next day.
- Quantity 0 removes an entry (proposed in v1-screens.md).