> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/cancellation.rb`][src] · Reference: [README § Cancelling jobs][readme]

[src]: https://github.com/rjrobinson/roundhouse_ui/blob/main/lib/roundhouse_ui/cancellation.rb
[readme]: https://github.com/rjrobinson/roundhouse_ui#cancelling-jobs

# Cancelling jobs

**Cancellation is cooperative.** Ruby cannot safely kill a running thread, so
nothing here interrupts work already in progress — it stops work from *starting*,
and lets a long job notice it should stop.

Anyone expecting a Cancel button to halt a running job is going to be
disappointed, and it is better to know that before the incident.

## Install the middleware

```ruby
# config/initializers/sidekiq.rb
Sidekiq.configure_server do |config|
  config.server_middleware { |chain| chain.add RoundhouseUi::CancelMiddleware }
end
```

Cancel is also **off by default**: set `c.cancel_enabled = true` to render the button
and open the route. Without the middleware (or jobs that poll
`RoundhouseUi.cancelled?(jid)`), the Cancel button records a flag nothing reads.

> **Sidekiq only.** Solid Queue does not advertise `:cancel`.

## What Cancel does

The Busy page's Cancel button flags a job's JID.

| Job state | Effect |
|---|---|
| Queued, scheduled, or retrying | Dropped before it runs ✅ |
| **Currently running** | Continues, unless it checks ⚠️ |

For a job to abandon itself mid-flight, it has to ask:

```ruby
class BackfillWorker
  include Sidekiq::Worker

  def perform(account_id)
    Account.find(account_id).records.find_each do |record|
      break if RoundhouseUi.cancelled?(jid)   # ← the cooperative bit
      process(record)
    end
  end
end
```

Worth adding to any job that loops over a large collection. That is exactly the
job someone will want to stop.

## Timing and cost

The middleware is close to free when nothing is cancelled. Rather than checking
each job's JID against Redis, it asks *"is anything cancelled at all?"* from a
process-local gate refreshed at most every two seconds, and only does the exact
per-job lookup while cancellations are pending.

The tradeoff is the honest one: **a cancellation takes up to ~2s to reach a
worker process.** The UI and your workers are separate processes, so expect a
brief lag after clicking Cancel. Jobs already in flight are unaffected either
way, since cancellation is cooperative.

`RoundhouseUi.cancelled?(jid)` — what a long-running job polls — is never gated,
so it always reads current state. A job checking in a loop sees a cancellation
immediately.

## Cancelled flags expire

The set carries a TTL (24h), so stale flags clean themselves up. A JID cancelled
long ago will not silently kill a re-used identifier.

## What to reach for instead

| You want | Use |
|---|---|
| Stop this one job before it runs | Cancel |
| Stop a whole queue being worked | [Pause](Pausing-queues) |
| Get rid of the work entirely | [Purge](Snapshots-and-purging) |
| Stop a job that is running *right now* | Nothing here — restart the worker |

That last row is the honest one. If a job is wedged and you need it dead, the
answer is a worker restart, and no admin UI can change that.
