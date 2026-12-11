# Changelog

## [4.3.0](https://github.com/christfriedbalizou/lincl/compare/v4.2.1...v4.3.0) (2026-12-11)


### Features

* **deps:** update dependency pytest ( 9.1.1 ➔ 9.2.0 ) ([#89](https://github.com/christfriedbalizou/lincl/issues/89)) ([ee4c3db](https://github.com/christfriedbalizou/lincl/commit/ee4c3db9bf381501e857f32b4e29289efa500148))

## [4.2.1](https://github.com/christfriedbalizou/lincl/compare/v4.2.0...v4.2.1) (2026-12-10)


### Bug Fixes

* **deps:** update dependency pip ( 26.3 ➔ 26.3.1 ) ([#103](https://github.com/christfriedbalizou/lincl/issues/103)) ([8dbfa1d](https://github.com/christfriedbalizou/lincl/commit/8dbfa1da95ee3e9145f2937475c1dd1db018df19))

## [4.2.0](https://github.com/christfriedbalizou/lincl/compare/v4.1.2...v4.2.0) (2026-11-30)


### Features

* **deps:** update dependency pip-tools ( 7.6.2 ➔ 7.7.0 ) ([#93](https://github.com/christfriedbalizou/lincl/issues/93)) ([07fe1df](https://github.com/christfriedbalizou/lincl/commit/07fe1df9667502aa5f91d35f5d0b85d8453b7666))


### Bug Fixes

* **deps:** update dependency exceptiongroup ( 1.3.1 ➔ 1.3.2 ) ([#94](https://github.com/christfriedbalizou/lincl/issues/94)) ([b2a9f61](https://github.com/christfriedbalizou/lincl/commit/b2a9f6108c6299b7c5583eebcd086c824e064054))

## [4.1.2](https://github.com/christfriedbalizou/lincl/compare/v4.1.1...v4.1.2) (2026-11-28)


### Documentation

* describe the separate test lockfile ([3420343](https://github.com/christfriedbalizou/lincl/commit/342034329359232fb2c77790e8a3bf6004e820ff))

## [4.1.1](https://github.com/christfriedbalizou/lincl/compare/v4.1.0...v4.1.1) (2026-10-15)


### Documentation

* **lincl:** consolidate project guidance and records ([c2dfe73](https://github.com/christfriedbalizou/lincl/commit/c2dfe732f837967cbd3581bf5424fe606f9d5a65))

## [4.1.0](https://github.com/christfriedbalizou/lincl/compare/v4.0.5...v4.1.0) (2026-10-12)


### Features

* **deps:** update dependency tomli ( 2.4.1 ➔ 2.5.0 ) ([#60](https://github.com/christfriedbalizou/lincl/issues/60)) ([5386f57](https://github.com/christfriedbalizou/lincl/commit/5386f57e8c2dd37d584c6596b724d8d578b27c09))

## [4.0.5](https://github.com/christfriedbalizou/lincl/compare/v4.0.4...v4.0.5) (2026-10-06)


### Bug Fixes

* **ci:** keep CodeQL action updates in sync ([ef5f5bc](https://github.com/christfriedbalizou/lincl/commit/ef5f5bc63c43bccef88aab219487df3a900ddecc))

## [4.0.4](https://github.com/christfriedbalizou/lincl/compare/v4.0.3...v4.0.4) (2026-10-06)


### Bug Fixes

* **deps:** resolve Renovate lockfiles and audit failures ([3893310](https://github.com/christfriedbalizou/lincl/commit/38933101b9663075816ae712a1c7284a59dfc8da))

## [4.0.3](https://github.com/christfriedbalizou/lincl/compare/v4.0.2...v4.0.3) (2026-09-08)


### Bug Fixes

* **ci:** align CodeQL action versions ([a460ec7](https://github.com/christfriedbalizou/lincl/commit/a460ec76e85baad158ed81b6d469c3d8f15a0ad7))

## [4.0.2](https://github.com/christfriedbalizou/lincl/compare/v4.0.1...v4.0.2) (2026-08-10)


### Documentation

* convert README to Markdown ([8f37c43](https://github.com/christfriedbalizou/lincl/commit/8f37c437da12fde8f93ec3f388c587686b2a1890))
* restructure README sections ([0d55c9a](https://github.com/christfriedbalizou/lincl/commit/0d55c9a08f96ff3081bf351607e8aa1a4c84e204))

## [4.0.1](https://github.com/christfriedbalizou/lincl/compare/v4.0.0...v4.0.1) (2026-08-10)


### Bug Fixes

* publish README updates to PyPI ([322496a](https://github.com/christfriedbalizou/lincl/commit/322496ac60fc066897afefc1197ecd3d8ce7e006))


### Documentation

* compare automation code side by side ([5518f6b](https://github.com/christfriedbalizou/lincl/commit/5518f6b53c3b6b6d3865fe18ad8ca7f18682d22d))
* move detailed example to appendix ([ce752de](https://github.com/christfriedbalizou/lincl/commit/ce752deab2a3aa3778601f5861e7fd0fc1cb3ef0))
* remove redundant comparison table ([7e6131b](https://github.com/christfriedbalizou/lincl/commit/7e6131bddd5c3240239ce8934dc987df5def9883))

## [4.0.0](https://github.com/christfriedbalizou/lincl/compare/v3.0.0...v4.0.0) (2026-08-10)


### ⚠ BREAKING CHANGES

* Command callables no longer expose subcommand(). Chain attributes for static names and use getattr() for names selected at runtime.

### Features

* remove explicit subcommand method ([e79e45b](https://github.com/christfriedbalizou/lincl/commit/e79e45b3d8d7fb09c627925699795a6332cfb42f))


### Documentation

* remove release instructions ([cbcc27c](https://github.com/christfriedbalizou/lincl/commit/cbcc27ccc86bc7f3418f32c15682f5b76a1c763b))
* showcase real-world Linux automation ([eeb3099](https://github.com/christfriedbalizou/lincl/commit/eeb3099cd002f9d08f774037500165facbdba90d))
* simplify subcommand example ([616cf4e](https://github.com/christfriedbalizou/lincl/commit/616cf4ee5eb4278dd4c2db6d15c87df4517d40f6))

## [3.0.0](https://github.com/christfriedbalizou/lincl/compare/v2.0.0...v3.0.0) (2026-08-10)


### ⚠ BREAKING CHANGES

* Dynamic commands no longer expose a run() execution method. Configure explicit process controls with configure(execution=ExecutionOptions(...)); attribute access such as docker.run() now invokes the real run subcommand.

### Features

* treat run as a command subcommand ([0221b2d](https://github.com/christfriedbalizou/lincl/commit/0221b2d41958e418a51e827a7398260ef92261ee))

## [2.0.0](https://github.com/christfriedbalizou/lincl/compare/v1.2.0...v2.0.0) (2026-08-10)


### ⚠ BREAKING CHANGES

* CommandCallable and transcribe are no longer exported from lincl. Import commands dynamically and use CommandResult, ExecutionOptions, and the exception types for programmatic handling.

### Features

* restrict public API to supported types ([cd5a57b](https://github.com/christfriedbalizou/lincl/commit/cd5a57b97ec13748bbb4d480ac189454414a5abc))

## [1.2.0](https://github.com/christfriedbalizou/lincl/compare/v1.1.1...v1.2.0) (2026-08-10)


### Features

* support command subcommands ([aa7b22f](https://github.com/christfriedbalizou/lincl/commit/aa7b22f0db244d6a46685fdf5719ee89c0669e13))


### Documentation

* reduce PyPI badge cache ([058dab9](https://github.com/christfriedbalizou/lincl/commit/058dab94157e6484710e2eb5b6cb59f52029a6cd))

## [1.1.1](https://github.com/christfriedbalizou/lincl/compare/v1.1.0...v1.1.1) (2026-08-10)


### Bug Fixes

* hide internal command type ([6adcce5](https://github.com/christfriedbalizou/lincl/commit/6adcce5b1619183a66f9690fcef7e421326f3bcd))

## [1.1.0](https://github.com/christfriedbalizou/lincl/compare/1.0.3...v1.1.0) (2026-08-10)


### Features

* add command-aware interactive help ([fc648f0](https://github.com/christfriedbalizou/lincl/commit/fc648f02cd90749298ff0ccf2429dc437b932571))
* add structured command execution ([f67ee80](https://github.com/christfriedbalizou/lincl/commit/f67ee8019ad10e0495882cbcb88fc9188f013266))
* automate package releases ([3d47cbb](https://github.com/christfriedbalizou/lincl/commit/3d47cbb063e94c8b47bea0cfc88824154408f884))
* clarify parser configuration API ([6399763](https://github.com/christfriedbalizou/lincl/commit/63997637dcb95fce87fef64fba575edb98a26cc8))
* load execution defaults from project config ([360e0c8](https://github.com/christfriedbalizou/lincl/commit/360e0c8e6816ef71c7c84f8573b6ea97decffa66))
* move parsing outside command options ([8bc58d3](https://github.com/christfriedbalizou/lincl/commit/8bc58d3a198f78bc251f5f10fa7240819e607abe))
* proxy parsed command values ([da2aded](https://github.com/christfriedbalizou/lincl/commit/da2aded5b697d53bf11adea2b531bae980b330ec))
* rename result parser method ([bc4714d](https://github.com/christfriedbalizou/lincl/commit/bc4714d3132e040a1490d530d1e915a2120bc541))
* standardize parser arguments ([a739742](https://github.com/christfriedbalizou/lincl/commit/a7397428a4e08d9311ff17683e4f314618a30669))
* support typed output parsers ([a8375e6](https://github.com/christfriedbalizou/lincl/commit/a8375e6a221c93f0169a8036c761011e71290664))


### Bug Fixes

* align delivery smoke tests with result API ([c90f807](https://github.com/christfriedbalizou/lincl/commit/c90f807eeed29467a4e6c5c539f32ded8dea92ae))
* README installation code section ([1a6d564](https://github.com/christfriedbalizou/lincl/commit/1a6d5649d7cb170a7bacb299458820be194dc1de))
* support locked dependencies across Python versions ([27dc6ce](https://github.com/christfriedbalizou/lincl/commit/27dc6cee659d075928baff9cf6162957f4c6337b))


### Documentation

* remove project status section ([a56a798](https://github.com/christfriedbalizou/lincl/commit/a56a798afcfced841ef12f774c97fc8866ea408d))
* rewrite README for users and contributors ([fd9ba79](https://github.com/christfriedbalizou/lincl/commit/fd9ba793ec21d26e338e2e94a3e52b9069c38dc9))
* update publish badge url ([430b7bf](https://github.com/christfriedbalizou/lincl/commit/430b7bf6fb492fc78d4b348cd30ccda6281e3e3f))
