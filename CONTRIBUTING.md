# Contributing to Ha Ha Ha

## Building

```sh
cargo xtask bundle hahaha --release        # target/bundled/Ha Ha Ha.{vst3,clap}
scripts/install.sh                         # bundle, sign ad hoc and install on macOS as X.Y.Z-dev+<sha>
scripts/release --dry-run                  # what the next release would be
scripts/clap-validator.sh "target/bundled/Ha Ha Ha.clap"
```

## Tests

`cargo test` runs the engine offline, in host-sized blocks, against
stored golden renders and synthetic checks. After an intended change to
the sound, rerun with `BLESS=1` to rewrite the renders, and listen to
them before committing.

## Working on the UI

The editor is a webview showing `ui/index.html`, which is compiled into
the plugin. Without the plugin, the page runs against a mock, so you can
work on it in a browser:

```sh
cd ui && python3 -m http.server 8765    # open http://127.0.0.1:8765
```

Add `?version=1.2.0` to show a version other than `0.0.0`. To load
the page live in the plugin, set `HAHAHA_UI_URL` to that URL
before starting the host.

## CI and releases

- `check.yml` runs `cargo fmt --check`, clippy and the tests on PRs and
  pushes to main, and skips changes that only touch docs or packaging.
  Pushes to main also build the macOS and Windows bundles and run
  clap-validator on each.
  `changelog.yml` checks that a PR with `feat`, `fix` or `perf`
  commits adds lines to `CHANGELOG.md`.
- `scripts/release` releases: it works out the version from the commits
  since the last release (breaking → major, minor before 1.0; `feat` →
  minor; `fix`, `perf`, `revert` → patch), finalizes `CHANGELOG.md`,
  commits, tags `vX.Y.Z` and pushes. Add `--dry-run` to only look.
- `release.yml` runs on that tag. It builds a universal macOS bundle and a
  Windows bundle, validates both, and publishes `hahaha-X.Y.Z.zip` with
  `INSTALL.txt` and `SHA256SUMS`, with the changelog section as the notes.
- Nothing on GitHub takes screenshots. `scripts/release` retakes
  `docs/hahaha.png` through `scripts/pre-release.sh` before the release
  commit, so the shot shows the new version. Between releases, retake it
  with `scripts/screenshot.sh` and commit it with the UI change it shows.
