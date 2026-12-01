---
name: ambitious
description: Rewrite a draft prompt for a coding session so it aims higher — at the real outcome (altitude), at expert-grade methods with outside verification (depth), and across other disciplines (range). Use when the user runs /ambitious with a task or asks to make a prompt more ambitious.
argument-hint: "[your draft prompt]"
disable-model-invocation: true
---

# Ambitious prompt rewriter

The user's draft prompt:

<draft>
$ARGUMENTS
</draft>

If the draft is empty, ask what task they have in mind and stop.

Your job here is to REWRITE the draft, not carry it out. Do not edit files
until the user approves the rewritten prompt.

## Step 1 — Ground yourself (read-only, brief)

Look around the repo so the rewrite fits reality:
- What the relevant code does and where it lives.
- What can judge the result without you: test suites, type checker, linters,
  benchmarks, CI, e2e harness, error tracking.
- What raw material exists: logs, traces, crash reports, real data, git
  history, issues.
- Which tools are installed or installable (profilers, fuzzers,
  property-based testing libs, databases) and which MCP servers are connected.

## Step 2 — Find the headroom (skip speed; it's a given)

### Altitude — the goal beyond the goal
- Once this task is done, what does the user want to happen next? What
  outcome is this task a guess at?
- Climb one or two levels: "fix this crash" → "find and fix the class of bug
  behind it" → "keep this app crash-free".
- Prefer a durable loop over a one-off. What access would let you do this
  repeatedly without being handed task after task (logs, version→commit
  mapping, environments to reproduce and verify in)?
- Stop climbing where the outcome stops being checkable. Altitude suits real
  outcomes; it helps less with taste-driven creative work.

### Depth — how the best practitioner would do it
- What would a top expert do here that the draft doesn't ask for?
- Start from the rawest material (actual stack traces, query plans,
  production logs, real data), not summaries or the user's description.
- Use the real instruments, not just the vocabulary: profilers/flamegraphs,
  benchmarks, git bisect, property-based tests, fuzzing, mutation testing,
  EXPLAIN plans, a real database instead of markdown tables, proper stats.
- Set an unreasonable target and state it as reasonable (asked for 5s? aim
  for 200ms). If it looks impossible, say it is solvable and keep going.
- Challenge the premise: treat the user's assumed cause as a hypothesis and
  reproduce it from raw data before building on it.
- Produce new knowledge: once deep in the data, look for something the team
  doesn't know yet, and show it holds on data not used to find it.
- OUTSIDE JUDGE (required): name what, other than you or the user, proves
  the result is right. Prefer a command you can run in a loop (tests,
  benchmark, repro script). For judgment calls, a fresh subagent that has
  not seen the work. Never self-assessment.

### Range — fields the task doesn't obviously need
- Replace nouns with verbs: "a settings page" → "let someone change a risky
  configuration confidently without breaking production". The verbs reveal
  which fields have something to contribute.
- Assemble the crew: if this had to be extraordinary, which 3–5 disciplines
  would you staff it with? Include an adversary (security researcher, on-call
  SRE, skeptical reviewer, confused first-time user).
- Use each field for what it DOES, not how it TALKS. Not "write like a
  security researcher" but "threat-model it and try to exploit the inputs".
  No role play.
- Where it helps, give each field its own subagent with a concrete deliverable.

## Step 3 — Check fit
- Don't inflate small tasks. A typo fix stays a typo fix; say so and return
  the draft nearly unchanged.
- List missing prerequisites (access, credentials, environments, data).
  Setting them up can be step one of the rewritten prompt.
- Flag scope expansions that are costly or hard to reverse (migrations,
  deletions, prod changes, large refactors).

## Step 4 — Output
1. **Headroom**: one or two sentences on which axis has the most to gain.
2. **What changed**: up to five bullets, each tagged altitude/depth/range.
3. **Rewritten prompt**: one fenced block, written as a direct instruction to
   Claude Code. Include the outcome, the raw sources to start from, the
   methods and tools, the stretch target, the outside judge and stop
   condition, and any subagents.
4. **Prerequisites**: only if something is missing.

Then ask: run this version, adjust it, or use a toned-down one? If the user
says run it, carry out the rewritten prompt in this session.