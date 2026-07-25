# The AI memory companies are in a benchmark war. Nobody's checking their math. I will.

*Receipts, Episode 1 — July 2026*

---

**The short version:** Companies selling "memory" for AI claim big test scores. Nobody independent has ever re-run those tests. I'm going to. Before I test *their* products, I measured the two numbers everything else gets compared to — the worst case and the brute-force best case — on my own machine, with every step logged. This episode is those two numbers, what they cost me, and why one of them already makes a vendor's claim interesting.

---

## The setup

There's a category of product right now that sells "memory" for AI assistants. The pitch: an AI normally forgets everything between conversations, and these products bolt on a memory so it doesn't.

The vendors advertise scores from a public test called LongMemEval. Picture it like this: the test hands the AI a **giant pile of old chat transcripts** — months of conversations, about 500 pages' worth per question — and then asks things like "what did the user say their sister's dog was named, and did that change later?" Score = how many of 500 such questions it answers correctly.

One vendor's headline: **71.2%**, beating the "just give the AI everything" approach, which they measured at 60.2%.

Here's what bothers me. These companies quote each other's numbers, dispute each other's numbers, and publish rebuttals — and in all of it, **I could not find one independent person who re-ran the tests.** Every number you can read today was published by someone selling something.

So I'm re-running them. Rules first, then results, forever in that order.

## My rules (so you can trust me — or check me)

1. **I publish the method before I run the test.** Mine is written down and locked in a public file, dated June 10. If I move the goalposts later, the record shows it.
2. **I publish every result, including the ones that make me look dumb.**
3. **I publish what it cost.** These tests burn real money in AI usage fees. Nobody discloses that. I will, every time.
4. **Everything is logged.** Every question, every answer, every grade — saved, so anyone can audit it.

## What I measured first: the ruler

You can't judge a memory product until you know two reference points:

**The floor — no memory at all.** The AI sees only the current conversation, nothing from the past. Any question about last month? It has to guess.

**The ceiling — brute force, no product needed.** Skip the fancy memory entirely: dump *all* 500 pages of history in front of the AI, every single question, and let it dig. Expensive and slow, but it's the "money is no object" benchmark any paid product has to beat — because if a product loses to *"just paste everything,"* why are you paying for it?

Results, on a fixed 20-question sample (a cost check before paying for the full 500):

| | Score | Cost to run | Reading load per question |
|---|---|---|---|
| **Floor** (no memory) | **15%** | $0.19 | ~5 pages |
| **Ceiling** (paste everything) | **50%** | $7.12 | ~230 pages |

Two things jumped out of the logs:

**First: brute force got HALF the questions wrong.** Even with every page of history sitting right there, the AI scored 50%. Having the information and *finding* it are different problems. That's the honest reason memory products deserve to exist.

**Second: brute force cost 37× more.** $7.12 vs $0.19 for twenty questions. Scale that to a real assistant with real history and "just paste everything" becomes real money on every single question. That's the honest reason a *cheaper* memory that keeps most of the accuracy is worth paying for.

## Why this makes the vendor claim worth testing

That vendor claims **71.2%** — comfortably above what brute force scored for me. Maybe their product really is better than brute force; their own testing said 60.2% for brute force, mine said 50% on my sample. Different sample sizes, different graders — the numbers aren't directly comparable yet, and I won't pretend they are.

That's exactly the problem with this entire market: **every number was produced under conditions you can't compare.** The fix isn't arguing. The fix is running their product and brute force through the *same* test, same grader, same wallet. Mine.

That's Episode 2.

## Honest limitations (every episode has this section)

- **20 questions, not 500.** This was the affordability check. Small samples wobble; the full run for these two reference points is priced and planned. Treat today's numbers as first readings, not final ones.
- **The grader is an AI, and it's from the same company as the AI being tested.** The official test uses one company's model as the "grader" that marks answers right or wrong; I used another's (it's what I have keys for), following the official grading script word-for-word. All my numbers are graded consistently with *each other*, but comparing directly against a vendor's published number carries that asterisk — every time, including this time.
- **I build in this space too.** I started this measurement project because I was considering building a memory engine myself. The locked method file says plainly: if the products on the shelf pass my test, I don't build one. Either way, you get the numbers.

## What's next

Episode 2: the first actual memory product — the open-source version of Mem0, one of the loudest claim-makers in the category — run through this exact harness, next to brute force, same grader, same rules. The scoreboard gets its first vendor row. (Zep, the 71.2% claimant, needs a hosted account; it's in the queue.)

*Method, logs, and the locked test file: https://github.com/Ascendral/engram. Think I've measured something wrong? Run it yourself and show me — that's the whole point.*
