# images

Container image definitions for the lanark.house cluster.

| Directory | Definition | Contents |
|---|---|---|
| `backup/` | apko config | Alpine with postgresql18-client, kubectl, bash and restic; the backup CronJobs' image |
| `pdsadmin/` | Dockerfile | Ubuntu with the Bluesky PDS pdsadmin script |
| `ssh-client/` | apko config | Alpine with bash and openssh-client |
| `vscode-tunnel/` | Dockerfile | Ubuntu with the VS Code CLI for tunnel access |

The images are built manually and published to GHCR. The cluster workloads consume the backup and pdsadmin images as `ghcr.io/lanark-house/k8s/backup` (digest-pinned) and `ghcr.io/lanark-house/k8s/pdsadmin:latest`.
