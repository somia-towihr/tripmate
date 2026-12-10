# TripMate – Beyond the Festival

**TATWEER Hackathon Edition 2 · Track 2 – Community: "From visitors to opportunity"**
Team: **TripMate**

> Transform every visit to Al Dhafra into a lasting opportunity for its community.
> **Plan Smarter. Explore Deeper. Come Back Again.**

| | |
|---|---|
| **Live prototype (working MVP)** | `https://<your-github-username>.github.io/<repository-name>/` *(replace after enabling GitHub Pages; see below)* |
| **Milestone 3 recording** | *Add YouTube (Unlisted) or Google Drive link by 15 December* |
| **Demo video (max 3 min)** | *Add link by 19 December* |
| **Pitch deck (max 8 slides)** | *Add `docs/pitch-deck.pdf` by 19 December* |
| **Plan and milestones** | [PLAN.md](PLAN.md) |
| **What already exists and how we differ** | [docs/EXISTING-SOLUTIONS.md](docs/EXISTING-SOLUTIONS.md) |
| **Models, data and assumptions** | [docs/MODELS-DATA-ASSUMPTIONS.md](docs/MODELS-DATA-ASSUMPTIONS.md) |
| **Impact on Al Dhafra and sustainability** | [docs/IMPACT-AND-SUSTAINABILITY.md](docs/IMPACT-AND-SUSTAINABILITY.md) |
| **AI tools used** | [docs/AI-TOOLS.md](docs/AI-TOOLS.md) |
| **User testing evidence** | [testing/](testing/) · [FINDINGS.md](testing/FINDINGS.md) |
| **Partnership proof** | *If obtained: `docs/partnership/`* |

---

## The problem

Every year hundreds of thousands of people come to Al Dhafra, with the Liwa International Festival as its premier event. Visitors struggle to plan a trip that fits them because information about activities, prices and local businesses is scattered, so they stay near the festival grounds, miss local businesses and heritage experiences, and do not return after the season. **Most of the value of those visits leaves when the visitors do.**

## Who in Al Dhafra gains

- **Small local businesses** (farms, home kitchens, craft families, small restaurants): visitors routed to them, repeat visits through the Dhafra Passport, and a free channel for seasonal offers all year.
- **Young people from the region:** roles as local guides and drivers for places reached over sand.
- **Visitors:** a trip that fits their group, time and budget, in English or Arabic.

Details: [docs/IMPACT-AND-SUSTAINABILITY.md](docs/IMPACT-AND-SUSTAINABILITY.md).

## The solution

**TripMate** is a bilingual (English / Arabic) web platform and AI travel companion.

| Area | What you can try |
|---|---|
| **Plan my trip with TripMate** (working core) | Short questions: group type and size, ages, trip length (1–3 days, or an exact number from 4 days up), festival dates, departure city and time, budget (exact amount above 5,000 AED), interests and a free-text note. TripMate generates a day-by-day itinerary. |
| **Personalised itinerary** | Stops are scored against every answer, so a family with children, a couple and a group of friends get different plans. Local businesses are ranked first. Costs scale with group size, the plan starts at the estimated arrival time, drive times between stops are shown, and TripMate swaps in cheaper stops when a plan is over budget. Each stop explains *why TripMate picked it*. |
| **Swap this stop** | Every stop offers 2–3 suitable alternatives with description, estimated cost and reason; choosing one updates the plan, total cost and remaining budget. |
| **Ready-made packages** | Home → Packages → Package Details → Book → Confirmation. |
| **Dhafra Passport** | Six stamp slots collected at any participating local business, simulated QR scan, progress bar, stamp animation, sample reward at 6/6, reset for demos. |
| **Beyond the Festival** | Seasonal calendar covering all 12 months with reminders, seasonal offers from local businesses, featured local businesses. |
| **Partner portal** (separate from the visitor site) | Demo sign-in for a local business; dashboard with visitors referred, passport stamps, returning visitors, monthly activity, popular seasons, and an **Add Seasonal Offer** form whose offers appear on the visitor site. |

> **All businesses, prices, figures and rewards in the prototype are sample data** for demonstration, clearly labelled in the interface. They are not real offers or partnerships.

## How TripMate works (in short)

TripMate is a transparent **rule-based recommendation model** that runs in the browser: every activity in a structured sample catalogue is scored against the visitor's answers, local businesses are prioritised, and the plan is adjusted to fit the budget. No large language model is used in this version. Full details: [docs/MODELS-DATA-ASSUMPTIONS.md](docs/MODELS-DATA-ASSUMPTIONS.md).

## How it is different

Ask Abu Dhabi and general AI planners build city itineraries from published or web content; the official Liwa Festival and Liwa Sports Club apps run the festival itself. TripMate is focused on Al Dhafra, **puts local businesses first**, plans around real arrival times and budgets, and adds a **cross-business passport** and **partner portal** so value continues after the festival. Full note: [docs/EXISTING-SOLUTIONS.md](docs/EXISTING-SOLUTIONS.md).

## User testing

| # | Tester (role, no name) | Relation to the problem | Feedback |
|---|---|---|---|
| 1 | *to be added* | | [testing/tester-1.md](testing/tester-1.md) |
| 2 | *to be added* | | [testing/tester-2.md](testing/tester-2.md) |

How we run sessions: [testing/TESTING-GUIDE.md](testing/TESTING-GUIDE.md). Names are removed and consent is recorded, as the organisers require.

## How to run it

The prototype is a single self-contained file: **`index.html`**.

- **Online:** open the GitHub Pages link above.
- **Locally:** download the repository and open `index.html` in any modern browser. No installation or build step.

### Enable GitHub Pages (one time)

1. **Settings → Pages**.
2. **Build and deployment → Source: Deploy from a branch**.
3. Branch **`main`**, folder **`/ (root)`**, **Save**.
4. After about a minute the site is live at `https://<your-github-username>.github.io/<repository-name>/`.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | The interactive bilingual prototype (working MVP). |
| `PLAN.md` | Plan, milestones, judging criteria and deliverables. |
| `docs/EXISTING-SOLUTIONS.md` | What already exists and how TripMate differs (Novelty). |
| `docs/MODELS-DATA-ASSUMPTIONS.md` | Recommendation model, data sources and assumptions (Proof). |
| `docs/IMPACT-AND-SUSTAINABILITY.md` | Who in Al Dhafra gains; how it keeps running (Impact, Sustainability). |
| `docs/AI-TOOLS.md` | AI tools used. |
| `docs/PITCH-DECK-OUTLINE.md` | 8-slide pitch outline and 3-minute demo script. |
| `docs/MILESTONE-3-CHECKLIST.md` | Checklist for 15 December. |
| `docs/FINAL-SUBMISSION-CHECKLIST.md` | Checklist for 19 December. |
| `docs/PARTNERSHIP-REQUEST-TEMPLATE.md` | Optional partnership request (English / Arabic). |
| `testing/TESTING-GUIDE.md` | Tasks, consent and recording steps for tester sessions. |
| `testing/tester-feedback-template.md` | Anonymous written feedback form for each tester. |
| `testing/FINDINGS.md` | Summary of testing results and the changes we made. |

## Team and commits

Built by Team TripMate during TATWEER Hackathon Edition 2. All team members are collaborators on this repository, and every commit comes from a registered team member.

## Credits and licences

Fonts: El Messiri and Readex Pro from Google Fonts (SIL Open Font License). No other third-party code. This repository is open source as required by the hackathon.

---

### ملخّص بالعربية

**TripMate** رفيق سفر ذكي لزوار منطقة الظفرة ومهرجان ليوا الدولي. يُعدّ برنامجاً مخصصاً من إجابات قصيرة، ويمنح الأولوية للمشاريع المحلية، ويشجّع الزوار على العودة بعد المهرجان عبر «جواز الظفرة» والعروض الموسمية، مع بوابة منفصلة لأصحاب المشاريع المحلية. جميع البيانات في النموذج تجريبية.
