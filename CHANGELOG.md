# Changelog

## [2.5.2](https://github.com/roadrunner-php/centrifugo/compare/2.5.1...2.5.2) (2026-12-16)


### Documentation

* add the Codecov badge and fix the response examples ([#40](https://github.com/roadrunner-php/centrifugo/issues/40)) ([732b1b2](https://github.com/roadrunner-php/centrifugo/commit/732b1b2180ee2af00643f5a1b5b64fa084145ed8))


### Dependencies

* require google/protobuf 4.31.1 ([#41](https://github.com/roadrunner-php/centrifugo/issues/41)) ([9059f80](https://github.com/roadrunner-php/centrifugo/commit/9059f80f5053e9d02730ff0d3900b693b7c247a8))


### Code Refactoring

* move Psalm to vendor-bin and upgrade to Psalm 7 ([#32](https://github.com/roadrunner-php/centrifugo/issues/32)) ([7501a88](https://github.com/roadrunner-php/centrifugo/commit/7501a88e03c50a227950b211a3c1b11e128583cd))

## [2.5.1](https://github.com/roadrunner-php/centrifugo/compare/2.5.0...2.5.1) (2026-10-19)


### Bug Fixes

* require roadrunner/roadrunner instead of spiral/roadrunner ([26dae5d](https://github.com/roadrunner-php/centrifugo/commit/26dae5d2fb77c3bf66a5ba83554c7ed20bbd7ab5))

## [2.5.0](https://github.com/roadrunner-php/centrifugo/compare/2.4.0...2.5.0) (2026-10-10)


### Features

* rename the package to roadrunner/centrifugo ([97e864e](https://github.com/roadrunner-php/centrifugo/commit/97e864e4ebd242cec23c05f0a64563ea4a30bc57))
* support RoadRunner v3 ([55884a8](https://github.com/roadrunner-php/centrifugo/commit/55884a88d546fa39e3c8064efbf2c0d3a0d8d347))

## [2.4.0](https://github.com/roadrunner-php/centrifugo/compare/2.3.0...2.4.0) (2026-10-09)


### Features

* migrate tests to Testo, require PHP 8.2 ([#23](https://github.com/roadrunner-php/centrifugo/issues/23)) ([e1ab68c](https://github.com/roadrunner-php/centrifugo/commit/e1ab68cdf528b7a305a21be71e1f76d69a646908))


### Bug Fixes

* accept the subrefresh request type sent by RoadRunner ([#28](https://github.com/roadrunner-php/centrifugo/issues/28)) ([337fba4](https://github.com/roadrunner-php/centrifugo/commit/337fba4a7a9319f2c7b530a7393c87dd647ca196))
* call centrifuge.Disconnect from RPCCentrifugoApi::disconnect() ([#27](https://github.com/roadrunner-php/centrifugo/issues/27)) ([6448dc8](https://github.com/roadrunner-php/centrifugo/commit/6448dc8bcbfbff1e21c19eb49b5eb1ea4c72cf53))


### Documentation

* refresh README ([#20](https://github.com/roadrunner-php/centrifugo/issues/20)) ([fb1cfc7](https://github.com/roadrunner-php/centrifugo/commit/fb1cfc7e84b3a490f8a8239bc7c5dcdeda15e981))


### Code Refactoring

* mark overriding methods with #[\Override] ([#26](https://github.com/roadrunner-php/centrifugo/issues/26)) ([288bdcd](https://github.com/roadrunner-php/centrifugo/commit/288bdcdda332968705f595ea210dae0f6fc7b4c5))
