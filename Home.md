# Roundhouse UI

A Sidekiq and Solid Queue admin UI for Rails — one mount, no build step, no
database of its own.

This wiki holds **guides**: how to use a feature, patterns that work, and the
tradeoffs behind them. The [README][readme] stays the reference — every option,
every default, in one place.

[readme]: https://github.com/rjrobinson/roundhouse_ui#readme

## Guides

| Page | What it covers |
|---|---|
| **[Runbooks](Runbooks)** | Putting recovery steps in front of whoever is on call |
| **[Job tags](Job-tags)** | Labelling jobs by owning team, tenant or product area |

## Start here instead

| You want | Go to |
|---|---|
| Install and mount it | [README § Installation][install] |
| Every config option, with when to turn it on | [README § Configuration][config] |
| Why the architecture is the way it is | [ADRs][adr] |
| Report something broken | [Issues][issues] |

[install]: https://github.com/rjrobinson/roundhouse_ui#installation
[config]: https://github.com/rjrobinson/roundhouse_ui#configuration
[adr]: https://github.com/rjrobinson/roundhouse_ui/tree/main/docs/adr
[issues]: https://github.com/rjrobinson/roundhouse_ui/issues

## About these pages

Wiki pages live in a **separate repository** from the code, so they are not
reviewed when a pull request changes behaviour. Two conventions keep that
manageable:

- Every page states the version it documents and links to the source file.
- Anything that must not drift — option names, defaults, security behaviour —
  belongs in the README, next to the code it describes. Pages here link to it
  rather than restating it.

If a page contradicts the README, the README is right and the page is stale.
[Open an issue][issues] or fix it directly — wiki pages need no pull request.
