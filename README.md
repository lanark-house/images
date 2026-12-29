# images

Container image definitions for the lanark.house cluster.

| Directory | Definition | Contents |
|---|---|---|
| `backup/` | apko config | Alpine with postgresql18-client, kubectl, bash and restic; the backup CronJobs' image |
| `pdsadmin/` | Dockerfile | Ubuntu with the Bluesky PDS pdsadmin script |
| `ssh-client/` | apko config | Alpine with bash and openssh-client |
| `vscode-tunnel/` | Dockerfile | Ubuntu with the VS Code CLI for tunnel access |

GitHub Actions builds and publishes each image to `ghcr.io/lanark-house/images/<name>` when that image's files change on main (which arrives here by the GitLab push mirror), each with a build provenance attestation: SLSA provenance from `actions/attest-build-provenance` for the apko images, BuildKit `mode=max` provenance and SBOM attestations for the Dockerfile images. The cluster workloads still consume the previously published `ghcr.io/lanark-house/k8s/backup` (digest-pinned) and `ghcr.io/lanark-house/k8s/pdsadmin:latest` until their image references are migrated.
