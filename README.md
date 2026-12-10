# UpstreamSync E2E Target

Dedicated **test target** for the UpstreamSync end-to-end acceptance. Test data only — do not use
it for real work.

* The issues created here are contract-checked test tasks produced from
  [`Shawlaw/UpstreamSync-E2E-Upstream`](https://github.com/Shawlaw/UpstreamSync-E2E-Upstream).
* The remote scan ledger lives on the `upstream-state` ref of this repository.
* `.github/workflows/e2e-scan.yml` calls the reusable workflow
  `Shawlaw/UpstreamSync/.github/workflows/watch.yml` at a pinned commit SHA.

Runbook and scripts: `e2e/` in the UpstreamSync repository (`docs/e2e.md`).
