# Capitol Ledger

Capitol Ledger is a responsive public-records browser for exploring a snapshot of the current U.S. congressional roster.

## Pages

- `index.html` — home page and searchable congressional directory
- `guide.html` — how to search and interpret the directory
- `about.html` — project purpose and data limitations
- `sources.html` — dataset, official records, and image credits

## Run locally

Serve the project directory over HTTP so the home page can fetch `members.json`:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Data and image credits

The roster snapshot is credited in `members.json` to the [unitedstates/congress-legislators project](https://github.com/unitedstates/congress-legislators), licensed CC0. The Capitol illustration in `assets/capitol-illustration.svg` is original artwork created for this project. See the [Sources page](sources.html) for details and links to official records.