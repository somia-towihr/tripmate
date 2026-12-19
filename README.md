# TripMate – Beyond the Festival

**TATWEER Hackathon Edition 2 · Track 2 – Community: "From visitors to opportunity"**
Team: **TripMate**

> Transform every visit to Al Dhafra into a lasting opportunity for its community.
> **Plan Smarter. Explore Deeper. Come Back Again.**

| | |
|---|---|
| **Live prototype (working MVP)** | https://somia-towihr.github.io/tripmate/ |
| **Working core recording** | [Watch on Google Drive](https://drive.google.com/file/d/1EaVVBPJNJcV1iAuabtuLO3k_AcP-dy-s/view?usp=sharing) |
| **Demo video (max 3 min)** | *Add link by 19 December* |
| **Pitch deck (max 8 slides)** | *Add `doc/pitch-deck.pdf` by 19 December* |
| **Plan and milestones** | [PLAN.md](PLAN.md) |
| **What already exists and how we differ** | [doc/EXISTING-SOLUTIONS.md](doc/EXISTING-SOLUTIONS.md) |
| **Models, data and assumptions** | [doc/MODELS-DATA-ASSUMPTIONS.md](doc/MODELS-DATA-ASSUMPTIONS.md) |
| **Impact on Al Dhafra and sustainability** | [doc/IMPACT-AND-SUSTAINABILITY.md](doc/IMPACT-AND-SUSTAINABILITY.md) |
| **AI tools used** | [doc/AI-TOOLS.md](doc/AI-TOOLS.md) |
| **User testing evidence** | [testing/](testing/) · [FINDINGS.md](testing/FINDINGS.md) |
| **Partners** | [doc/PARTNERS.md](doc/PARTNERS.md) – The Chef Box and Rqaq House (Liwa Al Dhafra Festival) |

---

## The problem

Every year hundreds of thousands of people come to Al Dhafra, with the Liwa International Festival as its premier event. Visitors struggle to plan a trip that fits them because information about activities, prices and local businesses is scattered, so they stay near the festival grounds, miss local businesses and heritage experiences, and do not return after the season. **Most of the value of those visits leaves when the visitors do.**

## Who in Al Dhafra gains

- **Small local businesses** (farms, home kitchens, craft families, small restaurants): visitors routed to them, repeat visits through the Dhafra Passport, and a free channel for seasonal offers all year.
- **Young people from the region:** roles as local guides and drivers for places reached over sand.
- **Visitors:** a trip that fits their group, time and budget, in English or Arabic.

Details: [doc/IMPACT-AND-SUSTAINABILITY.md](doc/IMPACT-AND-SUSTAINABILITY.md).

## The solution

**TripMate** is a bilingual (English / Arabic) web platform and AI travel companion.

| Area | What you can try |
|---|---|
| **Plan my trip with TripMate** (working core) | Short questions: group type and size, ages, trip length (1–3 days, or an exact number from 4 days up), festival dates, departure city and time, budget (exact amount above 5,000 AED), interests and a free-text note. TripMate generates a day-by-day itinerary. |
| **Personalised itinerary** | Stops are scored against every answer, so a family with children, a couple and a group of friends get different plans. Local businesses are ranked first. Costs scale with group size, the plan starts at the estimated arrival time, drive times between stops are shown, and TripMate swaps in cheaper stops when a plan is over budget. Each stop explains *why TripMate picked it*. |
| **Swap this stop** | Every stop offers 2–3 suitable alternatives with description, estimated cost and reason; choosing one updates the plan, total cost and remaining budget. |
| **Ready-made packages** | Home → Packages → Package Details → Book → Confirmation. |
| **Dhafra Passport** | Six stamp slots. A visitor scans a partner's printed QR code with the phone camera and the stamp is added (one per partner per day). QR posters: `doc/qr/`. |
| **Beyond the Festival** | Seasonal calendar covering all 12 months with reminders, and the Dhafra Passport. |
| **Support Liwa businesses** | Real festival food partners (The Chef Box, Rqaq House) on the home page, with WhatsApp and call buttons, and inside festival itineraries. |
| **Events and train** | Festival events from official sources with booking links, and the Etihad Rail timetable to Liwa as a departure option. |
| **Where to eat** | Verified restaurants in Liwa, Mezaira'a and Qasr Al Sarab (hotel and official sources) appear as lunch and dinner stops, with a *Book a table* or *Call to book* button. |
| **Accounts** | Email and password sign-in with Google Firebase: save trips and favourites across devices, reset a forgotten password, delete your data at any time. Guests can use everything without an account. |
| **Use it like an app** | Can be added to the phone's home screen from the browser menu (web app manifest and offline cache). |
| **Ask TripMate (chat)** | A chat button on every page, in English or Arabic (RTL). Quick actions for planning, activities, location, opening times, facilities and FAQ. Answers come only from the editable knowledge file [`chatbot/tripmate-knowledge.json`](chatbot/tripmate-knowledge.json), each with its source and update date; unclear questions get a short clarifying question, and it says so when it can’t confirm something. Local and rule-based: no API key, no paid AI. How to edit: [chatbot/README.md](chatbot/README.md). |
| **Partner portal** | A free sign-up form for local businesses. The request (with the business's consent) is sent to the TripMate team by email, and the team adds the business to the site. |

> **Being honest:** festival events, the train timetable, the restaurants and the two food partners are real and sourced (see `data/` and `doc/PARTNERS.md`). Some activities, ready packages and their prices are still sample data that we are replacing with verified listings. The passport reward is not confirmed by partners yet.

## How TripMate works (in short)

TripMate is a transparent **rule-based recommendation model** that runs in the browser: every activity in a structured sample catalogue is scored against the visitor's answers, local businesses are prioritised, and the plan is adjusted to fit the budget. No large language model is used in this version. Full details: [doc/MODELS-DATA-ASSUMPTIONS.md](doc/MODELS-DATA-ASSUMPTIONS.md).

## How it is different

Ask Abu Dhabi and general AI planners build city itineraries from published or web content; the official Liwa Festival and Liwa Sports Club apps run the festival itself. TripMate is focused on Al Dhafra, **puts local businesses first**, plans around real arrival times and budgets, and adds a **cross-business passport** and **partner portal** so value continues after the festival. Full note: [doc/EXISTING-SOLUTIONS.md](doc/EXISTING-SOLUTIONS.md) · Slides, one competitor per slide: [doc/TripMate-vs-Competitors.pdf](doc/TripMate-vs-Competitors.pdf).

## User testing

| # | Tester (role, no name) | Relation to the problem | Feedback |
|---|---|---|---|
| 1 | Student who also works | Has visited Al Dhafra 10+ times | [testing/tester-1.md](testing/tester-1.md) |
| 2 | Potential first-time visitor | Planning a 2-day family trip for 4 | [testing/tester-2.md](testing/tester-2.md) |

**What we changed after testing:** calmer beige questionnaire (Tester 2); real festival food partners and verified restaurants with booking buttons (Tester 1 asked for more restaurants and local businesses); booking links for events and the train. Full list: [testing/FINDINGS.md](testing/FINDINGS.md).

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
| `doc/EXISTING-SOLUTIONS.md` | What already exists and how TripMate differs (Novelty). |
| `doc/MODELS-DATA-ASSUMPTIONS.md` | Recommendation model, data sources and assumptions (Proof). |
| `doc/IMPACT-AND-SUSTAINABILITY.md` | Who in Al Dhafra gains; how it keeps running (Impact, Sustainability). |
| `doc/AI-TOOLS.md` | AI tools used. |
| `doc/PITCH-DECK-OUTLINE.md` | 8-slide pitch outline and 3-minute demo script. |
| `doc/MILESTONE-3-CHECKLIST.md` | Checklist for 15 December. |
| `doc/FINAL-SUBMISSION-CHECKLIST.md` | Checklist for 19 December. |
| `doc/PARTNERSHIP-REQUEST-TEMPLATE.md` | Optional partnership request (English / Arabic). |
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
