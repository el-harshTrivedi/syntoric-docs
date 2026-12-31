# Syntoric Official Documentation

Public documentation repository for **Syntoric** (`https://syntoric.com` · `https://console.syntoric.com`), built using Markdown/MDX and synced with Mintlify.

## Structure

- `docs.json` — Site branding, colors, navbar, SEO metadata, and sidebar navigation.
- `index.mdx` — Platform overview homepage covering Security, FinOps, Operations, Self-Hosted Cloud, AI Platform, Media, Social, IAM, Notifications, and CLI/MCP.
- `quickstart.mdx` — 5-minute onboarding guide.
- `cloud-security/cloud-accounts-and-posture.mdx` — Cloud accounts setup (AWS, Azure, GCP, DigitalOcean), Cloud Posture scans, remediation targets, and compliance frameworks.
- `code-security/repository-scanning.mdx` — Code host connections, repository scanning, PR checks, push webhooks, `.syntoric/config.yaml`, and CI/CD pipelines.
- `notifications/channels-and-routing.mdx` — Microsoft Teams, Slack, Email, Webhooks, PagerDuty, Opsgenie, routing filters, and weekly digests.
- `developer/cli-and-mcp.mdx` — Syntoric CLI (`syntoric` / `syntoric.exe`), IAM service accounts & custom roles, and MCP integration (`syntoric mcp`).
- `images/` — Official Syntoric logos, favicon, and preview image assets.

## Local Preview

Install the Mintlify CLI and start a local preview server at `http://localhost:3000`:

```bash
npm i -g mint
mint dev
```

## Contributing

1. Edit or add `.mdx` files in the corresponding guide folder.
2. Register new pages under `navigation.groups` in `docs.json`.
3. Open a pull request or push to `main` to publish updates automatically.
