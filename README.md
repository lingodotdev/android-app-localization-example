# Android App Localization Example

Demonstrates localizing Android `strings.xml` resources with the [Lingo.dev](https://lingo.dev) CLI (`@lingo.dev/cli`). Source strings live in the default `app/src/main/res/values/`, and the CLI writes each target locale into its own qualified resource directory.

> **Full walkthrough:** [lingo.dev/en/guides/android-app-localization](https://lingo.dev/en/guides/android-app-localization)

## What's inside

- `app/src/main/res/values/strings.xml` — source strings (English)
- `app/src/main/res/values-*/strings.xml` — translated resources, committed
- `.lingo/config.json` — Lingo.dev CLI configuration

## Quick start

```bash
# 1. Install the CLI (or prefix commands with `npx`)
npm install -g @lingo.dev/cli

# 2. Authenticate and link this repo to your engine
lingo login
lingo link

# 3. Translate changed source into every locale
lingo push --wait
```

This repo ships fully translated; after you edit a string in `values/strings.xml`, `lingo push --wait` translates only the delta. To bootstrap a brand-new locale, add it to `.lingo/config.json` and run `lingo push --backfill-missing`.

## How it works

`values/` has no locale qualifier — in Android that *is* the default language. The CLI recognises the bare `values/` segment as the source locale and appends the target qualifier to it:

| Locale | Resource directory |
| --- | --- |
| `en` (source) | `app/src/main/res/values/` |
| `es` | `app/src/main/res/values-es/` |
| `fr` | `app/src/main/res/values-fr/` |
| `de` | `app/src/main/res/values-de/` |
| `pt-BR` | `app/src/main/res/values-pt-rBR/` |

Note the last row: Android resource qualifiers are not BCP-47. A regional locale is spelled `pt-rBR`, not `pt-BR` — a `values-pt-BR/` directory is silently ignored by the build system, so the strings would exist and never load. The CLI emits Android's spelling for you (including the `b+` form for scripted locales, e.g. `values-b+zh+Hans`).

`<string>`, `<string-array>` and `<plurals>` entries are all translated, keyed by their resource `name`. Format specifiers like `%d` are preserved, resource names and attributes are left alone, entry order is kept, and `translatable="false"` resources are skipped. Comments live in the source file only — they are not copied into the translated resources.

## Automate in CI (optional)

Want translations on every push or PR without running the CLI yourself? See the [CI/CD Workflows guide](https://lingo.dev/en/guides/ci-cd-workflows) — the Lingo.dev GitHub App translates automatically once installed.

## Locales

- **Source:** `en`
- **Targets:** `es`, `fr`, `de`, `pt-BR`

## Links

- [Guide: Android App Localization with strings.xml](https://lingo.dev/en/guides/android-app-localization)
- [Lingo.dev CLI docs](https://lingo.dev/en/docs/cli)
- [Create a free account](https://lingo.dev)
