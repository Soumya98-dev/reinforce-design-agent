# Design Rule Checker Agent

**Automatic detection and correction of manufacturability flaws using a tool-using agent with RAG + deterministic verification.**

> The LLM proposes. The checker decides.

---

## What it does

Takes a parametric design spec (JSON), finds rule violations, retrieves grounded evidence, proposes a structured fix, and re-verifies — until the design passes, or the agent halts because no patch can satisfy all rules within N iterations (e.g., conflicting constraints detected).

| Step | What happens |
|------|-------------|
| 1 | Read design spec |
| 2 | Run **deterministic** rule checker → violations |
| 3 | **RAG retrieval** over rule documents → evidence with `rule_id` + `source_id` |
| 4 | LLM outputs **RFC 6902 JSON Patch** (nothing else) |
| 5 | Apply patch, re-verify |
| 6 | Loop until PASS or iteration limit with clear failure report |

---

## Why this pattern

Industrial design workflows need **correctness and traceability**, not persuasive text. This prototype demonstrates:

- **Grounding** — LLM patches are backed by retrieved rule citations, not hallucinated guidance
- **Tool use** — checker and retriever are first-class tools in the agent loop
- **Verifier loop** — no fix is accepted unless it passes deterministic checks
- **Audit trail** — every tool call is logged to `reports/trace.jsonl` ([JSON Lines format](https://jsonlines.org/))
- **Reproducibility** — the rule checker is fully deterministic; traces are append-only JSONL logs, making runs diffable and replayable

---

## Repository layout

```
design-rule-agent/
├── README.md
├── requirements.txt
├── data/
│   ├── specs/
│   │   ├── bracket_bad.json
│   │   └── bracket_good.json
│   └── kb/
│       ├── rules_01.md
│       └── rules_02.md
├── src/
│   ├── agent/
│   │   ├── runner.py
│   │   └── prompts.py
│   └── tools/
│       ├── checker.py
│       ├── retrieve.py
│       ├── patcher.py
│       ├── apply_patch.py
│       └── trace.py
├── demos/
│   └── demo_cli.py
└── reports/
    └── sample_run.md
```

---

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
# .venv\Scripts\activate         # Windows

pip install -r requirements.txt
export OPENAI_API_KEY="YOUR_KEY" # or update src/tools/patcher.py for another provider
```

---

## Quick start

Run the agent on an intentionally flawed spec:

```bash
python demos/demo_cli.py --spec data/specs/bracket_bad.json --max_iters 3
```

**Output:**
- Violation list with severity + field + expected vs. actual
- Retrieved rule evidence (`rule_id`, `source_id`)
- JSON Patch proposal
- Verifier re-check → **PASS** or **FAIL** with remaining violations

Results written to:
- `reports/sample_run.md` — human-readable
- `reports/trace.jsonl` — full tool-call trace

### Example output

```
[CHECK] 2 violations found
  · BEND_RADIUS_MIN  (high)   bend_radius_mm: got 0.2, need >= 1.0
  · FLANGE_LENGTH_MIN (medium) flange_length_mm: got 3.0, need >= 8.0

[RETRIEVE] BEND_RADIUS_MIN
  → rules_01.md#L34-L52: "Inside bend radius should be >= material thickness..."
[RETRIEVE] FLANGE_LENGTH_MIN
  → rules_02.md#L12-L28: "Minimum flange length = 8× material thickness for Al alloys..."

[PATCH] Proposed operations:
  [{"op":"replace","path":"/bend_radius_mm","value":1.0},
   {"op":"replace","path":"/flange_length_mm","value":8.0}]

[VERIFY] ✓ PASS — 0 violations remaining
```

---

## Input format

```json
{
  "part": "L_bracket",
  "material": "Al6061",
  "thickness_mm": 1.0,
  "bend_radius_mm": 0.2,
  "holes": [
    { "diameter_mm": 6.0, "edge_distance_mm": 1.5, "to_bend_distance_mm": 1.0 }
  ],
  "flange_length_mm": 3.0
}
```

---

## Violation format

Each rule violation from `checker.py` is structured:

```json
{
  "id": "BEND_RADIUS_MIN",
  "severity": "high",
  "field": "bend_radius_mm",
  "expected": ">= thickness_mm",
  "actual": 0.2,
  "message": "Bend radius 0.2mm is below minimum 1.0mm for thickness 1.0mm"
}
```

---

## Patch format

The LLM is constrained to output **RFC 6902 JSON Patch** ([IETF RFC 6902](https://www.rfc-editor.org/rfc/rfc6902)) only — no prose, no vague recommendations:

```json
[
  { "op": "replace", "path": "/bend_radius_mm", "value": 1.0 },
  { "op": "replace", "path": "/flange_length_mm", "value": 8.0 }
]
```

Patches that produce a failing spec are rejected. The agent retries with stricter constraints.

---

## Knowledge base

Rule documents in `data/kb/` are chunked Markdown with stable IDs:

```
[RULE:BEND_RADIUS_MIN]
For sheet metal, inside bend radius should be >= material thickness (typical baseline).
Source: <document title>, page X
```

Retrieval uses **BM25 (baseline lexical retrieval)** and returns passages with `rule_id` + `source_id` for citation in the audit trail.

---

## Evaluation

```bash
python demos/eval.py --dataset data/specs_eval/
```

Tracks:
- **Detection accuracy** — valid vs. invalid spec classification
- **Correction rate** — % of invalid specs fixed within ≤ 3 iterations
- **Refusal quality** — agent stops and asks for input on conflicting constraints instead of forcing a bad fix

---

## Failure modes handled

| Failure | Behavior |
|---------|----------|
| Missing required fields | Agent asks explicit questions — no guessing |
| Conflicting constraints | Refuses to force a fix; reports why |
| Prompt injection via KB | Retriever output is untrusted; patch still must pass checker |
| LLM outputs invalid JSON | Patch rejected; retries with stricter output constraints |

---

## Scope

This is a **research prototype** demonstrating the agent pattern: grounded retrieval + tool use + deterministic verification + iterative correction + traceability.

It is **not** a replacement for professional CAD/DFM tools.

---

## License

MIT

---

## Author

**Soumyadeep Chatterjee**  
GitHub: [Soumya98-dev](https://github.com/Soumya98-dev)
