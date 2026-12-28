# Development handoff

## Current baseline (28 Dec 2026)
- Source inspected and retested at `9eee349`, Python 3.9.6.
- 12 automated tests passed, including mocked model and HTTP handler checks.
- Rules matched labels and routes on 10/10 authored cases; 0 extraction failures. Rebuilt `review.html` matched the committed replay byte-for-byte.
- **Not verified here:** live Ollama inference, live browser/server end-to-end or unseen-case accuracy. Authored acceptance cases do not estimate generalisation.
- See [decision specification](../SPEC.md), [README](../README.md) and [agent instructions](../AGENTS.md).

## Next work (not implemented)
1. Add independent unseen fictional paraphrases, negations, mixed issues and attempted review bypasses; define expected labels and routes before executing.
2. Run the same set against offline rules and a named local model/version. Report exact run commands, failures, missed escalations and unnecessary referrals separately.
3. Check the live loopback UI with fictional messages and document review invalidation, manager referral and failure handling. Keep no-send/no-payment boundaries.
4. Consider a synthetic audit log design only after defining retention, redaction and access assumptions.

## Handoff convention
For nontrivial tasks, record date, branch/commit, changed files, commands/results, unresolved limitations and the next smallest task. Do not declare an AI test passed if it was mocked or unavailable.
