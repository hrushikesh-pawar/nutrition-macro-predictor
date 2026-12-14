# v1 screens

Date: 2026-12-14. From the paper sketch and the decisions below.

## Screen 1: Log a meal

- Meal: breakfast, lunch, dinner or snack.
- One row per food: food (type to search), quantity, unit.
- Unit is pre-filled with the food's usual unit (roti → piece, dal → katori) and can be changed; grams are always available.
- "+ Add another food" adds a row.
- "Confirm" saves all rows as one meal.

## Screen 2: Today

- Date at the top.
- Protein and calories first, shown larger.
- Fat, carbs, fibre and sodium below.
- Each nutrient: a progress bar coloured under / on track / over its target range, plus text such as "25 g to floor" or "over by 300 mg".
- Today's entries: food, quantity, unit. Tap an entry to edit its quantity.

## Test case

2 rotis + 1 katori dal: about 10 taps and 3 short typings. Target: under 60 seconds in total. Measure once built.

## Decisions (2026-12-14)

- Multiple foods per meal through "+ Add another food".
- Everyday units, pre-filled, changeable; grams always available.
- v1 tracks calories, protein, fat, carbs, fibre and sodium. Sodium was added on 2026-12-14; sodium values for Indian dishes are estimates because salt varies by cook.
- Targets shown as bar + colour + "to go" text.
- Mistakes fixed by editing an entry's quantity in today's list.

## Open

- Does setting a quantity to 0 remove the entry? (Proposed: yes.)