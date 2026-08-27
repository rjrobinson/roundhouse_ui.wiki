> Documents Roundhouse **0.11**. Reference: [README][readme]

[readme]: https://github.com/rjrobinson/roundhouse_ui#readme

# Getting started

Roundhouse is a Rails engine. There is no build step, no separate service, and
no database of its own — it reads your job backend directly.

## 1. Install

```ruby
# Gemfile
gem "roundhouse_ui"
```

Requires **Ruby >= 3.1**, **Rails >= 7.0**, and **Sidekiq >= 6.5** (or Solid
Queue — see [Backends](Backends)).

## 2. Mount it behind your auth

**Roundhouse ships no authentication of its own.** It exposes pause, purge,
retry, delete and job editing over your production job system. Mounting it
unprotected hands that to anyone who finds the URL.

```ruby
# config/routes.rb
authenticate :user, ->(u) { u.admin? } do        # Devise
  mount RoundhouseUi::Engine => "/roundhouse"
end
```

It is auth-agnostic — any constraint your app already uses works:

```ruby
# A Rails constraint
constraints ->(req) { req.session[:admin_id].present? } do
  mount RoundhouseUi::Engine => "/roundhouse"
end

# HTTP basic, if that is genuinely all you have
Rails.application.routes.draw do
  mount RoundhouseUi::Engine => "/roundhouse" if Rails.env.development?
end
```

See [Security](Security) before putting it in front of production.

## 3. Boot it

That is the whole install. Visit `/roundhouse` and the dashboard reads your
existing queues. Nothing has been written to your job system, and no migration
has run.

## 4. Then configure what you need

Nothing below is required. Add pieces as you find you want them.

| You want | Add |
|---|---|
| Pauses that actually stop work (OSS Sidekiq) | [Pausing queues](Pausing-queues) |
| Team ownership on job rows, and filtering by it | [Job tags](Job-tags) |
| Recovery steps on the failure someone is staring at | [Runbooks](Runbooks) |
| Slowest job classes on Metrics | [Cancelling jobs](Cancelling-jobs#slowest-job-classes) |
| A Cancel button that works | [Cancelling jobs](Cancelling-jobs) |
| Links into Datadog from a job | [Observability links](Observability-links) |
| Your own colours | [Theming](Theming) |

## Where things are

| Page | What it answers |
|---|---|
| **Dashboard** | Is anything wrong right now, and why |
| **Queues** | What is backed up, is it clearing, what is paused |
| **Retries / Dead / Scheduled** | Individual jobs, searchable, with bulk actions |
| **Errors** | Failures grouped by class + error, so one bad deploy is one row |
| **Busy** | What is running this second |
| **Metrics** | Throughput, failure rate, backlog velocity, capacity |
| **Snapshots** | Queue backups taken before purging — Sidekiq only |
| **Audit log** | Who did what — Sidekiq only, needs Redis |
| **Settings** | Per-person preferences, stored in your browser |

`⌘K` (or `Ctrl+K`) opens a command palette from anywhere — paste a JID, a queue
name or a search term and it offers the searches that will find it.

## Trying it without touching your app

The repository ships a dummy app:

```bash
git clone https://github.com/rjrobinson/roundhouse_ui
cd roundhouse_ui && bundle install
bin/rails test          # full suite, ~1s, no Redis needed
cd test/dummy && bin/rails server
```

It mounts the engine at `/roundhouse`. Point it at a local Redis with some jobs
in it and click around.
