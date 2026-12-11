# Code that differs by system

ludwie runs on macOS, Windows, Linux and in a browser, and nearly all of it is the same code on each: the engine, the
songs, the server, the studio's panels. What differs by system is in one crate, `crates/ludwie-os`: the Mac's title
bar, Apple Events and Finder, how a process is found and stopped, how each kind of install takes an update, the
system's own audio encoders, and where settings and permissions are.

That is what lets CI test each system for what it is. Linux runs every test, and what it tests is the same on every
system. macOS and Windows run the tests of `ludwie-os`, the code that is not. Running the whole suite on three systems
would test the shared code three times, at GitHub's price for a minute of macOS and Windows, and find nothing the
Linux run had not.

## The rules

`cargo xtask os` checks four rules. CI runs it in the clippy job, and `cargo xtask ci` runs it first.

1. **Outside `ludwie-os`, no code names a system.** No `cfg` on `unix`, `windows`, `target_os`, `target_vendor`,
   `target_env`, `target_abi` or `target_feature`, on a `target_family` other than `"wasm"` or a `target_arch` other
   than `"wasm32"`: not in `#[cfg]`, `#[cfg_attr]`, `cfg!`, `cfg_if!` or `cfg_select!`, and not in a manifest's
   `[target.'cfg(...)'.dependencies]`. No `std::os`, and no `std::env::consts::OS` or `FAMILY`. `EXE_SUFFIX` is
   allowed, as part of a file's name, and `ARCH`, which `ludwie doctor` only reports.
2. **`ludwie-os` depends on no other crate of ludwie.** Its tests cannot reach the engine, the songs or the studio, so
   what they leave out is what the systems share.
3. **No public item of `ludwie-os` has a system's `cfg`.** A body differs by system; what the crate offers does not.
   So code that builds on Linux builds on every system.
4. **No public name in `ludwie-os` contains a system's name** (`mac`, `macos`, `windows`, `linux`, `unix`, `apple`,
   `darwin` and the like, read word by word). The crate says what a system does (`desktop::TOP_BAR_IS_TITLE_BAR`,
   `process::stop`), never which system it is, so that no other crate can branch on the system by another name.
   `ludwie_os::system()` names the system for reports (feedback, telemetry, `ludwie doctor`), and cannot be compared.

The browser is not a system here. Code for it says `target_arch = "wasm32"` anywhere in the workspace, and the web
studio job builds it on Linux.

The check reads the source as Rust tokens, so code inside a macro's arguments counts, and comments and strings do not.
It leaves out build scripts, which run on the machine that builds and read the target from `CARGO_CFG_*` (earshot's
links clang's runtime library for Apple targets).

## Writing code that differs by system

Ask what the system does, and put the answer in `ludwie-os`. The studio's top bar is the window's title bar on a Mac
only:

```rust
// crates/ludwie-os/src/desktop.rs
pub const TOP_BAR_IS_TITLE_BAR: bool = cfg!(target_os = "macos");
```

```rust
// crates/ludwie-ui/src/app.rs
if ludwie_os::desktop::TOP_BAR_IS_TITLE_BAR {
    title_bar(ui, ludwie_os::desktop::title_bar_double_click());
}
```

- Name the item for what it does, and say in its doc comment what it does on each system, and what it does where the
  system has no such thing: a no-op, `None`, `false`.
- Keep its signature the same on every system, and put the `cfg` on its body or on private helpers. One system's own
  interfaces go in a private module (`mac` holds the calls into AppKit, the only `unsafe` code in ludwie outside its
  tests).
- Test it in `ludwie-os`, with one test that says what each system gives, a `cfg` on each assertion. The merge queue
  runs it on macOS and Windows, and every pull request on Linux.
- A dependency only one system needs goes in `crates/ludwie-os/Cargo.toml`, under that system's target table.

Some code differs by system with no `cfg` to show it: the rules of paths and files (case, the names Windows reserves,
such as `CON`, a file another program holds open), the text a system's tool prints, an exit code. These go in
`ludwie-os` too (`files::says_file_in_use`, `process::program_of`). The check cannot see them, so review has to.

Line endings are made the same: `.gitattributes` checks out every text file with LF on every system, so what ludwie
builds in (word lists, skills, test data) is the same bytes on Windows as on Linux. A Windows checkout used to end
each line with CRLF, and once a word list read on Windows matched no word. Files people give ludwie can still end
their lines with CRLF: test that with a string that has them, which runs on Linux
(`the_list_reads_the_same_with_the_carriage_returns_a_checkout_on_windows_adds` in `ludwie-intent`).

`#![windows_subsystem = "windows"]` in `crates/ludwie-cli/src/bin/ludwie-studio.rs` is an attribute, not a `cfg`:
Windows reads it, the other systems ignore it, and it needs no condition.

## What CI runs where

The job `what macos and windows check` decides what runs on GitHub's macOS and Windows machines, and says what it
decided in the run's notices.

| run | Linux (ludwie's own runner) | macOS and Windows |
|---|---|---|
| a pull request, once `/ci` is commented on it | everything: formatting, clippy and `cargo xtask os`, every test, the Windows build through MinGW, the web studio, the docs, the site, the browser tests | nothing |
| the merge queue | the same | `ludwie-os`'s clippy, tests and doctests, and the Intel Mac check, when the change touches `ludwie-os` or what the app is built from; the whole app, built as the release builds it, when it touches what the app is built from; the packages and the updater (`packages.yml`, `updates.yml`), when it touches how ludwie is packaged or updates itself |
| a push to main | the same | the whole app when what it is built from changed, which saves the build cache the merge queue then starts from; nothing when the merge queue built the same commit from caches that matched it exactly (a release, a change to a build script), since building it again would test the same code and save no new cache |
| a release branch, or CI started by hand | the same | all of the above, whatever changed |

What the app is built from: `Cargo.toml`, `Cargo.lock` and `build.rs` in any folder but `infra/`, `.cargo/`,
`rust-toolchain.toml`, `.github/workflows/platform.yml` (the macOS and Windows jobs, which `ci.yml` calls) and
`.github/actions/`. A change to `ci.yml` alone, which holds the Linux jobs, builds nothing on macOS and Windows, and
nor does a change in `infra/`, whose projects each have a workspace and a lockfile of their own.

## What this leaves out

- Libraries' own code for each system (winit, cpal, rfd, dirs): ludwie trusts what they offer to work the same on
  each. macOS and Windows build the whole app whenever a dependency changes, and the releases run it on each system.
- Shared code that behaves differently by system without asking which it is, as above. The Windows build on Linux
  catches code that does not compile for Windows, not code that does something else there. When you find such a
  difference, move it into `ludwie-os` with a test.
- Floating-point results that differ by processor, such as a whole song's render on Apple silicon and on x86_64: CI
  renders the songs on x86_64 Linux. `cargo xtask ci` runs every test on your own machine before you push, so on a
  Mac they also run on Apple silicon.
