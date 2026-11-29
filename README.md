# Guess the place

`street.html` is a geography-guessing game on live Google Street View: you are dropped at a random spot with official coverage, can move around like in Street View, then pin your guess on a world map. Five rounds, 5,000 points each, scored by distance.

`index.html` is the bundled-photo edition and needs no key.

## Run

```
node serve.js
```

Open http://localhost:8125/street.html (the server binds to 127.0.0.1:8125 only).

## API key

Create `config.local.js` next to `street.html` (it is git-ignored; `config.example.js` shows the format):

```js
window.GT_CONFIG = { googleMapsKey: "YOUR_KEY" };
```

Or skip the file: with no key configured, the start screen has a "Google Maps API key" field and a "Save on this device" button (kept in this browser's localStorage; "Forget key" removes it).

In Google Cloud:

- Enable the **Maps JavaScript API**. Enable the **Geocoding API** too if you want place names ("Near ...") on the result panel; without it the game falls back to the country.
- Restrict the key to the HTTP referrer `http://localhost:8125/*`.

## Cost

Each round loads one Street View panorama, and the map loads once per visit (one map is reused for guessing, results and the summary). Both are billed under Google Maps Platform pricing after its free monthly usage, and reverse geocoding on the result panel is a separate small charge. Set a quota or budget alert in Google Cloud.

## Notes

- Locations come from `data/sv-coverage.json` (countries with official coverage, checked 2026-11-17) and are found live with the Street View service, so nothing is pre-selected.
- Movement settings: Move (arrows and click-to-go, with Back to start and Undo step), Look around, Fixed view.
