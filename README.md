# teletype

Weather, printed like a 1970s wire bulletin.

**Live:** https://obsidianepoxy.github.io/teletype/

## What it does

Type a city and the page prints a bulletin: the current reading, the next twelve hours, a three-day
outlook, and a red stamp that says BULLETIN ENDS. It remembers the last city you looked up.

## How it works

One HTML file. No build, no dependencies. Geocoding and forecast come from Open-Meteo, which needs
no key and answers straight from the browser — nothing of mine sits in between.

## Run it

Open `index.html`, or `python3 -m http.server` and visit localhost.

## License

MIT
