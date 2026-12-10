# Models, data and assumptions

The organisers ask every team to state the models, data and assumptions behind their prototype. This page does that for TripMate.

## 1. Model: how TripMate builds an itinerary

The current prototype does **not** call a large language model. TripMate is a **transparent, rule-based recommendation model** that runs entirely in the browser (`index.html`).

### Inputs (the visitor's answers)

Group type and size · age groups · trip length (1–3 days or an exact number from 4) · whether the visit is during the Liwa Festival · departure city and time · budget (a range, or an exact amount above 5,000 AED) · interests · a free-text note.

### Steps

1. **Day structure.** Each day has time slots: breakfast, morning, lunch, afternoon, sunset, dinner and overnight stay. The last day of a multi-day trip ends after the afternoon so visitors can drive home. On day 1, slots before the **estimated arrival time** (departure time + drive time) are removed.
2. **Scoring.** For each slot, every eligible activity in the catalogue gets a score:
   - +3 for each tag that matches a chosen interest
   - +2 if it is run by a local business (local businesses are prioritised)
   - +1.5 for each age group it suits; −8 if it is marked unsuitable for an age group in the party
   - +2 if it suits the group type (family, couple, friends, solo)
   - −5 for high-effort activities and +1.5 for low-effort ones when the group includes seniors or the note mentions walking
   - +4 for camel experiences when the note mentions camels
   - a penalty that grows with cost per person relative to the per-person-per-day budget
   - −1.5 for repeating a theme already used that day
   Festival-only activities are excluded when the visit is not during the festival. The highest-scoring activity not already used in the trip is chosen.
3. **Budget fitting.** If the total is above the budget, TripMate repeatedly replaces the stop that saves the most money for the smallest loss in fit, never choosing an activity marked unsuitable for the group's ages. If nothing cheaper fits, the plan is shown as over budget and the visitor is told so.
4. **Costs.** Per-person prices are multiplied by the number of people; per-unit prices (tents, rooms, vehicles) use the number of units needed. Places reached over sand add an estimated local-driver transfer (150 AED per vehicle of up to 6).
5. **Explanations.** "Why TripMate picked it" is generated from the matches above (interests, ages, group type, budget, local business, note).
6. **Swap this stop.** Alternatives are the next best-scoring activities for the same slot that are not already in the plan; choosing one recalculates totals immediately.

### Why rule-based for now

It is predictable, explainable to testers and judges, works offline, and needs no paid API. A language model can be added later for free-text conversation, using the same catalogue and constraints.

## 2. Data

| Data | Source | Status |
|---|---|---|
| Activity and business catalogue (about 40 entries: names, descriptions, tags, suitability, prices) | Written by the team for the prototype | **Sample data.** Business names are illustrative; they are not real partners. |
| Prices | Team estimates | **Sample estimates**, not verified with providers |
| Ready-made packages | Written by the team | **Sample data** |
| Partner dashboard figures (visitors, stamps, returning visitors, monthly activity) | Invented for demonstration | **Demo data**, labelled in the interface |
| Seasonal offers and passport reward | Written by the team | **Sample**, labelled "demo only: not a real offer" |
| Drive time Abu Dhabi → Liwa | Visit Abu Dhabi: about 250 km, roughly 2.5–3 hours | Approximate; we use 2.5 hours |
| Drive time Dubai → Liwa | Visit Abu Dhabi (Liwa Hotel page): about 3.5 hours | Approximate |
| Drive time Al Ain → Liwa | About 300 km by road (travel press) | Approximate; we use 3.5 hours |
| Road to Moreeb Dune is paved | Lonely Planet | Used to decide which places need a 4x4 transfer |
| Drive times between stops inside Liwa | Team estimates by area (town centre, farms, Moreeb, desert, forts) | Approximate, labelled "(est.)" |

## 3. Assumptions

- Visitors travel to Liwa by ordinary car unless they choose otherwise; places reached over sand need a local driver.
- Activity opening times fit the time slots used in the plan.
- Prices per person apply equally to adults and children.
- Visitors stay overnight between days of a multi-day trip.
- Seasonal patterns (festival peak in winter, date season peak in July) reflect general knowledge of the region; exact dates vary each year.
- Passport stamps and seasonal offers created in the demo are stored only in the viewer's browser.

## 4. Limitations we are open about

- Sample data means recommendations show **how** the system works, not real availability or prices.
- The catalogue is small, so long trips repeat some activities.
- Accessibility is not verified; when a visitor mentions walking difficulties, TripMate prefers lower-effort options and asks them to confirm with each provider.
