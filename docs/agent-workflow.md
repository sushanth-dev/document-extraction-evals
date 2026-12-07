# Working on this repo with a coding agent

The harness gives an agent two deterministic checks, so a prompt can carry a number and a stop condition instead of a vague goal.

## Baseline (verified 7 Dec 2026)

| Check | Command | Result |
|---|---|---|
| Unit tests | `uv run --extra dev python -m pytest -q` | 21 passed |
| Benchmark | `uv run --extra dev python evals/run_evals.py` | 98.36% field accuracy, 100.0% triage accuracy, 10 fixtures, 61 fields, about 5 ms |

Record both before any change and report both after.

## Prompt template

```
Goal: <one metric, one number>, for example "keep triage accuracy at 100% and add
a fixture that exposes a failure the current extractor misses, then fix it".

Before you change anything: run the tests and the benchmark and report the output.
After each change: rerun both and report the diff against the baseline.

Rules:
- Do not edit fixtures/ground_truth.json or loosen a threshold to reach the number.
- Do not change the Pydantic schema field names.
- Stop when the target is met or after <N> iterations, whichever comes first.
- Report anything you could not verify.
```

## Failure-replay loop

1. Collect 3 to 5 documents where the extractor was wrong.
2. Add each as a fixture with hand-checked ground truth.
3. Ask the agent to make the benchmark pass, under the rules above.
4. Keep the fixtures. They become regression cases.

## Exploratory attempts

If a large attempt is too big to merge, keep it on a branch as a reference. Ask a fresh agent, with no history of the attempt, to extract the smallest change that carries most of the gain, and review that as the real PR.

## Limits

- The ground truth is hand-written, so a number that rises because the ground truth changed is not an improvement. Review any diff to `ground_truth.json` by hand.
- Ten synthetic fixtures is a small sample. A 100% score here does not predict performance on real contracts.
