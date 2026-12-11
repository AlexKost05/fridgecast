# Fridgecast — Interactive Mockup (V2)

**Fridgecast is a weather forecast for the food in your fridge.** It predicts how many days each grocery item has left and recommends recipes that use the items about to spoil, so you waste less food and money.

- **HW2 report (reviewer feedback and changes):** [REPORT.md](REPORT.md)
- V1 (HW1) is commit `fbc7739`.

## AI functionality
- **Predictive model (spoilage forecast):** For every item, the app estimates a freshness probability curve and the number of days until it spoils. Inputs: food type, purchase/open date, storage (fridge / pantry / freezer), opened or sealed, fridge temperature, local weather/humidity, and how long similar items lasted in *your* household (learned from "Used it / Tossed it" feedback). Changing storage, opened state or fridge temperature updates the forecast instantly.
- **Recommender system (recipes):** Recipes are ranked by a match score combining (a) urgency of the expiring ingredients they use (×0.45), (b) how many ingredients you already have, fridge plus pantry staples (×0.30), and (c) your taste profile from ratings and "More like this / Not for me" (×0.25). Each recipe shows this breakdown and explains *why* it was suggested. Allergies or disliked ingredients and a vegetarian setting hide unsuitable recipes.

## How to run
Open `index.html` in any browser. No build step or dependencies. On a wide screen, a side panel explains the app and links to each screen.

## What to try
1. Go through the 3-screen intro (or Skip).
2. **Fridge** tab: items sorted by predicted spoilage; filter by "Use soon", "Fridge", "Pantry", "Freezer".
3. Tap an item → forecast chart, explanation, storage tip. **Edit** where it's stored or whether it's opened and watch the forecast change. Then try "See recipes that use it" or "Used it / Tossed it".
4. **Recipes** tab → filters (Under 20 min, Vegetarian, Uses 3+ items) → open a recipe → see **why it's an X% match**, mark ingredients as "Have it" or add missing ones to the shopping list.
5. **Start cooking** → step-by-step instructions → "Done cooking" removes the used ingredients from your fridge.
6. **+** button → **scan a receipt** or **add an item manually** with a live shelf-life prediction.
7. **🛒** on the Fridge screen → shopping list.
8. **Settings** → your name, fridge temperature, vegetarian only, avoid ingredients (allergies/dislikes), pantry staples, "Replay intro".
9. **Insights** tab → weekly food-waste chart and learned habits.

All data is mocked; nothing is persisted.
