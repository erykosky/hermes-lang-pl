# Validation — v0.3.0

Sources: hermes-agent `8dda6c9fdf` (the release that shipped the redesigned shell) — `locales/en.yaml`
(3,586 keys), `locales/_keys.tui.json` (1,465 keys, English templates from `ui-tui`), `locales/_keys.desktop.json`
(7,536 keys: `apps/desktop/src/i18n/en.ts` plus the redesigned shell's copy modules under `redesign.*`; 6
intentionally absent, see README *Not translated*).

Coverage: core 3586/3586 · TUI 1465/1465 · desktop 7530/7536. v0.3.0 adds the 2,819 Desktop strings the shell
gained since v0.2.0 — the whole `redesign.*` namespace (Agents, Machines, Routines, Chats, Library, Settings,
Connections, onboarding) and the new Settings/Composer/Assistant copy — plus 258 core and 225 TUI strings. 461 of
them reused an already-approved Polish string with identical English source (translation memory), the rest were
translated per section.

258 legacy keys stay in the pack on purpose: the newest catalogs dropped them (`settings.plugins.*` and friends,
replaced by `redesign.settingsPages.*`), but the currently published `nousresearch/hermes-agent:latest` image still
ships and renders them. A newer build ignores keys it does not know, so keeping them costs nothing and stops the
Polish from regressing on an image that predates the redesign.

## `hermes plugins validate` (run from the `8dda6c9fdf` checkout)

```
✓ manifest — plugin.yaml parses
✓ manifest fields — name, version, description present
✓ requires_hermes — spec '>=0.22' parses
✓ config schema — not declared
✓ requires_env — all entries UPPER_SNAKE
✓ oauth — not declared
✓ loadable — entry: locales/ (language pack)
✓ python dependencies — none declared
✓ capability probe — skipped (no __init__.py)
✓ built-in tool collisions — no tools to check
✓ security scan — safe
✓ no core override — no runtime rebinds of Hermes core
✓ locale pl.desktop — pl.desktop.yaml: 7692 key(s), 7530 match the English 
desktop catalog
✓ locale pl.tui — pl.tui.yaml: 1475 key(s), 1465 match the English tui catalog
✓ locale pl — pl.yaml: 3684 key(s), 3586 match the English core catalog
⚠ no __init__.py — capability probe skipped (manifest-only plugin)
⚠ pl.desktop.yaml: 162 key(s) not in the English desktop catalog (ignored at runtime)
⚠ pl.tui.yaml: 10 key(s) not in the English tui catalog (ignored at runtime)
⚠ pl.yaml: 98 key(s) not in the English core catalog (ignored at runtime)
◆ Isolation — portable plugin (no Python): runs anywhere

Validation passed.
```

The "not in the English catalog" warnings are the 258 legacy keys kept for the published image (previous section).

## Key-set / placeholder parity script

```
[core]    pl.yaml keys=3684; en.yaml keys=3586; legacy=98; missing=0; placeholder_mismatch=0; empty=1 (display.verb_connector.default = " ", by design)
[tui]     pl.tui.yaml keys=1475; _keys.tui.json keys=1465; legacy=10; missing=0; placeholder_mismatch=0
[desktop] pl.desktop.yaml keys=7692; _keys.desktop.json keys=7536; legacy=162; intentionally absent=6 (documented in README)
[loader]  agent.i18n_layers.load_locale_source serves all 7530 desktop keys (probed redesign.hiddenAgent.*)
RESULT: PASS
```

Per-fragment checks during translation (30 fragments): key-set equality, `{placeholder}`/`{n}` parity, no empty
values, no leading/trailing-whitespace drift. Function-valued English entries were collapsed to number-neutral
positional forms (`Narzędzia: {0}`, `Czasy: {0}`), so the Polish never depends on a count the pack cannot branch
on.

## Previous release — v0.2.0

Sources: hermes-agent `origin/feat/pluggable-i18n` @ `e163ab83523` — `locales/en.yaml` (3,426 keys),
`locales/_keys.tui.json` (1,250 keys), `locales/_keys.desktop.json` (4,878 keys; 16 intentionally absent).

Coverage: core 3426/3426 · TUI 1250/1250 · desktop 4862/4878. `hermes plugins validate` reported
`✓ locale pl.desktop — 4862 key(s), 4862 match`, `✓ locale pl.tui — 1250`, `✓ locale pl — 3426`,
`⚠ security scan caution` (translated strings mentioning `sudo`, `~/.ssh`, `curl | sh`).

## Previous release — v0.1.0

Sources: hermes-agent origin/main 98278833e29 (locales/en.yaml, apps/desktop/src/i18n/en.ts); TUI en from lane/i18n-tui worktree (10 keys).

```
[core] pl.yaml: keys=374 source=374 failures=0
[desktop] pl.desktop.yaml: keys=4862 source=4862 failures=0
[tui] pl.tui.yaml: keys=10 source=10 failures=0
[tui] _keys.tui.json parity: OK
[manifest] hermes-lang-pl 0.1.0 provides_locales: [{'id': 'pl', 'endonym': 'Polski', 'rtl': False}]
RESULT: PASS
```
