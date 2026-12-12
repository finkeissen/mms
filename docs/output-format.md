# Output format — intake channel for the matrix

The pipeline emits audited knowledge as **line-based JSONL**: one valid
JSON object per line, UTF-8, `\n`-separated. This document specifies the
format; a normative JSON Schema follows as it stabilizes.

## Properties

- **Line-based:** each line is independently valid JSON. A torn line
  (interrupted run) is discarded; the remaining lines stay valid.
- **Memory-friendly:** readers can process a file line by line; no
  full-file parse is required.
- **Append-only:** new records are appended; existing records are never
  rewritten in place. Corrections appear as new records referencing the
  superseded `id`.

## Record shape (Ebene-1 schema)

| Field | Type | Meaning |
|---|---|---|
| `id` | string | stable identifier of the record |
| `type` | string | record type (`problem`, `solution`, `hypothesis`, `fact`, `verdict`) |
| `domain` | string | problem domain tag |
| `context` | string | the concrete problem context the statement is bound to |
| `claim` | string | the statement itself, bound to `context` |
| `provenance` | object | `source`, `run`, optional `refs` — where it comes from |
| `audit` | object | `state` (`admissible`, `rejected`, `stop`), optional `refs` |

Rule: a record without a bound `context` is epistemically inadmissible
and must not be ingested.

## Example

```json
{"id":"m-000001","type":"problem","domain":"example","context":"capacitor ageing in pulsed operation","claim":"ageing accelerates above 85 C junction temperature","provenance":{"source":"doc-123","run":"r-2026-12-12"},"audit":{"state":"admissible"}}
```

## Status

The format above is the intake channel for the knowledge matrix.
Field sets may be extended (append-only); removal of fields does not
happen. Scale targets and results from feasibility runs are published
as they come in (see releases).

Citation: `CITATION.cff`. Machine usage terms: `ai.txt`.
