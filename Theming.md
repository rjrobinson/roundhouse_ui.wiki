> Documents Roundhouse **0.11**. Source: [`lib/roundhouse_ui/theme.rb`][src] · Reference: [README § Theming][readme]

[src]: https://github.com/rjrobinson/roundhouse_ui/blob/main/lib/roundhouse_ui/theme.rb
[readme]: https://github.com/rjrobinson/roundhouse_ui#theming

# Theming

Pure CSS custom properties. No build step, no stylesheet to fork, nothing added
to the CSP.

```ruby
RoundhouseUi.theme = RoundhouseUi::Theme::PRESETS[:catppuccin]
```

## What ships

Eleven presets. Ten carry the light **and** dark variant their own authors
designed, so choosing one is never a choice to give up light mode:

| Preset | Dark | Light |
|---|---|---|
| `catppuccin` | Mocha | Latte |
| `catppuccin_macchiato` | Macchiato | Latte |
| `catppuccin_frappe` | Frappé | Latte |
| `rose_pine` | Main | Dawn |
| `rose_pine_moon` | Moon | Dawn |
| `nord` | Polar Night | Snow Storm |
| `gruvbox` | Dark | Light |
| `everforest` | Dark | Light |
| `kanagawa` | Wave | Lotus |
| `solarized` | Dark | Light |

The eleventh is `cyberpunk` — deliberately loud, and **dark-only**, which
Settings labels, because a single-mode palette is simply inert in the other mode.

Catppuccin and Rosé Pine each ship one light flavour and several dark ones, so
their entries share a light half. That is upstream's design, not a shortcut
here — which is why the preset name says which dark flavour you get.

Every value is lifted from the project's own palette file — `palette.json`,
`gruvbox.vim`, `nord.css`, `colors.lua` — and a check confirms each appears
literally in its source.

## Your own colours

```ruby
# Both modes
RoundhouseUi.theme = { accent: "#FF2BD1", accent_2: "#00E5FF" }

# Per mode — a colour that reads on near-black rarely reads on near-white
RoundhouseUi.theme = {
  dark:  { bg: "#0A0511", panel: "#140A24", accent: "#FF2BD1" },
  light: { bg: "#FFF7FB", panel: "#FFFFFF", accent: "#B3009E" }
}
```

Anything unset keeps its shipped value, so partial themes are fine. Keys are
token names with underscores for dashes — `accent_2` sets `--accent-2`.

### The tokens, and what each one has to do

Getting these roles right matters more than the individual colours:

| Token | Job | Must be |
|---|---|---|
| `bg` | The page | — |
| `panel` | Cards, tables | Distinct from `bg`, or cards vanish |
| `panel_2` | Pills, badges | Distinct from `panel`, and able to carry `muted` text |
| `panel_3` | Tooltips, active pills | — |
| `line` | Buttons, inputs, focus | **Soft.** ~1.2–1.3:1 against `panel` |
| `line_soft` | Card and row dividers | Softer still, but not equal to `panel` |
| `text` / `muted` / `faint` | Type hierarchy | Readable on `panel` *and* `panel_2` |
| `accent` / `accent_2` | Links, focus, brand | Not the same hue as a status colour |
| `good` / `warn` / `crit` | Status | — |
| `mono` / `sans` | Font stacks | — |

**`line` is the one people get wrong.** Reaching one surface step too far does
not look like a colour bug — it looks like the theme is broken, a hard outline
around every button and input. Two examples from building the shipped palettes:
Nord's light border landed at **6.4:1** against its own panel and Rosé Pine's
dark at **3.2:1**, where the shipped theme runs 1.20:1.

The test suite holds every shipped palette to contrast floors *and* to those
structural rules, so a new preset cannot regress it.

## Letting people choose

```ruby
RoundhouseUi.themes = RoundhouseUi::Theme::PRESETS.slice(:catppuccin, :nord)
```

All eleven are on offer by default; trim the list if that is more choice than
you want in a production console. Each person picks on the
[Settings](https://github.com/rjrobinson/roundhouse_ui#settings) page, stored in
their own browser. A palette beats `theme`, and "Default" means whatever `theme`
you configured — so a host palette is the floor, not something a viewer can be
stranded away from.

Withdraw the control entirely where recolouring a production console is not
something an operator should be doing:

```ruby
RoundhouseUi.allow_theme_selection = false
```

All eleven cost about 1.5 KB gzipped, emitted on every page — a taste question,
not a performance one.

## Why values are checked rather than escaped

This interpolates into a `<style>` block, and **there is no encoding that makes
arbitrary text safe in a stylesheet.** So:

- Token names are an **allowlist**. An unknown key is ignored rather than
  emitted, because a typo that silently adds a property is worse than one that
  visibly does nothing.
- Values are **shape-checked** and length-capped, rejecting anything that could
  close the declaration, open a rule, start an at-rule or comment, or use a CSS
  escape.
- A rejected value is dropped **without taking its valid siblings with it**.
- Palette *names* are checked too — they land in an attribute selector, where a
  quote would close it and everything after is arbitrary CSS.

The browser only ever stores a palette **name**, never colours, so a tampered
`localStorage` value can select nothing that was not already vetted server-side.
