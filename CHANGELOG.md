# Changelog

## [1.13.1](https://github.com/bmf-san/gogocoin/compare/v1.13.0...v1.13.1) (2026-12-11)


### Documentation

* drop references to the private my-gogocoin repository ([#167](https://github.com/bmf-san/gogocoin/issues/167)) ([cb7ef81](https://github.com/bmf-san/gogocoin/commit/cb7ef81ef9adf8cc59924259e3cda4ad71d8544b))


### Build System

* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.50 to 1.14.52 ([#159](https://github.com/bmf-san/gogocoin/issues/159)) ([5f813ea](https://github.com/bmf-san/gogocoin/commit/5f813ead24b1c0e10f4c61cdba46a6df33080b6d))
* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.52 to 1.14.53 ([#162](https://github.com/bmf-san/gogocoin/issues/162)) ([dcb11fa](https://github.com/bmf-san/gogocoin/commit/dcb11fa48eb68e13bae17420ae2a0e74ae1dd46b))
* **deps:** bump github.com/oapi-codegen/runtime from 1.7.0 to 1.8.0 ([#160](https://github.com/bmf-san/gogocoin/issues/160)) ([4e35e52](https://github.com/bmf-san/gogocoin/commit/4e35e5293293eb37f9c6573dceac11688f1b4cd3))
* **deps:** bump github.com/oapi-codegen/runtime from 1.8.0 to 1.9.0 ([#161](https://github.com/bmf-san/gogocoin/issues/161)) ([0ec04b6](https://github.com/bmf-san/gogocoin/commit/0ec04b66260b09e3d0da232537de78eb500e6463))
* **deps:** bump github.com/oapi-codegen/runtime from 1.9.0 to 1.9.1 ([#163](https://github.com/bmf-san/gogocoin/issues/163)) ([b08f553](https://github.com/bmf-san/gogocoin/commit/b08f5539af11ab451d694b8ab809a8bf94ecb512))
* tidy the example module ([#164](https://github.com/bmf-san/gogocoin/issues/164)) ([cdacf65](https://github.com/bmf-san/gogocoin/commit/cdacf65f384d5d0b3b2c7a8726d7ad2a4552f973))


### Continuous Integration

* run PR automation on pull_request instead of pull_request_target ([#166](https://github.com/bmf-san/gogocoin/issues/166)) ([0f709f9](https://github.com/bmf-san/gogocoin/commit/0f709f9df0db7ad2bb0cb8a1aeac8f59f8a6d2cf))
* use the latest Go 1.26 patch release in CI ([#168](https://github.com/bmf-san/gogocoin/issues/168)) ([e21048f](https://github.com/bmf-san/gogocoin/commit/e21048f066c094a3f45e6268aedb72ddf55199c6))

## [1.13.0](https://github.com/bmf-san/gogocoin/compare/v1.12.0...v1.13.0) (2026-08-27)


### Features

* **worker:** add runtime.shared_wallet to stop SELL falling back to the wallet ([#157](https://github.com/bmf-san/gogocoin/issues/157)) ([4eb9b73](https://github.com/bmf-san/gogocoin/commit/4eb9b73c6ca7ea4a998e0be3f8eef24828f9320d))

## [1.12.0](https://github.com/bmf-san/gogocoin/compare/v1.11.0...v1.12.0) (2026-08-27)


### Features

* **api:** add GET /api/positions ([#155](https://github.com/bmf-san/gogocoin/issues/155)) ([3c396b6](https://github.com/bmf-san/gogocoin/commit/3c396b663255552ce9280dd71590b97b8bef98a8))

## [1.11.0](https://github.com/bmf-san/gogocoin/compare/v1.10.0...v1.11.0) (2026-08-26)


### Features

* **backtest:** infer walk-forward range from the dataset and emit aggregate.csv ([ac2ac89](https://github.com/bmf-san/gogocoin/commit/ac2ac896bf326b0e4e61c1979a309e716a54b35f))
* **backtest:** infer walk-forward range from the dataset and emit aggregate.csv ([c1c568e](https://github.com/bmf-san/gogocoin/commit/c1c568e42faac7b538d810006acefcf533b4cd51))

## [1.10.0](https://github.com/bmf-san/gogocoin/compare/v1.9.0...v1.10.0) (2026-08-24)


### Features

* honor pnl_epoch in performance aggregates and dashboard ([11455f1](https://github.com/bmf-san/gogocoin/commit/11455f1c89501e9684eb3d99c6f3363253685178))
* honor pnl_epoch in performance aggregates and dashboard ([1997e5b](https://github.com/bmf-san/gogocoin/commit/1997e5b21429d91176e4a1d8aa9c36ae0e982992))

## [1.9.0](https://github.com/bmf-san/gogocoin/compare/v1.8.6...v1.9.0) (2026-08-24)


### Features

* add pnl_epoch to scope the total-loss limit ([9cc4880](https://github.com/bmf-san/gogocoin/commit/9cc488055879262712cdff4a52a427bdcb8801da))
* add pnl_epoch to scope the total-loss limit ([2227a01](https://github.com/bmf-san/gogocoin/commit/2227a0108360f89743e1fe5d2239dc97f7e1a600))

## [1.8.6](https://github.com/bmf-san/gogocoin/compare/v1.8.5...v1.8.6) (2026-08-24)


### Bug Fixes

* buffer log entries until the database is attached ([9285ea4](https://github.com/bmf-san/gogocoin/commit/9285ea4a9147cf4326cd0174adac496b2a1174e3))
* buffer log entries until the database is attached ([68ece8c](https://github.com/bmf-san/gogocoin/commit/68ece8cb0fd30e0feeb32449491b9ea6369dbbea)), closes [#142](https://github.com/bmf-san/gogocoin/issues/142)
* cap SELL size at the open position size ([685ed87](https://github.com/bmf-san/gogocoin/commit/685ed87d5175e1530275cac89fd5f6b5a0c85803))
* cap SELL size at the open position size ([78bd8c0](https://github.com/bmf-san/gogocoin/commit/78bd8c0b0486d41c90378bd10db16a7c226ad29f)), closes [#143](https://github.com/bmf-san/gogocoin/issues/143)

## [1.8.5](https://github.com/bmf-san/gogocoin/compare/v1.8.4...v1.8.5) (2026-08-24)


### Bug Fixes

* **pnl:** do not book unmatched SELL size as profit ([3fe0104](https://github.com/bmf-san/gogocoin/commit/3fe0104259fbc9825004747122c2074feaaed5a7))
* **pnl:** do not book unmatched SELL size as profit ([1911abe](https://github.com/bmf-san/gogocoin/commit/1911abe239888413188c0c06bd89aedc3c713187))

## [1.8.4](https://github.com/bmf-san/gogocoin/compare/v1.8.3...v1.8.4) (2026-08-24)


### Continuous Integration

* **deps:** bump actions/labeler from 6 to 7 ([26f7eff](https://github.com/bmf-san/gogocoin/commit/26f7eff278e4e0936f0310c6fb3042fbd3038064))
* detect example module dependency drift instead of hiding it ([42923f5](https://github.com/bmf-san/gogocoin/commit/42923f5bf9862d2088f60f0349d379db525dd500))
* detect example module dependency drift instead of hiding it ([50b97e4](https://github.com/bmf-san/gogocoin/commit/50b97e47ec99db6c2ddd31b6296c3f24d4524477))

## [1.8.3](https://github.com/bmf-san/gogocoin/compare/v1.8.2...v1.8.3) (2026-08-24)


### Bug Fixes

* **example:** sync example module dependencies with the root module ([c96b62f](https://github.com/bmf-san/gogocoin/commit/c96b62f87d5a943a024d46196d00ef92ecb4fa1a))
* **example:** sync example module dependencies with the root module ([d5da284](https://github.com/bmf-san/gogocoin/commit/d5da284c1fa5983b4c2f6bafe0b76c266ad6f2a0))
* **worker:** never silently drop stop-loss and take-profit signals ([7a7804a](https://github.com/bmf-san/gogocoin/commit/7a7804aa835ea3a1498057a3fb37bda5a903ba72))
* **worker:** never silently drop stop-loss and take-profit signals ([aa40762](https://github.com/bmf-san/gogocoin/commit/aa407627ab9a96313c06aec007252bb64ef5cb9f))


### Build System

* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.48 to 1.14.49 ([#132](https://github.com/bmf-san/gogocoin/issues/132)) ([ee8121d](https://github.com/bmf-san/gogocoin/commit/ee8121d6fb8c1772b543dda0c76f87a611da13f2))
* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.49 to 1.14.50 ([#134](https://github.com/bmf-san/gogocoin/issues/134)) ([13c858c](https://github.com/bmf-san/gogocoin/commit/13c858cd56e74216424dd4bbcc18acb1e8848d01))
* **deps:** bump github.com/oapi-codegen/runtime from 1.6.0 to 1.7.0 ([#133](https://github.com/bmf-san/gogocoin/issues/133)) ([de8b314](https://github.com/bmf-san/gogocoin/commit/de8b3144c8e2682a9b821f7f6f9d5b7392d2cf1e))

## [1.8.2](https://github.com/bmf-san/gogocoin/compare/v1.8.1...v1.8.2) (2026-07-19)


### Build System

* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.45 to 1.14.46 ([#123](https://github.com/bmf-san/gogocoin/issues/123)) ([b01e21d](https://github.com/bmf-san/gogocoin/commit/b01e21d42750eda8a1fcc12fad554272b597a0bb))
* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.46 to 1.14.47 ([#126](https://github.com/bmf-san/gogocoin/issues/126)) ([9fc90d0](https://github.com/bmf-san/gogocoin/commit/9fc90d0168966ebbc38084d56476f1da4f8d35c6))
* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.47 to 1.14.48 ([#129](https://github.com/bmf-san/gogocoin/issues/129)) ([a13a57c](https://github.com/bmf-san/gogocoin/commit/a13a57c425f5ea5dadcf219efe225f9c1cba517b))
* **deps:** bump github.com/oapi-codegen/runtime from 1.4.1 to 1.4.2 ([#125](https://github.com/bmf-san/gogocoin/issues/125)) ([66be303](https://github.com/bmf-san/gogocoin/commit/66be30342876292fc4d8b35510c77f581fc6ae58))
* **deps:** bump github.com/oapi-codegen/runtime from 1.4.2 to 1.6.0 ([#128](https://github.com/bmf-san/gogocoin/issues/128)) ([6ae5a7c](https://github.com/bmf-san/gogocoin/commit/6ae5a7cac36410740030a33aeb197fca44233cec))


### Continuous Integration

* **deps:** bump actions/checkout from 6 to 7 ([#124](https://github.com/bmf-san/gogocoin/issues/124)) ([0bc3328](https://github.com/bmf-san/gogocoin/commit/0bc3328deea160abdf3bd87687d02b366262c66e))
* **deps:** bump actions/setup-go from 6 to 7 ([#127](https://github.com/bmf-san/gogocoin/issues/127)) ([e3f14d2](https://github.com/bmf-san/gogocoin/commit/e3f14d26d6901e28363c260c444ad9dfd41ac3dc))
* **deps:** bump dependabot/fetch-metadata from 2 to 3 ([#122](https://github.com/bmf-san/gogocoin/issues/122)) ([613d9a6](https://github.com/bmf-san/gogocoin/commit/613d9a669209e1cb57d7062c8f17dc32149c8686))

## [1.8.1](https://github.com/bmf-san/gogocoin/compare/v1.8.0...v1.8.1) (2026-06-16)


### Bug Fixes

* sync example go.sum and regenerate API code ([#121](https://github.com/bmf-san/gogocoin/issues/121)) ([ac50866](https://github.com/bmf-san/gogocoin/commit/ac50866c168f05f6a683259b9f3675bf02c1e3bd))


### Build System

* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.44 to 1.14.45 ([#117](https://github.com/bmf-san/gogocoin/issues/117)) ([09de8df](https://github.com/bmf-san/gogocoin/commit/09de8df8f92e5f0e784db30b0f5557dbbb3afbb7))


### Continuous Integration

* add Dependabot auto-merge workflow ([#119](https://github.com/bmf-san/gogocoin/issues/119)) ([17c3521](https://github.com/bmf-san/gogocoin/commit/17c3521cd2d79a09bfe9886b98d9a73e2c8e0ac0))
* **deps:** bump codecov/codecov-action from 6 to 7 ([#118](https://github.com/bmf-san/gogocoin/issues/118)) ([86c700b](https://github.com/bmf-san/gogocoin/commit/86c700b994d0662834a11ca268f649a8d5b66fb5))

## [1.8.0](https://github.com/bmf-san/gogocoin/compare/v1.7.0...v1.8.0) (2026-05-29)


### Features

* **backtest:** add shared backtest engine and CLI ([a6750dd](https://github.com/bmf-san/gogocoin/commit/a6750dd8e7484c98c7a1eff46f854c1164fef95d))
* **backtest:** add shared backtest engine and CLI ([2ae96c1](https://github.com/bmf-san/gogocoin/commit/2ae96c16c2f0402e9c6e15163409f73e3bd6b418))
* **config:** add trading.observe_symbols for data-collection-only subscriptions ([#107](https://github.com/bmf-san/gogocoin/issues/107)) ([97ee6bd](https://github.com/bmf-san/gogocoin/commit/97ee6bd05f8e2b5a8d957cdab1645f146e7b2da5))
* **web:** add per-symbol realized pnl view ([d85492a](https://github.com/bmf-san/gogocoin/commit/d85492a0d86d1b9d8ef84c8416fe63ff1f8ff49c))
* **web:** add per-symbol realized PnL view ([264c484](https://github.com/bmf-san/gogocoin/commit/264c48438d1edfae9fa172ed51d9fb148c225aed))
* **web:** align dashboard with exchange-style pnl and positions ([92399b7](https://github.com/bmf-san/gogocoin/commit/92399b764bbf91617b6a7bd9dd36a11218c4a587))
* **web:** align dashboard with exchange-style pnl and positions ([c399371](https://github.com/bmf-san/gogocoin/commit/c39937107b4948702aba48a5a92f23f76f33a440))
* **web:** align dashboard with exchange-style pnl and positions ([#112](https://github.com/bmf-san/gogocoin/issues/112)) ([e7687be](https://github.com/bmf-san/gogocoin/commit/e7687bebfa7c52f8ee774734e98de5619ef242d4))
* **worker:** bar aggregation for strategy worker ([#110](https://github.com/bmf-san/gogocoin/issues/110)) ([d6f7020](https://github.com/bmf-san/gogocoin/commit/d6f70208e7904ed295e2269029fd8c0438c0f85b))


### Bug Fixes

* **ci:** sync openapi generated code and example sqlite3 checksum ([c360588](https://github.com/bmf-san/gogocoin/commit/c36058853d64be3064fff2fd6eef1ca4685ce379))
* **example:** sync go.sum for docker build ([0796a35](https://github.com/bmf-san/gogocoin/commit/0796a35f0e01160fc828ddb16df459b716f648b2))
* **example:** sync go.sum for docker build ([025195a](https://github.com/bmf-san/gogocoin/commit/025195a64f029a935b711775b4d6655d06289dca))
* **web:** use close-trade basis for daily realized pnl table ([56bc2c8](https://github.com/bmf-san/gogocoin/commit/56bc2c8c4af6157cd17e180c24197c2669e60791))
* **web:** use close-trade basis for daily realized pnl table ([45ea75b](https://github.com/bmf-san/gogocoin/commit/45ea75b4bb7960dace887088733604d11178b865))


### Build System

* **deps:** bump github.com/oapi-codegen/runtime from 1.4.0 to 1.4.1 ([#109](https://github.com/bmf-san/gogocoin/issues/109)) ([c67ee3c](https://github.com/bmf-san/gogocoin/commit/c67ee3c4f4f5efc03f0d61fd4da69ef6aa0afc91))


### Miscellaneous

* **lint:** relax gocritic for pkg/backtest import ([d6c5e83](https://github.com/bmf-san/gogocoin/commit/d6c5e83df1dd80588303646d72ac7b464272baf0))
* **main:** release 1.6.1 ([#106](https://github.com/bmf-san/gogocoin/issues/106)) ([a340e4a](https://github.com/bmf-san/gogocoin/commit/a340e4acb003087cfb43e6f64507a31346a63c77))
* **main:** release 1.7.0 ([#111](https://github.com/bmf-san/gogocoin/issues/111)) ([4f9b2ec](https://github.com/bmf-san/gogocoin/commit/4f9b2ec1965ef4fe3df159c94175055ad61ad3fe))

## [1.7.0](https://github.com/bmf-san/gogocoin/compare/v1.6.1...v1.7.0) (2026-05-28)


### Features

* **config:** add trading.observe_symbols for data-collection-only subscriptions ([#107](https://github.com/bmf-san/gogocoin/issues/107)) ([97ee6bd](https://github.com/bmf-san/gogocoin/commit/97ee6bd05f8e2b5a8d957cdab1645f146e7b2da5))
* **web:** align dashboard with exchange-style pnl and positions ([c399371](https://github.com/bmf-san/gogocoin/commit/c39937107b4948702aba48a5a92f23f76f33a440))
* **web:** align dashboard with exchange-style pnl and positions ([#112](https://github.com/bmf-san/gogocoin/issues/112)) ([e7687be](https://github.com/bmf-san/gogocoin/commit/e7687bebfa7c52f8ee774734e98de5619ef242d4))
* **worker:** bar aggregation for strategy worker ([#110](https://github.com/bmf-san/gogocoin/issues/110)) ([d6f7020](https://github.com/bmf-san/gogocoin/commit/d6f70208e7904ed295e2269029fd8c0438c0f85b))


### Bug Fixes

* **example/scalping:** evaluate cooldown/daily-limit against MarketData.Timestamp ([#105](https://github.com/bmf-san/gogocoin/issues/105)) ([4db8add](https://github.com/bmf-san/gogocoin/commit/4db8add99a776e9072801d713ea25a3e7b5d8b67))
* **pnl:** correct dashboard PnL aggregation and retention semantics ([#100](https://github.com/bmf-san/gogocoin/issues/100)) ([33cffb0](https://github.com/bmf-san/gogocoin/commit/33cffb0a61e77d1ec6c8a2c6528cb0ff83917467))


### Documentation

* align bundled scalping strategy docs with actual minimal implementation ([#102](https://github.com/bmf-san/gogocoin/issues/102)) ([abb09e1](https://github.com/bmf-san/gogocoin/commit/abb09e1bbb9bafcac922849e1b40e7ca61b7bc56))


### Build System

* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.42 to 1.14.44 ([#104](https://github.com/bmf-san/gogocoin/issues/104)) ([187eeeb](https://github.com/bmf-san/gogocoin/commit/187eeeb3cd91215f160adf5bf7ce41f50c84c189))
* **deps:** bump github.com/oapi-codegen/runtime from 1.3.1 to 1.4.0 ([#90](https://github.com/bmf-san/gogocoin/issues/90)) ([56124fe](https://github.com/bmf-san/gogocoin/commit/56124feca6f23f69df312613115d9e4af03920a8))


### Continuous Integration

* **dependabot:** add example/ ecosystem and use Conventional Commits prefixes ([#96](https://github.com/bmf-san/gogocoin/issues/96)) ([9810bb0](https://github.com/bmf-san/gogocoin/commit/9810bb0f7ae42ffea84a45b71cae88ef7709c824))
* **deps:** bump actions/labeler from 5 to 6 ([#99](https://github.com/bmf-san/gogocoin/issues/99)) ([1c9f113](https://github.com/bmf-san/gogocoin/commit/1c9f1137073506f0db27ae31fa9a8d3d728b188a))
* **deps:** bump amannn/action-semantic-pull-request from 5 to 6 ([#98](https://github.com/bmf-san/gogocoin/issues/98)) ([d1fd61b](https://github.com/bmf-san/gogocoin/commit/d1fd61bfb5feb312b1a10ff925622587a24930d0))
* **deps:** bump googleapis/release-please-action from 4 to 5 ([#103](https://github.com/bmf-san/gogocoin/issues/103)) ([0989ba6](https://github.com/bmf-san/gogocoin/commit/0989ba62c007d729fc90a771e47eb24e95504e59))
* **deps:** bump kentaro-m/auto-assign-action from 2.0.0 to 2.0.2 ([#97](https://github.com/bmf-san/gogocoin/issues/97)) ([25521da](https://github.com/bmf-san/gogocoin/commit/25521da178cde17bae6a6108a94d197a56121eb5))


### Miscellaneous

* **config:** bump example retention_days from 1 to 90 ([#101](https://github.com/bmf-san/gogocoin/issues/101)) ([b2b1a3c](https://github.com/bmf-san/gogocoin/commit/b2b1a3c1efd2c99f33b4e41b01a839547f57df17))
* **main:** release 1.6.1 ([#106](https://github.com/bmf-san/gogocoin/issues/106)) ([a340e4a](https://github.com/bmf-san/gogocoin/commit/a340e4acb003087cfb43e6f64507a31346a63c77))

## [1.6.1](https://github.com/bmf-san/gogocoin/compare/v1.6.0...v1.6.1) (2026-05-11)


### Bug Fixes

* **example/scalping:** evaluate cooldown/daily-limit against MarketData.Timestamp ([#105](https://github.com/bmf-san/gogocoin/issues/105)) ([4db8add](https://github.com/bmf-san/gogocoin/commit/4db8add99a776e9072801d713ea25a3e7b5d8b67))
* **pnl:** correct dashboard PnL aggregation and retention semantics ([#100](https://github.com/bmf-san/gogocoin/issues/100)) ([33cffb0](https://github.com/bmf-san/gogocoin/commit/33cffb0a61e77d1ec6c8a2c6528cb0ff83917467))
* remove Japanese content accidentally appended to English DESIGN_DOC.md ([#87](https://github.com/bmf-san/gogocoin/issues/87)) ([e7b8965](https://github.com/bmf-san/gogocoin/commit/e7b8965c55f96bad0d992ddc29e94e24387f4a08))


### Refactors

* **ci:** workflow の重複コマンドを Makefile ターゲットに置換 ([#94](https://github.com/bmf-san/gogocoin/issues/94)) ([3325c3c](https://github.com/bmf-san/gogocoin/commit/3325c3ce558e6f43a99abf480bc4f6abb44abe67))


### Documentation

* align bundled scalping strategy docs with actual minimal implementation ([#102](https://github.com/bmf-san/gogocoin/issues/102)) ([abb09e1](https://github.com/bmf-san/gogocoin/commit/abb09e1bbb9bafcac922849e1b40e7ca61b7bc56))


### Tests

* pkg/strategy と internal/utils のユニットテストを追加 ([#95](https://github.com/bmf-san/gogocoin/issues/95)) ([c7cde2e](https://github.com/bmf-san/gogocoin/commit/c7cde2e93d28a7ac544247e1186091d9a20836c2))


### Build System

* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.37 to 1.14.42 ([#89](https://github.com/bmf-san/gogocoin/issues/89)) ([859c7f3](https://github.com/bmf-san/gogocoin/commit/859c7f399c7904daa1c64dd4522bcb9dff5c1a57))
* **deps:** bump github.com/mattn/go-sqlite3 from 1.14.42 to 1.14.44 ([#104](https://github.com/bmf-san/gogocoin/issues/104)) ([187eeeb](https://github.com/bmf-san/gogocoin/commit/187eeeb3cd91215f160adf5bf7ce41f50c84c189))
* **deps:** bump github.com/oapi-codegen/runtime from 1.3.1 to 1.4.0 ([#90](https://github.com/bmf-san/gogocoin/issues/90)) ([56124fe](https://github.com/bmf-san/gogocoin/commit/56124feca6f23f69df312613115d9e4af03920a8))


### Continuous Integration

* add PR automation workflows (auto-assign, semantic title, labeler) ([#91](https://github.com/bmf-san/gogocoin/issues/91)) ([909b55f](https://github.com/bmf-san/gogocoin/commit/909b55fb8c06251596653877896a75847de339e9))
* **dependabot:** add example/ ecosystem and use Conventional Commits prefixes ([#96](https://github.com/bmf-san/gogocoin/issues/96)) ([9810bb0](https://github.com/bmf-san/gogocoin/commit/9810bb0f7ae42ffea84a45b71cae88ef7709c824))
* **deps:** bump actions/labeler from 5 to 6 ([#99](https://github.com/bmf-san/gogocoin/issues/99)) ([1c9f113](https://github.com/bmf-san/gogocoin/commit/1c9f1137073506f0db27ae31fa9a8d3d728b188a))
* **deps:** bump amannn/action-semantic-pull-request from 5 to 6 ([#98](https://github.com/bmf-san/gogocoin/issues/98)) ([d1fd61b](https://github.com/bmf-san/gogocoin/commit/d1fd61bfb5feb312b1a10ff925622587a24930d0))
* **deps:** bump googleapis/release-please-action from 4 to 5 ([#103](https://github.com/bmf-san/gogocoin/issues/103)) ([0989ba6](https://github.com/bmf-san/gogocoin/commit/0989ba62c007d729fc90a771e47eb24e95504e59))
* **deps:** bump kentaro-m/auto-assign-action from 2.0.0 to 2.0.2 ([#97](https://github.com/bmf-san/gogocoin/issues/97)) ([25521da](https://github.com/bmf-san/gogocoin/commit/25521da178cde17bae6a6108a94d197a56121eb5))
* harden CI pipeline and add security workflows (govulncheck, CodeQL, SECURITY.md) ([#93](https://github.com/bmf-san/gogocoin/issues/93)) ([4a29344](https://github.com/bmf-san/gogocoin/commit/4a293447e21cd0d231f0c5bd66e1d3f08fb0b700))
* introduce release-please for CHANGELOG.md and automated releases ([#92](https://github.com/bmf-san/gogocoin/issues/92)) ([9a9c014](https://github.com/bmf-san/gogocoin/commit/9a9c01491ba80ddc1f9207d767a12dcea64666d2))


### Miscellaneous

* **config:** bump example retention_days from 1 to 90 ([#101](https://github.com/bmf-san/gogocoin/issues/101)) ([b2b1a3c](https://github.com/bmf-san/gogocoin/commit/b2b1a3c1efd2c99f33b4e41b01a839547f57df17))
