# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- chore-pass cargo audit, toolkit 8.1.1(pr [#188])
- docs-add CLAUDE.md agent guidance(pr [#189])
- chore-add verify-signatures policy(pr [#190])
- chore-Adopt jci-audit(pr #194)
- chore-fail verify job on external contributors(pr [#195])

### Fixed

- deps: update rust crate clap to 4.6.10(pr [#184])
- deps: update rust crate log to 0.4.35(pr [#185])
- deps: update rust crate rand to 0.10.4(pr [#186])
- deps: lock file maintenance(pr [#193])
- deps: update rust crate rand to 0.10.5(pr [#192])
- deps: lock file maintenance(pr [#196])
- deps: update tracing packages(pr [#200])
- deps: update dependency toolkit to v8.1.3(pr [#197])
- deps: update rust crate rand_chacha to 0.10.1(pr [#198])
- deps: update rust crate thiserror to 2.0.24(pr [#199])

## [0.3.4] - 2026-10-26

### Fixed

- deps: update dependency toolkit to v7(pr [#172])
- deps: lock file maintenance(pr [#170])
- deps: update rust crate log to 0.4.34(pr [#171])
- deps: lock file maintenance(pr [#173])
- deps: update rust crate clap to 4.6.7(pr [#174])
- deps: update rust crate config to 0.15.26(pr [#175])
- deps: update rust crate rand to 0.10.3(pr [#176])
- deps: update rust crate thiserror to 2.0.21(pr [#177])
- deps: update dependency toolkit to v8(pr [#179])
- deps: lock file maintenance(pr [#180])
- deps: lock file maintenance(pr [#181])
- deps: update dependency toolkit to v8.0.3(pr [#182])
- deps: update rust crate config to 0.15.27(pr [#183])

## [0.3.3] - 2026-08-11

### Changed

- chore-remove redundant toolkit/label job(pr [#168])

### Fixed

- deps: update dependency toolkit to v6.6.2(pr [#167])
- deps: lock file maintenance(pr [#161])
- deps: update rust crate clap to 4.6.6(pr [#162])
- deps: update rust crate indicatif to 0.18.6(pr [#163])
- deps: lock file maintenance(pr [#169])
- deps: update rust crate rand to 0.10.2(pr [#164])
- deps: update rust crate thiserror to 2.0.20(pr [#165])
- deps: update rust crate trycmd to 1.2.1(pr [#166])

## [0.3.2] - 2026-06-30

### Changed

- ci-run sonarcloud security on main(pr [#154])

### Fixed

- deps: update rust crate rand to v0.10.1 [security](pr [#149])
- deps: update dependency toolkit to v6.2.0(pr [#152])
- deps: update rust crate clap to 4.6.1(pr [#150])
- deps: update rust crate rand to 0.10.1(pr [#151])
- deps: update rust crate config to 0.15.23(pr [#153])
- deps: update dependency toolkit to v6.4.2(pr [#155])
- deps: update rust crate config to 0.15.24(pr [#156])
- deps: update rust crate log to 0.4.33(pr [#157])
- deps: update dependency toolkit to v6.5.0(pr [#160])
- deps: update rust crate config to 0.15.25(pr [#158])
- deps: update rust crate indicatif to 0.18.5(pr [#159])

## [0.3.1] - 2026-03-27

### Changed

- ci-add sonarcloud security, code_coverage; drop jq from tools(pr [#142])
- chore-migrate CI to circleci-toolkit 6.0.0(pr [#148])

### Fixed

- deps: update rust crate config to 0.15.22(pr [#143])
- deps: update rust crate tracing-subscriber to 0.3.23(pr [#144])
- deps: update rust crate clap to 4.6.0(pr [#145])
- deps: update rust crate trycmd to 1.2.0(pr [#146])

## [0.3.0] - 2026-03-05

### Added

- BREAKING: migrate to circleci-toolkit v4.2.1(pr [#128])
- add security improvements to CI(pr [#133])

### Changed

- chore-add standard config files(pr [#129])
- refactor-convert to workspace structure(pr [#130])
- chore-migrate to 3-file CI model(pr [#140])

### Fixed

- deps: update dependency toolkit to v3(pr [#127])
- deps: update rust crate log to 0.4.29(pr [#124])
- deps: update tracing packages(pr [#125])
- deps: update rust crate clap to 4.5.54(pr [#131])
- deps: update rust crate thiserror to 2.0.18(pr [#132])
- deps: update rust crate clap to 4.5.60(pr [#134])
- deps: update rust crate rand to 0.10.0(pr [#137])
- deps: update rust crate trycmd to v1(pr [#139])

## [0.2.6] - 2025-11-28

### Fixed

- deps: update rust crate clap to 4.5.53(pr [#119])
- deps: update rust crate config to 0.15.19(pr [#120])
- deps: update rust crate indicatif to 0.18.3(pr [#121])
- deps: update rust crate trycmd to 0.15.11(pr [#122])
- deps: update dependency toolkit to v2.16.0(pr [#123])

## [0.2.5] - 2025-10-28

### Fixed

- deps: update dependency toolkit to v2.13.5(pr [#114])
- deps: update rust crate clap to 4.5.50(pr [#115])
- deps: update rust crate config to 0.15.18(pr [#116])
- deps: update rust crate indicatif to 0.18.1(pr [#117])
- deps: update rust crate thiserror to 2.0.17(pr [#118])

## [0.2.4] - 2025-09-28

### Added

- add release-hook.sh script for automated changelog generation(pr [#108])

### Changed

- chore-rename CHANGELOG.md to PRLOG.md(pr [#106])
- chore-update release.toml to reference PRLOG.md instead of CHANGELOG.md(pr [#107])

### Fixed

- deps: update rust crate tracing-subscriber to v0.3.20 [security](pr [#105])
- deps: update rust crate config to 0.15.16(pr [#110])
- deps: update rust crate clap to 4.5.48(pr [#109])
- deps: update rust crate log to 0.4.28(pr [#111])
- deps: update rust crate tracing-subscriber to 0.3.20(pr [#112])
- deps: update dependency toolkit to v2.13.0(pr [#113])

## [0.2.3] - 2025-08-28

### Fixed

- deps: update rust crate clap to 4.5.45(pr [#101])
- deps: update rust crate clap-verbosity-flag to 3.0.4(pr [#102])
- deps: update rust crate config to 0.15.14(pr [#103])
- deps: update rust crate thiserror to 2.0.16(pr [#104])

## [0.2.2] - 2025-07-28

### Added

- ✨ add AnagramFinder for advanced anagram search(pr [#74])

### Changed

- 💄 style(cli)-reorder print statements in anagram command(pr [#73])
- 🔧 chore(config)-update renovate configuration(pr [#87])
- ♻️ refactor(renovate)-streamline configuration by extending shared config(pr [#94])

### Fixed

- deps: update rust crate clap to v4.5.36(pr [#75])
- deps: update rust crate rand to v0.9.1(pr [#78])
- deps: update rust crate clap to v4.5.37(pr [#80])
- deps: update rust crate clap to 4.5.41(pr [#95])
- deps: update rust crate config to 0.15.13(pr [#96])
- deps: update rust crate rand to 0.9.2(pr [#97])
- deps: update rust crate trycmd to 0.15.10(pr [#98])
- deps: update dependency toolkit to v2.12.1(pr [#99])
- deps: update rust crate indicatif to 0.18.0(pr [#100])

### Security

- Dependencies: update dependency toolkit to v2.6.0(pr [#76])
- Dependencies: update dependency toolkit to v2.8.1(pr [#77])
- Dependencies: update dependency toolkit to v2.9.1(pr [#79])
- Dependencies: update dependency toolkit to v2.10.4(pr [#82])
- Dependencies: update dependency toolkit to v2.10.5(pr [#83])
- Dependencies: update dependency toolkit to v2.10.7(pr [#84])
- Dependencies: update dependency toolkit to v2.10.9(pr [#85])
- Dependencies: update rust crate clap to 4.5.38(pr [#88])
- Dependencies: update rust crate clap-verbosity-flag to 3.0.3(pr [#89])
- Dependencies: update rust crate log to 0.4.27(pr [#90])
- Dependencies: update rust crate rand to 0.9.1(pr [#91])
- Dependencies: update rust crate clap to 4.5.40(pr [#92])

## [0.2.1] - 2025-04-09

### Added

- ✨ add pangram support to word filtering(pr [#68])
- ✨ add anagram command(pr [#71])

### Changed

- 📝 docs(README)-add description for anagram subcommand(pr [#72])

### Fixed

- 🐛 words: update source file key naming(pr [#69])
- 🐛 solution: correct source file configuration key(pr [#70])

## [0.2.0] - 2025-04-08

### Added

- ✨ enhance file listing with colorful titles(pr [#56])
- ✨ add words command for listing word files(pr [#57])
- ✨ add new letter filtering methods(pr [#59])
- ✨ add required letters option to command(pr [#60])

### Changed

- ♻️ refactor(modules)-reorganize module structure(pr [#54])
- ♻️ BREAKING: refactor(cli)-consolidate puzzle commands under boxed module(pr [#55])
- ♻️ refactor(project)-rename PrepareWords to WordFilters(pr [#58])
- 🔧 chore(Cargo)-update package name and repository details(pr [#61])
- 👷 ci(circleci)-publish crate to crates.io on release(pr [#62])
- 📝 docs(cli)-update command descriptions(pr [#64])
- 🔧 chore(Cargo)-update package description and resources(pr [#65])
- 📝 docs(README)-enhance project documentation(pr [#66])
- 🔧 chore(cargo)-update metadata for keywords and categories(pr [#67])

### Fixed

- :bug: lib: update file extension to slb(pr [#63])

## [0.1.14] - 2025-04-07

### Added

- ✨ add word source management(pr [#52])
- ✨ add colorful crate to the project(pr [#53])

## [0.1.13] - 2025-04-05

### Added

- ✨ add shuffle depth option for word chain(pr [#46])
- ✨ add solution module for word chain puzzle(pr [#47])
- ✨ add progress bar to solution generation(pr [#48])

### Changed

- ♻️ refactor(cli)-streamline command structure and logic(pr [#49])
- ♻️ refactor(main)-update default source file name(pr [#50])
- Add-word-count-sorting-to-solutions(pr [#51])

## [0.1.12] - 2025-04-03

### Added

- ✨ add generate command(pr [#43])
- ✨ add bare option for letter output(pr [#44])
- ✨ enhance letter validation and output formatting(pr [#45])

## [0.1.11] - 2025-04-02

### Added

- ✨ add custom error handling with thiserror(pr [#42])

## [0.1.10] - 2025-04-02

### Changed

- ♻️ refactor(cli)-simplify letter handling in CmdSolutions and CmdSolve(pr [#41])

## [0.1.9] - 2025-04-02

### Added

- ✨ add solutions command for word chain generation(pr [#35])

### Changed

- restructure project into a workspace(pr [#33])
- Add-max-chain-length-option-for-solutions(pr [#37])
- 🔧 chore(workspace)-update Cargo.toml for workspace configuration(pr [#38])
- ♻️ refactor(workspace)-consolidate workspace structure(pr [#39])
- ♻️ refactor(project)-restructure project to remove CLI and workspace(pr [#40])

### Security

- Dependencies: update rust crate clap to v4.5.35(pr [#36])

## [0.1.8] - 2025-03-31

### Changed

- 🔧 chore(dependencies)-format dependencies and add metadata(pr [#31])
- ♻️ refactor(main)-update default source directory path(pr [#32])

## [0.1.7] - 2025-03-31

### Added

- ✨ add shuffle struct for word shuffling(pr [#30])

## [0.1.6] - 2025-03-31

### Added

- ✨ add twice shuffle option to command(pr [#29])

## [0.1.5] - 2025-03-31

### Added

- ✨ add randomness to word chain building(pr [#26])
- ✨ add shuffle iterations option(pr [#27])
- ✨ add shuffle count option for word chain building(pr [#28])

## [0.1.4] - 2025-03-27

### Added

- ✨ add configuration file support(pr [#25])

## [0.1.3] - 2025-03-27

### Added

- ✨ add list command for directory files(pr [#24])

## [0.1.2] - 2025-03-27

### Changed

- ✅ test(version)-update version in test cases(pr [#21])
- 🔧 chore(config)-update release.toml for version updates(pr [#22])
- 🔧 chore(config)-update version.trycmd file path(pr [#23])

## [0.1.1] - 2025-03-27

### Added

- ✨ add WeightedWord struct(pr [#17])
- ✨ convert words and letters to lowercase(pr [#18])
- ✨ add subcommands for prepare and solve(pr [#19])

### Changed

- Enable-changelog-replacements(pr [#16])

### Fixed

- deps: update rust crate clap to v4.5.34(pr [#20])

## [0.1.0] - 2025-03-26

### Added

- ✨ add command-line interface with logging support(pr [#10])

### Changed

- 👷 ci(circleci)-update toolkit orb source(pr [#6])
- Add-words-struct-for-word-list-preparation(pr [#7])
- Add-LettersBoxed-struct(pr [#8])
- Add-new-command-line-options-for-word-list(pr [#11])
- ✅ test(cli)-add CLI tests using trycmd(pr [#12])
- ♻️ refactor(main)-enhance words loading mechanism(pr [#13])
- Add-release-flag-parameter-to-CI-configuration(pr [#14])
- 🔧 chore(release)-comment out unused replacements(pr [#15])

### Fixed

- deps: update rust crate log to v0.4.27(pr [#9])

[#6]: https://github.com/jerus-org/wpsr/pull/6
[#7]: https://github.com/jerus-org/wpsr/pull/7
[#8]: https://github.com/jerus-org/wpsr/pull/8
[#9]: https://github.com/jerus-org/wpsr/pull/9
[#10]: https://github.com/jerus-org/wpsr/pull/10
[#11]: https://github.com/jerus-org/wpsr/pull/11
[#12]: https://github.com/jerus-org/wpsr/pull/12
[#13]: https://github.com/jerus-org/wpsr/pull/13
[#14]: https://github.com/jerus-org/wpsr/pull/14
[#15]: https://github.com/jerus-org/wpsr/pull/15
[#16]: https://github.com/jerus-org/wpsr/pull/16
[#17]: https://github.com/jerus-org/wpsr/pull/17
[#18]: https://github.com/jerus-org/wpsr/pull/18
[#19]: https://github.com/jerus-org/wpsr/pull/19
[#20]: https://github.com/jerus-org/wpsr/pull/20
[#21]: https://github.com/jerus-org/wpsr/pull/21
[#22]: https://github.com/jerus-org/wpsr/pull/22
[#23]: https://github.com/jerus-org/wpsr/pull/23
[#24]: https://github.com/jerus-org/wpsr/pull/24
[#25]: https://github.com/jerus-org/wpsr/pull/25
[#26]: https://github.com/jerus-org/wpsr/pull/26
[#27]: https://github.com/jerus-org/wpsr/pull/27
[#28]: https://github.com/jerus-org/wpsr/pull/28
[#29]: https://github.com/jerus-org/wpsr/pull/29
[#30]: https://github.com/jerus-org/wpsr/pull/30
[#31]: https://github.com/jerus-org/wpsr/pull/31
[#32]: https://github.com/jerus-org/wpsr/pull/32
[#33]: https://github.com/jerus-org/wpsr/pull/33
[#35]: https://github.com/jerus-org/wpsr/pull/35
[#36]: https://github.com/jerus-org/wpsr/pull/36
[#37]: https://github.com/jerus-org/wpsr/pull/37
[#38]: https://github.com/jerus-org/wpsr/pull/38
[#39]: https://github.com/jerus-org/wpsr/pull/39
[#40]: https://github.com/jerus-org/wpsr/pull/40
[#41]: https://github.com/jerus-org/wpsr/pull/41
[#42]: https://github.com/jerus-org/wpsr/pull/42
[#43]: https://github.com/jerus-org/wpsr/pull/43
[#44]: https://github.com/jerus-org/wpsr/pull/44
[#45]: https://github.com/jerus-org/wpsr/pull/45
[#46]: https://github.com/jerus-org/wpsr/pull/46
[#47]: https://github.com/jerus-org/wpsr/pull/47
[#48]: https://github.com/jerus-org/wpsr/pull/48
[#49]: https://github.com/jerus-org/wpsr/pull/49
[#50]: https://github.com/jerus-org/wpsr/pull/50
[#51]: https://github.com/jerus-org/wpsr/pull/51
[#52]: https://github.com/jerus-org/wpsr/pull/52
[#53]: https://github.com/jerus-org/wpsr/pull/53
[#54]: https://github.com/jerus-org/wpsr/pull/54
[#55]: https://github.com/jerus-org/wpsr/pull/55
[#56]: https://github.com/jerus-org/wpsr/pull/56
[#57]: https://github.com/jerus-org/wpsr/pull/57
[#58]: https://github.com/jerus-org/wpsr/pull/58
[#59]: https://github.com/jerus-org/wpsr/pull/59
[#60]: https://github.com/jerus-org/wpsr/pull/60
[#61]: https://github.com/jerus-org/wpsr/pull/61
[#62]: https://github.com/jerus-org/wpsr/pull/62
[#63]: https://github.com/jerus-org/wpsr/pull/63
[#64]: https://github.com/jerus-org/wpsr/pull/64
[#65]: https://github.com/jerus-org/wpsr/pull/65
[#66]: https://github.com/jerus-org/wpsr/pull/66
[#67]: https://github.com/jerus-org/wpsr/pull/67
[#68]: https://github.com/jerus-org/wpsr/pull/68
[#69]: https://github.com/jerus-org/wpsr/pull/69
[#70]: https://github.com/jerus-org/wpsr/pull/70
[#71]: https://github.com/jerus-org/wpsr/pull/71
[#72]: https://github.com/jerus-org/wpsr/pull/72
[#73]: https://github.com/jerus-org/wpsr/pull/73
[#74]: https://github.com/jerus-org/wpsr/pull/74
[#75]: https://github.com/jerus-org/wpsr/pull/75
[#76]: https://github.com/jerus-org/wpsr/pull/76
[#78]: https://github.com/jerus-org/wpsr/pull/78
[#77]: https://github.com/jerus-org/wpsr/pull/77
[#79]: https://github.com/jerus-org/wpsr/pull/79
[#80]: https://github.com/jerus-org/wpsr/pull/80
[#82]: https://github.com/jerus-org/wpsr/pull/82
[#83]: https://github.com/jerus-org/wpsr/pull/83
[#84]: https://github.com/jerus-org/wpsr/pull/84
[#85]: https://github.com/jerus-org/wpsr/pull/85
[#87]: https://github.com/jerus-org/wpsr/pull/87
[#88]: https://github.com/jerus-org/wpsr/pull/88
[#89]: https://github.com/jerus-org/wpsr/pull/89
[#90]: https://github.com/jerus-org/wpsr/pull/90
[#91]: https://github.com/jerus-org/wpsr/pull/91
[#92]: https://github.com/jerus-org/wpsr/pull/92
[#94]: https://github.com/jerus-org/wpsr/pull/94
[#95]: https://github.com/jerus-org/wpsr/pull/95
[#96]: https://github.com/jerus-org/wpsr/pull/96
[#97]: https://github.com/jerus-org/wpsr/pull/97
[#98]: https://github.com/jerus-org/wpsr/pull/98
[#99]: https://github.com/jerus-org/wpsr/pull/99
[#100]: https://github.com/jerus-org/wpsr/pull/100
[#101]: https://github.com/jerus-org/wpsr/pull/101
[#102]: https://github.com/jerus-org/wpsr/pull/102
[#103]: https://github.com/jerus-org/wpsr/pull/103
[#104]: https://github.com/jerus-org/wpsr/pull/104
[#105]: https://github.com/jerus-org/wpsr/pull/105
[#106]: https://github.com/jerus-org/wpsr/pull/106
[#107]: https://github.com/jerus-org/wpsr/pull/107
[#108]: https://github.com/jerus-org/wpsr/pull/108
[#110]: https://github.com/jerus-org/wpsr/pull/110
[#109]: https://github.com/jerus-org/wpsr/pull/109
[#111]: https://github.com/jerus-org/wpsr/pull/111
[#112]: https://github.com/jerus-org/wpsr/pull/112
[#113]: https://github.com/jerus-org/wpsr/pull/113
[#114]: https://github.com/jerus-org/wpsr/pull/114
[#115]: https://github.com/jerus-org/wpsr/pull/115
[#116]: https://github.com/jerus-org/wpsr/pull/116
[#117]: https://github.com/jerus-org/wpsr/pull/117
[#118]: https://github.com/jerus-org/wpsr/pull/118
[#119]: https://github.com/jerus-org/wpsr/pull/119
[#120]: https://github.com/jerus-org/wpsr/pull/120
[#121]: https://github.com/jerus-org/wpsr/pull/121
[#122]: https://github.com/jerus-org/wpsr/pull/122
[#123]: https://github.com/jerus-org/wpsr/pull/123
[#127]: https://github.com/jerus-org/wpsr/pull/127
[#124]: https://github.com/jerus-org/wpsr/pull/124
[#125]: https://github.com/jerus-org/wpsr/pull/125
[#128]: https://github.com/jerus-org/wpsr/pull/128
[#129]: https://github.com/jerus-org/wpsr/pull/129
[#130]: https://github.com/jerus-org/wpsr/pull/130
[#131]: https://github.com/jerus-org/wpsr/pull/131
[#132]: https://github.com/jerus-org/wpsr/pull/132
[#133]: https://github.com/jerus-org/wpsr/pull/133
[#140]: https://github.com/jerus-org/wpsr/pull/140
[#134]: https://github.com/jerus-org/wpsr/pull/134
[#137]: https://github.com/jerus-org/wpsr/pull/137
[#139]: https://github.com/jerus-org/wpsr/pull/139
[#142]: https://github.com/jerus-org/wpsr/pull/142
[#148]: https://github.com/jerus-org/wpsr/pull/148
[#143]: https://github.com/jerus-org/wpsr/pull/143
[#144]: https://github.com/jerus-org/wpsr/pull/144
[#145]: https://github.com/jerus-org/wpsr/pull/145
[#146]: https://github.com/jerus-org/wpsr/pull/146
[#149]: https://github.com/jerus-org/wpsr/pull/149
[#152]: https://github.com/jerus-org/wpsr/pull/152
[#150]: https://github.com/jerus-org/wpsr/pull/150
[#151]: https://github.com/jerus-org/wpsr/pull/151
[#153]: https://github.com/jerus-org/wpsr/pull/153
[#155]: https://github.com/jerus-org/wpsr/pull/155
[#154]: https://github.com/jerus-org/wpsr/pull/154
[#156]: https://github.com/jerus-org/wpsr/pull/156
[#157]: https://github.com/jerus-org/wpsr/pull/157
[#160]: https://github.com/jerus-org/wpsr/pull/160
[#158]: https://github.com/jerus-org/wpsr/pull/158
[#159]: https://github.com/jerus-org/wpsr/pull/159
[#167]: https://github.com/jerus-org/wpsr/pull/167
[#168]: https://github.com/jerus-org/wpsr/pull/168
[#161]: https://github.com/jerus-org/wpsr/pull/161
[#162]: https://github.com/jerus-org/wpsr/pull/162
[#163]: https://github.com/jerus-org/wpsr/pull/163
[#169]: https://github.com/jerus-org/wpsr/pull/169
[#164]: https://github.com/jerus-org/wpsr/pull/164
[#165]: https://github.com/jerus-org/wpsr/pull/165
[#166]: https://github.com/jerus-org/wpsr/pull/166
[#172]: https://github.com/jerus-org/wpsr/pull/172
[#170]: https://github.com/jerus-org/wpsr/pull/170
[#171]: https://github.com/jerus-org/wpsr/pull/171
[#173]: https://github.com/jerus-org/wpsr/pull/173
[#174]: https://github.com/jerus-org/wpsr/pull/174
[#175]: https://github.com/jerus-org/wpsr/pull/175
[#176]: https://github.com/jerus-org/wpsr/pull/176
[#177]: https://github.com/jerus-org/wpsr/pull/177
[#179]: https://github.com/jerus-org/wpsr/pull/179
[#180]: https://github.com/jerus-org/wpsr/pull/180
[#181]: https://github.com/jerus-org/wpsr/pull/181
[#182]: https://github.com/jerus-org/wpsr/pull/182
[#183]: https://github.com/jerus-org/wpsr/pull/183
[#188]: https://github.com/jerus-org/wpsr/pull/188
[#189]: https://github.com/jerus-org/wpsr/pull/189
[#190]: https://github.com/jerus-org/wpsr/pull/190
[#184]: https://github.com/jerus-org/wpsr/pull/184
[#185]: https://github.com/jerus-org/wpsr/pull/185
[#186]: https://github.com/jerus-org/wpsr/pull/186
[#193]: https://github.com/jerus-org/wpsr/pull/193
[#192]: https://github.com/jerus-org/wpsr/pull/192
[#195]: https://github.com/jerus-org/wpsr/pull/195
[#196]: https://github.com/jerus-org/wpsr/pull/196
[#200]: https://github.com/jerus-org/wpsr/pull/200
[#197]: https://github.com/jerus-org/wpsr/pull/197
[#198]: https://github.com/jerus-org/wpsr/pull/198
[#199]: https://github.com/jerus-org/wpsr/pull/199
[Unreleased]: https://github.com/jerus-org/wpsr/compare/v0.3.4...HEAD
[0.3.4]: https://github.com/jerus-org/wpsr/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/jerus-org/wpsr/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/jerus-org/wpsr/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/jerus-org/wpsr/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/jerus-org/wpsr/compare/v0.2.6...v0.3.0
[0.2.6]: https://github.com/jerus-org/wpsr/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/jerus-org/wpsr/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/jerus-org/wpsr/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/jerus-org/wpsr/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/jerus-org/wpsr/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/jerus-org/wpsr/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/jerus-org/wpsr/compare/v0.1.14...v0.2.0
[0.1.14]: https://github.com/jerus-org/wpsr/compare/v0.1.13...v0.1.14
[0.1.13]: https://github.com/jerus-org/wpsr/compare/v0.1.12...v0.1.13
[0.1.12]: https://github.com/jerus-org/wpsr/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/jerus-org/wpsr/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/jerus-org/wpsr/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/jerus-org/wpsr/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/jerus-org/wpsr/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/jerus-org/wpsr/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/jerus-org/wpsr/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/jerus-org/wpsr/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/jerus-org/wpsr/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/jerus-org/wpsr/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/jerus-org/wpsr/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/jerus-org/wpsr/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jerus-org/wpsr/releases/tag/v0.1.0
