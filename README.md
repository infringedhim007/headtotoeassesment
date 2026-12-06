# UMass Boston Nursing: Head-to-Toe Assessment Practice App

A virtual patient for practicing the head-to-toe physical assessment out loud, anytime, without a partner. You talk to a 3D patient the way you would at a check-off. The app listens, grades every step against the Head-to-Toe Assessment Guide, and shows you exactly what you said, what you missed, and how your time went.

**Open the app:** https://infringedhim007.github.io/headtotoeassesment/

> Independent study tool made for a UMass Boston nursing student. Not affiliated with, endorsed by, or an official resource of the University of Massachusetts Boston or its College of Nursing and Health Sciences. Always follow your instructors, course materials, and clinical guidelines.

---

## Features

- **3D virtual patient:** sits, reclines to 45°, lies supine, and stands as you position them. Acts out the movements you call (range of motion, face and eye tests, deep breaths, gait, Romberg) and lights up each body area as you assess it.
- **Graded by voice:** every key finding in the Assessment Guide is worth a point, graded live as you speak.
- **Pass/fail like a check-off:** passing is **90% or higher with every ♥ critical safety step done**. Missing any ♥ step is an automatic fail.
- **9 critical ♥ safety steps:** hand hygiene, name and DOB, privacy/draping, general survey, thorax, breath sounds (front and back), carotid pulses, and Romberg.
- **30-minute timer** with Pause/Resume and automatic grading at 0:00.
- **Any order:** sections can be done in whatever order you choose.
- **Your own wording:** clinically equivalent wording gets credit, like a tester would give it (“no crackles or wheezes,” “2+ and equal on both sides,” “PERRLA”). The Debrief shows the guide’s exact wording so you can still learn it. Turn on **Exact wording only** for word-perfect practice.
- **Misheard medical words:** if dictation misspells a term (sclera, nystagmus, uvula, exudate, Romberg…), the app recognizes what you meant.
- **Debrief:** replays your exam in your own words. Green is earned, amber is partly said (with the missing words), and red is what you skipped, shown where it belongs in the guide.
- **Drill mode:** practice one section at a time (Cardiac, Shoulders, Eyes…) with a short timer. Your weakest sections are marked ★ Needs work.
- **Pace tracking:** an On pace / Ahead / Behind badge during the exam, compared with your best run, plus a time-per-section breakdown afterward.
- **Progress:** score history, a pass/fail chart, and a strength bar for every section with one-tap drills.

## How to use

### One-time setup (iPhone)
1. Open the link in **Chrome** (works best) and save it with **⋯ › Add to Bookmarks**.
2. Turn on dictation: **Settings › General › Keyboard › Enable Dictation**.
3. Use a quiet room. Background talking gets typed into your answer.

### Taking the exam
1. Choose **Full exam · 30 min** or **Drill one section**.
2. Tap **Start exam**. The keyboard opens with the patient above it.
3. Tap the **🎤 on the keyboard** (bottom right) and talk to the patient. If dictation stops after a pause, tap the 🎤 again; your words stay in the box.
4. **Say your actions out loud** (“I’m performing hand hygiene,” “I’m checking your carotid pulses one at a time”). The app can only grade what it hears.
5. Use **Pause** if the mic or dictation acts up, then **Resume**.
6. Tap **Finish & grade**, or let the timer end the exam.

### On a Mac
Open the link in Chrome or Safari, click in the text box, and press the **🎤 key** (or **Edit › Start Dictation**). Turn on dictation first in **System Settings › Keyboard › Dictation**.

### After the exam
- **Results › Debrief:** your words, step by step, with anything missed or reworded.
- **Results › Checklist:** every step with points. Tap **I said it** if dictation misheard you.
- **Results › Pace:** your points over time and where your time went.
- **Progress:** scores over time and which sections to drill next.

## Grading rules

| Rule | Detail |
|---|---|
| Points | One point per key word or finding in each line of the Assessment Guide |
| Passing score | 90% or higher |
| Critical ♥ steps | All 9 must be said; missing any one is an automatic fail |
| Order | Any order is accepted |
| Wording | Clinically equivalent wording is accepted, unless Exact wording only is on |
| Cranial nerves | Graded by number only; nerve names aren’t required |
| Range of motion | “Without pain or limitation” isn’t scored |
| Drills | Practice only; they don’t count toward pass/fail |

## Privacy

- No account, no sign-in, no tracking.
- Scores and history are saved **only on your own device** (browser storage). Your iPhone and Mac keep separate histories. Use **Clear results** and **Clear history** to erase them.
- Speech is turned into text by your phone’s or computer’s built-in dictation, under Apple’s or Google’s settings. The app itself never records or uploads audio.

## Updating the app

The whole app is a single file, `index.html`. To update it: open this repository, choose **Add file › Upload files**, drag in the new `index.html`, and click **Commit changes**. The live site updates in about a minute; reload the page to get it.

## Technical notes

- One self-contained HTML file: HTML, CSS, and JavaScript, plus [three.js](https://threejs.org/) (r158) from a CDN for the 3D patient.
- Hosted free on GitHub Pages.
- Grading runs entirely in the browser (about 20 ms per update). Before each release it’s checked against the full guide: every step left out gets zero, every key word removed costs its point, every ♥ step left out fails, plus random section orders, reworded findings, and misheard medical words.

## Credits

Built by Mark Kloetzer for Sarah, to practice the head-to-toe assessment anytime. The Assessment Guide content is Sarah’s own study sheet, graded word for word.

You got this. ♥
