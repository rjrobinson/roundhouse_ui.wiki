> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/backends/`][src] · [ADR 0001][adr]

[src]: https://github.com/rjrobinson/roundhouse_ui/tree/main/lib/roundhouse_ui/backends
[adr]: https://github.com/rjrobinson/roundhouse_ui/blob/main/docs/adr/0001-backend-port-multi-queue.md

# Backends

Roundhouse reads through a **backend port**, so one UI drives different job
systems. Sidekiq is the default; Solid Queue is one line:

```ruby
# config/initializers/roundhouse.rb
RoundhouseUi.backend = RoundhouseUi::Backends::SolidQueue.new
```

## What each backend supports

The UI adapts rather than showing dead controls — a section you cannot see is a
section this backend genuinely cannot serve.

| | Sidekiq | Solid Queue |
|---|---|---|
| Dashboard, Queues, Scheduled, Dead, Busy, Errors | ✅ | ✅ |
| Retries (a distinct set) | ✅ | ❌ Solid Queue has none |
| Redis pressure | ✅ | ❌ not Redis-backed |
| Workers | ✅ | ❌ follow-up |
| Capsules | ✅ | ❌ Sidekiq 7+ concept |
| Native pause | Pro/Ent only | ✅ always |
| Snapshots | ✅ | ❌ reads Sidekiq's queues through Redis |
| Audit log | ✅ | ❌ needs Redis |
| Enqueue and Edit | ✅ (opt-in) | ❌ no `push` |
| Scheduled → "Enqueue now" | ✅ | ❌ no `add_to_queue` |
| Retry a dead job | ✅ | ✅ |

Capabilities are declared, not guessed — `backend.supports?(:retries)` — so the
navigation, the command palette and the bulk actions all gate on the same list, **and
so does the route**. A controller declares its gate beside its actions:

```ruby
requires_capability :snapshots, only: %i[snapshot]
```

and a `before_action` refuses the request server-side. Hiding a control while leaving
its route open is how an ungated bulk action once emptied a set.

## Running both at once

Not supported yet: one backend per Roundhouse instance. That is
[#17](https://github.com/rjrobinson/roundhouse_ui/issues/17), and it matters
mid-migration when half your jobs have moved.

The practical workaround is two mounts in one app, each with its own backend —
but note `RoundhouseUi.backend` is global config, so this needs the issue
resolved rather than a clever routes file.

## Writing your own backend

The port is a plain object. Nothing inherits, nothing registers — duck-type it:

```ruby
class MyBackend
  def supports?(capability) = %i[dead scheduled busy].include?(capability)
  def stats            = # → object answering processed/failed/enqueued/…
  def queues           = # → queue objects
  def queue_summaries  = # → RoundhouseUi::QueueSummary structs, in ONE batch
  def queue_jobs(name) = # → an Enumerable of job entries
  def paused_queues    = # → array of names
  # …plus whatever your declared capabilities imply
end

RoundhouseUi.backend = MyBackend.new
```

Two things worth copying from the shipped adapters:

**`queue_summaries` must batch.** Reading depth and latency per queue is the
difference between two round-trips and two hundred on a sixty-queue app. The
Sidekiq adapter pipelines; the Solid Queue adapter does one grouped query. There
is a test asserting the *count*, because "it still works" passes at any cost.

**Declare capabilities honestly.** Claiming `:retries` and then raising is worse
than not claiming it — the UI will render controls that break.
