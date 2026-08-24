> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/tags.rb`][src] · Reference: [README § Job tags][readme]

[src]: https://github.com/rjrobinson/roundhouse_ui/blob/main/lib/roundhouse_ui/tags.rb
[readme]: https://github.com/rjrobinson/roundhouse_ui#job-tags

# Job tags

Most apps already know who owns a job — usually as a constant on the class.
Point Roundhouse at it and that label becomes a badge on every job row and a
filter across Retries, Dead, Scheduled and Errors.

```ruby
# The job already says who owns it
class Billing::SyncWorker
  OWNER = :payments
end

# config/initializers/roundhouse.rb
c.job_tags = RoundhouseUi::Tags.from_constant(:OWNER, as: :squad)
```

Every job whose class defines `OWNER` now carries a `squad` badge, and
`?tag=squad:payments` filters to that team's work.

## Declaring the vocabulary

Without `tag_filters`, the filter UI can only offer values it happens to find on
the current page. Declaring them gives you stable dropdowns:

```ruby
c.tag_filters = { squad: %w[payments growth platform training] }
```

**Use a lambda if the values come from your app.** Initializers run before
autoloading, so referencing a constant directly raises `NameError`:

```ruby
# ✗ NameError — Squads is not loaded yet
c.tag_filters = { squad: Squads::ALL.map(&:to_s) }

# ✓ resolved on first use, after the app has loaded
c.tag_filters = -> { { squad: Squads::ALL.map(&:to_s) } }
```

This is the single most common mistake with this feature, and the lambda form
has a second benefit: the list stays correct when someone adds a team, instead
of drifting until a person notices.

## Tagging by something other than the class

Any callable works:

```ruby
c.job_tags = ->(klass:, item:) { { squad: OwnerRegistry.for(klass) } }
```

If your tags depend on the **payload** rather than the class — tenant, account,
region — you must also opt in:

```ruby
c.job_tags_per_job = true
```

Without it, Roundhouse memoizes per class and deliberately withholds the
payload, because a payload-reading resolver cached by class would tag every job
with the first job's values. Per-job mode costs one resolver call per row
instead of one per class.

## Cost and safety

- Resolution happens **at read time** — no middleware, no storage, no
  enqueue-time change. Tags apply retroactively to jobs already in your queues,
  and behave identically on Sidekiq and Solid Queue. ([ADR 0002][adr])
- Memoized per class per request. A page of 50 rows across 6 classes calls your
  resolver 6 times.
- Tag values pass through `redact_args`, so a tag named `token` is masked like
  any other sensitive value — and filtering on a redacted tag matches only the
  mask, so the filter cannot be used to probe values.
- A resolver that raises yields no tags rather than failing the page.

[adr]: https://github.com/rjrobinson/roundhouse_ui/blob/main/docs/adr/0002-job-tagging.md

## ActiveJob

Resolvers always see the real job class. A tag declared on
`ActionMailer::MailDeliveryJob` is found even though Sidekiq stores that job's
class as the adapter's wrapper.

## Related

- [Runbooks](Runbooks) — same resolver convention, for recovery steps
- [ADR 0002: job tagging](https://github.com/rjrobinson/roundhouse_ui/blob/main/docs/adr/0002-job-tagging.md)
