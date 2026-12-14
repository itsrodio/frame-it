# Changelog

## [0.5.1](https://github.com/itsrodio/frame-it/compare/v0.5.0...v0.5.1) (2026-12-14)


### 🐛 Bug Fixes

* **deps:** resolve dependabot vulnerabilities in transitive deps ([#39](https://github.com/itsrodio/frame-it/issues/39)) ([c7abb88](https://github.com/itsrodio/frame-it/commit/c7abb88fed9ce846a91b7c21c55f5ba04e6b181e))


### ⚙️ CI

* **release:** migrate Chrome Web Store publish to API v2 ([#32](https://github.com/itsrodio/frame-it/issues/32)) ([473fa80](https://github.com/itsrodio/frame-it/commit/473fa80af44004743af00f8cb36ffacd89534a1c))

## [0.5.0](https://github.com/itsrodio/frame-it/compare/v0.4.0...v0.5.0) (2026-11-24)


### 🚀 Features

* add interactive onboarding tour and help popover ([#30](https://github.com/itsrodio/frame-it/issues/30)) ([87eaf14](https://github.com/itsrodio/frame-it/commit/87eaf14bbad7044c31cf65029ebd6aacfd18eb0b))


### 📚 Documentation

* add GitHub community standards, license, and issue/PR templates ([#22](https://github.com/itsrodio/frame-it/issues/22)) ([55f5011](https://github.com/itsrodio/frame-it/commit/55f501147b7dcb1300119eb6321b5c34c7a6dd45))
* **readme:** add Chrome Web Store link ([#25](https://github.com/itsrodio/frame-it/issues/25)) ([c70832b](https://github.com/itsrodio/frame-it/commit/c70832bc637ad9161c073e3e1ccb8bf5d290ff98))
* **store-assets:** add demo gif ([#31](https://github.com/itsrodio/frame-it/issues/31)) ([fcf8976](https://github.com/itsrodio/frame-it/commit/fcf8976760478bd3468eadb044e264762c3fae1a))


### ⚙️ CI

* **release:** auto publish to CWS ([#27](https://github.com/itsrodio/frame-it/issues/27)) ([742a494](https://github.com/itsrodio/frame-it/commit/742a49438adf4162b0d7ae36dfd4fb1e11f1b475))
* update CI configuration for release app token and triggers ([#26](https://github.com/itsrodio/frame-it/issues/26)) ([f3fc782](https://github.com/itsrodio/frame-it/commit/f3fc78227c28d4e293c61f0b3f093e0a868ded65))
* upgrade GitHub Actions to Node.js 24 compatible versions ([#24](https://github.com/itsrodio/frame-it/issues/24)) ([0156b82](https://github.com/itsrodio/frame-it/commit/0156b82496266be6bfe0ab781de0739167793195))

## [0.4.0](https://github.com/itsrodio/frame-it/compare/v0.3.0...v0.4.0) (2026-11-21)


### 🚀 Features

* **design-overlay:** preview of the mockup on the live website ([#17](https://github.com/itsrodio/frame-it/issues/17)) ([2eba710](https://github.com/itsrodio/frame-it/commit/2eba71014ee513756122b6c663c47c02fea066fc))
* **export-tool:** export SVG or PNG of entire page ([#20](https://github.com/itsrodio/frame-it/issues/20)) ([3c133a9](https://github.com/itsrodio/frame-it/commit/3c133a99443daef2e657582c49321d0742f5650f))
* **inspect:** add style inspector card, and code/Figma export ([#16](https://github.com/itsrodio/frame-it/issues/16)) ([7953988](https://github.com/itsrodio/frame-it/commit/7953988870b2afe215e6b0e9bf1e74c197bd4a7a))


### 🛠 Refactors

* modularize options, inspect overlay, and app hooks ([#15](https://github.com/itsrodio/frame-it/issues/15)) ([e355c7b](https://github.com/itsrodio/frame-it/commit/e355c7b39ea370f4d44be0050992916f82231ab9))
* **ui:** migrate components to shadcn and standardize codebase ([#18](https://github.com/itsrodio/frame-it/issues/18)) ([ee18056](https://github.com/itsrodio/frame-it/commit/ee18056953f4457eacee4b8479ddf5d03476a1bb))


### 🧪 Tests

* **coverage:** improve coverage of unit tests & quality ([#19](https://github.com/itsrodio/frame-it/issues/19)) ([caf6f25](https://github.com/itsrodio/frame-it/commit/caf6f257fdea39f07a5185479c111fa973989237))


### ⚙️ CI

* **release:** configure release-please with custom sections and GitHub App token ([#11](https://github.com/itsrodio/frame-it/issues/11)) ([642375d](https://github.com/itsrodio/frame-it/commit/642375d5fd7450071263ba1af32c13a954cde0bc))

## [0.3.0](https://github.com/itsrodio/frame-it/compare/v0.2.0...v0.3.0) (2026-11-20)


### Features

* add localization for 9 languages and extension options page ([#4](https://github.com/itsrodio/frame-it/issues/4)) ([c9c88ed](https://github.com/itsrodio/frame-it/commit/c9c88edc5c1de2ee400f02893cf3c0ed256dda99))

## 0.2.0 (2026-11-17)


### Features

* **guides:** implement layout guides tool MVP ([596d5b4](https://github.com/itsrodio/frame-it/commit/596d5b479650ea235677872ad00f269d0a6ee789))
* **inspect-tool:** add inspect tool, improve layout guides and UI/UX ([3e1d446](https://github.com/itsrodio/frame-it/commit/3e1d446f12cd8dfcea5b5ca020e1f3bf4d37fffd))
* **layout-guides-tool:** save guides settings and reset to default ([7f40fb6](https://github.com/itsrodio/frame-it/commit/7f40fb6f1b85d535ac520a7ee59ddc1d64b9f91e))
* project setup ([0b1ef6b](https://github.com/itsrodio/frame-it/commit/0b1ef6bd55c0b12adc08672428c7f9c3fc3b5c23))


### Bug Fixes

* **ui:** prevent shadow DOM from breaking UI scaling on host pages ([230d0fc](https://github.com/itsrodio/frame-it/commit/230d0fcbee7191c60a86e5d668a5e554e569ba5b))


### Miscellaneous Chores

* release 0.2.0 ([89b359c](https://github.com/itsrodio/frame-it/commit/89b359c1af60a6520693b91dfab86a9726db8dcb))
