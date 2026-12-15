---
layout: post
title: "A spec-driven SDLC pipeline built from Claude Code subagents"
date: 2026-12-15 07:00:00 +0100
description: A case study of a pipeline of Claude Code subagents that writes the spec first, used on eight features. About 70% of the agents' time went into the spec and the tests. What it caught, what it cost, and where vibe coding is still the better choice.
img: spec-driven-pipeline-time-share.webp
tags: [AI, Agents, Claude Code, Spec-driven development]
---

With vibe coding, one agent writes the code, writes the tests, runs them and tells you it works. If a test is inconvenient, the agent can change the test. You are the only check, and you can only check what you can see.

I wanted the opposite for code that touches security or data: **a written contract first, and different agents that hold each other to it.** So I built a pipeline of Claude Code subagents that writes the spec first, and used it on eight features. This is what happened.

<div class="post-verdict">
<p class="post-verdict-label">In short</p>
<p><strong>About 70% of the agents' time went into the spec and the tests. The implementation was the cheap part. A separate design reviewer, a separate code reviewer and hooks caught problems a single agent would have shipped. It cost about two hours of agent time per feature, and I have no vibe-coding baseline to compare it with.</strong></p>
<ul class="post-facts">
<li><b>8</b> features</li>
<li><b>64</b> agent runs</li>
<li><b>15h15m</b> of agent work</li>
<li><b>15.3M</b> output tokens</li>
<li><b>69%</b> on spec and tests</li>
</ul>
</div>

## The approach

A request becomes a spec with numbered requirements (R1, R2, and so on) and numbered edge cases (E1, E2, and so on). A person approves it. Then tests are written from the spec, the code is written to pass the tests, and a review checks that every R# is in the code and every E# is in a test.

- **One job per agent.** Analyst, spec writer, design reviewer, test writer, implementer, reviewer and doc writer. Each knows only its brief.
- **Three gates are mine.** I answer the open questions, I approve the spec, and I accept the result. No agent pushes or merges.
- **Rules are hooks, not requests.** A hook denies any push, any commit by an agent, and any test edit by the implementer. It fails closed.
- **An orchestrator commits.** It is the main Claude Code session. It checks the agents' claims against the files and makes one commit per stage.

## How the pipeline runs

A request moves down the diagram. Filled pills are gates where I decide. The other boxes are agents.

<div class="post-chart">
<p class="post-chart-title">One feature, top to bottom</p>
<p class="post-chart-sub">Dashed lines are optional or go back to an earlier stage.</p>
<svg viewBox="0 0 700 750" role="img" aria-label="Flow of one feature: request, analyst, gate 1, spec writer, gate 2, test writer and implementer, test run, reviewer and code review, pass check, doc writer, gate 3, person pushes. A design reviewer runs between the spec writer and gate 2 when the spec touches security or data. A fix round after the pass check sends findings back to the implementer, the spec writer or the analyst." font-family="Lato, sans-serif" font-size="13">
<defs>
<marker id="flow-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#263959"/></marker>
<marker id="flow-ahg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#7d8aa0"/></marker>
</defs>
<g fill="none" stroke="#263959" stroke-width="1.5" marker-end="url(#flow-ah)">
<path d="M300 36 V62"/>
<path d="M300 102 V125"/>
<path d="M300 155 V180"/>
<path d="M300 220 V247"/>
<path d="M300 277 V292"/>
<path d="M300 384 V404"/>
<path d="M300 444 V455 H215 V466"/>
<path d="M300 455 H385 V466"/>
<path d="M215 506 V518 H300 V531"/>
<path d="M300 565 V590"/>
<path d="M300 630 V653"/>
<path d="M300 683 V710"/>
<path d="M350 548 H515"/>
</g>
<path d="M385 506 V518 H300" fill="none" stroke="#263959" stroke-width="1.5"/>
<g fill="none" stroke="#7d8aa0" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#flow-ahg)">
<path d="M190 200 H156"/>
<path d="M81 224 V262 H190"/>
<path d="M600 346 H465"/>
<path d="M600 200 H410"/>
<path d="M600 82 H410"/>
</g>
<path d="M600 526 V82" fill="none" stroke="#7d8aa0" stroke-width="1.5" stroke-dasharray="5 4"/>
<g fill="#fff" stroke="#7d8aa0" stroke-width="1.5">
<rect x="240" y="8" width="120" height="28" rx="14"/>
<rect x="190" y="62" width="220" height="40" rx="6"/>
<rect x="190" y="180" width="220" height="40" rx="6"/>
<rect x="6" y="176" width="150" height="48" rx="6"/>
<rect x="135" y="326" width="160" height="40" rx="6"/>
<rect x="305" y="326" width="160" height="40" rx="6"/>
<rect x="190" y="404" width="220" height="40" rx="6"/>
<rect x="135" y="466" width="160" height="40" rx="6"/>
<rect x="305" y="466" width="160" height="40" rx="6"/>
<rect x="250" y="531" width="100" height="34" rx="6"/>
<rect x="190" y="590" width="220" height="40" rx="6"/>
<rect x="180" y="710" width="240" height="28" rx="14"/>
</g>
<rect x="123" y="292" width="354" height="92" rx="8" fill="none" stroke="#a9b3c1" stroke-width="1.2" stroke-dasharray="3 3"/>
<g fill="#263959" stroke="#263959" stroke-width="1.5">
<rect x="190" y="125" width="220" height="30" rx="15"/>
<rect x="190" y="247" width="220" height="30" rx="15"/>
<rect x="190" y="653" width="220" height="30" rx="15"/>
<rect x="515" y="526" width="170" height="44" rx="22"/>
</g>
<g text-anchor="middle" fill="#263959">
<text x="300" y="27">Request</text>
<text x="300" y="87">analyst</text>
<text x="300" y="205">spec writer</text>
<text x="215" y="351">test writer</text>
<text x="385" y="351">implementer</text>
<text x="300" y="429">Run the tests</text>
<text x="215" y="491">reviewer</text>
<text x="385" y="491">/code-review</text>
<text x="300" y="553">PASS?</text>
<text x="300" y="615">doc writer</text>
<text x="300" y="729">Person pushes and opens the PR</text>
<text x="81" y="197" font-size="12">design reviewer</text>
</g>
<g text-anchor="middle" fill="#fff">
<text x="300" y="145">Gate 1: answer the questions</text>
<text x="300" y="267">Gate 2: approve the spec</text>
<text x="300" y="673">Gate 3: accept the result</text>
<text x="600" y="545">Fix round</text>
<text x="600" y="561" font-size="11">I choose where each goes</text>
</g>
<g font-size="11" fill="#5a6776">
<text x="81" y="213" text-anchor="middle">security or data only</text>
<text x="131" y="309">in parallel, or in series if tests need the stack</text>
<text x="308" y="582">yes</text>
<text x="432" y="541" text-anchor="middle">findings</text>
<text x="532" y="339" text-anchor="middle">code bug</text>
<text x="505" y="193" text-anchor="middle">spec gap</text>
<text x="505" y="75" text-anchor="middle">scope change</text>
</g>
</svg>
</div>

- **Design review is conditional.** It runs before gate 2, only when the spec touches security or data.
- **Tests and code run in parallel only when it is safe.** That means the spec fixes the interfaces and no test needs a shared stack. Otherwise the test writer goes first and runs its own tests.
- **Two reviews, two anchors.** The reviewer checks the change against the spec. `/code-review` looks for bugs with no spec in mind, so it can catch a bug the spec itself asked for.
- **The fix round goes back to where the problem is.** A code bug goes to the implementer, a spec gap to the spec writer (then tests and code again), and a scope change to the analyst, who returns only what changed.
- **One commit per stage.** After each stage the orchestrator commits its files. Later changes are fixups of that commit, folded into it after gate 3.

## Where the time went

The chart at the top of this post shows the share of agent work across the eight features. The spec writer and the test writer together take about 70% of the agent time and three quarters of the output tokens. The implementer, the agent most people picture when they say "AI coding", takes 11%.

One backend change that touched security or data shows it clearly. The test writer wrote almost six times as many tokens as the implementer. By the time the implementer started, the job was "make these tests pass, as the spec says", and it took six and a half minutes.

<div class="post-table">
<table>
<thead><tr><th>Agent</th><th>Active time</th><th>Output tokens</th></tr></thead>
<tbody>
<tr><td>Spec writer</td><td>21m20s</td><td>384,285</td></tr>
<tr><td>Test writer</td><td>28m45s</td><td>496,781</td></tr>
<tr><td>Design reviewer</td><td>7m08s</td><td>89,384</td></tr>
<tr><td>Implementer</td><td>6m28s</td><td>87,677</td></tr>
<tr><td>Reviewer</td><td>4m56s</td><td>58,756</td></tr>
</tbody>
</table>
</div>

## What it caught

**A hole in an approved spec.** In the first security-sensitive feature, the spec was approved and the code was built before a code review found a flaw in the design itself. The code did what the spec said. The fix was a new stage: a design reviewer that reads the draft spec and tries to break it before any test or code exists.

**Eight "needs changes" verdicts.** The design reviewer ran 17 times and returned "needs changes" in 8 of those runs. Its findings included a weak admin token on a locally reachable backend, a way to overwrite a disabled device's final state, and a stored credential that could re-enable a disabled client. Each became a line in the spec before any test was written.

**Green tests, red review.** On a smaller ticket, all five tests passed and the reviewer still returned FAIL. A SQL query joined tables before taking the latest row, so a missing company made it return an older contact's company. No live row hit it that day, and the regression test could not tell the buggy join from the fixed one. The reviewer proved it with a read-only check.

In each case the fix was written down as a new stage, rule or brief, and it changed how the next run worked.

## What it cost

- **Time.** About 1h54m of agent work per feature on average. The smallest run took 24 minutes and the largest took 4 hours.
- **Attention.** From 2 to 46 messages from me per run, about 10 in a typical one.
- **Size.** One spec grew to about 2,600 lines, and every agent re-read it each round. Later review rounds found only wording nits, so nits now go to a known-issues list instead of another round.
- **Friction.** The guard is a word match. All 7 refusals I could read were read-only commands that contained the word "commit", not an agent doing something dangerous.

## Limits of this evidence

These are one person's runs on their own projects. They are not a benchmark. I did not build the same features by vibe coding, so I can say what the structure cost and what it caught, not that it is faster or less buggy in general. Runs from before the reporting tool existed are not counted.

## When I use it

I write the spec first when a mistake would be invisible in the result: security, money, personal data, or code someone else will maintain. I vibe code prototypes, one-off scripts and low-risk fixes. A good test is whether I could tell by looking that the result is wrong.

The agents, hooks and rules are open source: [github.com/constantine2nd/sdlc-agents](https://github.com/constantine2nd/sdlc-agents). The numbers come from its README and the pipeline's run logs, taken in December 2026.
