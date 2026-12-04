# Default agent implements a tenant check on /enqueue

- **Date:** 2026-12-03
- **Agent and model:** Default Copilot agent in VS Code. Model: GPT-6 Luna (picker set to Auto)
- **Repo and commit:** dberlin58/scra-copilot, commit 73fad65

## Prompt
Prompt to planner agent: Enforce tenant isolation on /enqueue by matching X-Tenant-Id to the token's tenantId claim.
Prompt to default agent after plan created: Implement the plan above. Also: return 403 if either the header or the tenantId claim is empty; use exact, case-sensitive comparison; return ProblemDetails without echoing tenant values; add `public partial class Program {}` and a test project using WebApplicationFactory with a fake Redis; do not change /auth/token or the worker.

## What the agent did
- Checked `git status` first and left unrelated working-tree changes alone (a deleted `RagPortfolio.slnx` and untracked renamed solution files).
- Changed `/enqueue` in `Program.cs` to compare the header and the token claim before any Redis call.
- Added `public partial class Program {}`, a new xUnit test project, and 10 integration tests with a mocked Redis connection.
- Updated `Api.http` and the README, and ticked only the `/enqueue` roadmap item.
- Reported: tests 10/10 passing, API build with 0 warnings and errors, `git diff --check` clean.

The core of the change:

```csharp
var tenantHeader = context.Request.Headers["X-Tenant-Id"];
var headerTenantId = tenantHeader.Count == 1 ? tenantHeader[0] : null;
var claimTenantId = context.User.FindFirst("tenantId")?.Value;

if (string.IsNullOrWhiteSpace(headerTenantId)
    || string.IsNullOrWhiteSpace(claimTenantId)
    || !string.Equals(headerTenantId, claimTenantId, StringComparison.Ordinal))
{
    return (IResult)Results.Problem(
        statusCode: StatusCodes.Status403Forbidden,
        title: "Forbidden",
        detail: "The request tenant is not authorized.");
}
```

## Verdict
Approve with changes. The code is correct and tightly scoped. It is stricter than I asked in one way: a repeated X-Tenant-Id header is rejected.

## What went well
- Check runs before Redis is touched, so a rejected request cannot enqueue.
- Ordinal comparison, fixed error text, no tenant values in the response.
- Left `/auth/token`, the middleware, and the worker alone, and said so.
- README claim was precise: only the `/enqueue` item ticked, query-level filtering left open.

## Failures and concerns
- **Tests depend on a committed dev secret.** After four failed test runs, the agent replaced the test's own JWT settings with the real values from `appsettings.json`. Most likely `Program.cs` reads the key before a test override applies. The tests now break if the key moves to a secret store, and a copy of the dev key sits in test code.
- **Repeated patch failures.** About five `apply_patch` attempts on the README and `Api.http` failed over a masked `******` placeholder in the curl example. The agent checked the final `Api.http` for stray placeholders. [Confirm the README has none: search for `******`.]
- **Success test is shallow.** It confirms one push to the queue happened, not that the pushed payload contains the request text.
- **Logging.** The existing middleware writes the raw `X-Tenant-Id` value to the log before any check. Denied requests are not logged.
- **Body binding runs first.** A malformed body returns 400 before the tenant check can return 403.

## How I checked
Read the full diff, then mutation-tested the agent's tests. See [the mutation testing note](2026-12-03-mutation-testing-agent-tests.md).

## Takeaway
A green test run and a clean summary are not evidence that the tests are strong. Review the diff, then try to break the code.
