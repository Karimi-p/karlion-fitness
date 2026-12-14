# Karlion Fitness

A phone-first web app for building lean muscle at home with adjustable dumbbells (3 kg plates, 12 plates, 18 kg max per dumbbell). Installs to the home screen and works offline.

## What it does

- **Today:** finds today's session (Mon push, Tue pull, Thu legs, Fri full body + arms) or shows the rest-day screen. Log every set with reps and a tick, see what you did last time, get a "add a plate" suggestion when you hit the top of the rep range, and get a 🏆 when you beat your best. Auto rest timer, 45-minute workout timer, screen stays on, form guide with a demo link for every exercise.
- **Deload:** every 7th week drops to 2 sets per exercise.
- **History:** 12-week calendar, muscle recovery, hard sets per muscle this week, a strength chart per exercise (estimated 1-rep max) and every past workout.
- **Progress:** Monday weigh-ins against a lean-gain lane (0.25–0.5 kg a week), a weekly verdict on whether to eat more or less, monthly body measurements, totals and records.
- **Food:** Kenyan meal plan with protein and calorie rings (≈120 g protein, ≈2,800 kcal), quick-add for common foods, water and sleep.
- **Plates:** plate calculator, program notes, settings, backup download and restore.

All data stays in the browser (localStorage). No login, no server.

## Run it

Open `index.html`, or deploy the folder as a static site. Tailwind and the fonts load from cdn.jsdelivr.net and are cached by the service worker for offline use.
