---
title: BasisWatch
---

<header class="proj-head">
<a class="back" href="/work">← All projects</a>
<p class="eyebrow">Independent project · AI agents · 2026</p>
<h1>BasisWatch</h1>
<p class="lead">An LLM agent that watches the price gap between tokenised US stocks (xStocks on Kraken) and the underlying shares, and classifies each gap: a real opportunity to send to a human, or an edge case that makes it illusory. Read only, public data, no trading. The interesting part is less the agent than the scaffolding that makes its answers checkable.</p>
<div class="skills">
<span class="k">Methods</span><span class="chips"><span class="chip m">Tool-using LLM agent</span><span class="chip m">Rules cascade as critique and baseline</span><span class="chip m">Human-in-the-loop validation</span><span class="chip m">Schema validation and repair</span><span class="chip m">Pre-registered evaluation</span><span class="chip m">BM25 retrieval</span></span>
<span class="k">Tools</span><span class="chips"><span class="chip">Python</span><span class="chip">Anthropic SDK (Claude Haiku)</span><span class="chip">LangGraph</span><span class="chip">Pydantic</span><span class="chip">Kraken API</span><span class="chip">yfinance</span></span>
<span class="k">Domain</span><span class="v">Tokenised equities · market microstructure · agent evaluation</span>
</div>
<div class="tiles">
<div class="tile"><div class="n">100% / 100%</div><div class="l">agent accuracy on 50 real and 10 synthetic snapshots, against labels set before any run</div></div>
<div class="tile"><div class="n">−56%</div><div class="l">cost of a fixed tool sequence against the free agent loop, at the same accuracy</div></div>
<div class="tile"><div class="n">$0.00044</div><div class="l">average cost per real snapshot in the default configuration, about 2.6 s each</div></div>
</div>
<div class="btns">
<a class="btn primary" href="https://github.com/youness-yach/basiswatch">Code, data and traces</a>
</div>
</header>

<div class="proj-body">
<nav class="toc" aria-label="On this page">
<p class="eyebrow">On this page</p>
<a href="#the-question">The question</a>
<a href="#who-does-what">Who does what</a>
<a href="#guardrails">Guardrails</a>
<a href="#evaluation">Evaluation</a>
<a href="#loop-planner-or-fixed-sequence">Loop, planner or fixed sequence</a>
<a href="#what-went-wrong">What went wrong</a>
<a href="#limitations">Limitations</a>
</nav>
<div class="article">

## The question

A tokenised stock has two prices: the token's, which trades around the clock, and the underlying share's, which only trades during US sessions. A gap between them is not always an opportunity. It can come from a closed market, fees that eat it, a book too thin for a realistic size, stale data or a corporate event.

For each snapshot (the token's order book and the underlying's last price at one instant), the agent returns one of ten labels, a justification of at most 50 words, the figures it relied on, and a flag that escalates to a human. Two measurements from the collection shaped the design: gaps collapse at the US open (AAPL went from about +138 bp to +1 bp), and the mid price overstates them (MSFT: +78 bp at the mid against +11.5 bp at the price you could actually trade for $1,000).

## Who does what

- **Code** computes everything numeric: average execution price for a $1,000 size, gross and net gaps in both directions, US sessions and data ages. Five read-only tools expose these to the model, and the model never sees or chooses the size.
- **The model** (Claude Haiku) calls the tools, applies eight ordered rules (unclassifiable, market closed, stale data, corporate event, liquidity, no gap, fees, candidate) and writes the justification.
- **Code again** checks the model: `rules.py` applies the same cascade without an LLM, and a LangGraph graph routes the case to a human whenever the two disagree, the agent fails, or the label is a candidate.
- **A human** approves or rejects. The graph pauses with `interrupt()` and resumes on the same thread.

## Guardrails

- Every answer is validated by a Pydantic schema. On failure, the model gets one repair attempt with the error message; if that fails, the run stops as invalid and nothing is invented.
- Tool errors go back to the model as data, never as exceptions, and the loop stops on a repeated call, two tool errors, a token cap or an iteration cap.
- Every run appends a trace: tools called, arguments, results, tokens and cost. The tools are deterministic over frozen snapshots, so any cited figure can be replayed and checked.

## Evaluation

I labelled the snapshots from raw factsheets that showed neither the agent's nor the rules' label, and fixed the pass thresholds before the first measured run: at least 90% accuracy, at most 5% invalid JSON, at most 5% repetition stops, at most $0.002 per snapshot.

Real data only exercise three of the labels, so I also built 10 synthetic cases from real snapshots (aged bars and books, drained books, shifted prices) whose label is known by construction. Real and synthetic results are always reported separately.

The honest reading: every answer the agent gave was correct, but the rules in code also score 100% for $0, and my labels follow the same cascade. On this scope the agent adds a readable justification, a trace and an escalation path, not accuracy. Model and effort don't change that either: Sonnet was as accurate at 19 times the cost, and higher effort only added stops.

## Loop, planner or fixed sequence

| Configuration | Accuracy (real / synth) | Average cost, real | Duration |
|---|---|---|---|
| Agent loop | 100% / 100% | $0.001020 | 3.5 s |
| Planner, then writer | 100% / 100% | $0.000599 | 3.7 s |
| Fixed tool sequence | 100% / 100% | $0.000439 | 2.6 s |

The planner chose all five tools in 120 cases out of 120, so it behaved like a constant. The saving comes from not resending the conversation at every turn, so the fixed sequence is now the default and the loop stays available for cases where the tool choice would depend on results.

## What went wrong

- **Truncated JSON on MSFT:** the model's reasoning used the whole 800-token budget. The limit went to 1,500 and the stop got its own name.
- **Repetition stops (8 of 380 runs):** not random. Four came from 49 runs on snapshots with no quote, where two rules apply at once, and three from 7 runs on one synthetic case. Removing the overlap between those two rules in the prompt is the next fix to try; meanwhile the graph sends the missing answer to a human.
- **First-try invalid answers:** the model wrapped its JSON in a code fence despite the prompt. The parser now strips the fence; the repair stays for genuinely broken JSON.

## Limitations

- The 25 bp margin was never approached in real open-session data (largest gross gap 6.53 bp), so the candidate label is only tested on synthetic cases.
- Corporate actions are not collected, and the underlying's half-spread is assumed to be zero.
- Graph state lives in memory, so a pause does not survive the program closing.

The project was built in French; the repository holds the original and a full English translation, each runnable on its own.

<div class="pager"><a href="/projects/summr-strategy">← Summr strategy</a><a href="/quantitative-finance/geometry-of-risk/">Next: The Geometry of Risk →</a></div>

</div>
</div>
