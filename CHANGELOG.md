# Changelog

## [1.28.0](https://github.com/digenmatlab/Lithosphere/compare/v1.27.1...v1.28.0) (2026-05-11)


### Features

* **sdk:** implement layered @lithosphere/blockchain-core + @lithosphere/sdk ([e072604](https://github.com/digenmatlab/Lithosphere/commit/e07260481e8e26c47f24b1603a20575a40fb533f))


### Bug Fixes

* **deploy:** reach indexer /version via docker exec, not host curl ([9188ce8](https://github.com/digenmatlab/Lithosphere/commit/9188ce8d0b1b9fff0ac062b878822a12c697d719))
* **explorer:** revert OTel instrumentation to unblock deploys ([989d8f3](https://github.com/digenmatlab/Lithosphere/commit/989d8f31f73355b31c75f4900a9f37fcaa98a56d))
* **indexer:** bind /version + /health before DB wait ([52eae76](https://github.com/digenmatlab/Lithosphere/commit/52eae7627c31b6a52fc12c65e2605fe3bb78cbfd))
* **integration:** add sslmode=disable to test DATABASE_URL ([ba237aa](https://github.com/digenmatlab/Lithosphere/commit/ba237aa0b532dbbc848768ff854db0e1373cb58b))
* **slither:** also convert printers_to_run + detectors_to_exclude to strings ([6e1b511](https://github.com/digenmatlab/Lithosphere/commit/6e1b511b8c0322fdb3c1f3ac849056e7562bf645))
* **slither:** filter_paths must be a comma-separated string, not a list ([ab26b1c](https://github.com/digenmatlab/Lithosphere/commit/ab26b1c896857148878e21543d865660ec69f6d0))


### Security

* **images:** strip bundled npm from api/indexer/explorer runner stages ([b57395e](https://github.com/digenmatlab/Lithosphere/commit/b57395e96dcef2a1b549a5492b4eaca1af00d9f3))
* **p10:** add pre-construction path check for CodeQL js/request-forgery ([9fd27c3](https://github.com/digenmatlab/Lithosphere/commit/9fd27c3e5c757fbe0d556e9a14947f3f350b13b6))
* **p10:** close remaining 12 CodeQL alerts (4 fixed, 8 dismissed) ([af4dd96](https://github.com/digenmatlab/Lithosphere/commit/af4dd966d243b1f5b0d83aed7a29d8a4384f8b04))
* **p10:** CodeQL SAST for the JS/TS surface ([b9ad672](https://github.com/digenmatlab/Lithosphere/commit/b9ad67227a01223b4deba5cb777209c4e6be0667))
* **p10:** license allow/deny policy + CI gate ([7d3a8ad](https://github.com/digenmatlab/Lithosphere/commit/7d3a8ad9d66d231acb91010e096cdf235e862c6e))
* **p10:** make sanitizeForLog match CodeQL's recognised sanitizer pattern ([529561b](https://github.com/digenmatlab/Lithosphere/commit/529561bc9c1a492e378428975ffd709992d023eb))
* **p10:** SLSA Build L2 build-provenance attestation on published images ([573d154](https://github.com/digenmatlab/Lithosphere/commit/573d154cc07d83f07d90481b75c392208fc04751))
* **p10:** triage CodeQL first-scan — fix 8/23 at source ([f6b06ef](https://github.com/digenmatlab/Lithosphere/commit/f6b06ef53043d3eed35a26f8afc85e1212beaac4))
* **p7:** run Slither against production contracts, not just template ([9e8773e](https://github.com/digenmatlab/Lithosphere/commit/9e8773e9b8ace52be49851dc26fa68d54a4cb304))


### Observability

* **p9:** Cost dashboard — VPS spend visibility for operators ([2ac807e](https://github.com/digenmatlab/Lithosphere/commit/2ac807edd86d8a24bd2ce9f49f4ae2cf2f23b9c6))
* **p9:** explorer instrumentation.ts + /api/version ([0d4e4b6](https://github.com/digenmatlab/Lithosphere/commit/0d4e4b670c6ce9f5c2da88c30a6c346558cf2542))
* **p9:** HTTP request metrics + SLO Grafana dashboard ([739d9c2](https://github.com/digenmatlab/Lithosphere/commit/739d9c21e79fb31d986e37441d923e8f4793f047))
* **p9:** propagate build metadata commit -&gt; image -&gt; running container ([0650bd4](https://github.com/digenmatlab/Lithosphere/commit/0650bd4554aed1a53a4926ac21a96f31a495f5ee))
* **p9:** structured JSON logging + request-id correlation ([d21f67a](https://github.com/digenmatlab/Lithosphere/commit/d21f67abab7021d6707b86b82f62f3c585769826))
* **p9:** wire env-gated OpenTelemetry SDK in api + indexer ([12db97f](https://github.com/digenmatlab/Lithosphere/commit/12db97ffd66a035345b8f4b0f208f7fc2c893f4e))


### Deployment

* **p3:** Cosign + SLSA verify pre-check in deploy-simple ([d350a9b](https://github.com/digenmatlab/Lithosphere/commit/d350a9bdaaac4e585cb81dd87fac6e223170e66a))
* **p4:** formal approval flow + post-deploy SHA verification ([3389a5c](https://github.com/digenmatlab/Lithosphere/commit/3389a5c8d9ee59b243ee9d7a927ae35b04ef2706))


### Developer Experience

* **p8:** GraphQL schema artifact + drift gate ([5d524df](https://github.com/digenmatlab/Lithosphere/commit/5d524dff43ecbb4e53655ccaeb07d9d93c3c49d0))
* **p8:** OpenAPI REST artifact + drift gate ([ecb5049](https://github.com/digenmatlab/Lithosphere/commit/ecb50490d439bc85ef3822939eb0b20893b7f3c6))


### SDK

* **p8:** refresh sdk-template scaffold to consume @lithosphere/sdk ([c6d96e6](https://github.com/digenmatlab/Lithosphere/commit/c6d96e61adf444ba39ec01dec2f780993afd4969))
