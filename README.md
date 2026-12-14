# Karlion Fitness

A one-file web app for training at home with adjustable dumbbells (3 kg plates, 12 plates), built for lean muscle gain.

- **Today:** finds today's session (Mon, Tue, Thu, Fri) or shows the rest-day screen. Each exercise shows sets × reps, the weight, how many plates to load, set boxes to tick, a rest timer and a "How to?" form guide. A 45-minute workout timer and a progress bar run on top.
- **Plates:** slider from 6 to 18 kg that draws the dumbbell and tells you how many plates go on each side.
- **Progress:** Monday weigh-ins, a 12-week chart against a lean-gain lane (0.25–0.5 kg a week), workouts, sets and training streak, and a weekly check on whether you are gaining too slowly or too fast.
- **Food:** a Kenyan meal plan (about 120 g protein a day) with meal ticks, water glasses and a sleep check.

Everything is saved in the browser (localStorage). No login, no server.

## Run it

Open `index.html` in any browser. It loads Tailwind and the fonts from cdn.jsdelivr.net, so it needs internet the first time.
