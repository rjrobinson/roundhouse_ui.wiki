> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/observability.rb`][src] · Reference: [README § Observability deep-links][readme]

[src]: https://github.com/rjrobinson/roundhouse_ui/blob/main/lib/roundhouse_ui/observability.rb
[readme]: https://github.com/rjrobinson/roundhouse_ui#observability-deep-links

# Observability links

A link from a job in Roundhouse straight to its traces in your APM. The core
depends on nothing: it asks the configured adapter for a URL and renders a link
only if one comes back.

```ruby
RoundhouseUi.observability =
  RoundhouseUi::Observability::DatadogAdapter.new(site: "datadoghq.com", service: "sidekiq")
```

## Getting `service:` right

This is the setting that silently produces links matching nothing, so it is
worth stating precisely.

`service:` must be the service your **Sidekiq spans** carry — which is
frequently *not* your application name. Apps commonly configure:

```ruby
c.tracing.instrument :sidekiq, service_name: "sidekiq"
```

and **dd-trace has no default of its own** for Sidekiq spans. If you pass your
app name while the spans say `sidekiq`, every link resolves to an empty result
page. Nothing errors; you just get nothing, which is harder to notice than a
failure.

**If you are unsure, omit it.** The term is left out of the query entirely when
nil, and a slightly broad query beats a precisely wrong one.

To find the real value: open any Sidekiq trace in Datadog and read the service
on the span.

## Which facets are actually recorded

Learned the hard way — the first implementation invented facet names and shipped
links that matched nothing:

| Roundhouse queries | dd-trace records |
|---|---|
| `@sidekiq.job.id` | ✅ the JID |
| `@sidekiq.job.queue` | ✅ the queue |
| `resource_name` | ✅ the job class |
| ~~`@sidekiq.jid`~~ | ❌ does not exist |
| ~~`@sidekiq.queue`~~ | ❌ does not exist |

Two details that matter if you write your own adapter:

- **Values must be quoted.** `:` is a query operator in Datadog, so
  `resource_name:Ai::Foo::BarWorker` fails to parse outright — and practically
  every worker in a real app is namespaced.
- **The job link pins `operation_name:sidekiq.job`**, because the JID also
  appears on the enqueueing push span, and without it you land on the wrong one.

## Writing your own adapter

Duck-type three methods. Nothing to inherit or register:

```ruby
class HoneycombAdapter
  def label = "Honeycomb"                       # link text

  def job_url(klass:, jid:, queue: nil)
    "https://ui.honeycomb.io/…?query=#{CGI.escape(%(trace.job_id = "#{jid}"))}"
  end

  def queue_url(name) = "https://ui.honeycomb.io/…"

  def error_url(klass:, error: nil) = "https://ui.honeycomb.io/…"
end

RoundhouseUi.observability = HoneycombAdapter.new
```

Return `nil` from any of them and no link renders for that surface — which is
the right move when your backend has nothing sensible to link to.

**Keep the keyword arguments flexible.** Roundhouse may pass keywords your
adapter does not use; accept and ignore them rather than raising, or a future
version will break your adapter.

## Not yet included

A **time window** on the generated links. The Datadog explorer defaults to Past
15 Minutes and Roundhouse always links into the past, so a link to a job that
failed this morning lands on an empty view you have to widen by hand. Passing a
timestamp changes the helper signatures and would raise `ArgumentError` on
third-party adapters with fixed keywords, so it is still open on
[#29](https://github.com/rjrobinson/roundhouse_ui/issues/29).
