# Geometry Shapes Visual Builder · ARA 3327

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Builds polygons visually: perimeter, area, copies and diagonal at any scale.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Builds polygons visually: perimeter, area, copies and diagonal at any scale. The demo is offline and deterministic: same input, same output, every time.

- Doubling the side quadruples the area — scale with respect.
- Perimeter grows in a line, area grows in a square.
- The margin covers cutting, spacing and one honest mistake.
- Draw it on graph paper once; your eye learns faster than the formula.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:33270> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Side / radius** = `5.0`
- **Copies to build** = `4.0`
- **Scale (%)** = `100.0`
- **Margin (%)** = `10.0`

Outputs:

- **Perimeter (one)**: `31.42`
- **Area (one)**: `78.54`
- **Total area with margin**: `345.57`
- **Diagonal**: `7.07`

```console
$ ./bin/ara3327 demo
Geometry Shapes Visual Builder
{"agent": "ara3327", "name": "Geometry Shapes Visual Builder", "inputs": [5.0, 4.0, 100.0, 10.0], "result": [31.42, 78.54, 345.57, 7.07]}
$ ./bin/ara3327 calculate 5.0 4.0 100.0 10.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3327","port":33270}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a playful learning aid: formulas are exact for the model shown (arithmetic steps, quadratic pattern fit, square/circle geometry), but real-world patterns can break the model. Probability here is for dice, coins and classroom play — never betting advice. Check surprising results by hand; that is where the learning is.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
