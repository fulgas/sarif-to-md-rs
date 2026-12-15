## [1.6.3](https://github.com/fulgas/sarif-to-md-rs/compare/v1.6.2...v1.6.3) (2026-12-15)

### Bug Fixes

* **deps:** bump serde_json to 1.0.157 for RUSTSEC-2026-0649/0650/0659 ([#140](https://github.com/fulgas/sarif-to-md-rs/issues/140)) ([a093aeb](https://github.com/fulgas/sarif-to-md-rs/commit/a093aeb21d29cf71ee284c43a9cc1ce14b578aa8))

### Miscellaneous

* **deps:** update github actions ([#136](https://github.com/fulgas/sarif-to-md-rs/issues/136)) ([f586821](https://github.com/fulgas/sarif-to-md-rs/commit/f5868216f46a8075d1fa5f1969faa1dcc3d0bfd2))
* **deps:** update github actions ([#138](https://github.com/fulgas/sarif-to-md-rs/issues/138)) ([67947c1](https://github.com/fulgas/sarif-to-md-rs/commit/67947c1507d7fed40c5e13520b0ff6954b01f956))
* **deps:** update rust crate clap to v4.6.10 ([d940bd3](https://github.com/fulgas/sarif-to-md-rs/commit/d940bd31872ecd764862b3fc0f23bdf56fe71f91))
* **deps:** update rust crate rstest to v0.29.1 ([#139](https://github.com/fulgas/sarif-to-md-rs/issues/139)) ([924d822](https://github.com/fulgas/sarif-to-md-rs/commit/924d82233525b0c1cd4e62436729d8bbd1764532))

## [1.6.2](https://github.com/fulgas/sarif-to-md-rs/compare/v1.6.1...v1.6.2) (2026-11-25)

### Code Refactoring

* split the report template into summary and result partials ([#135](https://github.com/fulgas/sarif-to-md-rs/issues/135)) ([16aba91](https://github.com/fulgas/sarif-to-md-rs/commit/16aba915965688ae3d4b0c3ea62d19e03b388c9e))

### Miscellaneous

* remove unused result template ([#134](https://github.com/fulgas/sarif-to-md-rs/issues/134)) ([373434a](https://github.com/fulgas/sarif-to-md-rs/commit/373434a902e78b774308d2d0c4bdee7e3b7a177f))

## [1.6.1](https://github.com/fulgas/sarif-to-md-rs/compare/v1.6.0...v1.6.1) (2026-11-25)

### Bug Fixes

* keep templates at LF line endings on every OS ([#133](https://github.com/fulgas/sarif-to-md-rs/issues/133)) ([b9cdfab](https://github.com/fulgas/sarif-to-md-rs/commit/b9cdfab2bfd5da00ed293a49c65acd5ec9beca30))

## [1.6.0](https://github.com/fulgas/sarif-to-md-rs/compare/v1.5.2...v1.6.0) (2026-11-25)

### Features

* honor SOURCE_DATE_EPOCH for reproducible output ([#131](https://github.com/fulgas/sarif-to-md-rs/issues/131)) ([e948e17](https://github.com/fulgas/sarif-to-md-rs/commit/e948e1759f09b6c6f946305ab1af9e0f0bc6636f))

### Bug Fixes

* show message and description verbatim in a text code block ([#132](https://github.com/fulgas/sarif-to-md-rs/issues/132)) ([912b52f](https://github.com/fulgas/sarif-to-md-rs/commit/912b52fbb1f2cb9d6e79c432d7e5ac457460fc95))

## [1.5.2](https://github.com/fulgas/sarif-to-md-rs/compare/v1.5.1...v1.5.2) (2026-11-24)

### Bug Fixes

* close only the details blocks the GitHub-flavored report opens ([#130](https://github.com/fulgas/sarif-to-md-rs/issues/130)) ([1fef6c1](https://github.com/fulgas/sarif-to-md-rs/commit/1fef6c1550fe346f73b8e340533788d4c55a15ee))
* keep line breaks in multi-line messages and descriptions ([2b0aec8](https://github.com/fulgas/sarif-to-md-rs/commit/2b0aec8bef7f9d841a406746764837a6f86d1d88))
* take a result's level from its rule's default configuration ([#127](https://github.com/fulgas/sarif-to-md-rs/issues/127)) ([61141df](https://github.com/fulgas/sarif-to-md-rs/commit/61141df9bc262b09c2e153634b9e3f5ae908b0b9))
* treat null SARIF values as absent instead of failing ([#128](https://github.com/fulgas/sarif-to-md-rs/issues/128)) ([5658c2d](https://github.com/fulgas/sarif-to-md-rs/commit/5658c2dd36bd99ddfedfc6165b15fafcaf00860b))

### Miscellaneous

* drop redundant homepage from sarif-to-md-core ([#126](https://github.com/fulgas/sarif-to-md-rs/issues/126)) ([2005228](https://github.com/fulgas/sarif-to-md-rs/commit/200522840a013407228851c1075fedbf684d43d6))

## [1.5.1](https://github.com/fulgas/sarif-to-md-rs/compare/v1.5.0...v1.5.1) (2026-11-24)

### Bug Fixes

* exclude suppressed results from the report ([#124](https://github.com/fulgas/sarif-to-md-rs/issues/124)) ([f1f19f8](https://github.com/fulgas/sarif-to-md-rs/commit/f1f19f86388e6b8210c5798d972c5e8cd6866087))

## [1.5.0](https://github.com/fulgas/sarif-to-md-rs/compare/v1.4.1...v1.5.0) (2026-11-24)

### Features

* **deps:** update cycjimmy/semantic-release-action action to v8 ([41874a3](https://github.com/fulgas/sarif-to-md-rs/commit/41874a39fe143c8b72c6e6667b4e4ef2d1058ed6))

### Bug Fixes

* avoid doubled v prefix in tool version ([#121](https://github.com/fulgas/sarif-to-md-rs/issues/121)) ([efa9436](https://github.com/fulgas/sarif-to-md-rs/commit/efa94363668b531352a658faa8f326b352bb6406))
* **deps:** resolve unmaintained crate advisories ([#123](https://github.com/fulgas/sarif-to-md-rs/issues/123)) ([d1e3590](https://github.com/fulgas/sarif-to-md-rs/commit/d1e3590bc7b47717c6e8e40d7e4cfb42e6d381c4))

### Miscellaneous

* **deps:** lock file maintenance ([#120](https://github.com/fulgas/sarif-to-md-rs/issues/120)) ([1da3c31](https://github.com/fulgas/sarif-to-md-rs/commit/1da3c31d7b3a55e6c785cd220ba2ada60b75b70c))
* **deps:** update github actions ([5abda06](https://github.com/fulgas/sarif-to-md-rs/commit/5abda06c4152b48f5039e98768c72d74fa131dbb))
* **deps:** update github actions ([88e567c](https://github.com/fulgas/sarif-to-md-rs/commit/88e567ccf952e33aa6bc45a88f61dc53d8c503fd))
* **deps:** update rust crate anyhow to v1.0.105 ([c328a7e](https://github.com/fulgas/sarif-to-md-rs/commit/c328a7e1e26b0936959a0221c24333b979001aa5))
* **deps:** update rust crate clap to v4.6.7 ([da415d8](https://github.com/fulgas/sarif-to-md-rs/commit/da415d8cf748ccec9633e7492cb7887d2e83c121))
* **deps:** update rust crate clap to v4.6.9 ([0dd848d](https://github.com/fulgas/sarif-to-md-rs/commit/0dd848d5df3721a548bf9d18b33c67389c8989a0))
* **deps:** update rust crate insta to v1.49.0 ([faebe00](https://github.com/fulgas/sarif-to-md-rs/commit/faebe00e5b70c18d1686061aa2c5bb650b28f70d))
* **deps:** update rust crate public-api to v0.52.2 ([e78ad43](https://github.com/fulgas/sarif-to-md-rs/commit/e78ad43b430aa8b93c6a14d9045fffd648d6a177))
* **deps:** update rust crate regex to v1.13.2 ([b4105c5](https://github.com/fulgas/sarif-to-md-rs/commit/b4105c537629be0b56bd5a09c68843f7cf0300bd))
* **deps:** update rust crate rstest to v0.29.0 ([06686cb](https://github.com/fulgas/sarif-to-md-rs/commit/06686cb1bb692400691dd7210e63c4bf0e4d534b))
* **deps:** update rust crate thiserror to v2.0.21 ([41bb8bd](https://github.com/fulgas/sarif-to-md-rs/commit/41bb8bd6619bd4a6ad86d492c84111dc96db9cef))
* group renovate updates and use major-only version in README ([1f15817](https://github.com/fulgas/sarif-to-md-rs/commit/1f1581736165d04328d7d5dbce192cbf22c371e3))
* Renovate opens its pull requests on the 1st and 15th of each month ([fc5bf66](https://github.com/fulgas/sarif-to-md-rs/commit/fc5bf6654b064c52a7c86fdce47fc6b158d0e086))

## [1.4.1](https://github.com/fulgas/sarif-to-md-rs/compare/v1.4.0...v1.4.1) (2026-09-10)

### Bug Fixes

* **deps:** update dependencies ([aea2622](https://github.com/fulgas/sarif-to-md-rs/commit/aea26221677b7b0ee5b3ea11aa1c3810c8f3376b))

### Miscellaneous

* **deps:** lock file maintenance ([b3566fb](https://github.com/fulgas/sarif-to-md-rs/commit/b3566fb9fa1069ecdecfbf38b12ef1a6578d27c2))
* **deps:** update github actions ([a851bf6](https://github.com/fulgas/sarif-to-md-rs/commit/a851bf673829c61c97e51c487863612ef405f57b))
* **deps:** update github actions ([3585c52](https://github.com/fulgas/sarif-to-md-rs/commit/3585c5237dd7648c28dd747b6dffad79c97bcb9e))
* **deps:** update github actions ([ae9f835](https://github.com/fulgas/sarif-to-md-rs/commit/ae9f835cee204774c003b711a74f2ae56532d4be))
* **deps:** update github actions ([044e7e6](https://github.com/fulgas/sarif-to-md-rs/commit/044e7e6234a699ff0b6e848eaf502afff05bdaf5))
* **deps:** update rust crate anyhow to v1.0.103 ([910ae52](https://github.com/fulgas/sarif-to-md-rs/commit/910ae5293ba183e9c461c450de4bfee32aba58e5))
* **deps:** update rust crate anyhow to v1.0.104 ([5edacbc](https://github.com/fulgas/sarif-to-md-rs/commit/5edacbc039ba5502b6ef20c22f5382daf05e8d66))
* **deps:** update rust crate clap to v4.6.6 ([6cf5296](https://github.com/fulgas/sarif-to-md-rs/commit/6cf5296eb9b98e74769ca2dc353f22089fd4eaa0))
* **deps:** update rust crate insta to v1.48.0 ([d46628f](https://github.com/fulgas/sarif-to-md-rs/commit/d46628f8af56e06ae13abb130232de72364684c6))
* **deps:** update rust crate regex to v1.12.4 ([618403a](https://github.com/fulgas/sarif-to-md-rs/commit/618403a7b9a8e5c2cae1d691ea9305b49ca5ad91))
* **deps:** update rust crate rustdoc-json to v0.9.10 ([a6fd16d](https://github.com/fulgas/sarif-to-md-rs/commit/a6fd16dcacc5042e51ceecc2000360cbd83e4ccb))
* **deps:** update rust crate thiserror to v2.0.20 ([940dced](https://github.com/fulgas/sarif-to-md-rs/commit/940dced6940564de51410e310b8f53de6e580588))
* update semantic release dependencies ([9a41507](https://github.com/fulgas/sarif-to-md-rs/commit/9a4150783bf30b3ecbd5c1027dc390672e4917fe))
* use version 9 of conventional commits ([3141090](https://github.com/fulgas/sarif-to-md-rs/commit/3141090fed7e10b2080c18522cce8d708ff1d9d0))

## [1.4.0](https://github.com/fulgas/sarif-to-md-rs/compare/v1.3.3...v1.4.0) (2026-06-23)

### Features

* **deps:** update github actions ([222daa2](https://github.com/fulgas/sarif-to-md-rs/commit/222daa24f628598d7f045d0fd3b1291467009a66))

### Miscellaneous

* **deps:** lock file maintenance ([fe33ad5](https://github.com/fulgas/sarif-to-md-rs/commit/fe33ad564663eae2c45151754c5a0689b2b4f266))
* **deps:** update github actions ([b812fa8](https://github.com/fulgas/sarif-to-md-rs/commit/b812fa8da868b12e3e7af76a8c3cb0c0cb682e7a))
* **deps:** update github actions ([89dcf6a](https://github.com/fulgas/sarif-to-md-rs/commit/89dcf6aafa8d1d27a742d7a13c6c6abb8e74ed70))
* **deps:** update github actions ([ede3b94](https://github.com/fulgas/sarif-to-md-rs/commit/ede3b94e4e536512a2ebb14f48178a28b1b99100))
* **deps:** update github actions ([bd74a67](https://github.com/fulgas/sarif-to-md-rs/commit/bd74a6700c3811ca239e3631cb5cf93247f1de49))
* **deps:** update github actions ([925b903](https://github.com/fulgas/sarif-to-md-rs/commit/925b903ddab174d762e5a511982365fc6c53e605))
* **deps:** update rust crate assert_cmd to v2.2.2 ([1a741e5](https://github.com/fulgas/sarif-to-md-rs/commit/1a741e5acc6a6b5b7f5a827b6f305ae373c7f435))
* **deps:** update rust crate chrono to v0.4.45 ([6b32914](https://github.com/fulgas/sarif-to-md-rs/commit/6b329148c041c8a045d0b23bde481b7f4b31f3d7))

## [1.3.3](https://github.com/fulgas/sarif-to-md-rs/compare/v1.3.2...v1.3.3) (2026-05-12)

### Bug Fixes

* **generator:** align template for GHFM ([97fd916](https://github.com/fulgas/sarif-to-md-rs/commit/97fd916f73be5158a26afcf1b28858fdf0acdda0))

### Miscellaneous

* **deps:** update github actions ([f445866](https://github.com/fulgas/sarif-to-md-rs/commit/f44586606d5065716ce477021480c9096e1defda))

## [1.3.2](https://github.com/fulgas/sarif-to-md-rs/compare/v1.3.1...v1.3.2) (2026-05-05)

### Bug Fixes

* pin public_api test to nightly-2026-04-01 (1.95.0-nightly) ([f625cac](https://github.com/fulgas/sarif-to-md-rs/commit/f625cac3567c8cb3d3bcb86e9533852451865f46))
* use nightly channel for public_api test instead of pinned date ([2976b70](https://github.com/fulgas/sarif-to-md-rs/commit/2976b70d6e37b683299c96e76752af77f49590d3))

### Miscellaneous

* bump MSRV from 1.90 to 1.95 ([2af715a](https://github.com/fulgas/sarif-to-md-rs/commit/2af715ad69f30030684c61e8e2170152df1fab24))
* update public_api snapshot for nightly-2026-04-01 ([066f38b](https://github.com/fulgas/sarif-to-md-rs/commit/066f38bdbad13215657a37082b1b4306b1489917))

## [1.3.1](https://github.com/fulgas/sarif-to-md-rs/compare/v1.3.0...v1.3.1) (2026-05-04)

### Bug Fixes

* **deps:** update rust crate askama to 0.16.0 ([a7d92f1](https://github.com/fulgas/sarif-to-md-rs/commit/a7d92f18d26581ddfebc33c542839f88870c6791))

### Miscellaneous

* **deps:** lock file maintenance ([21957f8](https://github.com/fulgas/sarif-to-md-rs/commit/21957f8e610be03ee1486a8b7227f495c85ca624))
* **deps:** update github actions ([0514926](https://github.com/fulgas/sarif-to-md-rs/commit/05149265da7250b250798ccff53ed944552da4a3))
* **deps:** update github actions ([083f66f](https://github.com/fulgas/sarif-to-md-rs/commit/083f66f3c46a264c7d2da669ccb64faf7491bb8c))
* **deps:** update github actions ([3c034ce](https://github.com/fulgas/sarif-to-md-rs/commit/3c034ce2a0cefbc3afeec79eb58ec40e020a71f3))
* **deps:** update rust crate assert_cmd to v2.2.1 ([fd1f9b4](https://github.com/fulgas/sarif-to-md-rs/commit/fd1f9b4aa2ea24a0c0c2dac7d6e19d1fbdd2ec3f))
* **deps:** update rust crate clap to v4.6.1 ([be05da1](https://github.com/fulgas/sarif-to-md-rs/commit/be05da1e67237078d42f60189fc41e2cdf2a9266))

## [1.3.0](https://github.com/fulgas/sarif-to-md-rs/compare/v1.2.0...v1.3.0) (2026-04-13)

### Features

* **deps:** update github actions ([e2aba94](https://github.com/fulgas/sarif-to-md-rs/commit/e2aba9411081805a662d6c3f7f46208d1b6e0383))

### Miscellaneous

* **deps:** lock file maintenance ([cf93e6d](https://github.com/fulgas/sarif-to-md-rs/commit/cf93e6d7b9330e4d0c2bd8dec33719612cb572b9))
* **deps:** update github actions ([ecfb6c7](https://github.com/fulgas/sarif-to-md-rs/commit/ecfb6c750ecd33e05df14f91444309da2d3ca488))
* **deps:** update github actions ([1139e00](https://github.com/fulgas/sarif-to-md-rs/commit/1139e00134faf5fda3009c8c42abb26ed98ed730))
* **deps:** update rust crate insta to v1.47.1 ([95a18a3](https://github.com/fulgas/sarif-to-md-rs/commit/95a18a37f857cf35b6edc944771ad74c7815c386))
* **deps:** update rust crate insta to v1.47.2 ([13cadec](https://github.com/fulgas/sarif-to-md-rs/commit/13cadec5f55839d42b955790dc18701111f22f73))

## [1.2.0](https://github.com/fulgas/sarif-to-md-rs/compare/v1.1.0...v1.2.0) (2026-03-26)

### Features

* **deps:** update github actions ([a5c346a](https://github.com/fulgas/sarif-to-md-rs/commit/a5c346a8e8d9f6229398aeb446348aa7a26cddac))

### Miscellaneous

* **deps:** update rust crate askama to v0.15.6 ([9c195d5](https://github.com/fulgas/sarif-to-md-rs/commit/9c195d59f62e2f7245bdf1e5838dd4b3532f9d07))
* **deps:** update rust crate assert_cmd to v2.2.0 ([4720f7c](https://github.com/fulgas/sarif-to-md-rs/commit/4720f7c33456673739552c6aa1d920fd73a313bc))
* **deps:** update rust crate clap to v4.6.0 ([ad07f07](https://github.com/fulgas/sarif-to-md-rs/commit/ad07f077ab758d0061861e2af478ad39c506dd24))
* **deps:** update rust crate tempfile to v3.27.0 ([bccd2b0](https://github.com/fulgas/sarif-to-md-rs/commit/bccd2b0332add3f3a41b8feba0f3b3733c1cdfa1))

## [1.1.0](https://github.com/fulgas/sarif-to-md-rs/compare/v1.0.3...v1.1.0) (2026-03-09)

### Features

* **deps:** update github actions ([799b13e](https://github.com/fulgas/sarif-to-md-rs/commit/799b13e4b3b26a27dbcb257add4a2eb652b6fbc4))

### Bug Fixes

* **deps:** update rust crate askama to 0.15.0 ([6c63de0](https://github.com/fulgas/sarif-to-md-rs/commit/6c63de085f26f5a8e2a6f1ebcba12dd1e2ad7b9e))
* **deps:** update rust crate askama to 0.15.4 ([90118fc](https://github.com/fulgas/sarif-to-md-rs/commit/90118fcf94ab6ed81639423c511e75855c2ed60e))

### Miscellaneous

* **deps:** lock file maintenance ([0a8a0ab](https://github.com/fulgas/sarif-to-md-rs/commit/0a8a0abd18c0606447e677214c1da1858f010808))
* **deps:** update rust crate anyhow to v1.0.101 ([1c1359c](https://github.com/fulgas/sarif-to-md-rs/commit/1c1359ce23de33683a3fbb2219c98e04c6fa2727))
* **deps:** update rust crate anyhow to v1.0.102 ([655e091](https://github.com/fulgas/sarif-to-md-rs/commit/655e09105959ee7c5ccaed58b431ee9a55f5d881))
* **deps:** update rust crate assert_cmd to v2.1.2 ([69d298a](https://github.com/fulgas/sarif-to-md-rs/commit/69d298a981cfc8e2c7d3d5969b7090107669df8d))
* **deps:** update rust crate clap to v4.5.57 ([188240d](https://github.com/fulgas/sarif-to-md-rs/commit/188240dca6718860f29ce10554b3ea2f4b66bc7e))
* **deps:** update rust crate clap to v4.5.58 ([ef90d77](https://github.com/fulgas/sarif-to-md-rs/commit/ef90d77c37ab2ae738f667ccd2814e097d09df9c))
* **deps:** update rust crate clap to v4.5.60 ([878abcc](https://github.com/fulgas/sarif-to-md-rs/commit/878abccf70d3fffbc9ae868c0d80ffa645dacc23))
* **deps:** update rust crate criterion to v0.8.2 ([b178370](https://github.com/fulgas/sarif-to-md-rs/commit/b178370fac59ca0cf0c6ece57292c8dc7d570db3))
* **deps:** update rust crate insta to v1.46.2 ([a9d4006](https://github.com/fulgas/sarif-to-md-rs/commit/a9d40065b0f93e2bae7a7b0f2abfbb9e3a79007d))
* **deps:** update rust crate insta to v1.46.3 ([44a4431](https://github.com/fulgas/sarif-to-md-rs/commit/44a44312679712f3e11ed767d939cb93d8ed1bf3))
* **deps:** update rust crate predicates to v3.1.4 ([f110060](https://github.com/fulgas/sarif-to-md-rs/commit/f1100608816682b9f66b8e9b6f61860f48f489e8))
* **deps:** update rust crate public-api to v0.50.3 ([d42d20d](https://github.com/fulgas/sarif-to-md-rs/commit/d42d20d5993844758f7a7d2231652ddbeb6b05eb))
* **deps:** update rust crate public-api to v0.51.0 ([b93d26e](https://github.com/fulgas/sarif-to-md-rs/commit/b93d26ecfd5f877930eb80049fd1c0455f761658))
* **deps:** update rust crate regex to v1.12.3 ([ecf8a4d](https://github.com/fulgas/sarif-to-md-rs/commit/ecf8a4d4a56341ce48e9a9004695929f9e35fc2e))
* **deps:** update rust crate rustdoc-json to v0.9.9 ([9078bb8](https://github.com/fulgas/sarif-to-md-rs/commit/9078bb84a2f6726e9812949906d83c6e03dba020))
* **deps:** update rust crate tempfile to v3.26.0 ([572249d](https://github.com/fulgas/sarif-to-md-rs/commit/572249d1226472a107e9cdafa925851555ac51d4))

## [1.0.3](https://github.com/fulgas/sarif-to-md-rs/compare/v1.0.2...v1.0.3) (2026-02-01)

### Bug Fixes

* **deps:** update rust crate serde_json to v1.0.148 ([f7ee655](https://github.com/fulgas/sarif-to-md-rs/commit/f7ee655a727c8197d62695ea4f23c61bf5743800))

### Miscellaneous

* **deps:** lock file maintenance ([4091fa3](https://github.com/fulgas/sarif-to-md-rs/commit/4091fa326bfae0b1ede8ba8f9889525217bd10a5))
* **deps:** update rust crate insta to v1.45.0 ([21e4cd6](https://github.com/fulgas/sarif-to-md-rs/commit/21e4cd6c54a7d30bba920eaf7a01c3f11e6dd81d))
* **deps:** update rust crate public-api to v0.50.2 ([99473b8](https://github.com/fulgas/sarif-to-md-rs/commit/99473b84d3213870dea283c02a82b13b730b7362))
* **deps:** update rust crate rustdoc-json to v0.9.8 ([b5c5864](https://github.com/fulgas/sarif-to-md-rs/commit/b5c5864202bdd813a08cbbc5fe5d2367c060886f))
* **deps:** update rust crate tempfile to v3.24.0 ([d2d56a9](https://github.com/fulgas/sarif-to-md-rs/commit/d2d56a935cf2678fe00604f18a1a3d9de8e9606e))
* dont release on chore ([4523958](https://github.com/fulgas/sarif-to-md-rs/commit/45239586da96bba6e7c5c6142fed989c6114f4b8))
* update cargo audit version to 0.22.0 ([8911e6f](https://github.com/fulgas/sarif-to-md-rs/commit/8911e6f9adf586d3cd1a189c656b9cfce490e644))
* update renovate bot configuration ([153bb34](https://github.com/fulgas/sarif-to-md-rs/commit/153bb34741bdbdaa381b0401fb4699a67caaebdc))

## [1.0.2](https://github.com/fulgas/sarif-to-md-rs/compare/v1.0.1...v1.0.2) (2025-12-15)

## [1.0.1](https://github.com/fulgas/sarif-to-md-rs/compare/v1.0.0...v1.0.1) (2025-12-10)

### Bug Fixes

* remove invalid rustdoc flags causing docs.rs build failures ([f6fbc0c](https://github.com/fulgas/sarif-to-md-rs/commit/f6fbc0cca161271af4b9a743170530a8abe530ff))

## 1.0.0 (2025-12-09)

### ⚠ BREAKING CHANGES

* Parser trait now uses generics instead of ParsedReport
enum. Factory methods require explicit type parameters.

Signed-off-by: Nelson Silva <2473927+fulgas@users.noreply.github.com>
* **cli:** Command structure has changed
- Old: snyk-to-md <container|code> [OPTIONS]
- New: snyk-to-md <json|sarif> [SUBCOMMAND] [OPTIONS]

- Organize by input format (JSON/SARIF) as primary subcommands
- Add report type (container/code) as argument for JSON subcommand
- Add helper methods to Cli struct for cleaner parameter extraction
- Simplify main.rs by using CLI helper methods
- Improve command discoverability and logical grouping

Signed-off-by: Nelson Silva <2473927+fulgas@users.noreply.github.com>
* Complete architectural overhaul of the parsing and generation system

- Add serde-sarif dependency for SARIF format support
- Introduce ParserFormat enum (Json, Sarif) to distinguish input formats
- Implement factory pattern for parser format selection
  - Create ParserFormatFactory to manage format-specific parsers
  - Create ParserTypeFactory interface for type-specific parser creation
- Introduce ParsedReport enum to unify different report types
  - Container variant wraps Box<SnykContainer>
  - Code variant holds String placeholder
- Restructure markdown generator architecture
  - Create MarkdownParserFormatFactory for format-aware generation
  - Implement MarkdownFormatFactory trait for format-specific generators
  - Separate JSON and SARIF generator implementations
- Move vulnerability parsing logic from parser to generator layer
  - Consolidate deduplication logic in CommonMarkGenerator
  - Remove intermediate SecurityReport model
- Update CLI to support input format selection
  - Add --input-format/-t flag for format specification
  - Rename --format to --output-format/-f for clarity
  - Update short flags for better usability (-i, -o, -e)
- Fix vulnerability template to render nested dependency paths
  - Update macros.md with format_path helper
  - Modify vulnerability.md to handle Vec<Vec<String>> paths
- Make severity field required in VulnerabilitiesItem schema
- Remove obsolete model module from core library
- Add SARIF format scaffolding (generators and parsers)

This refactoring enables multi-format input support and cleaner separation
of concerns between parsing, internal representation, and output generation.

Signed-off-by: Nelson Silva <2473927+fulgas@users.noreply.github.com>

### Features

* a new beginning ([f060233](https://github.com/fulgas/sarif-to-md-rs/commit/f060233ec219d318ca794a2813faf77b42ecf4fa))
* add comprehensive CI improvements with coverage reporting ([f73e060](https://github.com/fulgas/sarif-to-md-rs/commit/f73e060e1b7c42b0255a1d69a12a974a7d710acd))
* add comprehensive cross-platform build workflow ([ff8f51a](https://github.com/fulgas/sarif-to-md-rs/commit/ff8f51a6710127587e59a63c3d4a1d99db32b168))
* add comprehensive testing infrastructure, examples, and markdown linting ([4103b2b](https://github.com/fulgas/sarif-to-md-rs/commit/4103b2b42afaf02738cea7c19be79e209d96e1ae))
* add SARIF format support ([af3d534](https://github.com/fulgas/sarif-to-md-rs/commit/af3d534ee2d84f9c28f2a7dbf7ab02a7494b0640))
* configure semantic-release with draft and prerelease support ([15db554](https://github.com/fulgas/sarif-to-md-rs/commit/15db554200fa934b22d54dda570fd92a61685b84))
* **core:** implement builder pattern for markdown report generation ([37551e7](https://github.com/fulgas/sarif-to-md-rs/commit/37551e7d671c3cda299638b069393b25640238d4))
* **core:** refactor with modular templates and configurable emoji support ([fb7ecb3](https://github.com/fulgas/sarif-to-md-rs/commit/fb7ecb37a7530420cbe271cc471e51310a965a83))
* enable automated publishing for beta and stable releases ([d6e2ebd](https://github.com/fulgas/sarif-to-md-rs/commit/d6e2ebd762b71127db25cbab0a9432031afd72b9))
* enhance release workflow with GitHub App authentication ([9478721](https://github.com/fulgas/sarif-to-md-rs/commit/9478721c69aae98a9f2750b06c7c594feb4e0692))
* extract serde_snyk_container module for better code organization ([9d5e1f8](https://github.com/fulgas/sarif-to-md-rs/commit/9d5e1f8bb31a783b8a12d9edd633795b457c6ab0))
* implement cross-platform build workflow ([2fb61cc](https://github.com/fulgas/sarif-to-md-rs/commit/2fb61cc57d72fcf31e72bb4d6802ea44d7c2b7c0))
* implement matrix-based competitive benchmarking workflow ([a715e70](https://github.com/fulgas/sarif-to-md-rs/commit/a715e70448844ee75ac383164cb4aaaf15e3235a))
* implement Pandoc-based HTML generation and fix benchmark links ([05c4b67](https://github.com/fulgas/sarif-to-md-rs/commit/05c4b677063adc29be9a8e7f49d3dc38c04f7664))
* merge all workflows into release ([bfa1e16](https://github.com/fulgas/sarif-to-md-rs/commit/bfa1e16a6e780ac9fa0067fc4b40d1cc0bac65fb))
* modernize CI testing with cargo-nextest and cargo-llvm-cov ([ef23264](https://github.com/fulgas/sarif-to-md-rs/commit/ef23264c1fa8b1d3a06b2b1bdb1b239c2964c8de))
* rename snyk to sarif ([f689d8f](https://github.com/fulgas/sarif-to-md-rs/commit/f689d8fcd326d9f422a9f848cd9fb82a62ac749b))
* **sarif:** add comprehensive rule metadata display ([0a93bf7](https://github.com/fulgas/sarif-to-md-rs/commit/0a93bf7e2a09ff126f17a15de4bb1bfe435bd477))
* simplify benchmarks to focus on internal performance tracking ([8926486](https://github.com/fulgas/sarif-to-md-rs/commit/8926486b31c1c6a31b6acae33824fe45dafbe51c))
* simplify build workflow with direct GITHUB_REF_NAME usage ([4608d89](https://github.com/fulgas/sarif-to-md-rs/commit/4608d89723a382807759d57a3689df7111f06c58))
* streamline issue management and enhance security infrastructure ([e20a0aa](https://github.com/fulgas/sarif-to-md-rs/commit/e20a0aa69ab50db5edeceb19885522fb0397147d))

### Bug Fixes

* add support for beta channel ([6dd928b](https://github.com/fulgas/sarif-to-md-rs/commit/6dd928b82cb77690ead56c9af871531bfd57d5e5))
* correct shell script syntax error in benchmarks workflow ([ddfc1f5](https://github.com/fulgas/sarif-to-md-rs/commit/ddfc1f513e192f18d91578b446fb586e4811928a))
* improve competitive benchmarking reliability and GitHub Pages deployment ([02c5d67](https://github.com/fulgas/sarif-to-md-rs/commit/02c5d6771f0e6dd403ee2067f10e91e224c7e197))
* improve crates.io publishing workflow and dependency management ([7def4fd](https://github.com/fulgas/sarif-to-md-rs/commit/7def4fdf12e687c1e7c228daa5d38bee1e3ddff2))
* quote description strings in issue template checklists ([002fe3f](https://github.com/fulgas/sarif-to-md-rs/commit/002fe3f83f55a581f75193f9d20ab54167e55c20))
* remove invalid --update flag from cargo audit command ([d63b0e2](https://github.com/fulgas/sarif-to-md-rs/commit/d63b0e2a53f0707b716fe88a6c17c39e68e55f6e))
* rename benchmarks workflow ([ab498d2](https://github.com/fulgas/sarif-to-md-rs/commit/ab498d21a6c947b992ea3372229e8b60b11627ca))
* set correct branches ([37a388a](https://github.com/fulgas/sarif-to-md-rs/commit/37a388aacee4a5e4a2217979703e74beef3a79e1))
* set correct dependency for sarif-to-md-core ([28d49a4](https://github.com/fulgas/sarif-to-md-rs/commit/28d49a4a6a3de40bc9de6b603767a2a7cd066044))
* set pull requests permission ([9596b8a](https://github.com/fulgas/sarif-to-md-rs/commit/9596b8ac13111bf0a25c49d1dae49df4ad955379))
* use proper GitHub Actions conditionals for cross-compilation ([814f6b5](https://github.com/fulgas/sarif-to-md-rs/commit/814f6b5ba380a86b09ac9433e27585a1a60941e1))

### Documentation

* add comprehensive API documentation and configure docs.rs ([b0ea012](https://github.com/fulgas/sarif-to-md-rs/commit/b0ea01236287c4fd1c66d71d7391f59ee34310df))
* add comprehensive documentation and PR template ([517d629](https://github.com/fulgas/sarif-to-md-rs/commit/517d62905638b91af512792d8b589198e589fee1))

### Code Refactoring

* **build:** replace prettyplease with rustfmt-wrapper ([8021951](https://github.com/fulgas/sarif-to-md-rs/commit/8021951336c297059ae90ecb8d5b441f9f5a3449))
* **cli:** reorganize commands by input format ([dc7c2a5](https://github.com/fulgas/sarif-to-md-rs/commit/dc7c2a5679eb832d416c11cb955cbf3098db3619))
* **core:** improve clarity and performance ([d924a04](https://github.com/fulgas/sarif-to-md-rs/commit/d924a0426b2eee9ee961a78deefaab768f8b5733))
* **core:** replace string severity with typed enums ([bcd905a](https://github.com/fulgas/sarif-to-md-rs/commit/bcd905a6a0b4aebce61b7ffbeae04227910143aa))
* enhance test infrastructure and separate CI workflows ([ec2c9c6](https://github.com/fulgas/sarif-to-md-rs/commit/ec2c9c6d05c0ca00f7a121d73f7be8f627be5700))
* improve template macros and build process ([7551e9a](https://github.com/fulgas/sarif-to-md-rs/commit/7551e9ab61deb13541016441b818b9e00e5bbbf0))
* migrate from enums to generics for type safety ([7712f81](https://github.com/fulgas/sarif-to-md-rs/commit/7712f81c850a4738b6ea122272f6a03283cb60a4))
* remove redundant performance tracking and focus on Criterion reports ([47be068](https://github.com/fulgas/sarif-to-md-rs/commit/47be0688ef1ea3c1db2c164836b23e958656ce5f))
* remove unused CLI subcommands and simplify command structure ([529d947](https://github.com/fulgas/sarif-to-md-rs/commit/529d947516c7dbec3a7e6701c691b4bcf07a38cb))
* restructure parser and generator architecture with format abstraction ([69198a9](https://github.com/fulgas/sarif-to-md-rs/commit/69198a931ee151d8b353305b0d7134831bb186fe))
* **sarif:** unify generators using MarkdownFormat enum ([892a6ec](https://github.com/fulgas/sarif-to-md-rs/commit/892a6ec39755601fcef5addf67d20c013f633ec8))
* **sarif:** unify templates using format flag ([5f4dc04](https://github.com/fulgas/sarif-to-md-rs/commit/5f4dc04f1edfdb24eb3197dc76cb26600fb5c99c))
