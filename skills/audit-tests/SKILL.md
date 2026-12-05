---
name: audit-tests
description: Audit the tests a PR adds or changes and report which ones catch a mistake we care about and which are noise; remove, rewrite or move them after approval. Use when asked to audit, review, prune, or clean up tests before a merge.
---

# Audit tests

A test is useful when it catches a mistake we care about. Make every retained test earn its execution and maintenance cost. Deletions, consolidations and moves are first-class deliverables.

The audit is read-only. Report the verdicts and wait: change or delete a test only after the user approves that verdict.

## Scope

The tests, fixtures and test helpers that the PR adds or changes (diff against the PR base). Change no production code: a product bug that a test reveals is reported, not fixed. The project's own testing rules win over this skill.

## Method

Read each subsystem's production code before its tests, and name its behavior contracts and the realistic regressions worth protecting. A contract comes from what outside callers observe (entry points, stored state, emitted records, user-visible output), never from how the code is shaped today.

For each test, state the mistake it catches as one plausible production change that turns it red. A test with no such change is noise.

Prefer tests of the whole system through its real entry points over unit tests, and a simulated server that speaks the external service's protocol over mocks of the client's calls. A unit test must demonstrate an independent contract to stay.

## Noise

- **Mirrors the implementation**: restates a table, regex, constant or call sequence of the code; calls private functions; rebuilds internal keys; mocks the code on the path.
- **Fails on a harmless refactor**: pins what isn't the rule. Exact error text where the rule is "rejected"; internal names, stages, record counts or shapes; whole internal objects; stored defaults; markup or selectors; a request count that no product rule fixes.
- **Stays green when the behavior is broken**: assertions that can't fail, checks skipped on an unexpected response, bounds that an idle system satisfies, expected values produced by the code under test.
- **Depends on the machine**: wall-clock windows, fixed sleeps followed by counts, states that last a moment, deadlines of seconds, random draws, test order. Judge from the code what happens when everything runs ten times slower.
- **Duplicates**: another retained test fails on the same regression. Verify that it does; don't trust the resemblance.
- **Covers nothing used**: a feature, endpoint, fixture or mock that no production path or retained test consumes.
- **Costs more than it protects**: a slow test whose rule a faster one can carry. A suite too slow to run in full gets skipped, so measure durations and weigh each end-to-end test's time against what it alone catches.
- **Can't be found**: a file location or test name that doesn't say what behavior it protects, so the next author writes the same test again.

A helper or fixture shared by many tests is often the single cause; name it first.

## Verdicts

- **Keep.**
- **Rewrite** when the rule is worth protecting and the test protects it badly: assert the outcome through a production entry point, wait on conditions, build on states that last. Repair a valuable flaky test; don't preserve its retry tax.
- **Consolidate** overlapping tests around the strongest behavior check.
- **Move or rename** so the test sits and is named where the next author will look for it.
- **Remove**, with the fixtures, helpers and mocks that become unused.

Test infrastructure (simulators, fakes) earns tests only for behavior that product tests rely on and wouldn't catch themselves.

## Report

Lead with the tally per verdict. The approver decides from the report alone, so each test that isn't kept gets:

- its name and location;
- the rule it claims to protect, in one sentence;
- why it's noise, with the line and construct as evidence, and the harmless change that breaks it or the broken behavior it misses;
- what the verdict costs: the behavior left unprotected, or the retained test that still protects it;
- for a rewrite or a move, the proposed form or place.

Group tests that share a cause. Close with the product bugs found and the time the suite takes now.

## After approval

Apply only the approved verdicts. Red-check each rewritten test: break the behavior it names and see it fail. Report coverage lost, and any time or order dependence that remains with its margin.

The machine is shared: never load it to provoke flakiness (no oversubscribed runs, no parallel stress runs). To see a test on a slow system, run it in a container with restricted CPU.
