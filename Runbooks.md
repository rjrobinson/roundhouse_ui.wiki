> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/runbooks.rb`][src] · Reference: [README § Runbooks][readme]

[src]: https://github.com/rjrobinson/roundhouse_ui/blob/main/lib/roundhouse_ui/runbooks.rb
[readme]: https://github.com/rjrobinson/roundhouse_ui#runbooks

# Runbooks

Whoever wrote the job knows what to do when it fails. The person paged at 3am
usually does not. A runbook closes that gap: a link, on the page they are
already looking at, at the moment they need it.

Roundhouse does not store runbooks or ask you to write them somewhere new. It
resolves a URL for a job class **when the page renders**, from whatever you
already have.

## The shortest version

```ruby
# config/initializers/roundhouse.rb
RoundhouseUi.configure do |c|
  c.job_runbooks = { "Billing::SyncWorker" => "https://wiki.example.com/billing" }
end
```

A **Runbook** link now appears on that job's detail page and on its row in
grouped Errors. That is the whole feature.

## Three ways to declare them

Pick whichever matches where the knowledge already lives.

### 1. A constant on the class

Best when the runbook belongs with the code and you want it reviewed alongside
the job.

```ruby
class Billing::SyncWorker
  include Sidekiq::Worker
  RUNBOOK = "https://wiki.example.com/runbooks/billing-sync".freeze

  def perform(account_id) = # …
end
```

```ruby
c.job_runbooks = RoundhouseUi::Runbooks.from_constant(:RUNBOOK)
```

**Inherited constants count.** One base class can carry the runbook for an
entire family, which is usually what you want — the recovery steps for
"any Stripe worker" are more often the same than different:

```ruby
class ApplicationStripeWorker
  RUNBOOK = "https://wiki.example.com/runbooks/stripe".freeze
end

class Stripe::SyncInvoiceWorker < ApplicationStripeWorker; end  # inherits it
class Stripe::RefundWorker < ApplicationStripeWorker; end       # inherits it
```

Name the constant whatever you like — `from_constant(:PLAYBOOK)`,
`from_constant(:DOCS)`. The default is `:RUNBOOK`.

### 2. A map

Best when you are retrofitting an existing app and do not want to touch several
hundred job files to find out whether this is useful.

```ruby
c.job_runbooks = {
  "Billing::SyncWorker"           => "https://wiki.example.com/billing",
  "ActionMailer::MailDeliveryJob" => "https://wiki.example.com/email",
  "Search::ReindexWorker"         => "https://wiki.example.com/search"
}
```

Keys are the **real** class name as a string. For ActiveJob, that is the job
class, not the adapter wrapper — see [ActiveJob](#activejob) below.

### 3. A callable

Best when your docs follow a predictable URL shape, which is the usual case
once a team has more than a handful of runbooks.

```ruby
# Convention over enumeration: every job gets a URL, whether the page exists yet
# or not.
c.job_runbooks = lambda do |klass:, item:|
  slug = klass.underscore.tr("/", "-")           # Billing::SyncWorker → billing-sync_worker
  "https://wiki.example.com/runbooks/#{slug}"
end
```

The callable receives `klass:` (a String) and `item:` (the job payload Hash, or
`nil`). Return a URL String, or `nil` for "no runbook".

Returning a URL for a page that does not exist is a real tradeoff: every job
gets a link, and some of them 404. Teams differ on whether a dead link is worse
than no link. If you would rather only link to pages that exist, enumerate them
in a map, or check an index:

```ruby
KNOWN = Set.new(YAML.load_file(Rails.root.join("config/runbooks.yml")))

c.job_runbooks = lambda do |klass:, item:|
  slug = klass.underscore.tr("/", "-")
  "https://wiki.example.com/runbooks/#{slug}" if KNOWN.include?(slug)
end
```

## Where the link appears

| Page | Why there |
|---|---|
| **Job detail** | You are looking at one failure and deciding what to do about it. |
| **Errors** (grouped) | The incident view. One row is one recurring failure, and the runbook is per class, so it belongs on the row. |

It deliberately does **not** appear on Retries, Dead or Scheduled rows. Those
tables are already dense, and a runbook link on every row would be noise
repeated dozens of times for the same class.

## ActiveJob

Roundhouse resolves runbooks against the **real** job class, not the adapter's
wrapper. So this works:

```ruby
c.job_runbooks = { "ActionMailer::MailDeliveryJob" => "https://wiki.example.com/email" }
```

even though Sidekiq stores that job's class as `Sidekiq::ActiveJob::Wrapper`
(or `ActiveJob::QueueAdapters::SidekiqAdapter::JobWrapper` on older versions).
The same unwrap serves display, search, error grouping and APM links, so all of
them agree on one name.

If you use `from_constant`, put the constant on the ActiveJob class:

```ruby
class SummarizeDocumentJob < ApplicationJob
  RUNBOOK = "https://wiki.example.com/runbooks/ai-summarize".freeze
end
```

## Only http(s) URLs render

The value lands in an `href`. There is no amount of escaping that makes
`javascript:` safe there, so Roundhouse checks the **scheme** instead of
escaping the content:

| Value | Renders |
|---|---|
| `https://wiki.example.com/x` | ✅ |
| `http://wiki.internal/x` | ✅ |
| `javascript:alert(1)` | ❌ no link |
| `data:text/html,…` | ❌ no link |
| `file:///etc/passwd` | ❌ no link |
| `//evil.example.com/x` | ❌ no link |
| `"See the Notion doc"` | ❌ no link |

A misconfigured host gets **no link**, never a link that runs. Links open in a
new tab with `rel="noopener noreferrer"`, so the runbook page is never handed a
`window.opener` reference back into your admin console.

That last row is worth noting: this only renders links, not prose. If your
"runbook" is three sentences rather than a URL, put those sentences on a page
and link to it.

## Cost

Resolution happens at read time and is memoized per class per request. A page
showing 50 rows of 6 distinct classes calls your resolver 6 times, not 50.

There is no middleware, no storage, and no enqueue-time change — which means
runbooks apply **retroactively** to jobs already sitting in your queues. You do
not have to wait for a deploy or for old jobs to drain.

## A resolver that raises never breaks a page

If your callable raises, Roundhouse logs a warning and renders no link. This is
deliberate: a documentation lookup must never be the reason someone cannot see
their failing jobs during an incident.

```ruby
c.job_runbooks = ->(klass:, item:) { SomeService.lookup(klass) }  # times out?
# → no link, one warning in the log, page renders normally
```

That said, an external HTTP call inside a resolver is a bad idea — it runs on
every page render. Read from a constant, a Hash, or a file loaded at boot.

## Rolling this out across a large app

A pattern that works, in order:

1. **Start with a map of your five worst offenders.** The job classes that page
   people most. You will know which they are; if not, sort Errors by count.
2. **Watch whether anyone clicks them.** If your wiki has analytics, this is
   the cheapest possible test of whether the feature earns its keep.
3. **Move to `from_constant` once you are convinced.** Now the runbook lives
   next to the code and gets reviewed when the job changes — which is the only
   mechanism that keeps a runbook true.
4. **Put constants on base classes, not leaves.** One `ApplicationStripeWorker`
   beats forty individual declarations, and it is far more likely to stay
   accurate.

Step 3 is the one that matters. A runbook in a wiki that nobody reviews goes
stale in about a quarter; a constant in the file you are already editing has a
chance.

## Related

- [Job tags](Job-tags) — the same read-time resolver convention, for ownership
- [README § Runbooks](https://github.com/rjrobinson/roundhouse_ui#runbooks) — the reference version
- [ADR 0002: job tagging](https://github.com/rjrobinson/roundhouse_ui/blob/main/docs/adr/0002-job-tagging.md) — why resolution happens at read time
