Retries let a step run again when it fails, for example when a downstream service is briefly unavailable. A step that is waiting for a retry is stored durably, so the retry still happens after the application restarts.

# Working with Retries

To retry a step you add a `RetryPolicy` with `.WithRetry(...)`. When the step's callback throws, Spindle waits for the backoff delay and then runs the step again, until it succeeds or it runs out of attempts.

```csharp
public async ValueTask<Guid> RunAsync(IFlowContext ctx, Unit _)
{
    var order = await ctx.Step(/* Place order */);

    // Try charging the card up to three times
    await ctx.Step<PaymentDto>("charge-card", "Charge card", async () =>
        {
            return await payments.ChargeAsync(order.Id);
        })
        .WithRetry(RetryPolicy.Exponential(3));

    await ctx.Step(/* Notify Customer */);

    return order.Id;
}
```

`MaxAttempts` includes the first attempt, so `RetryPolicy.Exponential(3)` runs the step at most three times. A step without a retry policy, or with `RetryPolicy.None`, runs once.

The policy can also be passed as `StepOptions` when declaring the step:

```csharp
await ctx.Step<PaymentDto>(
    "charge-card",
    "Charge card",
    () => payments.ChargeAsync(order.Id),
    new StepOptions { Retry = RetryPolicy.Exponential(3) });
```

The policy is stored when the step is first persisted. If you change the policy in your flow code, running flows keep using the policy they started with.

## Backoff

The delay between attempts depends on `BackoffKind`. After failed attempt `n`, the next attempt waits:

| `BackoffKind` | Delay                       | Example with `InitialDelay = 1s` |
|---------------|-----------------------------|----------------------------------|
| `Fixed`       | `InitialDelay`              | 1s, 1s, 1s, ...                  |
| `Linear`      | `InitialDelay × n`          | 1s, 2s, 3s, ...                  |
| `Exponential` | `InitialDelay × 2^(n−1)`    | 1s, 2s, 4s, ...                  |

The delay is then multiplied by a random factor between `1 - JitterFactor` and `1 + JitterFactor`, so many failing flows don't all retry at the same moment, and it is capped at `MaxDelay`.

```csharp
await ctx.Step(/* Sync inventory */)
    .WithRetry(new RetryPolicy
    {
        MaxAttempts = 5,
        BackoffKind = RetryBackoffKind.Linear,
        InitialDelay = TimeSpan.FromSeconds(10),
        MaxDelay = TimeSpan.FromMinutes(2),
        JitterFactor = 0
    });
```

| Property       | Default        | Allowed values              |
|----------------|----------------|-----------------------------|
| `MaxAttempts`  | `3`            | At least 1                  |
| `InitialDelay` | 1 second       | Not negative                |
| `MaxDelay`     | 1 minute       | At least `InitialDelay`     |
| `BackoffKind`  | `Exponential`  | `Fixed`, `Linear`, `Exponential` |
| `JitterFactor` | `0.2`          | Between 0 and 1             |

An invalid policy fails the flow when the step is declared, before the step runs.

## What gets retried

Only exceptions thrown by your step's callback are retried. This includes a `TimeoutException` thrown by your own code, for example from an HTTP client.

Problems inside Spindle are not retried and fail the step straight away, for example when the step's result can't be serialized.

## While a step waits

While a step waits for its retry, its status is `Waiting` and its `RetryAt` shows when it runs next. You can see both with `ISpindleRuntime.GetInstanceAsync`.

A waiting step counts as unfinished: steps that depend on it don't start, and `WaitAll`/`WaitAny` don't complete because of it. Steps that already completed are not run again.

Each attempt is recorded in the step's attempt history, with its own status, start time, end time and error.

# Retrying failed steps manually

When a step has run out of attempts, for example because a payment provider was down for an hour, you can retry it after the problem is fixed with `ISpindleRuntime.RetryAsync`.

```csharp
public async Task RetryChargeAsync(FlowInstanceId instanceId)
{
    // Retry one step
    await spindleRuntime.RetryAsync(instanceId, new NodeId("charge-card"));
}

public async Task RetryEverythingAsync(FlowInstanceId instanceId)
{
    // Retry every failed or timed-out step in the flow
    await spindleRuntime.RetryAsync(instanceId);
}
```

Each retried step gets a fresh set of attempts from its retry policy. Completed steps stay completed, the attempt history is kept, and a `WaitAll`/`WaitAny` that failed because of the step is evaluated again.

`RetryAsync` only schedules the steps. They run the next time the worker advances the flow, or on the next `RunAsync` call.

`RetryAsync` works on running, waiting, failed and timed-out flows. It throws an `InvalidOperationException` when:

- the flow is completed or cancelled,
- the flow or the step doesn't exist,
- the step isn't a failed or timed-out step,
- there is nothing left to retry, for example because another call already retried it.

## Cancellation

Stopping the host, or cancelling the token passed to `RunAsync`, interrupts a running step without failing it. The interrupted attempt is recorded as cancelled but doesn't use up one of the step's retry attempts, and the step runs again the next time the flow is advanced.

`ISpindleRuntime.CancelAsync` still cancels the whole flow, and pending retries of a cancelled flow never run.

## Upgrading

Retries need the `AddStepRetryPolicies` migration. Apply it before deploying the new version, as described in [Spindle EF Core persistence](https://github.com/Spindle-Net/Spindle/wiki/Spindle-EF-Core-persistence).
