# Fridgecast — HW2 Report: from V1 to V2

## 1. How we collected feedback

We were assigned 5 reviewer teams. We contacted each team, sent them our repository link and asked them to use the app first. We then collected each team's feedback separately with the same set of questions. These are the questions suggested in the assignment (who the app is for, what they tried first, where they got stuck, what should be added), plus questions about our two AI features (spoilage predictions and recipe recommendations) and two 1–5 ratings.

All 5 teams responded (30 Nov – 6 Dec 2026). Their answers are summarized below, close to how they wrote them. The Greek answers are translated.

## 2. Feedback per team

### Team 1 — Wearhouse team (Anastasia Kokkala)
| Question | Answer |
|---|---|
| Who is the app for? | People who want to waste less food and money. |
| What did you try first? | Checking the recipes. |
| Where did you get stuck? | Nowhere; the app was easy to navigate. |
| Spoilage predictions clear? | Yes, clear and easy to understand. |
| Recipe recommendations useful? | Yes, because they use items that are about to expire. |
| Liked most | The "weather forecast for food" idea. |
| Should be added | Another way to scan/add products. |
| Change / remove | Maybe the progress bars. |
| Ease of use / likely to download | 4 / 5 · 4 / 5 |

### Team 2 — Team 91 (ROAM)
| Question | Answer |
|---|---|
| Who is the app for? | Students, families and people who want to reduce food waste, save money and manage groceries efficiently. |
| What did you try first? | Checked which items were about to spoil, opened spinach to see its prediction, then explored the recommended recipes. |
| Where did you get stuck? | No major difficulties, but **the recipe filters did not change the results**, and they expected **"Start cooking" to show cooking instructions**. |
| Spoilage predictions clear? | Yes, thanks to the coloured labels, remaining days and freshness graphs. |
| Recipe recommendations useful? | Yes, because they prioritise ingredients that are about to spoil instead of random recipes. |
| Liked most | The combination of spoilage predictions and personalised recipe recommendations. |
| Should be added | **An option to manually enter and edit groceries.** |
| Change / remove | **"See recipes that use it" should show only recipes containing that ingredient.** Would not remove any major feature. |
| Ease of use / likely to download | 5 / 5 · 4 / 5 |
| Other | "A practical and well-designed app that addresses a common everyday problem." |

### Team 3 — 3230055 / 3230209
| Question | Answer |
|---|---|
| Who is the app for? | Everyone who has a fridge. |
| What did you try first? | Adding groceries and finding recipes. |
| Where did you get stuck? | **Changing the temperature of the fridge.** |
| Spoilage predictions clear? | Yes; it has colours and the days until expiry. |
| Recipe recommendations useful? | Yes, but **not all recipes could be opened**. |
| Liked most | The insights and the scanner. |
| Should be added | **Recommended purchases for recipes.** |
| Change / remove | **The "Good evening Alex" greeting.** |
| Ease of use / likely to download | 5 / 5 · 4 / 5 |

### Team 4 — Konstantina-Maria Fasoula
| Question | Answer |
|---|---|
| Who is the app for? | People who want to save money and not throw food away. |
| What did you try first? | Pressing **+** to see what can be done with a receipt. |
| Where did you get stuck? | Nowhere; very easy to use. |
| Spoilage predictions clear? | Yes; emojis make it interactive, it is simple with no unnecessary information, and foods are listed in the order they should be eaten. |
| Recipe recommendations useful? | **No: they don't take into account things in the cupboards that don't expire, and the match % is calculated with a logic we can't see.** |
| Liked most | Its main purpose: knowing when food will spoil. |
| Should be added | **Ask more about what you have, for more personalised recipes**; a section to take a photo of food and have the app predict spoilage from its appearance. |
| Change / remove | **Make it friendlier on desktop.** |
| Ease of use / likely to download | 5 / 5 · 4 / 5 |

### Team 5 — Nefeli-Anastasia Kyriazoglou
| Question | Answer |
|---|---|
| Who is the app for? | Everyday people who buy groceries, cook at home and want to reduce food and money waste by knowing what will spoil first. |
| What did you try first? | Looked at the item list, tried the filters, tapped an item to see its prediction. |
| Where did you get stuck? | **Recipe filters change appearance but only show "Filter applied (mockup)"** (e.g. "Vegetarian" still showed Chicken souvlaki bowl). **"Start cooking" only shows a message** — no instructions, and the list is not actually updated. **The receipt scanner has no way to add your own items manually.** |
| Spoilage predictions clear? | Very clear. Red/orange/green show what is urgent, and the explanation gives logical reasons (humidity, temperature, when the package was opened). |
| Recipe recommendations useful? | Yes: they combine expiring items, show what you have and what's missing, and explain why each is suggested. Would be even better **with cooking steps**. |
| Liked most | How directly "how fast something spoils" connects with "what can I cook now", and that the prediction gives real reasons instead of a random number. |
| Should be added | **Manual entry of groceries; real cooking steps; working recipe filters.** |
| Change / remove | Make filters and "Start cooking" do real actions; **make "in pantry?" interactive (tick it, or put the item on a shopping list)**; manual add next to receipt scanning; **filters for allergies or disliked ingredients.** "Otherwise, the app is very well built with no unnecessary elements." |
| Ease of use / likely to download | 5 / 5 · 5 / 5 |

### Summary of ratings
| | Ease of use | Likely to download |
|---|---|---|
| Average (5 teams) | **4.8 / 5** | **4.2 / 5** |

## 3. What we learned

- **The core idea works.** All 5 teams understood who the app is for, and all 5 found the spoilage predictions clear. They credited the colours, the remaining days, the freshness graph and the "why this prediction" explanation.
- **The problems were the "fake" buttons.** Every difficulty reported was a control that looked real but did nothing: recipe filters (2 teams), "Start cooking" (2 teams), "See recipes that use it" (1 team) and "in pantry?" (1 team). Users expect a clickable preview to respond, so these were the top priority.
- **Adding food only through a receipt is too limiting.** 4 of 5 teams asked for another way to add or edit groceries.
- **The recommender needed to be more transparent and more personal.** One team did not trust the match % because they couldn't see how it was computed, and it ignored pantry items. Another asked for allergy/dislike filters.
- **We found a real bug thanks to Team 3** ("not all recipes could be opened"). In V1, after marking an item as *Used* or *Tossed*, any recipe containing it crashed and could not be opened.

## 4. Changes in V2 and why

| # | Change in V2 | Requested by | Why |
|---|---|---|---|
| 1 | **Recipe filters now filter.** "Under 20 min", "Vegetarian" and "Uses 3+ items" change the list, with an empty state and a "Show all" button. | Teams 2, 5 | The most-reported problem; it broke trust in the mockup. |
| 2 | **"See recipes that use it" shows only recipes containing that item**, with a banner and a ✕ to clear it. | Team 2 | It is the natural next step after seeing an item will spoil, so it must be accurate. |
| 3 | **Step-by-step cooking mode.** "Start cooking" opens the steps one at a time with a progress bar. "Done cooking" removes the used ingredients from the fridge. | Teams 2, 5 | Expected behaviour, and it closes the loop between recipe and fridge. |
| 4 | **Add groceries manually.** A new "Add manually" tab next to the scanner: name, food type, storage, opened or sealed, with a live AI shelf-life preview before adding. | Teams 1, 2, 3, 5 | Requested by 4 of 5 teams. Not everything has a receipt (markets, leftovers, food already at home). |
| 5 | **Edit items.** In the item screen you can change storage (fridge / pantry / freezer) and opened/sealed, and the forecast updates instantly with an explanation. | Team 2 | "Enter and edit" groceries. It also shows the predictive model reacting to inputs. |
| 6 | **Adjustable fridge temperature** (1–8 °C) in Settings. It changes all fridge forecasts and the explanation. | Team 3 | They tried to change it and got stuck; in V1 it was only a label. Temperature is a real input of our model, so making it adjustable also shows how the prediction works. |
| 7 | **Interactive "in pantry?".** Each missing ingredient has "Have it" (saves it as a pantry staple) and "+ List" (adds it to the shopping list). | Teams 4, 5 | Turns a dead label into an action. |
| 8 | **Shopping list** (🛒 on the Fridge screen). "Add missing to shopping list" from any recipe, manual items, tick off and clear. | Teams 3, 5 | "Recommended purchases for recipes." |
| 9 | **Pantry staples** in Settings. They count as owned ingredients and raise a recipe's match. | Team 4 | Recipes ignored non-perishable cupboard items. |
| 10 | **"Why X% match?" breakdown** on every recipe: urgency ×0.45, ingredients you have ×0.30, your taste ×0.25, each with a bar and a one-line reason. 👍/👎 now changes the ranking. | Team 4 | Makes the recommender transparent. |
| 11 | **"Avoid in recipes"** (dairy, eggs, gluten, meat) in Settings. The "Vegetarian recipes only" switch now works too. | Teams 4, 5 | Allergies and dislikes make recommendations more personal. |
| 12 | **Fixed: recipes with a used/tossed ingredient can be opened.** Missing items now show as "not in fridge", and the match % is recalculated. | Team 3 | A real bug. |
| 13 | **Greeting no longer hard-coded.** It follows the time of day (morning / afternoon / evening), the name is editable in Settings and can be left empty, and the status-bar clock shows the real time. | Team 3 | "Good evening, Alex" was wrong at most times of day and personal to one tester. |
| 14 | **Desktop-friendly layout.** On wide screens a side panel explains the app, links to each screen and lists what's new. On real phones the app fills the screen without the phone frame. | Team 4 | The app is mobile-first, so we kept the phone view but made the desktop preview easier for a new user. |
| 15 | **Clearer progress bars.** A legend ("Bar = freshness left") with the colour meanings, and the bar is scaled to two weeks of freshness. | Team 1 | Team 1 was unsure about the bars, while Teams 2, 4 and 5 said the colours made predictions clear. So we explained them instead of removing them. |

## 5. Suggestions we did not follow (and why)

| Suggestion | Team | Decision |
|---|---|---|
| Remove the progress bars | 1 | **Not removed, clarified (change 15).** Three other teams said the colour-coded indicators were what made the predictions clear, so removing them would hurt more users than it helps. |
| Take a photo of food and predict spoilage from its appearance | 4 | **Not implemented in V2.** Visible signs usually appear only when food is already going bad, while our goal is to warn *before* that, using type, storage, temperature and habits. A reliable image model also needs real training data, which a mockup can't show honestly. We keep it as a possible future feature ("check if this is still OK"). |
| Ask more questions about what you have | 4 | **Partly addressed, without a longer onboarding.** Instead of more onboarding questions, the app learns what you have from manual adding, pantry staples, "Have it" on ingredients and 👍/👎 ratings. This keeps onboarding short and quick to get through. |

## 6. How to try V2

Open `index.html` in a browser. The README lists what to try. All data is simulated.
