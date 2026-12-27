# Clothing Upcycling Guide · ARA 4878

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4878/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4878/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Clothing Upcycling Guide logo">

**Interactive clothing upcycling guide with educational guidance, myths and truths and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive clothing upcycling guide with educational guidance, myths and truths and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Teach the first sewable step, not the whole garment: beginners learn by finishing one seam well, with the guide open beside the machine.
- Upcycle from the strongest fabric, not the prettiest print: map stains and thin spots first, then let the old seams suggest the new garment.
- Progress is information, not pressure: a slower sewing week is data for the plan, and rest for hands and eyes comes before speed to the fitting.
- Everything stays on this device: export a local JSON backup you control; nothing about your wardrobe, body measurements or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:48780> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Topics to learn (upcycled garments)** = `22.0`
- **Topics already covered** = `5.5`
- **Topics per week** = `1.0`
- **Weeks of study** = `6.0`

Outputs:

- **Topics left**: `16.5`
- **Needed per week**: `2.75`
- **Projected covered**: `11.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4878 demo
Clothing Upcycling Guide
{"agent": "ara4878", "name": "Clothing Upcycling Guide", "inputs": [22.0, 5.5, 1.0, 6.0], "result": [16.5, 2.75, 11.5, 25.0]}
$ ./bin/ara4878 calculate 22.0 5.5 1.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4878","port":48780}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your wardrobe and body measurements never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and body measurements stay on this device only. Respect pattern and design copyright; use commercial patterns under their licence. Upcycle from the strongest fabric, not the prettiest print: map stains and thin spots first, then let the old seams suggest the new garment.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (48xx · Fashion, Textiles & Clothing).
