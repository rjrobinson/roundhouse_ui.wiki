# Roundhouse UI

A Sidekiq and Solid Queue admin UI for Rails — one mount, no build step, no
database of its own.

This wiki holds **guides**: how to use something, patterns that work, and the
tradeoffs behind them. The [README][readme] stays the reference — every option
and every default, in one place.

[readme]: https://github.com/rjrobinson/roundhouse_ui#readme

## Setting up

| Guide | What it covers |
|---|---|
| **[Getting started](Getting-started)** | Install, mount behind your auth, what each page answers |
| **[Backends](Backends)** | Sidekiq vs Solid Queue, what each supports, writing your own |
| **[Security](Security)** | Deployment hardening, redaction's real limit, the trust model, and what this does *not* do |

## Operating

| Guide | What it covers |
|---|---|
| **[Pausing queues](Pausing-queues)** | OSS vs Pro vs Solid Queue — find your row and stop reading |
| **[Snapshots and purging](Snapshots-and-purging)** | Backing up a queue before destroying it, and when not to bother |
| **[Cancelling jobs](Cancelling-jobs)** | Cooperative cancellation, and why a running job does not stop |
| **[Forecast and capacity](Forecast-and-capacity)** | Will this queue clear, and how many workers to make it |

## Making it yours

| Guide | What it covers |
|---|---|
| **[Job tags](Job-tags)** | Labelling jobs by owning team, tenant or product area |
| **[Runbooks](Runbooks)** | Putting recovery steps in front of whoever is on call |
| **[Theming](Theming)** | Eleven presets, your own colours, and the token roles that matter |
| **[Observability links](Observability-links)** | Datadog deep-links, and the `service:` setting that silently matches nothing |

## Elsewhere

| You want | Go to |
|---|---|
| Every config option, with when to turn it on | [README § Configuration][config] |
| Why the architecture is the way it is | [ADRs][adr] |
| Report something broken | [Issues][issues] |

[config]: https://github.com/rjrobinson/roundhouse_ui#configuration
[adr]: https://github.com/rjrobinson/roundhouse_ui/tree/main/docs/adr
[issues]: https://github.com/rjrobinson/roundhouse_ui/issues

## About these pages

Wiki pages live in a **separate repository** from the code, so they are not
reviewed when a pull request changes behaviour. Two conventions keep that
manageable:

- Every page states the version it documents and links to its source file.
- Anything that must not drift — option names, defaults, security behaviour —
  belongs in the README, next to the code it describes. Pages here link to it
  rather than restating it.

If a page contradicts the README, the README is right and the page is stale.
[Open an issue][issues] or fix it directly — wiki pages need no pull request.
