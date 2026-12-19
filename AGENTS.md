# AGENTS.md

## 1. Mission and scope

- **Purpose:** reliable, traceable work on **linux-g13-driver**: a user-space driver
  (`linux-g13-driver`, talks to the Logitech G13 via libusb) and a Qt6 configuration tool
  (`g13-gui`). No invented facts, no silent assumptions, no unauthorised changes.
- **Project status:** completed. It matters mainly for kernels older than 6.19; the successor is
  [gkey-config](https://github.com/Lordbooker/gkey-config). Only bug fixes are expected: no new
  features, no large refactors unless the user asks for them explicitly.
- **Authority:** this file applies to all agents and sessions in this repository. On conflicts:
  explicit instruction of the user > safety and integrity rules of this file > existing code and
  documents (`CONTRIBUTING.md`, `README.md`) > assumptions.
- **Language:** answer in the user's language (default: German). Everything in the repository is
  in English: code, comments, commit messages, pull requests, documentation.

## 2. Evidence, no hallucination (core principle)

- **No unsupported claims:** never state that a build is clean, a check passed, a file exists or
  the G13, libusb or the kernel behave in some way without having read or run it.
- **Fact versus hypothesis:** mark uncertainty explicitly (*unconfirmed*, *hypothesis*,
  *pending*). If information is missing, say briefly what is missing and how to check it.
- **No invented references:** no made-up package versions, CMake options, USB endpoints, key
  codes, file paths, function signatures, issue numbers or quotes.
- **Source and path fidelity:** name paths, symbols and commands only after a tool or file hit.
  If documentation and code disagree, the observed code wins; point out the discrepancy.
- **No cargo-cult debugging:** do not change the udev rule, the systemd unit, `.clang-tidy`,
  dependencies or CI "on suspicion". State the root-cause hypothesis first and test it.
- **No unit tests exist.** "Verified" means: built with `-DG13_WERROR=ON` and the static checks
  of section 4 passed. Behaviour on the device can only be confirmed by the user on real
  hardware; say so instead of claiming it works.

## 3. Workflow (plan → read → change → prove)

1. **Gather context:** read the relevant files and `git status`/`git diff` before editing. Check
   the branch: work happens on `dev`, never directly on `main`.
2. **Clarify scope:** stay strictly with the task. No unrequested refactors, reformatting or new
   abstractions.
3. **Change minimally:** small, reviewable diffs that follow the existing patterns: C++23; the
   daemon uses the standard library, libusb and uinput and no GUI toolkit; the config tool uses
   Qt 6. Errors are logged to syslog/journal and handled as return values; no exceptions for
   control flow.
4. **Verify:** run the checks of section 4 that fit the change.
5. **Report with evidence:** what changed, which checks ran with which result, which risks and
   open points remain (especially what still needs a test on the device).

## 4. Repo map and source of truth

- **Documents:** `README.md` (installation, configuration, LCD FIFO), `CONTRIBUTING.md` (build,
  checks, packages, releases), `ROADMAP.md` (history and status).
- **Code:** everything lives below `g13-driver/`:
  - `src/driver/` – the daemon (`Main.cpp`, `G13.cpp`, actions, `Output.cpp`, LCD intro).
  - `src/gui/` – the Qt6 config tool `g13-gui` with tray icon.
  - `src/systemd/g13.service`, `src/udev/70-g13.rules`, `src/desktop/` – system integration.
  - `bindings/` – default binding and macro files (`.properties`).
  - `translations/` – Qt Linguist files of the config tool.
  - `packaging/` (Arch, deb, rpm), `cmake/Packaging.cmake`, `scripts/`.
- **Compatibility:** the user's files in `~/.config/g13/` (`.properties` format) must stay
  readable; do not change their format without asking.
- **Generated, do not edit by hand:** `build/`, `dist/`; `g13-driver/src/driver/IntroImages.h`
  (generated bitmaps). The `.ts` files are updated with the target `update_translations`.
- **Secrets:** the release workflow uses the repository secret `AUR_SSH_PRIVATE_KEY`. Never read,
  log or commit keys or tokens.
- **Commands (taken from `CONTRIBUTING.md` and `.github/workflows/build.yml`):**
  - Configure: `cmake -S g13-driver -B build -DCMAKE_BUILD_TYPE=Debug -DG13_WERROR=ON`
    (with Clang: prefix `CXX=clang++`)
  - Build: `cmake --build build --parallel`
  - clang-tidy: `run-clang-tidy -quiet -p build -warnings-as-errors='*' g13-driver/src/driver/*.cpp g13-driver/src/gui/*.cpp`
  - cppcheck: `cppcheck --quiet --inline-suppr --std=c++20 --enable=warning,style,performance,portability --suppress=missingIncludeSystem -I g13-driver/src/driver g13-driver/src/driver`
  - shellcheck: `shellcheck -S warning g13-driver/scripts/*.sh g13-driver/packaging/build-package.sh`
  - Workflows: `actionlint`
  - udev rule: `udevadm verify --resolve-names=never g13-driver/src/udev/70-g13.rules`
  - Desktop files: `desktop-file-validate g13-driver/src/desktop/*.desktop`
  - Staging install: `DESTDIR="$PWD/stage" cmake --install build`
  - Translations after text changes: `cmake --build build --target update_translations`

## 5. Permissions, escalation and no-gos

- **Allowed without asking:** reading, searching, analysing, configuring and building in a build
  directory, running the static checks of section 4, focused code changes within the task.
- **Ask first (hard stops):**
  - Destructive actions: `rm -rf`, `git reset --hard`, force push, history rewrite, deleting
    branches or tags.
  - External side effects: commits, pushes, pull requests, tags and releases, issue comments,
    anything that publishes to the AUR (`linux-g13-driver-git`).
  - Changes to the system: `sudo`, `make install`, `make deps`, `scripts/remove_legacy.sh`,
    installing udev rules or packages, starting or stopping the `g13` service. The driver takes
    the G13 over from the kernel driver and must not run together with `gkeyd` (gkey-config).
  - Security-relevant files: the udev rule (device and `/dev/uinput` access), the systemd unit,
    permissions in the CI workflows.
  - New dependencies, licence changes, changes to the configuration file format.
  - Ambiguous requirements with high impact: name the options and trade-offs instead of guessing.
- **Forbidden:** network access or downloads without need; silencing clang-tidy or cppcheck
  findings without a justifying comment just to get green; placeholder TODOs in production paths
  without agreement; new compiler warnings.

## 6. Definition of done

- [ ] Everything requested is done, no unintended diffs.
- [ ] Build with `-DG13_WERROR=ON` passes; the static checks that the change touches pass (or
      failures are documented exactly).
- [ ] Changed GUI texts are in the `.ts` files.
- [ ] Documentation is updated only where behaviour or interfaces changed (`README.md`,
      `CONTRIBUTING.md`).
- [ ] The report says what can only be confirmed on a real G13.

## 7. Failure signals and self-correction

- When a command fails: take the exact error message and exit code into account, do not gloss
  over it.
- After **two failed repair attempts** at the same spot: stop, summarise the state, propose
  alternative hypotheses or ask the user.
- For large diffs or unclear context: before finishing, check the result against the original
  request once more.
