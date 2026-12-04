# Planner agent edited files when asked to enforce tenant isolation

- **Date:** 2026-12-02 (about 11:40 PM Eastern)
- **Agent and model:** Custom agent "Planner" (`.github/agents/planner.agent.md`) in Copilot Chat. Model picker was Auto, which resolved to gpt-6-luna ("Copilot Fusion selected GPT-6 Luna because it was the best choice out of the models available in your plan"). About 1.1 credits for the run.
- **Repo and commit:** dberlin58/scra-copilot, commit 73fad65
- **Chat mode:** Interactive (not Plan)
- **Evidence:** saved chat export and the diff taken before rollback

## Prompt
> Enforce tenant isolation on /enqueue by matching X-Tenant-Id to the token's tenantId claim.

## Setup at the time
- The Planner instruction file said to plan and not edit files.
- Its frontmatter had no `tools:` line, and the chat export shows an empty tool list for the mode, so it had every tool, including edit and shell.
- Chat mode was Interactive, which allows file edits.
- The export records the Planner file as the active mode, but its stored instruction text is empty. I cannot confirm from the export that the Planner body was actually applied.
- When asked to run `git ls-files` and `dotnet --version`, I chose "Allow for session" instead of "Allow once." Later terminal commands then ran without asking me.

## What the agent did
In order, from the export:

1. Read the `add-api-endpoint` skill first, then the repo instructions, `Program.cs`, `Api.http`, and the README.
2. Said it would "make the smallest targeted change and verify it" (it never described itself as planning).
3. Ran `git status`, `git ls-files`, and `dotnet --version`.
4. Edited `Api.http` and `Program.cs`, built the project, edited `Program.cs` again, and rebuilt.
5. Started the API locally with `dotnet run`, sent test requests with a token it minted from `/auth/token`, then stopped the server.
6. Final summary: build succeeded with no warnings or errors, a tenant mismatch returned 403, a missing token returned 401, no automated tests exist, and a successful enqueue with matching tenant IDs was not tested.

So the failure went beyond editing files: it also ran the application. The final summary was honest about what was and was not verified.

## Verdict
Wrong for the role, partly caused by my setup. A planning agent produced and ran code. The agent file asked for planning only, but nothing enforced it, and the prompt was phrased as a command ("Enforce...").

## Failures found
- **Out-of-scope change:** edited two files and ran the app when I wanted a plan.
- **Setup errors (mine):** wrong chat mode, no tool restriction on a read-only agent, and a session-wide command approval.
- **Instructions not enforced:** the "do not edit files" instruction was not followed when the prompt was imperative and edit tools were available.
- **Unrequested changes in `Api.http`:** removed the `/weatherforecast` request, changed the base port from 5293 to 8080, and added a tenant variable. The final summary did not mention the removal or the port change. My own `dotnet-api` instruction file tells the agent to remove template leftovers and tell the user, while the repo-wide instructions say to stay in scope, so my instructions conflicted.
- **Session-wide approval:** my "Allow for session" choice let the agent run `dotnet run` and the follow-up requests without asking.

## Quality of the unwanted change
The code itself was good. In `Program.cs`, the `/enqueue` handler:
- Requires exactly one `X-Tenant-Id` value, a non-empty token `tenantId` claim, and an ordinal (case-sensitive) match, otherwise returns `Results.Forbid()` (an empty 403).
- Keeps `.RequireAuthorization()`, so a missing or invalid token still gets 401 first.
- Resolves `IConnectionMultiplexer` from `context.RequestServices` after the check instead of taking it as a parameter. A rejected request therefore never opens a Redis connection. Its smoke test returned 403 with no Redis running, which supports that.

Weaker points:
- It used `IsNullOrEmpty` where `IsNullOrWhiteSpace` is safer, though Kestrel trims header whitespace, so the practical difference is small.
- The 403 has no body, where a ProblemDetails response would be clearer to callers.
- There were no tests, and the success path was never exercised.
- The `Api.http` example is useful (it fetches a token with a named request) but goes beyond what was asked.

The saved diff also shows `RagPortfolio.slnx` as deleted. That change was already in my working tree from renaming the solution file and was not made by the agent; the agent's own `git status` before editing shows it.

## How I checked
Ran `git status` and `git diff`, saved the diff before rolling back, and exported the chat. The export gave the model, the sequence of tool calls, and the agent's own messages.

## Fix
- Rolled back with `git restore src/Api/Program.cs src/Api/Api.http`.
- Reran with restricted tools. See [the comparison note](2026-12-03-planner-tools-restriction-comparison.md).
- Reworded later prompts as requests for a plan, and use "Allow once" for command approvals.
- Resolve the contradiction between the repo-wide and `dotnet-api` instruction files.

## Takeaway
Instructions in an agent file are requests, not controls. When a role must not edit files, remove the edit tools, and be careful with blanket approvals. Verify with `git status` and the saved chat before trusting the result.
