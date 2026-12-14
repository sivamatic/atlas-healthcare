# atlas-healthcare: Atlas for a clinic

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/sivamatic/atlas-healthcare)

A finished Atlas. Atlas is an internal assistant that answers questions from company documents. It cites its sources. It never shows a user a document they are not allowed to read. It opens tickets only after a person approves them.

This build serves staff at a fictional community clinic. The company, people and policies are made up.

What it shows: role-based policies, refusal of any patient health information.

| Read | |
|---|---|
| [Design doc](examples/healthcare/docs/design.md) | problem, users, architecture, trade-offs, eval results, risks |
| [Demo run](examples/healthcare/demo.md) | a transcript of real CLI and HTTP runs, copied verbatim |
| [Golden set](examples/healthcare/golden.json) | the eval cases the merge gate scores |

It is the same code as [atlas-starter](https://github.com/sivamatic/atlas-starter) with every week's solution applied. Only the data changes: `ATLAS_DATA_DIR=examples/healthcare`.

## Run it

The easiest way: click the Codespaces badge. The codespace already has the dependencies installed. It also sets `ATLAS_DATA_DIR` and `LLM_MODE=stub`, so skip to the `python -m atlas.cli` line.

On your own computer you need Python 3.11 or later. After the install, everything runs offline. It uses a fake model that always gives the same answer for the same input (`LLM_MODE=stub`) and simple hash embeddings. So you need no API key and no network.

```
git clone https://github.com/sivamatic/atlas-healthcare.git
cd atlas-healthcare
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

$env:ATLAS_DATA_DIR="examples/healthcare"; $env:LLM_MODE="stub"     # macOS/Linux: export ATLAS_DATA_DIR=examples/healthcare LLM_MODE=stub
python -m atlas.cli ask --user devon "Within how many business days must insurance claims be submitted?"
python tools/eval_gate.py --data-dir examples/healthcare --compare
python -m pytest -q
```

`eval_gate.py` prints four scores: recall, citation precision, refusal accuracy and the permission-leak count. If any score is worse than its limit in `evals.thresholds.json`, it exits with a non-zero code (a failure). CI (continuous integration) runs the tests and the gate on every push (`.github/workflows/ci.yml`).

To use a real model, set `LLM_MODE=live`. Set `LLM_BASE_URL` to any OpenAI-compatible endpoint (see `.env.example`). The stub model tests retrieval, permissions and refusals. It does not test how well a real model writes.

## Make your own

1. Copy `examples/healthcare` to a new folder.
2. Write your documents. Give each one an `acl:` line (who may read it).
3. Write the users and at least ten golden cases (questions with known right answers).
4. Set `ATLAS_DATA_DIR` to the new folder and run the gate.

---

Part of [AI for Engineers](https://ai4e.phenome.app). The course explains why each piece is built the way it is.
