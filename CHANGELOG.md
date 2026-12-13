# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
## [0.3.35] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.34...v0.3.35) - 2026-12-13

### Fixes
- *(input)* support paste dispatch on Hyprland Lua configs ([#164](https://github.com/better-slop/hyprwhspr-rs/pull/164))

## [0.3.34] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.33...v0.3.34) - 2026-11-01

### Fixes
- honor clipboard opt-out with direct typing ([#154](https://github.com/better-slop/hyprwhspr-rs/pull/154))


### Other
- use locked dependency sources for API checks ([#157](https://github.com/better-slop/hyprwhspr-rs/pull/157))
- install native dependencies for release PR checks ([#155](https://github.com/better-slop/hyprwhspr-rs/pull/155))

## [0.3.33] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.32...v0.3.33) - 2026-08-30

### Chores
- *(deps)* bump quinn-proto from 0.11.14 to 0.11.16 ([#150](https://github.com/better-slop/hyprwhspr-rs/pull/150))


### Fixes
- bound evdev resync after input churn ([#151](https://github.com/better-slop/hyprwhspr-rs/pull/151))

## [0.3.32] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.31...v0.3.32) - 2026-06-26

### Fixes
- refresh stale evdev devices ([#147](https://github.com/better-slop/hyprwhspr-rs/pull/147))

## [0.3.31] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.30...v0.3.31) - 2026-06-21

### Features
- improve perf and tooling around resource analysis ([#145](https://github.com/better-slop/hyprwhspr-rs/pull/145))
- *(text)* normalize transcripts with ITN ([#144](https://github.com/better-slop/hyprwhspr-rs/pull/144))
- improve shortcut/input handling ([#143](https://github.com/better-slop/hyprwhspr-rs/pull/143))


### Fixes
- *(shortcuts)* input loss/rescan/change bugginess ([#139](https://github.com/better-slop/hyprwhspr-rs/pull/139))


### Other
- update readme

## [0.3.30] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.29...v0.3.30) - 2026-06-08

### Chores
- *(docs)* update readme


### Features
- *(providers)* support subscription providers ([#137](https://github.com/better-slop/hyprwhspr-rs/pull/137))

## [0.3.29] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.28...v0.3.29) - 2026-05-26

### Features
- *(config)* add versioned schema + bump openssl to 0.10.80 ([#133](https://github.com/better-slop/hyprwhspr-rs/pull/133))


### Fixes
- allow null vad max speech in schema ([#135](https://github.com/better-slop/hyprwhspr-rs/pull/135))

## [0.3.28] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.27...v0.3.28) - 2026-05-25

### Features
- custom providers/openai compat ([#130](https://github.com/better-slop/hyprwhspr-rs/pull/130))

## [0.3.27] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.26...v0.3.27) - 2026-05-09

### Chores
- update Cargo.lock dependencies

## [0.3.26] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.25...v0.3.26) - 2026-04-25

### Chores
- update Cargo.lock dependencies

## [0.3.25] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.24...v0.3.25) - 2026-04-16

### Fixes
- upgrade parakeet-rs for ort rc12 compatibility ([#121](https://github.com/better-slop/hyprwhspr-rs/pull/121))

## [0.3.24] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.23...v0.3.24) - 2026-04-16

### Features
- add recorder IPC commands and Hyprland capture-first binds ([#119](https://github.com/better-slop/hyprwhspr-rs/pull/119))

## [0.3.23] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.22...v0.3.23) - 2026-03-04

### Fixes
- *(config,injector)* add shift_insert object to paste_hints config ([#109](https://github.com/better-slop/hyprwhspr-rs/pull/109))

## [0.3.22] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.21...v0.3.22) - 2026-03-03

### Other
- add quickshell integration example ([#92](https://github.com/better-slop/hyprwhspr-rs/pull/92))

## [0.3.21] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.20...v0.3.21) - 2026-03-03

### Chores
- api key docs ([#105](https://github.com/better-slop/hyprwhspr-rs/pull/105))


### Docs
- add nix usage to readme ([#80](https://github.com/better-slop/hyprwhspr-rs/pull/80))


### Features
- more badges
- readme badges


### Fixes
- lazy-init enigo fallback to avoid idle suppression ([#107](https://github.com/better-slop/hyprwhspr-rs/pull/107))

## [0.3.20] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.19...v0.3.20) - 2026-02-10

### Chores
- fmt readme
- *(docs)* mention `--no-default-features` install in readme

## [0.3.19] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.18...v0.3.19) - 2026-02-10

### Features
- remove ghost deps and update outdated ([#100](https://github.com/better-slop/hyprwhspr-rs/pull/100))


### Fixes
- write absolute ExecStart in systemd install ([#98](https://github.com/better-slop/hyprwhspr-rs/pull/98))

## [0.3.18] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.17...v0.3.18) - 2026-02-10

### Chores
- *(deps)* bump time from 0.3.44 to 0.3.47 ([#95](https://github.com/better-slop/hyprwhspr-rs/pull/95))
- *(docs)* update integration examples & adds contributing.md ([#90](https://github.com/better-slop/hyprwhspr-rs/pull/90))


### Features
- update actions ([#96](https://github.com/better-slop/hyprwhspr-rs/pull/96))


### Other
- paths ([#93](https://github.com/better-slop/hyprwhspr-rs/pull/93))
- Migrate workflows to Blacksmith ([#94](https://github.com/better-slop/hyprwhspr-rs/pull/94))

## [0.3.17] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.16...v0.3.17) - 2026-02-03

### Features
- warn log/info on missing model & hardcode default models dir ([#88](https://github.com/better-slop/hyprwhspr-rs/pull/88))


### Fixes
- model load order ([#89](https://github.com/better-slop/hyprwhspr-rs/pull/89))
- shortcut is bound to keybind + `alt` key when alt is omitted ([#86](https://github.com/better-slop/hyprwhspr-rs/pull/86))

## [0.3.16] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.15...v0.3.16) - 2026-01-26

### Fixes
- fix conditional bail import ([#74](https://github.com/better-slop/hyprwhspr-rs/pull/74))
- fix order for config loading ([#73](https://github.com/better-slop/hyprwhspr-rs/pull/73))

## [0.3.15] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.14...v0.3.15) - 2026-01-22

### Other
- fix release notes sed

## [0.3.14] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.13...v0.3.14) - 2026-01-22

### Other
- drop musl release

## [0.3.13] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.12...v0.3.13) - 2026-01-22

### Other
- disable parakeet on musl

## [0.3.12] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.11...v0.3.12) - 2026-01-22

### Other
- add openssl for musl build

## [0.3.11] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.10...v0.3.11) - 2026-01-22

### Other
- use release token for release-plz

## [0.3.10] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.9...v0.3.10) - 2026-01-22

### Other
- add musl release artifacts

## [0.3.9] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.8...v0.3.9) - 2026-01-21

### Chores
- reset version to 0.3.8
- release v0.4.0
- release v0.3.9 ([#63](https://github.com/better-slop/hyprwhspr-rs/pull/63))


### Features
- readme badge


### Fixes
- add libudev build deps
- input device add/remove failing ([#62](https://github.com/better-slop/hyprwhspr-rs/pull/62))


### Other
- Revert "chore: release v0.4.0"

## [0.3.8] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.7...v0.3.8) - 2026-01-07

### Fixes
- max speech secionds config serialization issue & add tests ([#61](https://github.com/better-slop/hyprwhspr-rs/pull/61))
- stuff

## [0.3.7] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.6...v0.3.7) - 2026-01-06

### Fixes
- *(transcription)* import parakeet trait ([#57](https://github.com/better-slop/hyprwhspr-rs/pull/57))

## [0.3.6] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.5...v0.3.6) - 2025-12-12

### Fixes
- pipe walker history selection to wl-copy ([#56](https://github.com/better-slop/hyprwhspr-rs/pull/56))


### Other
- Remove hotplug recovery note from README ([#53](https://github.com/better-slop/hyprwhspr-rs/pull/53))

## [0.3.5] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.4...v0.3.5) - 2025-12-07

### Docs
- update readme


### Features
- opencode config and actions
- modular interactive install command ([#50](https://github.com/better-slop/hyprwhspr-rs/pull/50))


### Fixes
- json decoding ([#52](https://github.com/better-slop/hyprwhspr-rs/pull/52))

## [0.3.4] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.3...v0.3.4) - 2025-12-05

### Other
- Fix Elephant menu path and JSONL parsing

## [0.3.3] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.2...v0.3.3) - 2025-12-04

### Features
- service install and waybar module stuff ([#47](https://github.com/better-slop/hyprwhspr-rs/pull/47))

## [0.3.2] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.1...v0.3.2) - 2025-12-04

### Features
- systemd, walker/elephant config, and waybar ([#46](https://github.com/better-slop/hyprwhspr-rs/pull/46))
- scaffold

## [0.3.1] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.3.0...v0.3.1) - 2025-12-03

### Chores
- readme


### Docs
- readme ([#38](https://github.com/better-slop/hyprwhspr-rs/pull/38))


### Fixes
- add empty guard after preprocess_text to prevent empty clipboard ([#40](https://github.com/better-slop/hyprwhspr-rs/pull/40))


### Other
- Update README.md ([#36](https://github.com/better-slop/hyprwhspr-rs/pull/36))

## [0.3.0] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.2.1...v0.3.0) - 2025-11-30

### Features
- add Parakeet TDT from NVIDIA as transcription provider ([#34](https://github.com/better-slop/hyprwhspr-rs/pull/34))

## [0.2.1] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.2.0...v0.2.1) - 2025-11-29

### Fixes
- documentation

## [0.2.0] (https://github.com/better-slop/hyprwhspr-rs/compare/v0.1.1...v0.2.0) - 2025-11-29

### Features
- add global paste shortcut toggle ([#28](https://github.com/better-slop/hyprwhspr-rs/pull/28))


### Other
- Handle shortcut hotplug recovery ([#31](https://github.com/better-slop/hyprwhspr-rs/pull/31))

## [0.1.1] (https://github.com/better-slop/hyprwhspr-rs/releases/tag/v0.1.1) - 2025-10-21

### Chores
- bump version
- release v0.1.0 ([#24](https://github.com/better-slop/hyprwhspr-rs/pull/24))
- *(ci)* bump version ([#23](https://github.com/better-slop/hyprwhspr-rs/pull/23))
- release v0.1.1-alpha.1 ([#20](https://github.com/better-slop/hyprwhspr-rs/pull/20))


### Features
- add release-plz, update docs & ci ([#19](https://github.com/better-slop/hyprwhspr-rs/pull/19))
- readme
- improve metrics formatting and config
- update README
- metrics ([#17](https://github.com/better-slop/hyprwhspr-rs/pull/17))
- add demo
- update readme
- readme
- auto paste works with ctrl+shift+v
- awesome
- cleaner logging, move whisper-cli to trace
- add models_dirs config
- capitalization stuff
- add "shortcuts" config key for press and hold
- more punctuation stuff
- remove non speech markers
- more vad and fixes
- fixed sentence capitalization step and hardened with unit tests
- better punctuation parsing for commands and added VAD (optional) via whisper.cpp
- add AGENTS.md
- read me
- readme frame lol
- hot reload and jsonc support
- fix readme
- fix readme
- more readme fmt
- logo
- fmtttt
- fmt readme
- more readme
- readme
- update readme
- add license
- more comma stuff
- more comma stuff
- improve injection and whisper manager
- adjust replacements and symbol/formatting injection
- add "--suppress_tokens 11" to whisper command to suppress ","
- improve visual \n \t etc logging
- owo-color formatting and minor logging improvements
- even better logging
- better-logging
- claude's tui abilities suck
- transformation debug logs
- fix clipboard clear
- enigo dep
- fix models
- awesome


### Fixes
- *(ci)* add libxkbcommon-dev to actions
- bump version ([#21](https://github.com/better-slop/hyprwhspr-rs/pull/21))
- alsa dep
- fmt
- readme formatting
- readme formatting
- keybinds
- punctuation transformation
- hyprwhispr reference
- attempt comma fix
- bracket/brace cleanup strips the bogus trailing commas


### Other
- Revert "fix: bump version ([#21](https://github.com/better-slop/hyprwhspr-rs/pull/21))" ([#22](https://github.com/better-slop/hyprwhspr-rs/pull/22))
- Move VAD configuration to WhisperCpp provider ([#18](https://github.com/better-slop/hyprwhspr-rs/pull/18))
- Add optional Earshot fast VAD pipeline ([#13](https://github.com/better-slop/hyprwhspr-rs/pull/13))
- Feat/ci ([#12](https://github.com/better-slop/hyprwhspr-rs/pull/12))
- Add remote transcription providers ([#10](https://github.com/better-slop/hyprwhspr-rs/pull/10))
- Feat/readme ([#3](https://github.com/better-slop/hyprwhspr-rs/pull/3))
- Add Wayland/Hyprland text injection with fallbacks and tests ([#2](https://github.com/better-slop/hyprwhspr-rs/pull/2))

## [0.1.0] (https://github.com/better-slop/hyprwhspr-rs/releases/tag/v0.1.0) - 2025-10-21

### Chores
- release v0.1.1-alpha.1 ([#20](https://github.com/better-slop/hyprwhspr-rs/pull/20))


### Features
- add release-plz, update docs & ci ([#19](https://github.com/better-slop/hyprwhspr-rs/pull/19))
- readme
- improve metrics formatting and config
- update README
- metrics ([#17](https://github.com/better-slop/hyprwhspr-rs/pull/17))
- add demo
- update readme
- readme
- auto paste works with ctrl+shift+v
- awesome
- cleaner logging, move whisper-cli to trace
- add models_dirs config
- capitalization stuff
- add "shortcuts" config key for press and hold
- more punctuation stuff
- remove non speech markers
- more vad and fixes
- fixed sentence capitalization step and hardened with unit tests
- better punctuation parsing for commands and added VAD (optional) via whisper.cpp
- add AGENTS.md
- read me
- readme frame lol
- hot reload and jsonc support
- fix readme
- fix readme
- more readme fmt
- logo
- fmtttt
- fmt readme
- more readme
- readme
- update readme
- add license
- more comma stuff
- more comma stuff
- improve injection and whisper manager
- adjust replacements and symbol/formatting injection
- add "--suppress_tokens 11" to whisper command to suppress ","
- improve visual \n \t etc logging
- owo-color formatting and minor logging improvements
- even better logging
- better-logging
- claude's tui abilities suck
- transformation debug logs
- fix clipboard clear
- enigo dep
- fix models
- awesome


### Fixes
- bump version ([#21](https://github.com/better-slop/hyprwhspr-rs/pull/21))
- alsa dep
- fmt
- readme formatting
- readme formatting
- keybinds
- punctuation transformation
- hyprwhispr reference
- attempt comma fix
- bracket/brace cleanup strips the bogus trailing commas


### Other
- Move VAD configuration to WhisperCpp provider ([#18](https://github.com/better-slop/hyprwhspr-rs/pull/18))
- Add optional Earshot fast VAD pipeline ([#13](https://github.com/better-slop/hyprwhspr-rs/pull/13))
- Feat/ci ([#12](https://github.com/better-slop/hyprwhspr-rs/pull/12))
- Add remote transcription providers ([#10](https://github.com/better-slop/hyprwhspr-rs/pull/10))
- Feat/readme ([#3](https://github.com/better-slop/hyprwhspr-rs/pull/3))
- Add Wayland/Hyprland text injection with fallbacks and tests ([#2](https://github.com/better-slop/hyprwhspr-rs/pull/2))

## [0.1.1-alpha.1] (https://github.com/better-slop/hyprwhspr-rs/releases/tag/v0.1.1-alpha.1) - 2025-10-21

### Features
- add release-plz, update docs & ci ([#19](https://github.com/better-slop/hyprwhspr-rs/pull/19))
- readme
- improve metrics formatting and config
- update README
- metrics ([#17](https://github.com/better-slop/hyprwhspr-rs/pull/17))
- add demo
- update readme
- readme
- auto paste works with ctrl+shift+v
- awesome
- cleaner logging, move whisper-cli to trace
- add models_dirs config
- capitalization stuff
- add "shortcuts" config key for press and hold
- more punctuation stuff
- remove non speech markers
- more vad and fixes
- fixed sentence capitalization step and hardened with unit tests
- better punctuation parsing for commands and added VAD (optional) via whisper.cpp
- add AGENTS.md
- read me
- readme frame lol
- hot reload and jsonc support
- fix readme
- fix readme
- more readme fmt
- logo
- fmtttt
- fmt readme
- more readme
- readme
- update readme
- add license
- more comma stuff
- more comma stuff
- improve injection and whisper manager
- adjust replacements and symbol/formatting injection
- add "--suppress_tokens 11" to whisper command to suppress ","
- improve visual \n \t etc logging
- owo-color formatting and minor logging improvements
- even better logging
- better-logging
- claude's tui abilities suck
- transformation debug logs
- fix clipboard clear
- enigo dep
- fix models
- awesome


### Fixes
- fmt
- readme formatting
- readme formatting
- keybinds
- punctuation transformation
- hyprwhispr reference
- attempt comma fix
- bracket/brace cleanup strips the bogus trailing commas


### Other
- Move VAD configuration to WhisperCpp provider ([#18](https://github.com/better-slop/hyprwhspr-rs/pull/18))
- Add optional Earshot fast VAD pipeline ([#13](https://github.com/better-slop/hyprwhspr-rs/pull/13))
- Feat/ci ([#12](https://github.com/better-slop/hyprwhspr-rs/pull/12))
- Add remote transcription providers ([#10](https://github.com/better-slop/hyprwhspr-rs/pull/10))
- Feat/readme ([#3](https://github.com/better-slop/hyprwhspr-rs/pull/3))
- Add Wayland/Hyprland text injection with fallbacks and tests ([#2](https://github.com/better-slop/hyprwhspr-rs/pull/2))
