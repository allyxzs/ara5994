# Rural Energy & Autonomy Curator · ARA 5994

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5994/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5994/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Rural Energy & Autonomy Curator logo">

**Organizer for firewood, stove and wood oven.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Organizer for firewood, stove and wood oven. The demo is offline and deterministic: same input, same output, every time.

- Rank by the property you actually have: your soil, water, seasons and notes on this device beat any generic list, and farm data stays private.
- Sun, wood and biogas each have a season: measure consumption first, then size the system to the property you have.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59940> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (energy tasks)** = `66.0`
- **Already ranked** = `16.5`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `9.0`

Outputs:

- **Still to rank**: `49.5`
- **Needed per week**: `5.5`
- **Projected ranked**: `34.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5994 demo
Rural Energy & Autonomy Curator
{"agent": "ara5994", "name": "Rural Energy & Autonomy Curator", "inputs": [66.0, 16.5, 2.0, 9.0], "result": [49.5, 5.5, 34.5, 25.0]}
$ ./bin/ara5994 calculate 66.0 16.5 2.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5994","port":59940}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. Sun, wood and biogas each have a season: measure consumption first, then size the system to the property you have.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
