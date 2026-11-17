# How I Found and Fixed the Wrong Error in Agentling's README

## Overview

I worked on agentling which is a Python library and found that its README was telling people to expect the wrong error. The error table said the agent loop raises `ModelOutputError` when it can't read a tool call but the code actually tries to get the model to correct its output first and then raises `ModelError`. I wrote a script to see what really happened and then fixed the row in the README. I opened [PR #37](https://github.com/lunarstack-co/agentling/pull/37) on November 4, 2026 and the maintainer approved and merged it on November 5 about 12 hours later. I also used my voice guard which is a tool I built to check my comments and PR writing against a voice guide I wrote myself. It stopped my PR description once so I changed it before posting.

## What happened

### Finding the issue

I ran my issue-scout skill several times between October 25 and November 3. My first scan on October 25 didn't finish but my third one did and graded the top 5 results. My fourth scan on November 3 came back with 361 results and 114 made it through my filters. I went through the top 45 myself and picked issue #21 in lunarstack-co/agentling. This is the line from my scan notes:

> "2026-11-03 scan ...: 361 results, 114 survived the filters. ... Picked by hand from the top 45: lunarstack-co/agentling #21"

The maintainer had opened it that same day and this is what it said:

> "The error table in the README says the loop raises `ModelOutputError` for unparseable tool calls. It doesn't. The loop corrects the model a few times, and then raises a plain `ModelError`."

### Claiming the issue, and what my voice guard caught

My voice guard checks my writing against the rules in my own voice guide before I post anything. On November 3 it stopped my claim comment twice and finally passed it on the third try. These were the rules it showed me:

```
- 2026-11-03 16:37 [manual] stop: rule broken: "I promise what I will do next (reproduce, investigate, report), never a fix, a date, or a guarantee." | target: claim-agentling-21.md
- 2026-11-03 16:38 [manual] stop: rule broken: "A claim says which issue, the first thing I will do, and when I will report back, measured in my real evening and weekend blocks." | target: claim-agentling-21.md
- 2026-11-03 16:39 [manual] pass
```

### Proving the bug before touching anything

After I claimed the issue I wanted to see the problem for myself instead of just assuming it was wrong. I made a scratch script using agentling's `ScriptedModel` and had it send three turns of broken tool call JSON (just `{`). This is what the script printed:

```
raised: ModelError
module: agentling.errors
message: Model produced unparseable tool calls on 3 consecutive turns: Invalid tool call arguments: '{'
model calls made: 3
```

That showed me the README really was wrong. The loop gave the model three chances to fix the tool call and then raised `ModelError` instead of `ModelOutputError`. I posted my claim on the issue on November 3 and added a comment showing my reproduction result after I opened the PR.

### The fix

All I needed to fix was one row in the README's error table. I left the code alone since that part was already working and it was the docs that were wrong.

```diff
-| `ModelOutputError` | The output can't be used, such as `provider_data` that isn't JSON-serialisable. The loop raises it for unparseable tool calls. | no |
+| `ModelOutputError` | The output can't be used, such as `provider_data` that isn't JSON-serialisable. For an unparseable tool call the loop asks the model to fix it, then raises `ModelError` if the model keeps failing. | no |
```

I also wanted to make sure the repo's README test was actually reading this table. I changed the Retryable cell from `no` to `yes` and `tests/test_readme.py` failed (1 failed, 11 passed). Then I changed it back and everything passed again (12 passed).

### What my voice guard caught in my PR description

On November 4 I ran into a bigger issue with my PR description. At 10:53 PM the guard stopped it because of the rule "One short sentence, no apology." I had written too much about how I used AI. This was my draft:

> BEFORE: "I used Claude Code to search the code for where the loop raises each error, to draft the scratch script and this description, and to run the checks. I read the loop code, ran the script myself, and checked the new wording against what it printed."

I shortened it to one sentence and at 10:55 PM the guard passed it. This is what actually went into the PR:

> AFTER: "Drafted and checked with Claude Code; the run and the output are mine."

### Checks before opening the PR

My ship-gate blocked me three times on November 4. Twice it was because I was still on `main` instead of my fix branch, and once it couldn't read a command I typed. Once I switched branches it passed and this was the result:

```
## 2026-11-04 23:06 [manual] lunarstack-co/agentling @ docs/readme-model-output-error (base main)
- verdict: PASS
  - Lint: `uv run ruff check src tests examples` -> ok (1s)
  - Types: `uv run mypy src tests examples` -> ok (1s)
  - Tests: `uv run pytest --deselect tests/test_agent.py::test_parallel_timeout_keeps_other_results` -> ok (8s)
```

### The result

I opened PR #37 at 11:07 PM on November 4. CI passed on Python 3.11, 3.12, and 3.13. This is from `gh pr checks 37`:

```
test (3.11)	pass	17s
test (3.12)	pass	15s
test (3.13)	pass	14s
```

On November 5 the maintainer approved it and left this review:

> "Looks great. Can you optionally star the project to support?"

The maintainer merged it a minute later and issue #21 closed automatically. Now the README tells people what error the code actually raises instead of giving them the wrong one.

## Limitations and what's next

My change only fixed the docs and I didn't add a test for the new wording. So if the loop starts doing something different it's possible the README could fall behind again and nothing would catch it. My reproduction script was also just a scratch file and I never committed it. One test called `test_parallel_timeout_keeps_other_results` fails on my Windows PC even when I'm on `main` so I skipped it each run instead of figuring out why. My own tools showed another gap on November 8 after the merge when repro-check rejected my report because I didn't list the OS, agentling version, or Python version. This is part of what it printed:

```
{"name": "env-recorded", "grade": "fail", "evidence": "repro report names no OS, no Agentling version/commit, no Python version; CONTRIBUTING asks for Agentling and Python versions"},
"verdict": "reject"
```

Next time I will run repro-check and plan-check before opening the PR and make sure I record my environment in the report. If I work on agentling again I would offer a test that checks the README's error table against the errors the loop actually raises.
