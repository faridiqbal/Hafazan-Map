# Hafazan map

A one-screen tracker for Quran memorization (hafazan). Open `index.html` in a browser; no build step.

- **Map**: all 114 surahs grouped by juz, with a progress bar for each, plus a juz ribbon and an overall percentage.
- **Ayah grid**: select single ayat or a range, then set the status: Not yet, Vague, Fair or Strong.
- **Today's review**: vague and overdue ranges come first. Recite each one, then rate it.
- Review spacing: vague every 2 days, fair every 7, strong every 21.
- Data is saved in the browser (localStorage). Use Backup to copy or restore a JSON backup.

## Motivation
"Your journey" band: daily streak, today's goal (due reviews plus new ayat, goal adjustable), ayat strengthened this week, projected finish date, a 12-week activity calendar, next milestone, and a rotating hadith on revising the Quran. A message appears when you complete a surah or juz.

## Reader
Select ayat to see the Arabic (Uthmani Hafs) with an English (Saheeh International) or Malay (Abdullah Muhammad Basmeih) translation. **Test me** hides the Arabic so you can recite from the translation, then tap to check.

Text is bundled in `quran/<surah>.json`, built from the open dataset at github.com/fawazahmed0/quran-api (sources: Tanzil, King Fahd Complex). If those files can't be loaded, the page falls back to api.alquran.cloud. Serve the folder over HTTP (for example `python3 -m http.server`); opening `index.html` directly from disk will block the file loads.

## Play mode (`#play`)
A game view over the same data, switched from the header.
- **Garden**: each surah is a plant (seed → sprout → young tree → fruit tree). It droops when ayat are due for review.
- **Today's tasks**: water drooping plants (3 correct answers on fading ayat), play one 5-question round, plant at least 1 new ayah.
- **Recall games**: What comes next?, Fill the missing word, Put the ayat in order. A correct answer on a due ayah raises it one level; a miss lowers it one level (never below vague). No lives or penalties.
- **Planting**: read 3 times, recite from memory, then the ayat are saved as vague.
- **Stars, weekly target (5 days) and badges**. A rest reminder appears after 15 minutes.
