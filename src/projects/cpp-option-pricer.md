---
title: C++ option pricer
---

<header class="proj-head">
<a class="back" href="/work">← All projects</a>
<p class="eyebrow">Baruch C++ certificate, completed with Distinction · Level 9 · 2026</p>
<h1>C++ option pricer</h1>
<p class="lead">An object-oriented pricer in C++20 for European options under generalised Black-Scholes and for perpetual American options, with exact and finite-difference Greeks, put-call parity, mesh arrays and a matrix pricer. A single test program checks every result against reference values.</p>
<div class="skills">
<span class="k">Methods</span><span class="chips"><span class="chip m">Generalised Black-Scholes (cost of carry)</span><span class="chip m">Perpetual American closed form</span><span class="chip m">Exact and finite-difference Greeks</span><span class="chip m">Put-call parity checks</span><span class="chip m">Parameter sweeps</span></span>
<span class="k">Tools</span><span class="chips"><span class="chip">C++20</span><span class="chip">Boost.Math</span><span class="chip">Visual Studio</span><span class="chip">STL containers</span></span>
<span class="k">Domain</span><span class="v">Derivatives pricing · object-oriented design · numerical validation</span>
</div>
<div class="tiles">
<div class="tile"><div class="n">58 / 58</div><div class="l">checks pass, against reference prices, Greeks, parity and invalid inputs</div></div>
<div class="tile"><div class="n">4 underlyings</div><div class="l">stock, index, future and currency, through one cost-of-carry term</div></div>
<div class="tile"><div class="n">&lt; 10⁻⁶</div><div class="l">gap between finite-difference and exact delta at step h = 0.05</div></div>
</div>
<div class="btns">
<a class="btn primary" href="https://github.com/youness-yach/cpp-option-pricer">Code</a>
</div>
</header>

<div class="proj-body">
<nav class="toc" aria-label="On this page">
<p class="eyebrow">On this page</p>
<a href="#what-it-prices">What it prices</a>
<a href="#design">Design</a>
<a href="#results">Results</a>
<a href="#limitations">Limitations</a>
</nav>
<div class="article">

## What it prices

- **European options** under generalised Black-Scholes with a cost of carry `b`: `b = r` for a stock, `r − q` for an index, `0` for a future (Black-76) and `r − R` for a currency.
- **Greeks:** exact delta and gamma, plus finite-difference versions that work for any option able to price itself.
- **Put-call parity** used both ways: rebuilding one price from the other, and checking that a given call and put are consistent.
- **Perpetual American options** in closed form, with the intrinsic value returned beyond the early-exercise boundary.
- **Grids:** mesh arrays over spot, volatility, expiry or strike, a matrix pricer that takes one option per row, and one-parameter sweeps around a base option.

## Design

An abstract class, `ApproxGreek`, declares the call and put prices as pure virtual and builds the finite-difference Greeks on top of them. `Option` derives from it and holds the shared parameters as private data with read-only getters. `EuropeanOption` and `AmericanOption` add only what is specific to them: expiry, d1 and d2, exact Greeks and parity for the European side, and the perpetual formulas for the American side.

- **Enums instead of strings** for option type, asset type, Greek and matrix columns, so an invalid value is a compile error. Strings like `"C"` and `"P"` had caused a bug earlier.
- **Templates** for parameter sweeps that work for both option types despite their different parameter counts, with column indices resolved at compile time.
- **Const and memory discipline:** every pricing method is `const`, parameters go by const reference, vectors are pre-sized with `reserve`, and there is no manual `new` or `delete`.
- **Errors as exceptions:** invalid inputs throw, and the matrix pricers report the offending row.

## Results

| Batch | Call (computed / expected) | Put (computed / expected) |
|---|---|---|
| 1 | 2.133368 / 2.13337 | 5.846282 / 5.84628 |
| 2 | 7.965567 / 7.96557 | 7.965567 / 7.96557 |
| 3 | 0.204058 / 0.204058 | 4.073262 / 4.07326 |
| 4 | 92.175704 / 92.1757 | 1.247499 / 1.2475 |

- On a futures option, exact call and put deltas are 0.594629 and −0.356601 (references 0.5946 and −0.3566), and gamma is 0.013494. Finite differences match all three to 6 decimals at `h = 0.05`, and the error grows smoothly as `h` rises to 1.
- The perpetual American test case prices the call at 18.503500 and the put at 3.031060, matching the references.
- Over a mesh of spot prices the call never decreases, the put never increases, and parity holds at every point. A call off by 0.01 is rejected, as are a zero volatility, a negative spot and a matrix row of the wrong length.

## Limitations

- The perpetual American degenerate cases compare floating-point values with exact equality; no test case reaches them.
- Finite-difference Greeks use a fixed step per call, with no automatic step selection.
- Scope is the exercise: finite-expiry American options and Monte Carlo come in later parts of the course.

Built in Visual Studio on Windows; the README explains how to build it there or with g++, where I reproduced the same output.

<div class="pager"><a href="/projects/basiswatch">← BasisWatch</a><a href="/quantitative-finance/geometry-of-risk/">Next: The Geometry of Risk →</a></div>

</div>
</div>
