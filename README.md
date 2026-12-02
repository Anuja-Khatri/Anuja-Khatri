## Hi, I'm Anu 👋

I'm building **The Consilience**, a verification layer for AI-for-science. I build it with Claude. The results and receipts on this page are public and re-runnable; the method and code behind the engine are available to researchers, reviewers and collaborators on request (anuja@theconsilience.io).

Based in Bengaluru. Before this I worked in blockchain at Polygon and then the Arbitrum Foundation, where I was Head of Growth and Strategic Operations. I studied physics.

[theconsilience.io](https://theconsilience.io) · [writing](https://theconsilience.io/writing/) · [anujakhatri.com](https://anujakhatri.com) · ORCID [0009-0008-3375-7858](https://orcid.org/0009-0008-3375-7858)

---

### Why this exists

Every field that sped up with AI paired a fast generator with a checker it could trust. Mathematics has proof assistants like Lean, and code has execution. Scientific claims have had nothing like that. Whether two results really agree, whether a citation supports the sentence that cites it, whether an experiment plan is safe to run, whether a grader scores what it says it scores: all of this is still checked by hand, or by another language model.

AI has made claims almost free to produce. The bottleneck has moved to checking them.

### How it works

A language model does one job: it reads text and fills in typed fields (schema-guided information extraction). Plain deterministic code does all the judging (a deterministic rule-based verifier). The judge never reads free text, so text-level prompt injection cannot reach a verdict.

Every result comes with:
- a **receipt** that anyone can re-run and confirm by hash;
- a **named reason** whenever two things cannot fairly be compared, so the engine refuses and says why;
- its **limits**, written before the results.

Every study is preregistered where possible, and null results are published.

> **Method and code.** The method and code behind this work are available to researchers, reviewers and collaborators on request. Email anuja@theconsilience.io with your name, affiliation and what you want to check.

---

### Two halves

**1. Verification (most of the public work).** Checking claims, data, plans, and the graders and judges that score AI. The results and receipts below are public and re-runnable.

**2. Discovery (ongoing research).** The question I started with: can a machine tell when two fields share real structure, beyond shared words? This is research, and I report it with chance rates.
- **MIU demo:** a cross-field discovery demo on physics sources. It blindly re-found a known result: the avalanche exponent of 3/2 from cortical criticality. [Demo video](https://youtu.be/-1VeEku6Cgc).
- **The one preregistered hunt** on real literature found 0 of 60 candidate pairs above the match bar. That is published as a null in [consilience-ledger](https://github.com/Anuja-Khatri/consilience-ledger).

---

### Checking the checkers: graders, scorers and AI judges

If AI does more of the work, the thing that grades the work matters most. These tools attack graders before an optimiser or a benchmark leans on them.

| Repo | What it checks | What it found |
|---|---|---|
| [consilience-benchmarks](https://github.com/Anuja-Khatri/consilience-benchmarks) | `consilience stress`: does a scoring function used for program search (AlphaEvolve, OpenEvolve, ShinkaEvolve, CodeEvolve) accept invalid answers before an optimiser exploits it? | Contracts for 89 public scorers. Caught 11 of 13 publicly reported scorer bugs; a second checker sharing no code agreed on 76 of 76 findings |
| [consilience-judge-check](https://github.com/Anuja-Khatri/consilience-judge-check) | Where a rubric's right answer is arithmetic ("$30.8B within $0.5B"), is the LLM judge right? No human labels needed | On Perplexity's DRACO, one of the paper's judges accepted a value just outside the stated tolerance on 27 of 76 criteria. [One-page results](https://github.com/Anuja-Khatri/consilience-judge-check/blob/main/RESULTS.md) |
| [consilience-judges](https://github.com/Anuja-Khatri/consilience-judges) | When a guardrail judge cites evidence, is the cited phrase really in what it was given? | In a public Mozilla.ai study, 87 of 610 highlighted phrases were in none of the judge's inputs, and 35 of 56 judgments had at least one |

### Checking AI research agents

| Repo | What it checks | What it found |
|---|---|---|
| [consilience-ai2](https://github.com/Anuja-Khatri/consilience-ai2) | For Ai2's Asta tools: is each quote word for word in its source, do reported numbers appear in the run's output, does a reproduction decide anything? | In Theorizer's released export, 195 of 14,343 cited evidence links (1.36%) point to no evidence record |

### Checking lab plans and lab data

| Repo | What it does | What it found |
|---|---|---|
| [lab-gate](https://github.com/Anuja-Khatri/lab-gate) | A safety gate for autonomous labs, built on Caltech's helao-async. It checks a typed experiment plan against written rules and returns PASS with a proof certificate, BLOCK with a replayable counterexample, or ABSTAIN to a human | In its simulator: 0 of 240 adaptive attacks got through, and 0 of 13,627 safe plans were blocked. Evaluated in simulation with stand-in rules. Preregistered on [OSF](https://osf.io/jxhfe) |
| [consilience-ledger](https://github.com/Anuja-Khatri/consilience-ledger) | A claims layer for autonomous labs. It turns results into typed records with their measurement conditions, refuses unfair comparisons with the condition named, and ranks real contradictions | On a public 140,708-record Caltech materials dataset: 5,131 rows over their own recorded limit and 920 physically impossible values. Planted disagreements were all found (1.00, n = 33), and on clean data it invented none (0.000, n = 1,228) |
| [consilience-core](https://github.com/Anuja-Khatri/consilience-core) | The engine as a package: `pip install consilience`. It compares measurements with units and conditions, checks tables against written limits, and re-runs any receipt. No AI model is called anywhere | The base under every tool above |

### The engine and the paper

| Repo | What it is |
|---|---|
| [consilience-verification](https://github.com/Anuja-Khatri/consilience-verification) | The paper's code and locked numbers. The judge was re-expressed as a logic program and an SMT theory, and both agree with it on every verdict. Blind test against the COGITATE adversarial collaboration's preregistered predictions: 2 of 3 held-out disagreements recovered after a disclosed re-review (originally 1 of 3), p = 0.075 against a 1,000-key permutation null, so suggestive only. On a second key it scored below chance (0 exact, 6 partial of 14, p = 0.981, with no rows unmappable), reported in the abstract. Preregistration: [OSF](https://doi.org/10.17605/OSF.IO/5N24M). Paper: [Zenodo](https://doi.org/10.5281/zenodo.23672883) |
| [theconsilience-engine](https://github.com/Anuja-Khatri/theconsilience-engine) | An architecture overview of the engine: a neurosymbolic design in which language models extract typed claims and deterministic code judges them, with a determinism check on every commit. Method and code on request |

**The weak link, stated plainly:** reading messy text into typed fields. Test-retest stability is 0.25 on the identical passage. A prompt injection can steer extraction 0.30 of the time overall, and 0.91 in the worst class. The judge has no text channel, so steered extraction cannot change how a verdict is decided. Raising extraction reliability is open research.

---

### Videos

- [Theory comparison demo](https://www.youtube.com/watch?v=_umCzGnxJNY)
- [Cross-field discovery demo (MIU)](https://youtu.be/-1VeEku6Cgc)

### Reach me

Open an issue on any repo, or find me through [anujakhatri.com](https://anujakhatri.com).
