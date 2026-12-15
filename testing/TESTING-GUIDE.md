# Testing guide – Milestone 3

**Goal:** at least **2 real people** try TripMate **themselves** (in person or remotely), we record the working core being used, and each tester gives **written feedback** saying who they are and how they relate to the problem.

**Testers can be anyone in the UAE who genuinely tried the work.** The Liwa International Festival runs from 11 December 2026 to 2 January 2027, so visitors and local businesses are in Liwa now.

**Strongest testers:** people from Al Dhafra, people who have visited or plan to visit the Liwa Festival, families who plan trips, international visitors, or a local business owner (for the partner portal).

---

## Before the session (5 minutes)

- [ ] Open the live prototype link on the tester's own phone or laptop: `https://<your-github-username>.github.io/<repository-name>/`
- [ ] Ask permission to record the screen (and their voice, if they agree), and tick the consent boxes in the feedback form. Avoid filming faces, names or phone notifications. If they do not want to be recorded, record a team member repeating the same steps instead and note this in the feedback file.
- [ ] Start screen recording:
  - **iPhone:** Control Centre → Screen Recording (hold to turn the microphone on).
  - **Android:** Quick Settings → Screen recorder.
  - **Laptop:** Windows `Win + Alt + R` (Xbox Game Bar) or Mac `Shift + Cmd + 5`.
  - **Remote:** a Zoom / Google Meet / Teams call with the tester sharing their screen, recorded.
- [ ] Tell the tester: *"We are testing the website, not you. Please think out loud. There are no wrong answers."* (العربية: «نحن نختبر الموقع وليس أنت. فكّر بصوت مرتفع، ولا توجد إجابات خاطئة.»)

## Tasks for the tester (10–15 minutes)

Give the tasks one at a time. Do not help unless they are completely stuck; write down where they hesitate.

1. **Plan a real trip.** "Imagine you are planning a trip to Al Dhafra or the Liwa Festival with the people you would really go with. Use the website to get a plan." *(working core)*
2. **Check the plan.** "Does this plan suit your group? Is anything missing or wrong?"
3. **Change one stop.** "Find one stop you don't like and replace it."
4. **Budget.** "Is the plan within your budget? Where can you see that?"
5. **Language.** "Switch the website to the other language and back."
6. **Passport.** "Go to Beyond the Festival and collect a stamp in the Dhafra Passport. What do you think it is for?"
7. *(Optional, business owners)* "Open the partner portal from the bottom of the page and add a seasonal offer."

## After the session (5 minutes)

- [ ] Ask the tester to fill in [`tester-feedback-template.md`](tester-feedback-template.md) **in their own words** (or fill it in together and read it back to them to confirm).
- [ ] Save it as `testing/tester-1.md`, `testing/tester-2.md`, …
- [ ] Note the time it took to reach an itinerary.
- [ ] Thank them. Write only their **role**, never their name or contact details (organisers' rule: remove names before submitting).

## After all sessions

- [ ] Summarise the top problems and what we changed in `testing/FINDINGS.md`.
- [ ] Make the **short recording** for the submission (see below).
- [ ] Add the video link to `README.md`.

---

## The short recording (1–2 minutes)

Use the best real tester recording, trimmed, or record a clean run that shows the working core. Suggested flow:

| Time | Show |
|---|---|
| 0:00–0:10 | Home page: the two options; choose **Plan my trip with TripMate** |
| 0:10–0:40 | Answer the questions (group, ages, days, departure city and time, budget, interests, a note) |
| 0:40–1:10 | The generated itinerary: reasons, costs, drive times, budget within limit, local businesses |
| 1:10–1:25 | **Swap this stop** and watch the budget update |
| 1:25–1:40 | Switch to Arabic |
| 1:40–2:00 | Dhafra Passport scan, then the partner portal and a seasonal offer appearing for visitors |

Upload to **YouTube (Unlisted)** or **Google Drive (Anyone with the link can view)**, then test the link from a phone while signed out.
