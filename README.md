# Zugbench

**The all-in-one workbench for building and testing UCI chess engines: SPRT matches, automated perft bisection, UCI compliance checks, a 2-minute Elo estimator, a headless CLI, and a drop-in GitHub Action.**

[CI](https://www.google.com/search?q=https://github.com/iman-zamani/zugbench/actions/workflows/ci.yml)
[Release](https://www.google.com/search?q=https://github.com/iman-zamani/zugbench/releases)
[Downloads](https://www.google.com/search?q=https://github.com/iman-zamani/zugbench/releases)

C++17 · GPL-2.0 · Windows, macOS, Linux



## Why use it?

Most chess GUIs are built for playing; most engine-testing tools are CLI-only. Zugbench puts your entire engine development loop in one native app—and ships the same checks as `chess-cli` and a GitHub Action for CI:

- **Find move-generator bugs in seconds:** Automated **perft bisection** diffs your engine's `go perft` against a verified generator, walks down to the exact failing FEN, and names the missing or illegal moves.
- **Catch UCI protocol bugs before users do:** **13 automated compliance checks** (handshake, `isready` during search, `stop`, `go` modes, mates, no legal moves, ponder, time management) with explanations and raw engine logs.
- **Measure strength in minutes or full games:** A cross-validated **2PL IRT position-based Elo estimator** (CCRL Blitz scale) plus **Elo from games** against Stockfish 11's `UCI_Elo` levels (1350–2850).
- **Run parallel SPRT & tournaments:** Colour-swapped EPD/PGN book pairs, match / round-robin / gauntlet modes, resign / draw / Syzygy adjudication, pentanomial counts, GSPRT (`fastchess` conventions), LOS, a "dev vs base" preset, and resumable runs.
- **Automate everything in CI:** Drop a 5-line **GitHub Action** into your engine repo to run `uci-check`, `perft`, `sprt`, or `elo-estimate` on every push.



## Add to your engine's CI in 5 lines

```yaml
- uses: iman-zamani/zugbench@v1.3.0
  with:
    engine: ./my-engine
    checks: uci-check,perft
```

Every `chess-cli` subcommand supports `--json` and returns non-zero exit codes when a check fails or an SPRT accepts H0:

```bash
chess-cli uci-check --engine cmd=./myengine
chess-cli perft --engine cmd=./myengine --depth 4
chess-cli perft-bisect --engine cmd=./myengine --fen "<FEN>" --depth 5
chess-cli sprt --engine cmd=./dev name=dev --engine cmd=./base name=base --tc 10+0.1 \
               --book book.epd --random --concurrency 4 --elo0 0 --elo1 5
chess-cli elo-estimate --engine cmd=./myengine --quick
chess-cli elo-games --engine cmd=./myengine --tc 60+0.6 --games 300
```

See [docs/github-action.md](https://www.google.com/search?q=docs/github-action.md) for full workflow options, or run `chess-cli help`.

## How it compares

Out-of-the-box capabilities as of late 2026 (corrections welcome):

| Feature | Zugbench | Arena | Cute Chess | fastchess | En Croissant |
|---|---|---|---|---|---|
| Graphical interface | Yes | Yes | Yes | No (CLI) | Yes |
| Windows / macOS / Linux | All three | Windows (old Linux) | All three | All three | All three |
| Parallel engine matches | Yes | No | Yes | Yes | No |
| SPRT | GUI & CLI | No | CLI (`cutechess-cli`) | Yes | No |
| Perft check & bisection | Yes | No | No | No | No |
| UCI compliance checker | Yes | No | No | No | No |
| Position-based Elo estimator | Yes | No | No | No | No |
| GitHub Action for CI | Yes | No | No | No | No |
| License | GPL-2.0 | Freeware | GPL-3.0 | MIT | GPL-3.0 |

## Quick start

Download a prebuilt binary for Windows, macOS (Apple Silicon / Intel), or Linux (`.deb`, `.rpm`, `AppImage`) from [Releases](https://www.google.com/search?q=https://github.com/iman-zamani/zugbench/releases), or build from source ([docs/building.md](https://www.google.com/search?q=docs/building.md)):

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/chess-gui
```

Open **Engines > Manage engines** to register your engine, then check the [Engine Developer Guide](https://www.google.com/search?q=docs/engine-developer-guide.md).

> **macOS first launch:** Releases are not notarized. Click **Done**, then go to **System Settings > Privacy & Security > Open Anyway**, or run `xattr -dr com.apple.quarantine "/Applications/Zugbench.app"` (and on the `chess-cli` folder if using the CLI).

## Fast Elo estimation

The position-based estimator scores your engine on calibrated test positions using a 2PL item response model anchored to CCRL Blitz (1578–3487), with a 95% confidence interval. To keep results consistent across machines, it benchmarks your CPU with bundled reference engines (Stockfish 11 and Blunder 8.0.0), pins engines to a performance core, and monitors for throttling or illegal moves throughout the run.

Cross-validation accuracy across 32 calibration engines from 9 families (CCRL Blitz 1271–3563):

| CCRL Blitz range | Engines | MAE (engine left out) | MAE (whole family left out) |
|---|---:|---:|---:|
| 2500+ | 18 | 76 Elo | 81 Elo |
| 2000–2500 | 6 | 55 Elo | 55 Elo |
| Below 2000 | 8 | 174 Elo | 249 Elo |

Ratings past 3487 report a lower bound rather than a point estimate; for measuring time management and full-game strength, use **Elo from games** (`chess-cli elo-games`). Full methodology, replay validation, and limits are documented in [docs/elo-estimator.md](https://www.google.com/search?q=docs/elo-estimator.md) and [docs/elo-from-games.md](https://www.google.com/search?q=docs/elo-from-games.md).

## Full feature set

**Engine development & diagnostics**
- **Live UCI console (`Ctrl+U`):** Inspect and send commands to every running engine.
- **Search telemetry:** Per-move depth, seldepth, nodes, NPS, hash usage, and time graphs.
- **Chess960:** Full X-FEN / Shredder-FEN, `UCI_Chess960`, matches, and perft support.

**Playing & game analysis**
- Play vs. engine or human with clocks, premoves, and pondering.
- Analysis board with MultiPV clickable lines, board arrows, eval bar, variations, comments, NAGs, and PGN import/export.
- Automated game review with move classifications (`!!`, `!`, `?!`, `?`, `??`), accuracy per side, eval graph, and annotated PGN export (`[%eval]` + NAGs).
- Board editor, custom SVG piece sets, themes, sounds, and keyboard shortcuts (`F1`).



## Documentation

- [Engine developer guide](https://www.google.com/search?q=docs/engine-developer-guide.md) — UCI checks, perft bisection, SPRT how-to
- [Elo estimator](https://www.google.com/search?q=docs/elo-estimator.md) — 2PL IRT model, CPU speed calibration, and validation results
- [Elo from games](https://www.google.com/search?q=docs/elo-from-games.md) — Rating engines against Stockfish's `UCI_Elo` levels
- [GitHub Action](https://www.google.com/search?q=docs/github-action.md) — CI workflow configuration
- [Building from source](https://www.google.com/search?q=docs/building.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

## License

GPL-2.0 — see [LICENSE](https://www.google.com/search?q=LICENSE). Third-party components and assets are listed in [docs/building.md](https://www.google.com/search?q=docs/building.md) and **Help > About**.
