# AI Coding Agent Evaluation Notes

Short, evidence-based notes on how AI coding agents handle real engineering tasks. Each note records the exact prompt, what the agent did, how I checked it, and what I would change next time.

The test bed is [scra-copilot](https://github.com/dberlin58/scra-copilot), a portfolio project that combines a .NET API with a Python AI service. All data is synthetic, and nothing here comes from an employer.

## Notes

| Date | Note | Main finding |
| --- | --- | --- |
| 2026-12-02 | [Planner agent edited files](notes/2026-12-02-planner-agent-edited-files.md) | A "planning" agent edited code because it had edit tools and the chat mode allowed edits |
| 2026-12-03 | [Restricting tools vs. chat mode](notes/2026-12-03-planner-tools-restriction-comparison.md) | Removing edit tools kept the agent plan-only in both Plan and Interactive modes (3 runs) |
| 2026-12-03 | [Implementing a tenant check](notes/2026-12-03-enqueue-tenant-check-implementation.md) | Correct, well-scoped code and 10 passing tests, with a design weakness in how the tests get their JWT settings |
| 2026-12-03 | [Mutation testing the agent's tests](notes/2026-12-03-mutation-testing-agent-tests.md) | A passing suite hid a real gap: no test covered a missing header and a missing claim together |
| 2026-12-03 | [Creating tests for the chunker](notes/2026-12-03-create-chunker-tests.md) | Focused tests with 18 passing; direct probing showed `split_into_chunks` does not validate its own arguments, and overlap larger than chunk size silently returns no chunks |

## How I run each evaluation

1. Write the task as a prompt and save it word for word.
2. Record the agent, chat mode, tool restrictions, and the model shown in the picker.
3. Review every change with `git diff` before accepting it.
4. Run the tests, then deliberately break the code (mutation testing) to see whether the tests notice.
5. Write down failures by type: hallucinated API, weak test, out-of-scope change, skipped requirement, wrong assumption, or my own setup error.

## Ground rules

- Only facts from the session and my own checks. Unknown fields say "unknown" or "verify."
- No secrets, tokens, or employer material.
- One model-name field per note, taken from the tool's display.
- Small samples. Results describe these runs and are not general claims about any model.