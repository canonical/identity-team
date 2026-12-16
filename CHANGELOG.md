# Changelog

## [1.25.0](https://github.com/canonical/identity-team/compare/v1.24.0...v1.25.0) (2026-12-16)


### Features

* **rock:** write Trivy CVE failure summary to step summary ([988db6c](https://github.com/canonical/identity-team/commit/988db6c67e066d030309d0f58a17306d50b3c483))

## [1.24.0](https://github.com/canonical/identity-team/compare/v1.23.1...v1.24.0) (2026-12-07)


### Features

* **ci:** add opt-in setup-lxd input for Concierge integration runners ([8129f98](https://github.com/canonical/identity-team/commit/8129f98d90f452e6a940d2a7422fed5841c94e16))
* **ci:** add opt-in setup-lxd input for Concierge integration runners ([#198](https://github.com/canonical/identity-team/issues/198)) ([5ebf681](https://github.com/canonical/identity-team/commit/5ebf681e1ef473dc34b20cd4ac811256b44dfceb))

## [1.23.1](https://github.com/canonical/identity-team/compare/v1.23.0...v1.23.1) (2026-12-07)


### Bug Fixes

* **ci:** install charmcraft in integration test runner setup ([f805c9f](https://github.com/canonical/identity-team/commit/f805c9fe2db0b889be056baf596282578f2a54c9))
* **ci:** install charmcraft in integration test runner setup ([#194](https://github.com/canonical/identity-team/issues/194)) ([36175aa](https://github.com/canonical/identity-team/commit/36175aa18eab4689e2dde42c1432340963e70810))

## [1.23.0](https://github.com/canonical/identity-team/compare/v1.22.0...v1.23.0) (2026-12-07)


### Features

* **ci:** add filters input and consolidated Quality Gate check to charm-pull-request ([2a06887](https://github.com/canonical/identity-team/commit/2a06887202d2078c7a10ddd0cd0a08ad14f29b83))
* **ci:** add filters input and consolidated Quality Gate check to charm-pull-request ([#193](https://github.com/canonical/identity-team/issues/193)) ([26eb1b2](https://github.com/canonical/identity-team/commit/26eb1b23715c2dc6d2e177f64bb5ac9c3bcadc5e))


### Bug Fixes

* **ci:** add timeouts and non-interactive permissions to openspec drift workflow ([#187](https://github.com/canonical/identity-team/issues/187)) ([fd6dda4](https://github.com/canonical/identity-team/commit/fd6dda4ee31bea19a03ab7e71a5423775257b410))

## [1.22.0](https://github.com/canonical/identity-team/compare/v1.21.0...v1.22.0) (2026-12-03)


### Features

* support testing on canonical k8s ([758b2c1](https://github.com/canonical/identity-team/commit/758b2c16aadbeca958b1dd2999905710ff4682d0))
* support testing on canonical k8s ([#188](https://github.com/canonical/identity-team/issues/188)) ([400377c](https://github.com/canonical/identity-team/commit/400377cb074fabc0ce4adee08672bd492a821049))

## [1.21.0](https://github.com/canonical/identity-team/compare/v1.20.1...v1.21.0) (2026-12-03)


### Features

* **ci:** support multi-juju channel matrix in charm integration tests ([#178](https://github.com/canonical/identity-team/issues/178)) ([995d5d4](https://github.com/canonical/identity-team/commit/995d5d406d8a0717ef20174867716ab1d9264354))

## [1.20.1](https://github.com/canonical/identity-team/compare/v1.20.0...v1.20.1) (2026-11-29)


### Bug Fixes

* **ci:** avoid indented heredoc in openspec drift fallback ([81304df](https://github.com/canonical/identity-team/commit/81304dfe6f8c280fd1565abee35f89b8424f28bb))
* **ci:** fix openspec drift fallback heredoc and persist credentials ([#179](https://github.com/canonical/identity-team/issues/179)) ([54ce301](https://github.com/canonical/identity-team/commit/54ce3018c432d0e5376689a272f80e4e9ae2d075))
* **ci:** persist git credentials for opencode drift check ([0b4fa66](https://github.com/canonical/identity-team/commit/0b4fa6696d554da9149c5e677d066ba2f88e59df))

## [1.20.0](https://github.com/canonical/identity-team/compare/v1.19.2...v1.20.0) (2026-11-25)


### Features

* add candidate quarantine and target promotion to rock workflows ([8b6f0f3](https://github.com/canonical/identity-team/commit/8b6f0f34ecef0168e0d636f2e02e2510a4ec8dea))
* add openspec-related reusable workflows ([4dd81a7](https://github.com/canonical/identity-team/commit/4dd81a7f911cc455ac358f896906f081f9972333))

## [1.19.2](https://github.com/canonical/identity-team/compare/v1.19.1...v1.19.2) (2026-11-12)


### Bug Fixes

* **deps:** update module maunium.net/go/mautrix to v0.32.0 ([7e8d3a2](https://github.com/canonical/identity-team/commit/7e8d3a2ce9401ef2d283f5aa3a9d7fce4182aa7f))

## [1.19.1](https://github.com/canonical/identity-team/compare/v1.19.0...v1.19.1) (2026-11-11)


### Bug Fixes

* keep juju models for pytest-jubilant integration tests ([e144aca](https://github.com/canonical/identity-team/commit/e144aca5ca5bea33acc4df88b11692878564f108))

## [1.19.0](https://github.com/canonical/identity-team/compare/v1.18.0...v1.19.0) (2026-11-05)


### Features

* **openspec:** add shared openspec-harness toolkit and reusable validation workflow ([2dde174](https://github.com/canonical/identity-team/commit/2dde1748f842e6a490d91361aaee7d223caf3e40))
* **openspec:** add shared openspec-harness toolkit and reusable validation workflow ([#162](https://github.com/canonical/identity-team/issues/162)) ([ffa1acf](https://github.com/canonical/identity-team/commit/ffa1acfaf9885eaa9a115a3d307cbd2c4b44b18e))

## [1.18.0](https://github.com/canonical/identity-team/compare/v1.17.2...v1.18.0) (2026-10-23)


### Features

* add reusable rock upstream upgrade workflows and tooling ([b45a7b1](https://github.com/canonical/identity-team/commit/b45a7b1a268f0bf328dd34a197cb4a5872d282da))
* add reusable rock upstream upgrade workflows and tooling ([#160](https://github.com/canonical/identity-team/issues/160)) ([d70b98e](https://github.com/canonical/identity-team/commit/d70b98e4b4e242d0af6a20b8898eff3b4e0d9e0b))

## [1.17.2](https://github.com/canonical/identity-team/compare/v1.17.1...v1.17.2) (2026-10-19)


### Bug Fixes

* **rock:** skip pebble binaries during Trivy image scan ([45a669e](https://github.com/canonical/identity-team/commit/45a669ec0175bbe75ad527d284479f9d6faac4d1))
* **rock:** skip pebble binaries during Trivy image scan ([#158](https://github.com/canonical/identity-team/issues/158)) ([e5cc59a](https://github.com/canonical/identity-team/commit/e5cc59a8b8a773d42de897740c1c9ed5fd1d36e8))

## [1.17.1](https://github.com/canonical/identity-team/compare/v1.17.0...v1.17.1) (2026-10-15)


### Bug Fixes

* **rock:** preserve multi-arch manifest list during skopeo promotion ([da82ed0](https://github.com/canonical/identity-team/commit/da82ed08b9f720fbd252c5b93f1f8035b4327ce4))
* **rock:** preserve multi-arch manifest list during skopeo promotion ([#156](https://github.com/canonical/identity-team/issues/156)) ([0935cc3](https://github.com/canonical/identity-team/commit/0935cc33059dd3c3102b6caf92851a2238b4a606))

## [1.17.0](https://github.com/canonical/identity-team/compare/v1.16.2...v1.17.0) (2026-09-15)


### Features

* **rock:** support candidate publishing, scan gating, and promotion ([ba598b5](https://github.com/canonical/identity-team/commit/ba598b53b5e5f485eb7c600a83b5e38d26c6da41))
* **rock:** support candidate publishing, scan gating, and promotion workflows ([#150](https://github.com/canonical/identity-team/issues/150)) ([69e3509](https://github.com/canonical/identity-team/commit/69e350907b1c0284cbeb4d540255e36ac9db8fdf))

## [1.16.2](https://github.com/canonical/identity-team/compare/v1.16.1...v1.16.2) (2026-09-02)


### Bug Fixes

* unblock charm publish from secscan ([690bbd0](https://github.com/canonical/identity-team/commit/690bbd09578dd436aa732d685d2c98f61709ead6))

## [1.16.1](https://github.com/canonical/identity-team/compare/v1.16.0...v1.16.1) (2026-09-02)


### Bug Fixes

* add timeout to secscan sub workflow ([307b463](https://github.com/canonical/identity-team/commit/307b463d6952e1610e4d08b3a994bd7ea2a6722c))

## [1.16.0](https://github.com/canonical/identity-team/compare/v1.15.0...v1.16.0) (2026-08-24)


### Features

* support ignore-vulnerabilities in rock oci publish workflow ([4a6a193](https://github.com/canonical/identity-team/commit/4a6a193df237713ccf67bbcb10df461a263f9125))
* support ignore-vulnerabilities in rock oci publish workflow ([#142](https://github.com/canonical/identity-team/issues/142)) ([8ac6683](https://github.com/canonical/identity-team/commit/8ac6683699b94bf636004c4bda5232191896ec56))

## [1.15.0](https://github.com/canonical/identity-team/compare/v1.14.3...v1.15.0) (2026-07-31)


### Features

* add charm-release-pr workflow ([4452d17](https://github.com/canonical/identity-team/commit/4452d1707af2dff9046222f9e7eaf4ea83758830))
* support multiple bases ([769e852](https://github.com/canonical/identity-team/commit/769e85299a743827684d350c7454e7c590bcf72d))
* support multiple bases ([#139](https://github.com/canonical/identity-team/issues/139)) ([c6ac91a](https://github.com/canonical/identity-team/commit/c6ac91a721ece83888346545b939d0798c950921))

## [1.14.3](https://github.com/canonical/identity-team/compare/v1.14.2...v1.14.3) (2026-07-17)


### Bug Fixes

* migrate rockcraft-pack action ([6542c2d](https://github.com/canonical/identity-team/commit/6542c2dfe20b53ab00470f2df96e53264542833c))
* pin canonical/craft-actions to v0.1.1 ([bcc360c](https://github.com/canonical/identity-team/commit/bcc360c16d8e55a8fc244755c656ea783fee1e4b))
* pin canonical/craft-actions to v0.1.1 ([#137](https://github.com/canonical/identity-team/issues/137)) ([f859f1d](https://github.com/canonical/identity-team/commit/f859f1d541b16da425c27d6f8b2e5aee7040e7f6))

## [1.14.2](https://github.com/canonical/identity-team/compare/v1.14.1...v1.14.2) (2026-07-08)


### Bug Fixes

* upload multi-architecture oci resource ([089ede3](https://github.com/canonical/identity-team/commit/089ede35177ddb25b8d0c13cdb030e13dfdf9ed9))
* upload multi-architecture oci resource ([#130](https://github.com/canonical/identity-team/issues/130)) ([2e42857](https://github.com/canonical/identity-team/commit/2e42857e32972e98e577dbeadbcc05234e5b311e))

## [1.14.1](https://github.com/canonical/identity-team/compare/v1.14.0...v1.14.1) (2026-07-07)


### Bug Fixes

* publish workflow ([4ac4e1c](https://github.com/canonical/identity-team/commit/4ac4e1c73fb1d0f9caa41010af08908ba991ad8a))
* publish workflow ([#128](https://github.com/canonical/identity-team/issues/128)) ([cad64e6](https://github.com/canonical/identity-team/commit/cad64e67d5961d13fc00e89e6b7b64c9d0834570))

## [1.14.0](https://github.com/canonical/identity-team/compare/v1.13.0...v1.14.0) (2026-07-02)


### Features

* install dependencies if missing ([#125](https://github.com/canonical/identity-team/issues/125)) ([ce52da3](https://github.com/canonical/identity-team/commit/ce52da38ecf49eae11829a3d0c165a63b67bd08e))
* install pipx and yq if missing ([bcdec69](https://github.com/canonical/identity-team/commit/bcdec698e9c15c68bb6c88c2d9070c05cbe0f94f))

## [1.13.0](https://github.com/canonical/identity-team/compare/v1.12.2...v1.13.0) (2026-07-01)


### Features

* add `multi-arch` parameter ([#123](https://github.com/canonical/identity-team/issues/123)) ([b67c3ec](https://github.com/canonical/identity-team/commit/b67c3ec69a92437364770032b53279e305081aa8))
* add multi-arch parameter ([542327d](https://github.com/canonical/identity-team/commit/542327df3162c26d4ab2ffd603c831b8d35e36c4))

## [1.12.2](https://github.com/canonical/identity-team/compare/v1.12.1...v1.12.2) (2026-06-30)


### Bug Fixes

* add package permissions ([24e7eab](https://github.com/canonical/identity-team/commit/24e7eab22fb5cb5ce28425f659163521322cf287))
* add package permissions ([#121](https://github.com/canonical/identity-team/issues/121)) ([e719bb4](https://github.com/canonical/identity-team/commit/e719bb487fcf359ca9e1dd8c0f64ebd330089541))

## [1.12.1](https://github.com/canonical/identity-team/compare/v1.12.0...v1.12.1) (2026-06-29)


### Bug Fixes

* publish action ([db03484](https://github.com/canonical/identity-team/commit/db03484820645ad51eeebf1b23e1fbcfb1f143f5))
* publish action ([#119](https://github.com/canonical/identity-team/issues/119)) ([871c42c](https://github.com/canonical/identity-team/commit/871c42c44fab4433f824807600a7f8997b38c781))

## [1.12.0](https://github.com/canonical/identity-team/compare/v1.11.4...v1.12.0) (2026-06-26)


### Features

* add multiple architectures support for charms ([b9be937](https://github.com/canonical/identity-team/commit/b9be937ced989e56d6e789cbc1108e90b978e529))
* add multiple architectures support for rocks ([7b7b71a](https://github.com/canonical/identity-team/commit/7b7b71abd51099d9887aa94027f5037baca4030b))
* support multiple architectures ([#117](https://github.com/canonical/identity-team/issues/117)) ([b13995d](https://github.com/canonical/identity-team/commit/b13995d608e7183c82bf23a6ea3d9a1ed82544ce))

## [1.11.4](https://github.com/canonical/identity-team/compare/v1.11.3...v1.11.4) (2026-06-12)


### Bug Fixes

* add the support to pytest-jubilant 2.0 plugin ([d90257c](https://github.com/canonical/identity-team/commit/d90257ca29eadd63112ce2d1c39bec20c9c48707))
* add the support to pytest-jubilant 2.0 plugin ([#110](https://github.com/canonical/identity-team/issues/110)) ([b584f42](https://github.com/canonical/identity-team/commit/b584f424ad865d75095e0c911eb2a1a3bb341907))

## [1.11.3](https://github.com/canonical/identity-team/compare/v1.11.2...v1.11.3) (2026-06-04)


### Bug Fixes

* make permissions explicit for calling workflows to use ([17d39ec](https://github.com/canonical/identity-team/commit/17d39ec47a183f327bb0a178be2dc53ee82c7e54))

## [1.11.2](https://github.com/canonical/identity-team/compare/v1.11.1...v1.11.2) (2026-05-05)


### Bug Fixes

* secscan workflow ([1f85bf1](https://github.com/canonical/identity-team/commit/1f85bf1f5b48187aa79b3e95c3c68521ec820af3))
* secscan workflow ([#103](https://github.com/canonical/identity-team/issues/103)) ([f385d01](https://github.com/canonical/identity-team/commit/f385d01921f4858a662821b68d3910ff78513a54))

## [1.11.1](https://github.com/canonical/identity-team/compare/v1.11.0...v1.11.1) (2026-04-15)


### Bug Fixes

* support ignored restrictions in rockcraft build ([3d6fcfb](https://github.com/canonical/identity-team/commit/3d6fcfb3dd33a1b480dd20d8eaf0c2e361b72f03))

## [1.11.0](https://github.com/canonical/identity-team/compare/v1.10.0...v1.11.0) (2026-04-08)


### Features

* add portal repos to the list ([80e79c3](https://github.com/canonical/identity-team/commit/80e79c3d305d6eb42368aeec4bf513bb38ef95af))
* add portal repos to the list ([#96](https://github.com/canonical/identity-team/issues/96)) ([7076b7f](https://github.com/canonical/identity-team/commit/7076b7f8c550670012fdf645de52e0715f148302))
* define `GH_PAT` and `GH_USERNAME` to pull internal images ([#99](https://github.com/canonical/identity-team/issues/99)) ([e90eb6b](https://github.com/canonical/identity-team/commit/e90eb6b060184e99d8e211bcf9ba51cff7f8a251))
* define GH_PAT and GH_USERNAME to pull internal images ([e05e85f](https://github.com/canonical/identity-team/commit/e05e85fd7ae02c843ccc4c0a97a900666fb403b7))

## [1.10.0](https://github.com/canonical/identity-team/compare/v1.9.3...v1.10.0) (2026-01-23)


### Features

* allow a plan-only workflow to be run, for debugging and testing ([9c603ed](https://github.com/canonical/identity-team/commit/9c603ed160a97438698a73c7e37996163e2b2171))
* allow a plan-only workflow to be run, for debugging and testing ([#89](https://github.com/canonical/identity-team/issues/89)) ([68f9dbe](https://github.com/canonical/identity-team/commit/68f9dbed00d3ac851e0d4dbdf96672bd20fadf77))

## [1.9.3](https://github.com/canonical/identity-team/compare/v1.9.2...v1.9.3) (2026-01-05)


### Bug Fixes

* enable tmate debugging session for charm integration tests ([23283b7](https://github.com/canonical/identity-team/commit/23283b70a7afbe5812bc3ca927816b3e5fdf84a3))
* enable tmate debugging session for charm integration tests ([#84](https://github.com/canonical/identity-team/issues/84)) ([8ace0ff](https://github.com/canonical/identity-team/commit/8ace0ffb9f634202b203c946a2b4ef3c87830d95))

## [1.9.2](https://github.com/canonical/identity-team/compare/v1.9.1...v1.9.2) (2025-12-02)


### Bug Fixes

* fix the Rock gh publish workflow ([a15e25e](https://github.com/canonical/identity-team/commit/a15e25e5b88bb4fbbe27570123dabbb4d0f10212))
* fix the Rock gh publish workflow ([#82](https://github.com/canonical/identity-team/issues/82)) ([4dd18c0](https://github.com/canonical/identity-team/commit/4dd18c0073aacdf80ec71b1cc9a0838868e11533))

## [1.9.1](https://github.com/canonical/identity-team/compare/v1.9.0...v1.9.1) (2025-11-13)


### Bug Fixes

* add ps6 debugging document ([bbe4c25](https://github.com/canonical/identity-team/commit/bbe4c2539ef4806e47ee89a784685f7f9ea33a33))
* fix the rock oci publish reusable workflow ([094089a](https://github.com/canonical/identity-team/commit/094089a77de265e2ed0e392681dcbf73a6ef11f8))
* fix the rock oci publish reusable workflow ([5b96d7b](https://github.com/canonical/identity-team/commit/5b96d7be4e590e14c27bf55ba26e76acd0d40b51))

## [1.9.0](https://github.com/canonical/identity-team/compare/v1.8.7...v1.9.0) (2025-10-20)


### Features

* add daily message post script ([13d5cdf](https://github.com/canonical/identity-team/commit/13d5cdf71e62ab59e0a9a6de5cad111087c42c2e))
* add decicion about async dailies ([8ae9f0c](https://github.com/canonical/identity-team/commit/8ae9f0cb986d5cbcfca348669daa54662f2a6881))


### Bug Fixes

* add group management decision ([fc47fd2](https://github.com/canonical/identity-team/commit/fc47fd2eb97d2ae6b239c2b6b60849f715a497f4))
* add log4brains ([0bae68f](https://github.com/canonical/identity-team/commit/0bae68f40731daf954af78e4e7061d357e39bdb0))
* fix the rock gh publish reusable workflow ([cf78453](https://github.com/canonical/identity-team/commit/cf78453de48b3f5c44f467013873c19da4483a19))
* fix the rock gh publish reusable workflow ([684332a](https://github.com/canonical/identity-team/commit/684332a4352b4271c6a574d6e3ac125783e3bdf1))

## [1.8.7](https://github.com/canonical/identity-team/compare/v1.8.6...v1.8.7) (2025-06-12)


### Bug Fixes

* make application resource path configurable ([c6c5005](https://github.com/canonical/identity-team/commit/c6c5005af647103ec02dd16a19c009d1520f11cf))

## [1.8.6](https://github.com/canonical/identity-team/compare/v1.8.5...v1.8.6) (2025-06-06)


### Bug Fixes

* fix the charm promotion action ([80d0d36](https://github.com/canonical/identity-team/commit/80d0d36f2bca5b8011005be4bcb403e64b2f2c9f))
* fix the charm promotion action ([9acd96b](https://github.com/canonical/identity-team/commit/9acd96b47bcf585b30f4df8ee8be3991e7d69e4a))

## [1.8.5](https://github.com/canonical/identity-team/compare/v1.8.4...v1.8.5) (2025-04-24)


### Bug Fixes

* create outputs in secscan step before cmd failure ([7f37f85](https://github.com/canonical/identity-team/commit/7f37f85ef7a2035998056e856810ca59209b811a))

## [1.8.4](https://github.com/canonical/identity-team/compare/v1.8.3...v1.8.4) (2025-04-23)


### Bug Fixes

* make the charm lib update workflow use the conventional commit message ([43d7005](https://github.com/canonical/identity-team/commit/43d70059c5c20ec60790ddfe69d4fda31f7d93e9))
* make the charm lib update workflow use the conventional commit message ([6d5e428](https://github.com/canonical/identity-team/commit/6d5e428206ecc729ff74baafe7a33295be104533))

## [1.8.3](https://github.com/canonical/identity-team/compare/v1.8.2...v1.8.3) (2025-04-22)


### Bug Fixes

* enhance secscan job fialure with proper output in issue body ([fa22f11](https://github.com/canonical/identity-team/commit/fa22f1108387b92236300d65f3a62d91031b82ff))

## [1.8.2](https://github.com/canonical/identity-team/compare/v1.8.1...v1.8.2) (2025-04-15)


### Bug Fixes

* adjust cve and secscan wf ([2ae7d52](https://github.com/canonical/identity-team/commit/2ae7d5240696b05751803b21a35af29b7b641eac))
* set issue id in case of gh event in cve wf ([37faded](https://github.com/canonical/identity-team/commit/37faded53244b89d0304271f2e310e8e8f31457e))
* use github.run_id for the secscan issue creator ([8d0faa0](https://github.com/canonical/identity-team/commit/8d0faa0983d6480e972b9891f26f33dd19fe83d9))

## [1.8.1](https://github.com/canonical/identity-team/compare/v1.8.0...v1.8.1) (2025-04-15)


### Bug Fixes

* move container structure tests to rock-build wf ([561fd6d](https://github.com/canonical/identity-team/commit/561fd6dff45195ba67706bf49a748ada305eacd8))

## [1.8.0](https://github.com/canonical/identity-team/compare/v1.7.7...v1.8.0) (2025-04-08)


### Features

* adjust rock publishing ([2461510](https://github.com/canonical/identity-team/commit/2461510896333ee6fa3a7141ee0c46fad8400a8b))
* introduce oci updater wf ([4267eb2](https://github.com/canonical/identity-team/commit/4267eb223e3763720f96c2027dd68b82e4319c0d))

## [1.7.7](https://github.com/canonical/identity-team/compare/v1.7.6...v1.7.7) (2025-04-04)


### Bug Fixes

* allow tox targets to be specified in ci ([a16520c](https://github.com/canonical/identity-team/commit/a16520cbfc4c95a172e9699564d274e781c9e267))
* specify tox targets for int and unit tests ([54fefed](https://github.com/canonical/identity-team/commit/54fefed6a7fd67e8dd0feb4d461d9c0411a692bf))

## [1.7.6](https://github.com/canonical/identity-team/compare/v1.7.5...v1.7.6) (2025-03-31)


### Bug Fixes

* drop charm-name input and infer it from charmcraft.yaml ([aaf2239](https://github.com/canonical/identity-team/commit/aaf2239d49017be82ce8ffb29f9071e76af9e9e5))
* move to self hosted runners ([f3d2ac3](https://github.com/canonical/identity-team/commit/f3d2ac3be2e9c1c81a306b1d1a3fdbdbf456c7ca))
* specify addons for microk8s ([d77470d](https://github.com/canonical/identity-team/commit/d77470d4e0eb25aadd682f5148f1e2ab87998bc7))
* specify node size as input ([d9be03c](https://github.com/canonical/identity-team/commit/d9be03c371e141c3b560f22c6f625cd390129e11))
* update k8s and juju versions ([7dd9e22](https://github.com/canonical/identity-team/commit/7dd9e22a4b2b161af5d8feb8e5aa9e9c5239f037))
* use self hosted runners to overcome disk issues when running integration tests ([a066c5a](https://github.com/canonical/identity-team/commit/a066c5a8a785c3d30c75c2d89c53353f4cabd6ce))

## [1.7.5](https://github.com/canonical/identity-team/compare/v1.7.4...v1.7.5) (2025-03-27)


### Bug Fixes

* add GH_TOKEN to address https://github.com/canonical/charmcraftcache/issues/1 ([511be98](https://github.com/canonical/identity-team/commit/511be98aaf4f4e350bece03e775d674712812b2d))
* use GH_TOKEN for ccc build ([0707d86](https://github.com/canonical/identity-team/commit/0707d867fa1ec0667a1b7ce58d6277458a72a4ad))

## [1.7.4](https://github.com/canonical/identity-team/compare/v1.7.3...v1.7.4) (2025-03-27)


### Bug Fixes

* remove CHARMCRAFT_CREDENTIALS from charm-pull-request ([3a6a4d4](https://github.com/canonical/identity-team/commit/3a6a4d471ecc00a5b3fe39b48df97bfbf01628cb))
* remove CHARMCRAFT_CREDENTIALS from charm-pull-request ([30c1589](https://github.com/canonical/identity-team/commit/30c15894893e713b9fd8a83ddc710be6ffc35422))

## [1.7.3](https://github.com/canonical/identity-team/compare/v1.7.2...v1.7.3) (2025-03-26)


### Bug Fixes

* adjust secrets for charm build ([133857e](https://github.com/canonical/identity-team/commit/133857e965dd1f3a6a2ddb9fb0b287de46616c4d))
* drop secret for charm-build ([64a9632](https://github.com/canonical/identity-team/commit/64a9632b5a62e55686bdb8693782536975068890))

## [1.7.2](https://github.com/canonical/identity-team/compare/v1.7.1...v1.7.2) (2025-03-26)


### Bug Fixes

* adjust build artifact name output ([f38acc4](https://github.com/canonical/identity-team/commit/f38acc4617e5eb77c0587c85e63abf7d1ffe2654))
* ensure artifact name is consistent ([542fdd8](https://github.com/canonical/identity-team/commit/542fdd84ef09db9bef611efba4871453f81069be))

## [1.7.1](https://github.com/canonical/identity-team/compare/v1.7.0...v1.7.1) (2025-03-25)


### Bug Fixes

* drop CHARMCRAFT_CREDENTIALS from build wf secrets ([ae5cbef](https://github.com/canonical/identity-team/commit/ae5cbef6cfe8b37109cb4ffeaa741fc1d5fb21ae)), closes [#24](https://github.com/canonical/identity-team/issues/24)

## [1.7.0](https://github.com/canonical/identity-team/compare/v1.6.0...v1.7.0) (2025-03-25)


### Features

* add cve label checker workflow ([ddcbf12](https://github.com/canonical/identity-team/commit/ddcbf12bcc3c679473842f14e23143b8aa3185f8))

## [1.6.0](https://github.com/canonical/identity-team/compare/v1.5.0...v1.6.0) (2025-03-21)


### Features

* **ci:** get charm and container logs on tests failure ([4429a38](https://github.com/canonical/identity-team/commit/4429a3807a4d6a7175ed2789110a7b20fd0012b3))
* **ci:** use charmcraftcache in integration tests ([341d5b8](https://github.com/canonical/identity-team/commit/341d5b838ae14a8828b06e3a293f47f706599bf7))


### Bug Fixes

* **ci:** require secrets on workflow call ([f52cfa1](https://github.com/canonical/identity-team/commit/f52cfa1341f939003fe09173d7de3644f2937852))

## [1.5.0](https://github.com/canonical/identity-team/compare/v1.4.2...v1.5.0) (2025-03-14)


### Features

* add charm build reusable workflow ([dfe91f1](https://github.com/canonical/identity-team/commit/dfe91f156c87b8ff6dc5e9ada5dae9cbde54faf5))
* add secscan reusable workflow ([a0c45ad](https://github.com/canonical/identity-team/commit/a0c45adf4760d880cc5472523a7262afe67ba72b))
* hook up secscan on charm publish ([c0b2f0a](https://github.com/canonical/identity-team/commit/c0b2f0a31b57b7546ac93f2da092acbffed2ce7d))
* use build workflow instead of upload-charm build ([bd17a3c](https://github.com/canonical/identity-team/commit/bd17a3c05f66c99886f9be64c0fe6fd382a23c62))


### Bug Fixes

* do no add tag and release on charm upload ([ebd4b1d](https://github.com/canonical/identity-team/commit/ebd4b1d3ee44eae6e6dff0b82b2fc938e7fdf113))
* use gh token for secscan issue creation ([0f8ae85](https://github.com/canonical/identity-team/commit/0f8ae853fe12034450d37681e348e6ab54fdab0b))
* use gh token for secscan issue creation ([c81ed96](https://github.com/canonical/identity-team/commit/c81ed961dd271bd7c79be2970dc0425efb7cfde3))

## [1.4.2](https://github.com/canonical/identity-team/compare/v1.4.1...v1.4.2) (2025-03-05)


### Bug Fixes

* add inputs for charm-deployment ([b56d179](https://github.com/canonical/identity-team/commit/b56d179019ac4d51529092bce579463c271eb608))

## [1.4.1](https://github.com/canonical/identity-team/compare/v1.4.0...v1.4.1) (2025-03-04)


### Bug Fixes

* use jq to parse git tag ([2490314](https://github.com/canonical/identity-team/commit/2490314a9662a42a7227fee48e3b81da773abfa0))

## [1.4.0](https://github.com/canonical/identity-team/compare/v1.3.0...v1.4.0) (2025-03-04)


### Features

* add charm deploy workflow ([5e71c36](https://github.com/canonical/identity-team/commit/5e71c366dce99d9ee76b9d0ce726033d9a01b027))
* set up the team umbrella repository ([008e719](https://github.com/canonical/identity-team/commit/008e719725edf30127554142c251712f7dda111a))
* use release please for charm releases ([5d4302f](https://github.com/canonical/identity-team/commit/5d4302f4c63586a04cc7bd4d507afda949d89afc))


### Bug Fixes

* adjust release-please manifest ([098c8ab](https://github.com/canonical/identity-team/commit/098c8ab3d3d57ce05e5b666ab98086cbcb99f676))
* secret name  within  can not be used since it would collide with system reserved name ([a699b8d](https://github.com/canonical/identity-team/commit/a699b8d2123f454233736286c2417b3f9613540e))

## [1.3.0](https://github.com/canonical/identity-team/compare/v1.2.0...v1.3.0) (2025-03-04)


### Features

* add charm deploy workflow ([5e71c36](https://github.com/canonical/identity-team/commit/5e71c366dce99d9ee76b9d0ce726033d9a01b027))
* set up the team umbrella repository ([008e719](https://github.com/canonical/identity-team/commit/008e719725edf30127554142c251712f7dda111a))
* use release please for charm releases ([5d4302f](https://github.com/canonical/identity-team/commit/5d4302f4c63586a04cc7bd4d507afda949d89afc))


### Bug Fixes

* adjust release-please manifest ([098c8ab](https://github.com/canonical/identity-team/commit/098c8ab3d3d57ce05e5b666ab98086cbcb99f676))

## [1.2.0](https://github.com/canonical/identity-team/compare/identity-hall-v1.1.0...identity-hall-v1.2.0) (2025-03-04)


### Features

* set up the team umbrella repository ([008e719](https://github.com/canonical/identity-team/commit/008e719725edf30127554142c251712f7dda111a))

## [1.1.0](https://github.com/canonical/identity-team/compare/identity-hall-v1.0.0...identity-hall-v1.1.0) (2024-08-14)


### Features

* set up the team umbrella repository ([008e719](https://github.com/canonical/identity-team/commit/008e719725edf30127554142c251712f7dda111a))
