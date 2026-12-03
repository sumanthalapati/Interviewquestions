# Pipelines and Deployment Practice

> **Training checkpoint:** Build one release, verify that the deployment job starts that exact package, and explain how you would stop or reverse a bad rollout. [Training path](../../training/TRAINING-ARCHITECTURE.md).

Use these lessons with the [Azure DevOps reference](../azure-devops.md) and the [CI/CD workbook module](../../system-design/systems-engineering-workbook.md#13-cicd-azure-devops-rollout-and-recovery).

| Study order | Lesson | Evidence to save |
|---|---|---|
| 1. Build and verify | [CI/CD pipelines: build once and promote](pipelines.md) | Commit, build ID, artifact checksum, and smoke-test result |
| 2. Release and recover | [Deployment: canary, compatibility, and rollback](deployment.md) | A rollout decision and proof that traffic and data recovered after a failed release |
