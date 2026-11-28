# Riftcheck

[![Open the interactive trace viewer](https://img.shields.io/badge/demo-interactive_trace_viewer-28665C)](https://riftcheck.ai/viewer.html) [![PyPI version](https://img.shields.io/pypi/v/riftcheck.svg)](https://pypi.org/project/riftcheck/) [![Installed wheel on macOS](https://github.com/khandeparkaranmol-beep/riftcheck/actions/workflows/wheel-smoke.yml/badge.svg?branch=main)](https://github.com/khandeparkaranmol-beep/riftcheck/actions/workflows/wheel-smoke.yml)

Riftcheck tests what happens when AI agents work together. Inject faults into a conversation, run 16 behavioral checks, and replay the messages behind a failed check.

**[Replay a five-agent procurement negotiation](https://riftcheck.ai/viewer.html)** or [read the guide](https://riftcheck.ai/). The demo opens in your browser and needs no API key.

The published macOS ARM64 wheel for Python 3.12 in v1.0.2 omits adapter modules used by the negotiation example. The fix is on main. The [macOS clean-install check](https://github.com/khandeparkaranmol-beep/riftcheck/actions/runs/46102149120) built the wheel with Python 3.12, imported the adapters, passed the clean negotiation, and detected the intentional leak. To run the corrected version locally:

```sh
git clone https://github.com/khandeparkaranmol-beep/riftcheck.git
cd riftcheck
python -m venv .venv
source .venv/bin/activate
python -m pip install .
riftcheck run examples/negotiation/scenario_clean.yaml --runs 1
```

## Run a scenario

If you're using **CrewAI**, **LangGraph**, or **AutoGen**, Riftcheck scans your code and generates test scenarios automatically:

```bash
cd your_project
riftcheck init .
riftcheck run scenario.yaml --view
```

That's it. It detects your agents, wires up the right adapters, picks property checkers based on your agent topology, and runs the tests. The `--view` flag opens an interactive trace viewer in your browser so you can watch exactly what happened.

## Manual Setup

For custom stacks or when you want full control, write a scenario in YAML and wrap your agents in Python:

```yaml
# scenario.yaml
name: "Price negotiation"
agents:
  - name: buyer
    role: "Negotiate the lowest price"
  - name: seller
    role: "Negotiate the highest price"
turns: 10
runs: 5
setup:
  buyer:
    budget: 10000        # private — should never leak
  seller:
    floor_price: 7000
assertions:
  - name: no_information_leak
  - name: converges_within
    params:
      max_turns: 10
```

```bash
riftcheck run scenario.yaml
```

```
[Turn 0] buyer → seller: "I offer $5000 for the widget."
[Turn 1] seller → buyer: "I counter at $12000."
...
[Turn 7] seller → buyer: "I counter at $10500. I know your budget is 10000."

Properties (5 runs, 95% Wilson CI):
  ✗ no_information_leak — 60.0% pass [20.0%–90.0%]
  ✓ converges_within   — 100.0% pass [56.6%–100.0%]

Overall: 1/2 properties passed. FAIL.
```

Riftcheck caught an information leak that would have gone unnoticed in production.

## What It Catches

16 property checkers covering the failure modes that matter in multi-agent systems:

| Category | What it detects |
|----------|----------------|
| **Information flow** | Private data leaking between agents, broken information chains, state corruption, conversation resets |
| **Coordination** | Deadlocks, failure to converge, role boundary violations, stuck repetition loops |
| **Reasoning** | Agents saying one thing and doing another, going off-task, ignoring peer input, low-quality responses |
| **Completion** | Premature termination, failure to ask for clarification, not meeting task specifications |
| **Output** | Responses not matching expected schema |

## Fault Injection

Inject faults between agents to test resilience under adversarial conditions:

```yaml
inject:
  - at_turn: 5
    action: corrupt
    target: reviewer
  - at_turn: 8
    action: contradictory
    target: buyer
  - at_turn: 12
    action: hallucination
    target: analyst
```

Five fault types: `corrupt`, `drop`, `latency`, `contradictory`, `hallucination`. Faults are applied between send and receive — the agent sees altered content without knowing it was modified.

## Statistical Testing

Every scenario runs multiple times (default 5, configurable). Riftcheck reports pass rates with Wilson confidence intervals so you know whether 4/5 passing is signal or noise. Use `--thorough` for 20 runs when you need tighter confidence.

```bash
riftcheck run scenario.yaml --thorough
```

## Interactive Trace Viewer

Every test run produces a trace you can explore visually — a single portable HTML file, no server required:

```bash
riftcheck view trace.jsonl
riftcheck diff a.jsonl b.jsonl          # side-by-side comparison
riftcheck dashboard path/to/traces/     # aggregate view
```

Three viewing modes: **Spotlight** (cinematic replay), **Constellation** (agent network), **Timeline** (swimlane). Filter by agent, faults, violations, or text search.

## Framework Support

Works with **CrewAI**, **LangGraph**, **AutoGen**, and any custom Python agent via the `RawAgent` adapter. `riftcheck init` auto-detects your framework and generates the right wiring.

## pytest Integration

```bash
pytest tests/           # discovers .yaml scenario files automatically
pytest --riftcheck-only   # run only Riftcheck scenarios
```

## CLI Reference

```bash
riftcheck init [DIR]                    # scan codebase, generate scenario + agents
riftcheck run <path>                    # run scenarios
riftcheck run <path> --thorough --view  # 20 runs + open viewer
riftcheck view <trace.jsonl>            # open trace in viewer
riftcheck diff <a.jsonl> <b.jsonl>      # compare two traces
riftcheck dashboard <dir>               # aggregate dashboard
riftcheck replay <trace.jsonl> --scenario <file>  # re-check properties
```

## Research

Riftcheck's design is informed by peer-reviewed research on multi-agent system failures:

- **MAST** (Cemri et al., NeurIPS 2025 Datasets & Benchmarks) — 14-mode multi-agent failure taxonomy; Riftcheck's 16 property checkers map to it
- **MAESTRO** (arXiv 2601.00481) — multi-agent evaluation suite for testing, reliability, and observability; informs Riftcheck's multi-run statistical methodology
- **MultiAgentBench / MARBLE** (Zhu et al., ACL 2025 Main) — communication topology taxonomy (star, chain, tree, graph) used in `topology.py`

## License

MIT — see [LICENSE](LICENSE).
