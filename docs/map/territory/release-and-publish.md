# Release and publish

## What it is

How the package gets to pub.dev: the version, the CHANGELOG, the tag, the
archive's file list and the Flutter floor it declares. These files rarely
change, and when one is wrong nothing fails locally. The failure only shows
up for the person who installs the package.

## Governing decisions

- [ADR-0009](../../adr/0009-take-flutter-smooth-wheel-scroll-as-the-first-runtime-dependency.md#consequences)
  takes the first runtime dependency and the floor it brings.

The process is written here and in
[lessons, Step 6/7](../../agents/lessons.md#step-67--정합성--게이트), not in a record.

## Design model

- Having a `.pubignore` turns off pub's git-based file listing, so git's
  ignore rules stop applying. `build/`, `.dart_tool/` and `coverage/` must be
  listed in it explicitly, unanchored, so they also match under `example/`.
- `docs/`, `tool/` and `.github/` are excluded too, so this map and its
  checker do not ship. A published archive cannot be withdrawn, so a file
  this list misses ships for good.
- The floor is Dart 3.8 and Flutter 3.32, the floor
  `flutter_smooth_wheel_scroll` 0.1.5 declares
  ([ADR-0009](../../adr/0009-take-flutter-smooth-wheel-scroll-as-the-first-runtime-dependency.md#decision)).
  It is the only runtime dependency besides Flutter. A Dart lower bound of
  3.7 or more also moves `dart format` to the tall style, so raising it
  past 3.7 reformatted the tree (#58).
- Nothing gates the declared Flutter floor. CI builds against a pinned
  newer SDK, not the floor. The floor is checked by hand, with the
  `git log -S` and `git tag --contains` method in
  [lessons, Step 6/7](../../agents/lessons.md#step-67--정합성--게이트)
  (#24), run in the Flutter SDK tree that
  [`thegraph.md`](../../agents/thegraph.md) names.
- Before a release, run `pub-ready`.
- A tag is an immutable pointer. For 1.0.0 the tag was moved rather than
  skipping to a new version.
- Dependabot watches the root manifest with `increase-if-necessary`. The
  root commits no `pubspec.lock`, so a release the caret already allows
  changes nothing and opens no PR. Only a release outside the caret does:
  every major release from `1.0.0` on, and every minor release below it.
  For a runtime dependency such a PR raises the floor consumers resolve
  against; for the dev dependency `flutter_lints` it brings new lint
  rules. Either way it is a decision, not a chore, so root PRs are not
  grouped: one PR is one decision.
- The root is checked weekly. #51 asked for monthly; the maintainer chose
  weekly to match the sibling packages. That was their call, and it is
  theirs to reverse.
- `example/` is checked monthly and its updates come in one grouped PR,
  because nothing ships from it. It commits a `pubspec.lock`, so its PRs
  also move resolved versions inside the caret.
- The actions pinned in the workflows are checked monthly in one grouped
  PR, so `actions/checkout`, `actions/upload-artifact` and
  `subosito/flutter-action` move together.
- Every Dependabot PR is labelled `needs-triage`. Dependabot ignores a
  label the repository does not define, and this one is defined.
- **Publishing is a tag push, approved in GitHub.** Pushing a `v<version>` tag
  runs `.github/workflows/publish.yml`, which waits for approval in the GitHub
  environment `pub.dev` and then runs `flutter pub publish --force` with the
  OIDC token `dart-lang/setup-dart` fetches, on Flutter 3.41.9, the CI pin.
  pub.dev accepts the upload only because its admin page names this repository,
  the tag pattern `v{{version}}` and that environment, and only when
  `pubspec.yaml`'s `version` equals the tag's (dart.dev "Automated publishing",
  read 2026-12-10). The tag push asks for a publish; approving the run is the
  publish.

## Code

- `.pubignore`
- `pubspec.yaml`
- `CHANGELOG.md`
- `.github/dependabot.yml`
- `.github/workflows/publish.yml`

## Reference behaviour

**None.**

## Cross-cutting invariants

**None.**

## Blast radius

- [Public surface](public-surface.md): what the barrel exports is what a
  version number promises.
- [Menu body layout](menu-body-layout.md): its scroll controller comes
  from `flutter_smooth_wheel_scroll`, whose floor is this package's floor.
  Its use of `WidgetStatePropertyAll` needs 3.22, below that.
- [CI gates](ci-gates.md): CI's pinned SDK is not the floor, so a green
  build says nothing about the floor.
- [Example app](example-app.md): it ships in the archive, and what
  `.pubignore` leaves out of `example/` decides what pub.dev shows.

## Known holes / open

- No gate checks the floor, so a new SDK API used in `lib/` can make it
  dishonest again without any red build.
