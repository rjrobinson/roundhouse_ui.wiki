> Documents Roundhouse **0.11**. Issues: [#35][i35], [#36][i36]

[i35]: https://github.com/rjrobinson/roundhouse_ui/issues/35
[i36]: https://github.com/rjrobinson/roundhouse_ui/issues/36

# Forecast and capacity

The first question in a backlog incident is not *how long if arrivals stopped* —
it is **will this clear at all**. Those are different questions, and the second
one needs net velocity rather than throughput.

## Reading the Forecast column

On the Queues page and each queue's own page:

| Reading | Means |
|---|---|
| `clears in ~35m` | Draining. Depth divided by the measured net rate. |
| `stalled` | Under one job a minute in either direction. Nothing is happening. |
| `growing 12/s — will not drain` | Arrivals exceed throughput. **This one is the alarm.** |
| `measuring…` | Only one sample so far. Wait one poll interval. |
| `clear` | Empty. |

**`measuring…` is not a bug.** Velocity needs two samples, so the first paint
cannot know one. It says so rather than showing a zero, because a zero is a
claim. If it never resolves, your poll is failing — check the "live" indicator
in the header.

### Why the numbers move smoothly

Depth is an integer and polls are seconds apart, so a single sample's velocity is
quantised and noisy enough that one unlucky tick would flip the label between
"clears in 35m" and "will not drain". The velocity is smoothed, so the label
reflects a trend rather than a tick.

A queue that disappears and comes back starts measuring afresh — stale velocity
is discarded rather than blended into the first new sample.

### Why "stalled" is a rate, not a ratio

Under one job a minute in either direction. Deliberately a rate rather than a
fraction of depth, so a 20-job queue draining at 0.3/s reads as *draining*, not
as stuck. A queue with 900 jobs moving one a minute is technically draining —
in fifteen hours. The forecast will say so, which is more useful than "clearing".

## Reading Capacity

On the Metrics page, with a 15m / 1h / 4h deadline picker:

> **+18** · on top of 5 — 23 threads to clear in time

Two things it is doing that are worth knowing.

**Arrivals are in the arithmetic.** The required rate is
`backlog / deadline + measured inflow`, not `backlog / deadline`. Sizing to the
backlog alone under-provisions exactly when it matters, because work keeps
arriving while you drain.

**It is whole-fleet, not per queue.** Sidekiq counts processed jobs globally, so
there is no honest way to say what share of throughput belongs to one queue. A
per-queue thread count would be inventing the split, so it is not offered.

| Reading | Means |
|---|---|
| `5 ✓` | The current fleet clears it inside the deadline. |
| `+18` | Add 18 threads. The note gives the total. |
| `—` with "no workers reporting in" | No process set. Nothing to divide by. |
| `—` with "no throughput" | Nothing has completed yet; no rate to measure. |

### Threads, not processes

It reads **total configured threads** across every reporting process — not
threads busy this instant. Busy-count goes to zero on an idle fleet, and
dividing a required rate by zero would claim infinite headroom.

Translate to processes yourself: 23 threads at concurrency 5 is five processes.

## The honest limits

- **Both are measurements over a short window**, not predictions. A queue whose
  arrival rate is spiky will give you a forecast that moves. Read the direction,
  not the decimal.
- **They need the tab open.** Velocity comes from consecutive polls in your
  browser; nothing is stored. Close the tab and the measurement restarts.
  Persisting it is the retention question in
  [#34](https://github.com/rjrobinson/roundhouse_ui/issues/34).
- **Capacity assumes threads are interchangeable.** If your backlog is one slow
  job class and your fleet is busy with another, the number is optimistic.

## During an actual incident

1. **Queues, sorted by Forecast.** Growing queues sort to the urgent end.
2. **Anything growing?** That is where the problem is. A draining queue with a
   large depth is unpleasant but self-correcting.
3. **Metrics → Capacity** for what it takes to clear by when you need it.
4. **Errors** to see whether the growth is retry churn rather than real load —
   a job failing and retrying forever inflates arrivals without doing work.
5. **[Pause](Pausing-queues)** if the work is harmful, remembering a paused
   queue keeps growing. That is the point; the depth is the bill.
