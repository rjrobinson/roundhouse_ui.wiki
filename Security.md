> Documents Roundhouse **0.11**. Reference: [README § Security][readme]

[readme]: https://github.com/rjrobinson/roundhouse_ui#security

# Security

Roundhouse is an admin console over your production job system. It can retry,
delete, purge, pause, edit and enqueue. Treat it as you would a database console.

## The one thing you must do

**Mount it behind authentication.** It ships none.

```ruby
authenticate :user, ->(u) { u.admin? } do
  mount RoundhouseUi::Engine => "/roundhouse"
end
```

There is no configuration that substitutes for this. A `read_only` install still
exposes every job argument in your system.

## What it does for you

- **Every destructive action is a CSRF-protected `POST`.** Never a GET, so a
  link in an email cannot purge a queue.
- **Its own strict Content-Security-Policy**, self-contained and nonce'd:
  `default-src 'none'`, same-origin only, inline script and style carrying a
  per-request nonce. It applies to Roundhouse's responses whether or not your
  app sets a policy, and it does not weaken yours.
- **No external requests.** No CDN, no fonts, no analytics. Turbo is vendored.
- **An audit log** of every state-changing action with the actor, so "who purged
  that queue" has an answer.

## What you should configure

### Read-only where writing is not the point

```ruby
c.read_only = true
```

Hides and refuses every mutating action. Good for a dashboard more people can
see than should touch. It does **not** hide job arguments.

### Redaction, and its real limit

```ruby
c.redact_args = %w[password token secret api_key authorization]
```

Masks matching keys in job arguments and in tag values, everywhere they render.

**The limit is worth stating plainly: it is key-based.** A credit card number
under a key called `reference` renders in full. If your payloads carry PII under
unexpected names, redaction by key will not save you — audit what your jobs
actually carry.

### Who did it

```ruby
c.actor_resolver = ->(controller) { controller.current_admin_user&.email }
```

Without this the audit log records actions with no attribution, which is most of
the value gone.

## The trust model, stated honestly

**Job payloads are data, not code — but they come from Redis.** Anyone who can
write to your Redis can shape what Roundhouse renders and resolves.

That matters most for `Tags.from_constant` and `Runbooks.from_constant`, which
turn `item["class"]` into a Class:

- Malformed names never reach a lookup. Ruby rejects `"../../etc/passwd"` as a
  constant path *before* attempting to resolve anything, so no autoload occurs.
  (A shape check on the name therefore buys nothing — it rejects exactly what
  was already harmless. Worth knowing, because it reads like a control.)
- A **well-formed name of a class that exists** does resolve, and resolving
  loads it. In production this is close to inert: Rails sets `eager_load = true`,
  so every app constant is already loaded and no new file is executed.
- Crafting a payload requires Redis write access — which on a Sidekiq install
  already lets you enqueue a real job, a more serious compromise than this.

Two ways to tighten it:

```ruby
# Bound which namespaces may be resolved at all. Runs BEFORE the lookup, which
# is why this one is a control and a shape check is not.
c.job_class_namespaces = %w[Workers Jobs Billing]

# Or resolve nothing at all — a Hash never constantizes
c.job_tags = ->(klass:, item:) { { squad: OWNER_MAP[klass] } }
c.job_runbooks = { "Billing::SyncWorker" => "https://wiki/billing" }
```

My recommendation for most apps: **leave `job_class_namespaces` unset.** Your
payloads come from your own app, production eager-loads, and the setting costs
maintenance every time a job changes namespace. It exists so that the answer to
a security review is "yes, and here is the knob" rather than "it's fine".

## Themes and runbooks are host config, and still checked

Both interpolate host-supplied values into the page, so both are constrained
rather than escaped:

- **Theme values** land in a `<style>` block, where no escaping makes arbitrary
  text safe. Token names are an allowlist; values are shape-checked and capped;
  a rejected value is dropped without taking its valid siblings with it.
- **Runbook URLs** land in an `href`, where no escaping makes `javascript:`
  safe. Only `http(s)` renders, capped in length, opened with
  `rel="noopener noreferrer"`.

The browser only ever stores a palette **name**, never colours — so a tampered
`localStorage` value can select nothing that was not already vetted server-side.

## Things this does not do

Being clear about the gaps, because a list of features reads as a list of
guarantees:

- **No RBAC.** The model is read-only or not. There is no "support can retry but
  not delete". That is [#44](https://github.com/rjrobinson/roundhouse_ui/issues/44).
- **The audit log is not tamper-evident.** It is a capped Redis list — 1,000
  entries, no TTL, and evictable under `allkeys-lru`. It answers "who did that"
  for debugging; it is not evidence. That is
  [#51](https://github.com/rjrobinson/roundhouse_ui/issues/51).
- **No second-approver step** on destructive actions.
  [#50](https://github.com/rjrobinson/roundhouse_ui/issues/50).
