# I tested an AI memory product. It beat brute force — and hid its real price tag.

*Receipts, Episode 2 — July 2026*

---

**The short version:** I ran Mem0 — an open-source AI memory product from a company advertising mid-90s scores on memory tests — through my own locked test. It scored **70%**, beating the brute-force "just paste everything" approach (50%) while reading **less than 1%** as much text per question. The claim category survived independent measurement, and I'm reporting that as plainly as I'd report the opposite. But the bill told a story no marketing page mentions: answering my 20 questions cost **10 cents** — *building the memory* cost **$38.79**. The memory works. Making it is where they get you.

---

## Where we left off

Episode 1 built the ruler: on my 20-question sample of a public memory test (an AI gets months of old conversations, then gets asked things like "what did I say my sister's dog was named?"), **no memory scores 15%** and **brute force — pasting all ~500 pages of history in front of the AI every single question — scores 50%** at 37× the cost.

Today, the first product goes on the scoreboard.

## What I tested and how

Mem0's open-source version, running entirely on my desk: it reads each conversation as it happens, decides *on its own* what's worth remembering (I'm not allowed to help it — that's rule one of my method), and files each memory away. At question time, it pulls the ten most relevant memories and answers from those.

Same 20 questions as Episode 1. Same AI model doing the answering. Same grader, same rules, everything logged. From 20 people's worth of chat history, it distilled **4,909 memories** — little one-line facts like "User's sister has a dog named Biscuit."

## The result

| | Score | Reading load per question | Cost for 20 questions |
|---|---|---|---|
| No memory | 15% | ~5 pages | $0.19 |
| Brute force (paste everything) | 50% | ~230 pages | $7.12 |
| **Mem0** | **70%** | **~1.5 pages** | **$38.89** — see below |

Two honest headlines:

**The product beat brute force.** Not "held its own" — beat it, 70 to 50, while reading 150× less per question. Having a good filing system genuinely beats having every document in a pile on your desk. On this sample, the core promise of the memory-product category held up under independent measurement. When a claim survives, I say so — that's what makes it meaningful when one doesn't.

**Now look at the cost column.** Mem0's *answering* was nearly free — 10 cents for all 20 questions, the cheapest on the board. But building its memory took **932 AI calls chewing through 11.4 million words-worth of text, costing $38.79** — about **$2 per person's chat history**, before the first question is ever asked. Brute force has no setup cost but bleeds on every question; Mem0 bleeds up front, then answers cheap. If you run an AI assistant, that's the actual math of the buying decision — and I've never seen a vendor publish the left half of it.

## The blind spots (this is why you test)

The score-by-category table exposed two specific weaknesses:

- **It forgot its own words.** On questions about what the *assistant* said in past conversations (rather than the user), it scored **0%**. The memory watches the user attentively and barely listens to itself.
- **It's shaky about time.** On questions requiring date reasoning — what happened *before* what, how long *between* events — it scored 33%, no better than brute force.

If your use case is "remember what my customer told me," this product measured well. If it's "reconstruct what was said and when," this exact test says caution.

## Confessions (every episode has this section)

- **My first run crashed and claimed success anyway.** The measurement process died silently 40 seconds in, and my own tooling reported "exit code 0" because of how I'd wired the logging. I only caught it because no results file existed. I fixed it, and I'm telling you because a measurement outfit that hides its own bugs is just a vendor with extra steps.
- **The product silently ignored one of my settings.** I configured it to retrieve 10 memories; it returned 20, because the setting's name had changed between versions and it didn't warn me. Caught in the smoke test, fixed, and verified in the final log (mean retrieved: exactly 10.0). Details like this decide whether numbers are comparable — which is precisely why nobody's numbers currently are.
- **Standing caveats:** 20 questions (the affordability sample — full-test run is priced at ~$875 and pending a spend decision), the grader is an AI from the same family as the AI under test, and Mem0's own advertised scores come from different tests under different conditions — my 70% doesn't confirm or refute their marketing number. It's the first number in this category measured by someone with nothing to sell you.

## What's next

Zep — the vendor claiming 71.2%, whose number started this whole project — needs a hosted account, which is a spend decision. Also on deck: the full-500-question run for the anchors, and the scoreboard page where every row from every episode accumulates.

*Method, logs, and the harness: https://github.com/Ascendral/engram. Every number in this post traces to a committed audit file. Think I got something wrong? Run it yourself — that's the point.*
