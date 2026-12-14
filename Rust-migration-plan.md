# Rust migration plan

Status: **plan only, not started.** Written 2026-12-14. Covers both sibling
repos, SteamDeck_rEFInd and rEFInd_GUI; the same file lives in each.

## Summary

Qt Bridge for Rust (crate `qtbridge`, 0.4.0, Technology Preview) only provides
a Qt Quick/QML frontend. Both apps are Qt Widgets, so a bridge-based port is a
logic port **plus** a UI rewrite, and the bridge is blocked today on SteamOS
and on ARM. The Qt-free core (roughly 75% of the code) ports to plain Rust
with no bridge involved, and that part is worth doing on its own.

## Current code size

| | SteamDeck_rEFInd | rEFInd_GUI |
|---|---|---|
| Non-test C++ (`GUI/src`) | ~9.2k lines | ~13.9k lines |
| Tests (QtTest) | ~2.0k lines | ~3.1k lines |
| QtCore-only logic | ~6k lines | ~10k lines |
| `mainwindow.cpp` / `.ui` | 1841 / 1269 | 1825 / 1250 |
| `efiutilitiesdialog.cpp` | n/a | 1186 |
| Translations | 21 `.ts`, 148 strings | 21 `.ts`, 253 strings |

31 source files are byte-identical between the two repos (`espops/`, `uki/`,
`previewdialog`, `scripttrust`, `uitranslation`, most tests).

## Qt Bridge for Rust: blockers as of 2026-12-14

- **No Qt Widgets.** QML/Qt Quick only. Its own docs point Widgets users at
  CXX-Qt.
- **Qt 6.10 minimum.** `scripts/build_GUI_pinned.sh` pins qt6-base 6.9.1 to
  match SteamOS 3.8.16, so SteamDeck_rEFInd would have to bundle Qt.
- **Architectures.** Docs list Linux x86_64, Windows x64 and experimental
  macOS arm64. We ship aarch64 Linux and Windows arm64.
- **Technology Preview.** API, platforms and requirements can still change.
- **Unverified:** MinGW/MSYS2 (UCRT64, CLANGARM64) support on Windows, and the
  `.ts`/`.qm` translation workflow.

Other bridge facts: Rust 1.88+, a C++ toolchain is still required, `qmake` on
`PATH`, types exposed with `qobject`/`qslot`/`qsignal`/`qproperty`, list and
table models via traits, `QThreadHandle` for cross-thread calls.

## Phase 1: Rust core and helper (no bridge)

Port to a Cargo workspace, shared by both repos as one crate instead of the
copy-and-reapply parity workflow:

- `espops` (config install, themes, randomizer, load options, ESP resolve,
  Windows tasks, user I/O)
- `uki` (plus `ukirefresh` for rEFInd_GUI)
- `efiutil` (rEFInd_GUI only)
- `osdetect_common` / `_linux` / `_win`
- `platform`, `scripttrust`
- the privileged helper binary

The C++ Widgets GUI stays and keeps invoking the helper exactly as now, so the
helper CLI, exit codes and output are the compatibility contract.

Replacements:

| Qt / C++ | Rust |
|---|---|
| `QProcess` | `std::process::Command` (argument lists only, as now) |
| `QJsonDocument` etc. | `serde_json` |
| `QCryptographicHash` | `sha2` |
| zlib | `flate2` |
| `QNetworkAccessManager` | `ureq` |
| `QRegularExpression` | `regex` |
| `QSaveFile` | `tempfile` + fsync + rename |
| `QSettings` (INI) | hand-rolled or `rust-ini`, must match Qt's escaping |
| Win32 / Task Scheduler COM | `windows` crate |
| `QtTest` | `cargo test` |

Gains:

- The root/admin helper no longer links Qt.
- `wintaskguids.cpp` and the `taskschd` link-line workaround go away.
- One shared crate ends the byte-identical file discipline.

Risks:

- `QSettings` INI escaping must stay compatible with existing
  `rEFInd_GUI.ini` files.
- `QSaveFile` staged-write semantics (no direct-write fallback, short-write
  check) must be reproduced exactly.
- Rust `regex` has no lookaround or backreferences; audit every pattern.
- GUI/helper version handshake must survive a mixed C++ GUI + Rust helper.
- Packaging: RPM, PKGBUILD, deb, Inno Setup and the SteamOS pinned build all
  gain a Rust toolchain; SignPath signing covers the new helper exe.

## Phase 2: tests

Port each QtTest suite to `cargo test` together with its module:
`loadoption`, `configinstall`, `themesinstall`, `randomize`, `themeconf`,
`scripttrust`, `uki`, `osdetect`, `espresolve`, and `efiutil` (rEFInd_GUI,
with its fixtures). Keep POSIX-only cases gated as they are today.

## Phase 3: UI decision

Option A, **CXX-Qt, keep Widgets.** Keep `mainwindow.ui` and the dialogs,
call the Rust core through CXX-Qt. Smallest change, keeps the native Plasma
style, keeps the existing `.ts` contexts, works with the Qt already shipped.

Option B, **Qt Bridge for Rust, QML rewrite.** Only once the bridge is stable,
SteamOS ships Qt 6.10+, and ARM is supported. Work involved:

- Rewrite `mainwindow.ui` (~65 widgets, 54 `MainWindow` methods),
  `previewdialog` (QPainter compositing) and `efiutilitiesdialog` in QML with
  Qt Quick Controls.
- Remap 21 `.ts` files per repo from C++ contexts to QML contexts; define a
  scheme for strings that originate in Rust.
- Add qt6-declarative to every package and to the Windows deploy.
- Accept losing the native widget style.

Option C, **stay on the C++ Widgets GUI** over the Rust core indefinitely.

## Rough estimates

Not validated by a build against the bridge.

- Phase 1 + 2: 3 to 5 weeks
- QML UI (Option B): 1 to 2 weeks
- Packaging and CI: about 1 week

## References

- https://www.qt.io/development/qt-framework/qt-bridges/rust-gui
- https://doc.qt.io/qtbridge-rust/qtbridge/index.html
- https://github.com/qt/qtbridge-rust-examples
- https://www.qt.io/blog/qt-bridges-technology-preview-rust-csharp
