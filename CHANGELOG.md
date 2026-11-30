# Changelog

## [0.2.4](https://github.com/vergissberlin/railwayapp-mqtt/compare/v0.2.3...v0.2.4) (2026-11-30)


### Bug Fixes

* pin docker-compose Mosquitto image to 2.1.4-alpine ([0c1af5f](https://github.com/vergissberlin/railwayapp-mqtt/commit/0c1af5f86772e5a173e037f2a2db0982442fbf3c))

## [0.2.3](https://github.com/vergissberlin/railwayapp-mqtt/compare/v0.2.2...v0.2.3) (2026-11-30)


### Chores

* **deps:** update eclipse-mosquitto docker tag to v2.1.4 ([#15](https://github.com/vergissberlin/railwayapp-mqtt/issues/15)) ([5c0dcb7](https://github.com/vergissberlin/railwayapp-mqtt/commit/5c0dcb7a298b0c2830c6bca677556645daf382d3))

## [0.2.2](https://github.com/vergissberlin/railwayapp-mqtt/compare/v0.2.1...v0.2.2) (2026-10-28)


### Bug Fixes

* pin eclipse-mosquitto to 2.1.2-alpine ([#14](https://github.com/vergissberlin/railwayapp-mqtt/issues/14)) ([1d0de3f](https://github.com/vergissberlin/railwayapp-mqtt/commit/1d0de3fcaec9bef3ce09c17ca4b04a40d1286621))


### Documentation

* fix Railway deploy button link and add template forum link ([#12](https://github.com/vergissberlin/railwayapp-mqtt/issues/12)) ([116c4ff](https://github.com/vergissberlin/railwayapp-mqtt/commit/116c4ff70727c36ca17670eabdf39bf98b4816eb))

## [0.2.1](https://github.com/vergissberlin/railwayapp-mqtt/compare/v0.2.0...v0.2.1) (2026-10-06)


### Bug Fixes

* restore authenticated broker startup and persistent healthchecks ([bf6ba0f](https://github.com/vergissberlin/railwayapp-mqtt/commit/bf6ba0f05395d48348cbcdc0b6d371fcf4598ad8))


### Documentation

* refresh shared template footer badges ([7d7c54c](https://github.com/vergissberlin/railwayapp-mqtt/commit/7d7c54c2e914fc1235df050e06fb763d6a4dbb70))


### Chores

* update shared template footer ([7126c87](https://github.com/vergissberlin/railwayapp-mqtt/commit/7126c87bb7849849f4655a02bc55a86ae56be388))
* update shared template footer ([9eca710](https://github.com/vergissberlin/railwayapp-mqtt/commit/9eca710864f0e3e8caa78005264c77bcc5d8657f))

## [0.2.0](https://github.com/vergissberlin/railwayapp-mqtt/compare/v0.1.0...v0.2.0) (2026-08-14)


### Features

* add railway-template.json metadata ([4f29ad0](https://github.com/vergissberlin/railwayapp-mqtt/commit/4f29ad05d8ed637acbb09840b9aa68d2fdd1dffa))


### Bug Fixes

* add missing packages map to release-please-config.json ([b2a0d69](https://github.com/vergissberlin/railwayapp-mqtt/commit/b2a0d69e0645285470e8d69cc0e481d79b112dd1))
* correct LICENSE copyright holder (was TTN Leipzig) ([#9](https://github.com/vergissberlin/railwayapp-mqtt/issues/9)) ([c4e1012](https://github.com/vergissberlin/railwayapp-mqtt/commit/c4e10127ddc6e58945048af626aa7b2659f3e216))
* enforce persistent volume guidance for Railway deploys ([45737b6](https://github.com/vergissberlin/railwayapp-mqtt/commit/45737b6bba53af50eb00ec679f968333dd112df4))
* remove duplicated footer marker and resync badge footer ([#5](https://github.com/vergissberlin/railwayapp-mqtt/issues/5)) ([83cadd3](https://github.com/vergissberlin/railwayapp-mqtt/commit/83cadd382d3d06dfbe6811404cb0e935ceae5e92))
* **security:** remove hardcoded MQTT credentials, add container HEALTHCHECK ([#7](https://github.com/vergissberlin/railwayapp-mqtt/issues/7)) ([21f54ea](https://github.com/vergissberlin/railwayapp-mqtt/commit/21f54eacf72e12e51f7c13d523b8e2f4daee9bd5))


### Documentation

* add AGENT guide for template maintenance ([22ba714](https://github.com/vergissberlin/railwayapp-mqtt/commit/22ba7144d39dad1b48313c3e4343426a1258ddf5))
* add architecture diagram to README ([#8](https://github.com/vergissberlin/railwayapp-mqtt/issues/8)) ([02d0b7f](https://github.com/vergissberlin/railwayapp-mqtt/commit/02d0b7f81c71519a1de9a03882eb52ef0659ce16))
* add flat template header banner with software logo ([49342c7](https://github.com/vergissberlin/railwayapp-mqtt/commit/49342c709d537895c657a3aa593cfa2e6bead8e4))
* add RAILWAY.md for deploying Mosquitto MQTT on Railway ([f033bfe](https://github.com/vergissberlin/railwayapp-mqtt/commit/f033bfe53c44c4a721ddf450c522cc5a77a80d46))
* add software badge footer to template README ([5457dbc](https://github.com/vergissberlin/railwayapp-mqtt/commit/5457dbcf83210c21abf1813c43f59798e3c5661a))
* normalize deploy button links to referral schema ([e9361c2](https://github.com/vergissberlin/railwayapp-mqtt/commit/e9361c24d47ef4c3493df8e3a5f366219ef6b92e))
* rename AGENT.md to AGENTS.md ([#6](https://github.com/vergissberlin/railwayapp-mqtt/issues/6)) ([156e7c6](https://github.com/vergissberlin/railwayapp-mqtt/commit/156e7c69267dda2d08e03e5cb05e722265f4f012))
* replace README footer with shared badge footer ([72fa8dd](https://github.com/vergissberlin/railwayapp-mqtt/commit/72fa8dd638b294c9b502e5d7800146b6959a465d))
* sync template header and cross-repo footer badges ([98d4cf5](https://github.com/vergissberlin/railwayapp-mqtt/commit/98d4cf5c7325ca7dfa638dd1e95119a335278ddd))
* sync template header and cross-repo footer badges ([f97c961](https://github.com/vergissberlin/railwayapp-mqtt/commit/f97c96188ebca67da7e97098f23be1a8d9f25690))
* update RAILWAY.md with Mosquitto logo ([1c61f01](https://github.com/vergissberlin/railwayapp-mqtt/commit/1c61f01e3cbc8f808b5d4a04f65ae5df147cd7d2))
* update README footer with new badge links ([713e0c3](https://github.com/vergissberlin/railwayapp-mqtt/commit/713e0c38c12a65bb3de7941584bf7a8b196d6737))
* use condensed shared footer badges in README ([afc016a](https://github.com/vergissberlin/railwayapp-mqtt/commit/afc016a8f5021e5396ced404245109bea90f36e5))


### Chores

* add manual trigger for release-please ([3779b58](https://github.com/vergissberlin/railwayapp-mqtt/commit/3779b58bd76220190105e61b743cb0de4250e270))

## Changelog

All notable changes to this project will be documented in this file.
