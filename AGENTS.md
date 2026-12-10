# CLAUDE.md

## Working discipline — thegraph

Substantive changes (bug fix / feature / behavior change) run through
**`/thegraph`**. The outside sources this package is read against are in
**`docs/agents/thegraph.md`**; what each part does and what moves with it is the
territory map under [`docs/map/`](docs/map/README.md); the per-incident evidence
is in **`docs/agents/lessons.md`**. Read the territory notes you will touch
and lessons before designing a change; after it lands, bring those notes back in
line, and ask whether the fact the fix revealed holds at every site that shares
its assumption: if yes, it lands with an invariant note. Add new war-stories to
lessons.

## Identity & invariants (the boundary)

`flutter_show_menu` shows menus through an **`OverlayEntry`** (not a Navigator
route) — a drop-in `showMenu` replacement anchored to any widget. The full
domain language lives in **`GLOSSARY.md`**; decisions in **`docs/adr/`**.

- **`Close` latches its result the moment it is *requested*** (ADR-0002), not when
  the exit animation ends; a second Close arriving first cannot change it. Every
  human-asked Close is **Animated**; force-cleanup (route-change **Auto-close**,
  **Close All**) is **Instant**.
- **The `Open Menu Registry` is app-wide** (ADR-0001) — `closeAllOverlayMenus`
  finds menus the caller holds no `OverlayMenuController` for. A menu part-way
  through an Animated Close is still in the registry.
- **The scale origin is resolved during *layout*** (ADR-0004) by a custom render
  object, because flip needs the menu's own size (#18).
- **Fix at the layer where the invariant is decided**, and prove a defensive
  `catch`/guard's reachability from SDK source before adding or removing it (#9).
- **`showOverlayMenu` requires the anchor `context` to have a `RenderBox`** — this
  package's *contract*, guarded with a `FlutterError` that also runs in release
  (#8).

There are **no consumers yet** — downstream verification and migration are N/A
(no target), not skipped.

## Comments

A comment is one of: a license header; behaviour forced by an outside dependency,
platform, vendor or protocol we cannot reshape (Rust's `SAFETY:` on `unsafe` is
one); a tool directive; a doc comment on a public API; an issue or RFC link for a
constraint the code cannot express. Nothing else: a surprise in our own code is
fixed, not explained.

A measured value, an outside constraint and the reason behind a design judgement
go to the territory note under [`docs/map/`](docs/map/README.md). Where none
seems to hold it, search the folder and the code symbol first; only then start a
new note, named for what the system does there, not for the file. A workaround's
reason goes nowhere: the workaround is fixed. History goes to the commit message.
Comments written before this rule may still carry what the map keeps: never
delete one whose content the map does not yet hold — move it there first. A
doc-comment on an exported symbol keeps the behaviour a caller depends on, even
where it reads like a why: `docs/` does not ship, so pub.dev users cannot read
the map.

The refactoring standard is `docs/agents/refactoring.md`; `check-it`'s
refactoring reviewer reads it.

## Agent skills

- Before filing, reading or labelling an issue, read `docs/agents/issue-tracker.md`
  and `docs/agents/triage-labels.md`.
- Before naming a domain concept or contradicting a decision, read
  `docs/agents/domain.md`.
