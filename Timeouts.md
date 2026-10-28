Timeouts limit how long a single attempt of a step may run, so a step that hangs doesn't block the rest of the Flow forever.

# Working with Timeouts

To add a timeout you add a `TimeoutPolicy` with `.WithTimeout(...)`. Pass the step context's `CancellationToken` to the code you call, so the work stops when the timeout is reached.

```csharp
public async ValueTask<Guid> RunAsync(IFlowContext ctx, Unit _)
{
    var order = await ctx.Step(/* Place order */);

    var label = await ctx.Step<ShippingLabelDto>("create-label", "Create shipping label", async stepCtx =>
        {
            return await shipping.CreateLabelAsync(order.Id, stepCtx.CancellationToken);
        })
        .WithTimeout(new TimeoutPolicy { Timeout = TimeSpan.FromSeconds(30) });

    await ctx.Step(/* Notify Customer with the label */);

    return order.Id;
}
```

When the 30 seconds are up, Spindle cancels `stepCtx.CancellationToken` and gives the step `CancellationGracePeriod` (5 seconds by default) to stop. After that, the attempt counts as timed out, even if the step returned a value while it was stopping.

## What happens on a timeout

`Behavior` decides what happens after a timeout:

- **`Fail`** (default): the attempt fails. If the step has a retry policy with attempts left, it is retried. Otherwise the step ends as `TimedOut`, and awaiting it throws a `TimeoutException`.
- **`Cancel`**: the step ends as `TimedOut` and the whole Flow is cancelled. The step is not retried.
- **`Continue`**: the step completes with `default` (`null`, `0`, ...) and the Flow carries on. The step is not retried.

Timeouts work together with [Retries](https://github.com/Spindle-Net/Spindle/wiki/Retries). Each attempt gets the full timeout:

```csharp
await ctx.Step<ShippingLabelDto>(/* Create shipping label */)
    .WithTimeout(new TimeoutPolicy
    {
        Timeout = TimeSpan.FromSeconds(30),
        CancellationGracePeriod = TimeSpan.FromSeconds(10),
        Behavior = TimeoutBehavior.Fail
    })
    .WithRetry(RetryPolicy.Exponential(3));
```

If an optional step shouldn't hold up the Flow, use `Continue` and handle the default value:

```csharp
var recommendations = await ctx.Step<List<ProductDto>?>(/* Fetch recommendations */)
    .WithTimeout(new TimeoutPolicy
    {
        Timeout = TimeSpan.FromSeconds(5),
        Behavior = TimeoutBehavior.Continue
    });

// recommendations is null if the step timed out
```

| Property                  | Default    | Allowed values                |
|---------------------------|------------|-------------------------------|
| `Timeout`                 | (required) | Greater than zero             |
| `CancellationGracePeriod` | 5 seconds  | Not negative                  |
| `Behavior`                | `Fail`     | `Fail`, `Cancel`, `Continue`  |

## Code that ignores cancellation

Spindle can't stop code that ignores the `CancellationToken`. If the step is still running after the grace period, Spindle stops waiting for it and moves on, but the code keeps running in the background:

- it can still cause side effects, such as sending an email,
- it can run at the same time as a retry of the same step,
- whatever it returns or throws is ignored.

To avoid this, pass the `CancellationToken` to everything the step calls, and make steps that may be retried safe to run more than once.
