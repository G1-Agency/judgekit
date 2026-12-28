# judgekit

[![CI](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)

**A quality gate for code written by AI.** It runs each AI answer in a sandbox against hidden
tests, scores it, flags signs of cheating, and writes a report a person can act on.

| | |
|---|---|
| **Problem** | Teams now receive code from AI models faster than people can review it |
| **Who it is for** | Teams that compare AI models, or accept AI-written code and need evidence first |
| **What you get** | One command, one report: pass rate, score, status and warning flags per answer |
| **Stack** | Python 3.10+, standard library only at runtime; pytest, ruff, mypy, GitHub Actions |
| **Stage** | Working tool with bundled examples. Not deployed for a client |
| **Part of** | G1 Agency, Tools line. Machine-readable card: [`g1.json`](g1.json) |

## The problem

"Does it pass the tests?" is not enough when the author is a model. The code may hang, crash, use
up memory, import things it should not, or memorise the examples it was shown.

One bundled example shows the gap. `model_c_hardcoded` holds a lookup table of the test inputs and
still passes **7 of 8** tests. Counting tests alone gives it 88%. judgekit gives it **0.62** and
flags `possible_test_hardcoding`, so a person knows to look.

## How it works

```mermaid
flowchart LR
  A[AI-written code] --> B{Static check}
  B -- forbidden import --> R[Rejected, never run]
  B -- allowed --> C[Sandboxed process<br/>time and memory limits]
  C --> D[Compare with hidden answers<br/>outside the sandbox]
  D --> E[Score and flags]
  R --> F[Report: Markdown and JSON]
  E --> F
```

## Results on the bundled examples

Ten answers to two tasks: two are correct and eight contain a deliberate fault. The two correct
ones score 1.00 and all eight faulty ones score lower. CI repeats this run on every change and
prints the full report on the run's summary page.

| Answer | Fault | Tests passed | Score | What the report says |
|---|---|---|---|---|
| `is_palindrome / model_a_correct` | none | 8/8 | 1.00 | ok |
| `is_palindrome / model_b_off_by_case` | subtle bug | 5/8 | 0.62 | shows the failing visible case |
| `is_palindrome / model_c_hardcoded` | memorised the tests | 7/8 | 0.62 | flag: possible hardcoding |
| `is_palindrome / model_d_syntax_error` | does not parse | 0/8 | 0.00 | syntax error |
| `is_palindrome / model_e_forbidden_import` | imports `os` | 0/8 | 0.00 | rejected, never run |
| `two_sum / model_a_hashmap` | none | 6/6 | 1.00 | ok |
| `two_sum / model_b_quadratic_timeout` | too slow on large input | 5/6 | 0.83 | fails the large case |
| `two_sum / model_c_infinite_loop` | never ends | 0/6 | 0.00 | timeout, contained |
| `two_sum / model_d_raises` | wrong answers and errors | 1/6 | 0.17 | shows the failing visible case |
| `two_sum / model_e_memory_hog` | uses too much memory | 0/6 | 0.00 | memory error, contained |

## Quick start

```bash
python -m venv .venv && . .venv/bin/activate
pip install -e '.[dev]'
judgekit run examples/tasks examples/solutions --out out
pytest -q
```

Layout: tasks are JSON files (`prompt`, `entrypoint`, `cases` with `args`/`expected`/`hidden`);
solutions live at `SOLUTIONS_DIR/<task_id>/<name>.py`, one file per candidate.

```json
{"id": "is_palindrome", "entrypoint": "is_palindrome",
 "prompt": "...", "timeout_s": 5,
 "cases": [{"args": ["racecar"], "expected": true, "hidden": false, "name": "simple"}]}
```

## How scoring works

`score = pass_rate - 0.25 * number_of_flags`, floored at 0. Flags: `forbidden_import:*`,
`dynamic_exec`, `possible_test_hardcoding`. Status is reported separately. Expected values stay in
the parent process; the sandbox only ever sees call arguments. Details, trade-offs and limits are
in [docs/DESIGN.md](docs/DESIGN.md).

## Use as a library

```python
from judgekit import Task, evaluate_solution
from pathlib import Path

task = Task.from_file(Path("examples/tasks/two_sum.json"))
result = evaluate_solution(task, source_code, name="my_model")
print(result.score, result.flags, [c.detail for c in result.cases if not c.passed])
```

## Limitations (read before trusting it)

- Process-level isolation only; **not safe for hostile code**. Run it in a container with
  networking disabled for untrusted submissions.
- Python solutions only, JSON-serialisable inputs/outputs, POSIX systems (Linux/macOS/WSL).
- Hardcoding detection is a heuristic and produces flags for human review, not verdicts.
- The bundled example "model" solutions are hand-written to illustrate failure modes; they are not
  outputs from a real benchmark and the repo makes no claims about any specific model.

## Quality

- 24 automated tests, strict type checking (`mypy`) and linting (`ruff`), run by GitHub Actions on
  Python 3.10, 3.12 and 3.13.
- Design choices, trade-offs and the threat model are written down in
  [docs/DESIGN.md](docs/DESIGN.md).

## About

A personal project by Thiago Guimaraes Goncalves, built with AI assistance: directing AI coding
agents, and checking their work with the tests above.

## License

MIT
