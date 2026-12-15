# us-site-update

Production site configuration repository and real-world usage example for [CloudServiceSiteUpdater](https://github.com/UntilSoftwareDevs/CloudServiceSiteUpdater).

## Managed Sites

| Site ID | Upstream Source | Provider / Project | Custom Domain |
| --- | --- | --- | --- |
| `nerchat-frontend` | `element-hq/element-web` (latest stable release) | Tencent EdgeOne Pages (`nerchat`, `mainland`) | `https://chat.neboer.site` |
| `nerchat-element-call` | `element-hq/element-call` (latest stable release) | Tencent EdgeOne Pages (`nerchat-element-call`, `mainland`) | `https://meet.neboer.site` |
| `nerchat-ketesa` | `etkecc/ketesa` (latest stable release) | Tencent EdgeOne Pages (`nerchat-ketesa`, `mainland`) | `https://synapse-admin.neboer.site` |

## Directory Conventions

Every site lives under `sites/<site-id>/` following the [CloudServiceSiteUpdater Site Configuration Specification](https://github.com/UntilSoftwareDevs/CloudServiceSiteUpdater/blob/main/docs/site-config-spec.md):

```text
sites/<site-id>/
├── site.yaml           # Declarative source, transforms, verification, and target spec
├── state.json          # Auto-managed last verified deployment state (committed by CI)
├── edgeone.json        # EdgeOne Pages headers, cache rules, and rewrites
├── overlay/            # Static files overlaid verbatim onto upstream build
├── edge-functions/     # Optional EdgeOne Edge Functions
├── templates/          # Optional templates injected by transforms
└── tests/              # Optional site-local verification tests
```

## Automation & Secrets

- Scheduled via GitHub Actions (`.github/workflows/sync-sites.yml`) daily at **19:17 UTC (03:17 Asia/Shanghai)**, on pushes to `sites/` or `workspace.yaml`, or via manual `workflow_dispatch` (supporting optional `site`, `force`, and `dry_run` inputs).
- **Single-site fault isolation**: A failure in one site never blocks updates or state commits for healthy sites.
- **Secrets**: Credentials are never stored in this repository. Only `EDGEONE_API_TOKEN` is configured as a GitHub Actions Repository Secret and injected via `${EDGEONE_API_TOKEN}` interpolation.

## Local Usage

Using a local checkout of `CloudServiceSiteUpdater`:

```bash
# Validate all site configurations
EDGEONE_API_TOKEN=placeholder node ../CloudServiceSiteUpdater/dist/cli.js validate --workspace .

# Dry-run all sites (downloads, transforms, and verifies locally without deploying)
EDGEONE_API_TOKEN=placeholder node ../CloudServiceSiteUpdater/dist/cli.js sync --workspace . --dry-run

# Sync a single site (requires a real EDGEONE_API_TOKEN in environment)
node ../CloudServiceSiteUpdater/dist/cli.js sync --workspace . --site nerchat-element-call
```
