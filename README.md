# hackMunich: datasheet-to-Verilog for legacy logic chips

A multi-agent pipeline that reproduces old logic chips (such as the 74138 decoder) as synthesizable Verilog. AI coding agents ([Devin](https://devin.ai)) write the RTL. Every design is then checked by simulation against a reference model of the chip, and it only passes if every possible input combination gives the correct output.

Built by Shady, Will and Emre.

## How it works

1. **Reference model.** Each chip has a Python model of its truth table in `spec/chips/`, written from its datasheet. New chips can be drafted from an uploaded datasheet PDF by a separate agent session. A draft only becomes a reference model after a person reviews and approves it.
2. **Coder.** A Devin session writes the Verilog for the chip on its own git branch. Agents run in isolated cloud VMs, so git is how they hand work to each other: each step is a commit.
3. **Verification.** `harness/check_vectors.py` compiles the design with Icarus Verilog, simulates every input combination, and compares the outputs with the reference model. A failing design goes back to the Coder, up to a fixed number of attempts.
4. **Testbench and cleanup.** Two more agent stages add test coverage and tidy the code. The full verification runs again after each one.
5. **Synthesis.** `harness/run_synth.py` maps the design onto real FPGA primitives with Yosys (iCE40 by default, ECP5 optional) and reports how many resources it uses.

Pass or fail is always decided by the simulation, never by what an agent says about its own work. No agent writes both a reference model and the RTL that is checked against it.

A FastAPI server streams the pipeline's events to a React web UI. The UI shows each agent's status, the generated Verilog, verification results, a leaderboard of attempts and a schematic view.

## Chips

| Chip | Function | Inputs checked |
| --- | --- | --- |
| 74138 | 3-to-8 line decoder / demultiplexer | 64 combinations |
| 82S100 | Programmable logic array, set up as a 16-bit address decoder | 65,536 combinations |
| SN5446A | BCD-to-seven-segment decoder / driver (drafted from its datasheet) | 128 combinations |

Chips are registered in `_KNOWN_CHIP_IDS` in `spec/registry.py`. The UI's **Reset** button empties this list so a demo can start from a blank chip menu. Approving a chip afterwards commits and pushes the registry, so if you reset during a demo, check that list before pushing.

## Repository layout

| Path | Contents |
| --- | --- |
| `spec/` | Reference models and the chip registry. Only edited by people. |
| `orchestrator/` | Pipeline, Devin API client, session limits, datasheet drafting |
| `harness/` | Simulation-based verification and Yosys synthesis |
| `server/` | FastAPI server that runs the pipeline and streams events (SSE) |
| `ui/` | React + Vite web UI |
| `rtl/` | Where generated Verilog is written |

## Running it

Requirements: Python 3, Node.js, [Icarus Verilog](https://steveicarus.github.io/iverilog/), [Yosys](https://yosyshq.net/yosys/), and a Devin account with API access whose GitHub app is connected to this repository.

```bash
export DEVIN_API_KEY=...            # read from the environment only
pip install fastapi uvicorn
uvicorn server.app:app --port 8000
```

In a second terminal:

```bash
cd ui
npm install
npm run dev
```

The UI expects the server at `http://localhost:8000`; set `VITE_API_BASE` to change it.

To run one chip from the command line without the UI:

```bash
python3 -m orchestrator.run --chip sn5446a
python3 -m orchestrator.run --chip sn5446a --attempts 4 --parallel
```

`--fast-demo` skips the testbench and cleanup stages. Verification still checks every input combination.

Each run has hard limits on Devin usage (`orchestrator/caps.py`): at most 6 attempts per chip, 4 sessions at once and 20 sessions per run. The pipeline also stops after 4 minutes.
