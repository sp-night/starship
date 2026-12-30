<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/starship/starship">Starship</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.toml`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Starship themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.toml`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Starship themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.toml`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Starship themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

Starship has no way to include a file, so the palette goes inside your
`starship.toml`. Append the flavour you want (or all three):

```sh
curl -L https://raw.githubusercontent.com/sp-night/starship/main/themes/sp_night_noite.toml \
  >> ~/.config/starship.toml
```

Then name it at the top of the file, before the first `[section]`:

```toml
palette = "sp_night_noite"
```

That is enough for a prompt written with colour names such as `cyan` or
`bold purple`: the palette redefines them. To follow the roles instead, use
their names in your styles:

```toml
[character]
success_symbol = "[❯](accent_alt)"
error_symbol = "[❯](error)"

[directory]
style = "bold accent"

[git_branch]
style = "fg_dim"

[git_status]
style = "modified"
```

> [!NOTE]
> Below a `[section]`, `palette = …` belongs to that section and Starship
> ignores it. It has to come first.

## What gets themed

| palette name | Role | Meaning |
|---|---|---|
| `accent` | `ui.accent` | where you are, in *sódio*, the signature of the theme |
| `accent_alt` | `ui.accent_alt` | the arrow waiting for a command |
| `fg` / `fg_dim` / `fg_muted` | `ui.fg` / `ui.fg_dim` / `ui.fg_muted` | three steps of text, for whatever is not the point |
| `error` / `warn` / `info` / `ok` | `diagnostic.*` | how the last command went |
| `added` / `modified` / `removed` / `conflict` | `git.*` | the only three colours a diff gets |
| `panel` / `selection` / `on_accent` | `ui.*` | backgrounds, and the text that goes on a bright one |
| `red` … `bright-white` | `ansi.*` | the same sixteen colours as the terminal ports |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`starship.toml.tmpl`](starship.toml.tmpl) is the full record of which palette name means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding that the last command failed.

## License

[MIT](LICENSE)
