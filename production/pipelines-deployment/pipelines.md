# CI/CD Pipelines: Build Once and Promote

> **Training checkpoint:** Match the tested package to the artifact consumed by the deployment job. [Pipelines and deployment](README.md).

## Interview question: Why should staging and production use the same artifact?

**Answer:** A pipeline turns reviewed source into a release package, then verifies and promotes that package. If you rebuild before production, a different SDK, dependency resolution, or build setting can change the bytes. A staging success then proves less about what production will run. Environment-specific configuration and credentials are supplied at deploy or startup time.

**Before this concept:** Each deployment job builds from source independently and sends its own output to the environment. A test failure in staging may block the pipeline, but a successful staging deployment still cannot prove that the production rebuild is identical.

❌ **Wrong/before example:** Both jobs create their own package.

```yaml
jobs:
- job: Stage
  steps:
  - bash: dotnet publish src/Checkout.Api/Checkout.Api.csproj -c Release -o out
- job: Prod
  dependsOn: Stage
  steps:
  - bash: dotnet publish src/Checkout.Api/Checkout.Api.csproj -c Release -o out
```

**What problem does it solve?** The release record needs to answer three questions: which commit was built, which exact package did staging verify, and which package should be reused after an incident?

✅ **After/correct example:** Build once, publish the package, and download it in a separate deployment job. This rehearsal starts the app on the pipeline agent. It does not provision a cloud service or modify a production environment.

**Prerequisites:** An Azure DevOps Services pipeline with a `checkout-training` environment the pipeline may use, a .NET solution `Checkout.sln`, and a repo-root `global.json` selecting the SDK. The sample web project is `src/Checkout.Api/Checkout.Api.csproj`, emits `Checkout.Api.dll`, and serves `GET /health/ready`. Adjust these names for your project. The example assumes the app can start with local training configuration and that all test projects are in the solution.

```yaml
trigger:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

stages:
- stage: Build
  jobs:
  - job: Package
    steps:
    - task: UseDotNet@2
      inputs:
        packageType: sdk
        useGlobalJson: true
    - bash: |
        set -euo pipefail
        dotnet build Checkout.sln -c Release
        dotnet test Checkout.sln -c Release --no-build
        dotnet publish src/Checkout.Api/Checkout.Api.csproj -c Release --no-build -o app-publish
        mkdir -p "$BUILD_ARTIFACTSTAGINGDIRECTORY/release"
        tar -C app-publish -czf "$BUILD_ARTIFACTSTAGINGDIRECTORY/release/checkout.tar.gz" .
        cd "$BUILD_ARTIFACTSTAGINGDIRECTORY/release"
        sha256sum checkout.tar.gz > SHA256SUMS
        printf 'commit=%s\nbuild=%s\n' "$BUILD_SOURCEVERSION" "$BUILD_BUILDID" > release.txt
      displayName: Test, package, and record release identity
    - publish: $(Build.ArtifactStagingDirectory)/release
      artifact: checkout

- stage: Verify
  dependsOn: Build
  jobs:
  - deployment: SmokeTest
    environment: checkout-training
    strategy:
      runOnce:
        deploy:
          steps:
          - download: none  # Disable the deployment job's automatic artifact download.
          - download: current
            artifact: checkout
          - checkout: self  # Only needed here to read global.json for the SDK installer.
          - task: UseDotNet@2
            inputs:
              packageType: sdk
              useGlobalJson: true
          - bash: |
              set -euo pipefail
              cd "$PIPELINE_WORKSPACE/checkout"
              sha256sum -c SHA256SUMS
              cat release.txt
              mkdir -p unpacked
              tar -xzf checkout.tar.gz -C unpacked
              cd unpacked
              ASPNETCORE_URLS=http://127.0.0.1:5080 dotnet Checkout.Api.dll > "$AGENT_TEMPDIRECTORY/checkout.log" 2>&1 &
              app_pid=$!
              trap 'kill "$app_pid" 2>/dev/null || true' EXIT
              for ((attempt = 1; attempt <= 20; attempt++)); do
                kill -0 "$app_pid" 2>/dev/null || break
                if curl --fail --silent --max-time 2 http://127.0.0.1:5080/health/ready; then
                  exit 0
                fi
                sleep 1
              done
              echo 'Readiness probe failed. Inspect the application logs.' >&2
              exit 1
            displayName: Start and smoke-test the packaged application
```

**How it works now:** Build and tests run before publication. `Verify` downloads `checkout` from the same run and validates its checksum before it starts the app. `checkout: self` retrieves the SDK configuration but never rebuilds the app in that stage. For a real rollout, point a production deployment job at the approved build ID, promote that same artifact to the target, and run additional checks there. An environment approval or exclusive lock belongs on the protected deployment resource. A YAML step that prints “approved” cannot replace that check. [Pipeline artifacts](https://learn.microsoft.com/en-us/azure/devops/pipelines/artifacts/pipeline-artifacts) · [Deployment jobs](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/deployment-jobs) · [Approvals and checks](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals).

**Trade-offs and production checks:** A checksum detects corruption or a mismatch against a trusted manifest. It cannot establish provenance when an attacker can replace both files. Protect the build identity and artifact store, and verify signed provenance if your release policy requires it. Keep builds separate from environment credentials and retain the last known-good artifact for rollback. This loopback readiness probe is an early signal. Make a real pre-traffic check exercise configuration and dependencies in the target environment, and test one critical business flow before increasing traffic.

### Workbook questions and answers

1. **Can a failed test still produce a release artifact?** With the default job behavior and the script's fail-fast setting, the publish step is skipped. Check that a deliberately failing test actually blocks the artifact and downstream stage.
2. **Should the deploy job download the latest successful build?** Resolve and record a specific approved build ID or digest. A newer build can finish while someone is approving the old one, so “latest” can change which bytes are released.
3. **What should a failed smoke test trigger?** Stop promotion. Inspect startup logs, package identity, environment configuration, and dependency connectivity before retrying. Regenerate an artifact only if source or build inputs actually need to change.

**Try it:** Run three rehearsals: a green build, a failing test, and a package whose readiness path never returns success. Record whether an artifact was published, whether `Verify` ran, and whether the release was eligible to advance. Expected results are pass/pass, no artifact/no verification, and published artifact/failed verification, respectively.
