# Ubike

I kept walking to YouBike stations in Taipei that turned out to be empty, so I built this. It's a phone app that shows where bikes and free docks are right now, and how full each station will probably be over the next 36 hours. It only looks at regular bikes and ignores e-bikes.

<p>
  <img src="docs/screenshots/phone-today.png" width="200" alt="Today screen with the next trip and when to leave">
  <img src="docs/screenshots/phone-find.png" width="200" alt="Find a bike with distance and direction">
  <img src="docs/screenshots/phone-future.png" width="200" alt="Forecast slider with risky areas in red">
  <img src="docs/screenshots/phone-map.png" width="200" alt="Map of stations colored by available bikes">
</p>

## What it does

- Shows my next usual trip, when I have to leave, and which station to pick up and return the bike at
- Finds the nearest bikes or free docks with walking time, a compass arrow and a guess of how many will be left when I get there
- Vibrates if my station empties while I'm walking there and points me to the next one
- Has a Future tab with a slider over the next 36 hours, where red areas mean I'll probably find 3 bikes or fewer (or 3 free docks or fewer)
- Has a map of all stations and a small ride log that works out what each ride cost
- Keeps my places and rides on the phone

The forecast learned from about 8 million real trips in May 2026 and adjusts for rain and holidays. It's good for the next few hours. Further out it shows the usual pattern, and it tends to underestimate stations that are empty all the time.

## How to run it

- Set it up once with `python3 -m venv .venv && .venv/bin/pip install -e .`
- The phone app works without a server. Run `.venv/bin/python scripts/deploy_static.py --build` and put the `deploy/static-build` folder on any static host (from the root, not a subfolder). Open it in Safari and add it to the home screen.
- With a server on your computer you also get the last 24 hours per station, heatmaps and weather station data. Start it with `.venv/bin/python -m ubike serve` and open `http://localhost:8000/app/` with the key it prints.
- To use the server from your phone, run `scripts/phone.sh` in a second terminal and scan the QR code it shows.
- For weather station data, copy `.env.example` to `.env` and add a free key from the Central Weather Administration.
- If you want the server running all the time, `deploy/vm/push.sh` sets it up on a free cloud VM.

The data comes from Taipei's open YouBike data, Open-Meteo, the Central Weather Administration and OpenStreetMap. I'm not affiliated with YouBike or the city of Taipei. The code is MIT licensed.
