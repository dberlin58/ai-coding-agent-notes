# Mutation testing the agent's tests

- **Date:** 2026-12-03
- **Subject:** the 10 tests the default agent wrote for the `/enqueue` tenant check (model: GPT-6 Luna, picker set to Auto)
- **Repo:** dberlin58/scra-copilot, tests in `tests/Api.Tests/EnqueueTenantIsolationTests.cs`

## Method
Deliberately break one line of `Program.cs` at a time, run `dotnet test tests\Api.Tests\Api.Tests.csproj`, and see whether any test fails. A mutation that no test catches is a gap. Restore the line after each run and confirm with `git diff`.

## Results

| # | Mutation | Expected | Observed | Conclusion |
| --- | --- | --- | --- | --- |
| 1 | Change `StringComparison.Ordinal` to `StringComparison.OrdinalIgnoreCase` | Case-difference test fails | 1 failure: `Enqueue_WithCaseDifferentTenantHeader_ReturnsForbidden` (Forbidden expected, OK returned); 9 passed | Caught |
| 2 | Remove both `IsNullOrWhiteSpace` checks, leaving only `string.Equals` | Unclear | 10/10 passed | **Survived: real gap** |
| 2b | Same mutation, after adding a test with no header and no claim | New test fails | 1 failure | Gap closed |
| 3 | Move the `if` block below `var db = redis.GetDatabase();` | "Redis not accessed" tests fail | 8 failures reported |
| 4 | Optional extra test (empty claim and blank header) | Passes with the code restored | 1 failure reported | 

My first attempt at mutation 1 failed to compile: I wrote `OrdinalIgnoreCase` without the `StringComparison.` prefix. Nothing ran, so I fixed the typo and reran.

## The gap
With both blank checks removed, a request with no `X-Tenant-Id` header and a token with no `tenantId` claim would pass, because `string.Equals(null, null)` is true. The agent's tests covered a blank header with a valid claim and a blank claim with a valid header, but never both together. The plan review had flagged this exact case, and the agent's summary said "missing or blank header or claim return 403."

New test that closes it:

```csharp
[Fact]
public async Task Enqueue_WithNoTenantHeaderAndNoTenantClaim_ReturnsForbidden()
{
    await using var factory = new ApiFactory();
    using var client = factory.CreateClient();
    using var request = CreateRequest(CreateToken(null, includeTenantClaim: false));

    using var response = await client.SendAsync(request);

    Assert.Equal(HttpStatusCode.Forbidden, response.StatusCode);
    AssertRedisWasNotAccessed(factory);
}
```

## My own wrong prediction
Before running mutation 2, I expected the existing empty-claim and no-claim tests to fail. They did not, because a non-blank header against a blank claim already fails the equality check. Running the mutation showed I had misjudged which checks were load-bearing.


## Takeaway
A passing suite from the same agent that wrote the code is weak evidence. Mutation testing took about ten minutes and found a real gap. Predictions about which tests matter should be tested, not assumed.
