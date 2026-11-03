# Fridgecast — HW 1 Interactive Mockup

**Fridgecast is a weather forecast for the food in your fridge.** It predicts how many days each grocery item has left and recommends recipes that use the items about to spoil, so you waste less food and money.

## AI functionality
- **Predictive model (spoilage forecast):** For every item, the app estimates a freshness probability curve and the number of days until it spoils. Inputs: food type, purchase/open date, storage location, fridge temperature, local weather/humidity, and how long similar items lasted in *your* household (learned from "Used it / Tossed it" feedback).
- **Recommender system (recipes):** Recipes are ranked by a match score that combines (a) urgency of the expiring ingredients they use, (b) how many of your items they cover, and (c) your taste profile (ratings, "More like this / Not for me", similar users). Each recommendation explains *why* it was suggested.

## How to run
Open `index.html` in any browser. No build step or dependencies.

## What to try
1. Go through the 3-screen intro (or Skip).
2. **Fridge** tab: items sorted by predicted spoilage; filter by "Use soon", "Fridge", "Pantry".
3. Tap an item → forecast chart, explanation of the prediction, storage tip, "Used it / Tossed it" feedback.
4. **Recipes** tab → recommended recipes with match % → open one to see why it's recommended.
5. **+** button → simulate scanning a receipt → AI detects items and their shelf life → add them.
6. **Insights** tab → weekly food-waste chart and learned habits.
7. **Settings** → toggles and "Replay intro".

All data is mocked; nothing is persisted.
