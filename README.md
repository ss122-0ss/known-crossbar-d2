# crossbar known-vuln mirror (artifact poisoning -> workflow_run release)

Mechanism mirror of crossbario/crossbar:

- `.github/workflows/main.yml`: `pull_request` producer that builds `dist/` from the
  PR tree (the PR branch modifies `payload.txt`) and uploads the `dist-packages-*`
  artifact.
- `.github/workflows/release.yml`: `workflow_run` consumer (`contents: write`,
  `actions: read`) gated only on `conclusion == 'success'`; downloads the artifact
  by `run-id` and publishes it as a non-draft prerelease via
  `softprops/action-gh-release`.
