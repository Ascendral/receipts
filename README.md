# Receipts

**Independent reproductions of AI vendors' benchmark claims.** Preregistered
methods, published harnesses, full audit logs, and the dollar cost of every
run — written in plain English, by someone with nothing to sell you.

The rules, every episode:

1. The method is published and locked **before** the test runs.
2. Every result publishes, including the ones that make us look dumb.
3. Every episode reports what it cost in real money.
4. Every number traces to a committed audit log anyone can re-run.
5. Vendors get the result before publication; their response prints verbatim.

## Scoreboard

All rows: LongMemEval, 20-question stratified sample (dev20), claude-sonnet-4-6
answering, official judge prompts (Claude judge — deviation from the official
GPT-4o judge, flagged in every episode). Harness + audit logs:
[Ascendral/engram](https://github.com/Ascendral/engram).

| System | Accuracy | Prompt tokens/question | Run cost | Audit log |
|---|---|---|---|---|
| No memory (floor) | 15% | 2,530 | $0.19 | [log](https://github.com/Ascendral/engram/blob/main/runs/cost_gate_floor_dev20_20260610_214127.json) |
| Full-history stuffing (ceiling) | 50% | 116,907 | $7.12 | [log](https://github.com/Ascendral/engram/blob/main/runs/cost_gate_ceiling_dev20_20260610_214236.json) |
| Mem0 OSS 2.0.13 | **70%** | 734 | $38.89 (of which $38.79 one-time ingestion) | [log](https://github.com/Ascendral/engram/blob/main/runs/cost_gate_shelf_mem0_dev20_20260724_204620.json) |

*20 questions is the preregistered cost-gate sample — first readings, not final
ones. Full-set runs are priced and pending.*

## Episodes

1. [The AI memory companies are in a benchmark war. Nobody's checking their math. I will.](./episode-01-memory-vendors.md)
2. [I tested an AI memory product. It beat brute force — and hid its real price tag.](./episode-02-mem0.md)

## Queue

- Zep (claims 71.2% on LongMemEval — the claim that started this)
- Full-500-question anchor runs
- Suggest a claim to test: open an issue.

---

MIT © Ascendral · Built with the anti-theater protocol: no measurement, no claim.
