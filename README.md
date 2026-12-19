# Pipe Support Design: "Cursor for pipe supports"

**An engineer sends a plain piping layout with no supports on it. Back comes a calculated support layout: every hanger, spring hanger, guide, anchor and slide, with its load, size and the code rule behind it. The aim is fewer supports than the 10-ft rule of thumb wherever the calcs allow, with the saving shown. Hand-off files load into the engineer's own stress software (such as CAESAR II) to re-run, check and stamp.**

> "This must be correct. Errors could lead to fatalities." We sell peace of mind.

> This is a case study. The product is in private development, so the source code stays private. Everything below comes from the real repository: its rules, its numbers and its validation log.

## The problem

Most everyday building piping (heating hot water, chilled water, condenser water, low-pressure steam) is never actually calculated. Supports go in by rule of thumb, which wastes material where they aren't needed and misses loads where they are. Calculating it properly is slow, careful hand work. An engineer reads the piping drawings, works out thermal growth, pressure thrust and weight for every run, sizes springs and loops, places supports, and writes a calc package for review. One mistake can mean a failed anchor or a cracked joint. Generic AI can't be trusted to "just do the math", because a confident wrong number in a stamped calc package is worse than no tool at all.

## The rules I built it on

These come straight from the project's agent instructions, and they outrank convenience.

1. **The math is deterministic.** AI may read drawings and propose network values, which a human confirms. Every number computed after that comes from plain, tested code, never from a model. AI may explain results; it never produces them.
2. **A human approves the inputs first.** A calculation runs only on a confirmed pipe network.
3. **Every result is traceable.** Each support names the rule and the inputs behind it. A support without a reason is a bug.
4. **Code data is edition-aware.** Every rule carries its code, edition and paragraph (ASME B31.1 first, B31.9 kept). Licensed tables are loaded from the user's own files and never committed.
5. **Pure core.** The extractor and the calc engine are framework-free Python libraries with no network, database or AI imports. Anything that calls out is an adapter.

## How it's checked: validation that is designed not to fool me

The calc engine is checked against references its authors never saw, under rules registered **before** any comparison was run:

- **Blind references.** A separate agent re-derives the values from the spec in a sparse checkout with no engine code. The values are committed first, and a third agent does the comparison.
- **An independent solver.** A finite-element model (PyNite) checks loads that statics fixes, within ±2%.
- **Published worked cases** from industry and government sources (HPAC, USACE, Hyspan and others), within ±3%.
- **Physics invariants** as property tests (Hypothesis): equilibrium, symmetry, scaling, limiting cases.
- **Planted errors.** Deliberately broken designs that the engine must flag. CI fails on any miss, or on any false alarm on a clean design.
- **A second outside solver and random stress tests.** PSI runs on the same networks, and a seeded generator builds a few hundred random building networks (NPS 1–12, loops, risers, branches) to hunt for failures.
- **A fail is never tuned away.** It starts a learn-and-improve loop: diagnose, research prior art, make a general fix justified in physical units, then get a fresh review.

**Latest result on the committed cases: 275 compared values, 0 fails.** 126 pass inside their band. 149 differ for a stated reason a reviewer can check by re-running the row with that one cause removed, and a direction audit confirms the engine sits on the conservative side. Published worked cases (HPAC, USACE, Hyspan, ETB) agree within 1%.

Being honest about the gaps is part of the result. The log records where the engine disagrees with a published loop schedule (it sizes larger, conservative loops), which published cases it can't handle yet, and which questions need a professional engineer. Those go to a PE question list worded "We assumed X, which raises Y by Z%. Would you do X here?", never decided silently.

## Who does what

AI reads the drawing, runs the steps and explains the results. The deterministic engine computes every number. A licensed PE confirms the input and signs the output. The tool is never sold to contractors as a final design. Each value read from a drawing is tagged READ, INFERRED or ASSUMED, with the sheet and note it came from, so the engineer can see exactly what to check.

## Reading drawings

Turning DXF and vector-PDF drawings into a pipe network is scored against ground truth from a synthetic drawing generator. Every rule change must pass a leave-one-sheet-out check, and a sealed holdout set is scored only at each freeze. Researching how others detect double-line pipe (instead of tuning a threshold) took one drawing region from **0.000 to 0.713**.

## How I build it with agents

- Work arrives as tickets, each marked **AFK** (an agent can finish it alone) or **HITL** (it needs a human decision).
- Coding agents work test-first in isolated worktrees. A task counts as done only when its report states the real exit code of the full check (Ruff, strict pyright, pytest). Hooks enforce it.
- Before a human is asked anything, an agent does a ~30-minute cited research pass and saves it to `docs/research/`.

**554 commits, 80 merged PRs and 78 finished tickets so far.**

## Stack

Python 3.13 · uv workspace · pytest + Hypothesis · Ruff · pyright (strict) · ezdxf · pypdfium2 · PyNite (validation only) · FastAPI · React + TypeScript (in progress) · GitHub Actions

## Status

The engine produces a full review package for risers and horizontal runs, including reducers and branch tees: a calc report, a support schedule, an anchor-load table, a run schematic and a PCF hand-off. The first acceptance jobs are public drawings (Rockford IFB 23-15 heating-water main, CU Anschutz Fitzsimons heating riser), followed by everyday drawings from a practising-engineer adviser.

*Interested in early access, or a practising piping engineer willing to review outputs? → abin3669@gmail.com*
