# Changelog

## [1.4.3](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.4.2...v1.4.3) (2026-12-27)


### Bug Fixes

* **lambda:** add sns subscription ingored message ([#30](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/30)) ([7596209](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/759620907303db01fff26ff093e500deb23481c5))

## [1.4.2](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.4.1...v1.4.2) (2026-11-03)


### Bug Fixes

* **module:** change health events to notification lambda processing ([#28](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/28)) ([c9a69ab](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/c9a69ab2dfa1b83895b47d76fabf5f8add5e5dc2))

## [1.4.1](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.4.0...v1.4.1) (2026-06-14)


### Bug Fixes

* **lambda:** add multiple embeds for long discord messages ([#25](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/25)) ([0e3a14e](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/0e3a14e4b8fb2e6c129d8abccac76ff535a68171))

## [1.4.0](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.3.0...v1.4.0) (2026-06-05)


### Features

* **lambda:** add alarm link in cw alarms notifications ([#23](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/23)) ([cf2377f](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/cf2377f81ba57085df699b6607a5259048b7395a))

## [1.3.0](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.2.0...v1.3.0) (2026-06-02)


### Features

* **lambda:** update status code for teams messages ([#21](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/21)) ([032aca5](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/032aca5f7ab3c9f04fa74850adf5cff05e6623ff))

## [1.2.0](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.1.4...v1.2.0) (2026-05-02)


### Features

* **module:** add cost anomaly alarm & fix unknown message process ([#19](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/19)) ([31c735b](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/31c735b1a5530077aac0f473096b044931a94c28))

## [1.1.4](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.1.3...v1.1.4) (2026-03-03)


### Bug Fixes

* **lambda:** add support for no recreation ([#16](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/16)) ([2aa59c8](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/2aa59c896f8568029f5d2a7d8cfa2eb9df5179b4))

## [1.1.3](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.1.2...v1.1.3) (2026-02-26)


### Bug Fixes

* **deps:** bump terraform-aws-modules/lambda/aws from 8.1.2 to 8.7.0 in the all-terraform-dependencies group across 1 directory ([#14](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/14)) ([9978b41](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/9978b41fba1f1ad5dd84e0fb979d8ee80ddb6d72))

## [1.1.2](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.1.1...v1.1.2) (2026-02-02)


### Bug Fixes

* **lambda:** add unknown states values in alarms ([#12](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/12)) ([8c02afd](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/8c02afd39621128e383b271e9e31da15d1c6fd21))

## [1.1.1](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.1.0...v1.1.1) (2025-12-10)


### Bug Fixes

* **deps:** bump terraform-aws-modules/lambda/aws from 8.1.0 to 8.1.2 in the all-terraform-dependencies group across 1 directory ([#8](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/8)) ([35fb610](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/35fb610ab5b68635461bf1811016056fe138111d))
* **module:** add cw alarm unknowns message & error notifications ([#10](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/10)) ([6744a7e](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/6744a7e10b9af84e73d684b224e85522f8be0019))

## [1.1.0](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.0.1...v1.1.0) (2025-10-11)


### Features

* **ecs:** add alarm capacity unavailable ([#6](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/6)) ([3fd7246](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/3fd7246c9ad02a012af1115c5e557f966e5bab2a))

## [1.0.1](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/compare/v1.0.0...v1.0.1) (2025-09-08)


### Bug Fixes

* **lambda:** log level evaluation ([#4](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/4)) ([7eb8777](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/7eb8777ace0d5e557b7eb9b0ae84abf1f82aa7f3))

## 1.0.0 (2025-09-05)


### Features

* **ci:** Add Dependabot configuration. ([01d10c5](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/01d10c56a20f402347d0931980122d1903b1d44b))
* **module:** initial release ([#1](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/1)) ([3d6b6ab](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/3d6b6ab78846ec0939724048a351bb86903d6d56))


### Miscellaneous Chores

* release 1.0.0 ([8625dd4](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/8625dd4c4175a8af466913a75eae8c4ca501f6cb))

## 1.0.0 (2025-09-04)


### Features

* **ci:** Add Dependabot configuration. ([cc467d2](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/cc467d29acfa6a9bb1c0c43a2fb26d96cb142ba8))
* **ci:** Add Dependabot configuration. ([d6b5fc5](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/d6b5fc5d96faf251f56465b545d7a8a00d22e2fd))
* **module:** initial release ([#1](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/issues/1)) ([2f8bed6](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/2f8bed6e58fa5ba7cff9c05534762438510525d0))


### Miscellaneous Chores

* release 1.0.0 ([89d6de4](https://github.com/gocloudLa/terraform-aws-wrapper-notifications/commit/89d6de494874e0e8a0c3e16f6ed2aa0f5a9489fd))
