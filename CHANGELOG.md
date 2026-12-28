# Changelog

## [0.0.14](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.13...v0.0.14) (2026-12-28)

## [0.0.13](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.12...v0.0.13) (2026-12-28)

### Bug Fixes

* keep verified provider records in signed time order ([#12](https://github.com/pkcprotocol/pkc-http-router/issues/12)) ([ce60e31](https://github.com/pkcprotocol/pkc-http-router/commit/ce60e31b160123676afe9b91aab9892f865160cc)), closes [#11](https://github.com/pkcprotocol/pkc-http-router/issues/11)

## [0.0.12](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.11...v0.0.12) (2026-11-09)

### Bug Fixes

* **ci:** release only after a push to master, not a fork PR's CI run ([#10](https://github.com/pkcprotocol/pkc-http-router/issues/10)) ([b35b9cb](https://github.com/pkcprotocol/pkc-http-router/commit/b35b9cb0ba28954a75be7f57aa4f4db9dad0fbf5))

## [0.0.11](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.10...v0.0.11) (2026-11-08)

### Bug Fixes

* **providers:** drop unroutable addrs by default, replace NO_IP_VALIDATE with STRICT_IP_MATCH ([38063a0](https://github.com/pkcprotocol/pkc-http-router/commit/38063a0a5577539add682395d9fdfb73fa57e69f)), closes [#7](https://github.com/pkcprotocol/pkc-http-router/issues/7)

## [0.0.10](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.9...v0.0.10) (2026-10-30)

## [0.0.9](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.8...v0.0.9) (2026-10-25)

### Bug Fixes

* **deps:** patch body-parser compressed-body DoS [skip github-alerts] ([9f63a7c](https://github.com/pkcprotocol/pkc-http-router/commit/9f63a7c5cf854214e61552045fcee7adfb23a310))

## [0.0.8](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.7...v0.0.8) (2026-10-18)

## [0.0.7](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.6...v0.0.7) (2026-08-18)

### Bug Fixes

* always verify record signatures, drop the kill switch ([1305232](https://github.com/pkcprotocol/pkc-http-router/commit/1305232648f23f92bbe4a7b70d3032fbc6f4308a))

## [0.0.6](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.5...v0.0.6) (2026-08-17)

### Features

* **providers:** verify ipip-0526 signatures on announced records ([4c56e88](https://github.com/pkcprotocol/pkc-http-router/commit/4c56e88a0b1bba65e246f1d05395e01743fb4982))

## [0.0.5](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.4...v0.0.5) (2026-08-12)

## [0.0.4](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.3...v0.0.4) (2026-08-12)

### Features

* **ci:** build and publish the docker image from ci ([b19cf5c](https://github.com/pkcprotocol/pkc-http-router/commit/b19cf5c6935580b9a77f2f94b52f6cee72dd0c98))
* **docker:** add docker compose setup with optional https profile ([f90eb88](https://github.com/pkcprotocol/pkc-http-router/commit/f90eb8883ea171ee66f0481f5e1f1c82467378fd))

## [0.0.3](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.2...v0.0.3) (2026-07-14)

### Bug Fixes

* **utils:** drop unspecified and private relay ips that bypassed addr validation ([fb7d1c5](https://github.com/pkcprotocol/pkc-http-router/commit/fb7d1c5ccbd97714320c4004e02270f131046c1c))

## [0.0.2](https://github.com/pkcprotocol/pkc-http-router/compare/v0.0.1...v0.0.2) (2026-07-12)

### Performance

* **database:** store cids as raw bytes, peers as integer refs, shrinking the database ~73% ([3b03a78](https://github.com/pkcprotocol/pkc-http-router/commit/3b03a7893ee83308f7627bca49061e9931d95c24))

## 0.0.1 (2026-07-12)
