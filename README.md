# teletype

Weather printed like a wire bulletin — on a page with a sky that changes.

**Live:** https://obsidianepoxy.github.io/teletype/

## What it does

Type a city and it prints the reading, the next twelve hours and a three-day outlook. The
wallpaper behind the panel is picked from the sky: day, night, rain, or rainy night. The last
city you looked up is remembered.

## How it works

One HTML file, no build step, no dependencies. Geocoding and forecast come from Open-Meteo
(no key, answers straight from the browser). The four backgrounds are public-domain / CC0 /
CC BY photos from Wikimedia Commons, credited in the footer.

The animated 88×31 buttons at the bottom are in `assets/badges/` — the fonts are the IBM VGA
8x16 face from VileR's Oldschool PC Font Pack (CC BY-SA 4.0).

## Run it

Open `index.html`, or `python3 -m http.server` and visit localhost.

## License

MIT
