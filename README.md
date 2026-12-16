# Lift log (web app)

The standalone build of Lift log, John's workout logger for the machines at Capitola Mill in Marshall, NC, served with GitHub Pages.

- **Data:** saved in each browser's own storage. Nothing syncs between devices and nothing is sent anywhere.
- **Moving data:** History > Your data > Export saves a backup file. Import on another device adds it there.
- **Phone:** open the page in Safari, then Share > Add to Home Screen, so it opens like an app.

The code backup and the Claude artifact version live in the private repo `lift-log`.

## Mill Crawl (`/quest/`)

A pixel-art RPG fork of Lift log at `/quest/`: a hero with a class and a companion, a foe for every machine, loot chests, gear, a shop, weekly bounties and a mill to climb. It keeps its own data in the browser (separate from Lift log) and can bring in Lift log's workouts on the same phone with one tap. Lift log at the site root is unchanged. Source and build script are kept with John's Claude project files.
