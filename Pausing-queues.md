> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/pause.rb`][src] · Reference: [README § Pausing queues][readme]

[src]: https://github.com/rjrobinson/roundhouse_ui/blob/main/lib/roundhouse_ui/pause.rb
[readme]: https://github.com/rjrobinson/roundhouse_ui#pausing-queues

# Pausing queues

The most confusing part of Roundhouse, because the answer depends on which job
system you run. Find your row and stop reading:

| You run | Do this | Enforced? |
|---|---|---|
| **Solid Queue** | Nothing | ✅ natively |
| **Sidekiq Pro / Enterprise** | Nothing | ✅ natively |
| **OSS Sidekiq** | Install `RoundhouseUi::Fetch` | ✅ once installed |
| **OSS Sidekiq**, nothing installed | — | ❌ recorded only, and the UI says so |

## OSS Sidekiq

Sidekiq's open-source fetcher has no concept of a paused queue, so pausing has
to happen where jobs are pulled:

```ruby
# config/initializers/sidekiq.rb
Sidekiq.configure_server do |config|
  config[:fetch_class] = RoundhouseUi::Fetch
end
```

`RoundhouseUi::Fetch` subclasses `Sidekiq::BasicFetch` and skips paused queues,
inheriting all of Sidekiq's weighting and ordering. Restart your workers.

Until it is installed, the Queues page records pauses and **warns that they are
not enforced**. That warning is not a guess — the web process and your workers
are separate, so Roundhouse checks whether a fetcher has actually reported in.
If you install it and the warning persists, your workers have not restarted.

## Sidekiq Pro and Enterprise

**Install nothing.** Pro ships enforced pause and Roundhouse uses it automatically:
when `Sidekiq::Queue` responds to `pause!`, Roundhouse delegates to it instead of
writing its own registry. Any Pro worker then enforces pauses with no Roundhouse
fetcher installed.

How Pro enforces it is Pro's business and is not documented here — nothing in this
project exercises it, so anything we wrote about it would go stale unnoticed.

When Roundhouse detects Pro it delegates to `Sidekiq::Queue#pause!`, reads
paused state from Pro's registry, advertises `native_pause`, and drops the
warning.

Two things not to do on Pro:

- **Do not install `RoundhouseUi::Fetch`.** It is unnecessary, and on
  `super_fetch` installs it would displace reliable fetch and lose its
  crash-recovery guarantees — a real regression in exchange for nothing.
- **Do not set `pause_enabled = false`.** Pause genuinely works; turning it off
  only hides a feature you already have.

### Why Roundhouse never writes Pro's Redis key directly

Pro's fetchers read the paused set once at startup and afterwards only update on
the `pro:config` pubsub message that `pause!` publishes. Writing the key
directly would leave every running worker pulling the queue until it restarted —
a pause that looks applied in the UI and is not. So Roundhouse always goes
through `Sidekiq::Queue#pause!`.

## Solid Queue

Native, nothing to install, no warning. Pause is a row in Solid Queue's own
tables and its workers honour it.

## Turning the feature off entirely

```ruby
c.pause_enabled = false
```

**Rarely what you want.** It removes the controls and the state filter from the
Queues page. It does not make pausing safer — it makes it unavailable. The only
good reason is that you want the buttons gone from an install where nobody
should be pausing anything.

## What pausing does and does not do

- ✅ Stops **new** jobs being pulled from that queue.
- ❌ Does **not** stop jobs already running. Those finish. See
  [Cancelling jobs](Cancelling-jobs) for in-flight work.
- ❌ Does **not** stop jobs being *enqueued*. Your app keeps pushing; the queue
  grows. Watch the [forecast](Forecast-and-capacity) while paused — "growing
  12/s — will not drain" is the expected reading, not a fault.

A paused queue that keeps growing is doing its job. It is holding work back
while you fix something, and the depth is the bill for the time you take.

## Finding what is paused

The Queues page has **All / Active / Paused** chips. Every pause and resume is
also recorded in the audit log with who did it — useful when a queue has been
quietly paused since last Tuesday and nobody remembers why.
