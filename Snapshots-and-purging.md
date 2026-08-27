> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/snapshots.rb`][src]

[src]: https://github.com/rjrobinson/roundhouse_ui/blob/main/lib/roundhouse_ui/snapshots.rb

# Snapshots and purging

Purging a queue deletes every job in it, permanently. A snapshot is the backup
you take first.

## The workflow

1. **Snapshot** the queue. Copies its jobs to the configured store.
2. **Purge** it. The confirm dialog states how many jobs that is.
3. If you were wrong, **restore** from Snapshots.

Both actions are audit-logged with who did them.

> **Sidekiq only.** Snapshots read Sidekiq's queues through Redis, so on Solid Queue
> the Snapshot button and the Snapshots page are hidden and the routes refuse. Purge
> still works — take a database backup instead.

## When you actually need this

The honest answer is: when a queue is full of work you cannot let run right now
but might want later. A poison payload wedging a worker, a runaway backfill, a
partner API returning garbage that every job is dutifully persisting.

If the jobs are simply wrong and you will never want them, purge without a
snapshot. A backup you will never restore is just storage.

## Where snapshots are stored

Default is Redis:

```ruby
RoundhouseUi.snapshot_store   # → RoundhouseUi::Snapshots::RedisStore
```

**Only the Redis store ships.** For anything else you write it — the contract is
four methods:

```ruby
class S3SnapshotStore
  def write(id, blob) = # persist the serialized jobs
  def read(id)        = # → the blob, or nil
  def delete(id)      = # remove it
  def ids             = # → array of snapshot ids
end

RoundhouseUi.snapshot_store = S3SnapshotStore.new
```

### Why you might want a different store

**A Redis snapshot of a stuck queue lives in the Redis you are trying to
relieve.** If the queue is stuck because Redis is under memory pressure, taking
a snapshot makes it worse at the moment you can least afford it. A queue of
400,000 jobs is a large blob.

Check `used_memory` and `maxmemory_policy` on the Redis page before snapshotting
something enormous. Under `allkeys-lru`, a snapshot is itself evictable — which
means your backup can silently disappear.

## Restoring

Pushes the jobs back onto their original queue. Two caveats:

- **Restore is not idempotent.** Restoring twice enqueues everything twice.
- **The jobs are the same jobs.** If they failed because of a bad payload, they
  will fail again. Restore when the *cause* is fixed, not before.

## Before you purge

The confirm dialog gives you a count. Worth a moment's thought on:

- **Is it growing?** Check the [forecast](Forecast-and-capacity). A queue that
  is growing will be full again shortly, and purging treats the symptom.
- **Is this retry churn?** Failing jobs that retry forever look like a backlog.
  Check [Errors](https://github.com/rjrobinson/roundhouse_ui#readme) — the fix
  is usually one job class, not the queue.
- **Would pausing do?** [Pausing](Pausing-queues) stops the work being pulled
  without destroying it. It is reversible; purging is not.

## Known limits

- **Restore issues one push per job**, so restoring a very large snapshot is
  slow. Fine for thousands; noticeable at hundreds of thousands.
- **No automatic snapshot before a purge.** You must remember. Making that
  automatic is [#38](https://github.com/rjrobinson/roundhouse_ui/issues/38),
  which is the feature most likely to save someone's afternoon.
