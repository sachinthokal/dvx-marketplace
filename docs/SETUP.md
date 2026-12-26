# Setup, Deployment & DNS Guide

Maintainer guide for running **DevOpsVaultX Marketplace** locally, building production assets, and deploying to GitHub Pages.

## Repository Structure

```text
devopsvaultx-marketplace/
├── .github/workflows/release-pipeline.yml # Validate -> Security Scan -> Deploy -> Release -> Summary
├── assets/
│   ├── app.js                        # Dynamic catalog, search, filtering, and contact popup
│   └── styles.css                    # Storefront styles
├── data/
│   └── products.json                 # Store config & product catalog
├── docs/
│   ├── CATALOG.md                    # Catalog schema, release manifests & submission template
│   └── SETUP.md                      # Local dev, CI/CD & Cloudflare DNS setup
├── releases/
│   └── retail-management-system.json # Metadata-only version manifest (no binaries hosted)
├── app.py                            # Local dev server & static dist/ builder
├── CNAME                             # Custom domain: marketplace.devopsvaultx.com
├── index.html                        # Storefront UI
├── README.md                         # Public repository overview
└── SECURITY.md                       # Vulnerability reporting policy
```

## Local Preview & Building `dist/`

Run the local preview server:

```bash
python3 app.py
```

Open `http://127.0.0.1:8080/` in your browser.

Validate and build the production `dist/` folder:

```bash
node --check assets/app.js && python3 app.py -v build
```

## Git Push & Deploy Workflow

1. Push changes to `main`:
   ```bash
   git add .
   git commit -m "Update marketplace"
   git push origin main
   ```
2. Trigger `.github/workflows/release-pipeline.yml` using a `v*` tag (or run **workflow_dispatch** from GitHub Actions):
   ```bash
   git tag v1.0.1
   git push origin v1.0.1
   ```

## GitHub Pages & Cloudflare DNS Setup

- **GitHub Pages**: In **Settings → Pages**, set **Build and deployment → Source** to **GitHub Actions**. Custom domain is read from `CNAME` (`marketplace.devopsvaultx.com`) with **Enforce HTTPS** enabled.
- **Cloudflare DNS** for `devopsvaultx.com`:

| Type  | Name          | Target                   | Proxy Status           |
|-------|---------------|--------------------------|------------------------|
| CNAME | `marketplace` | `sachinthokal.github.io` | DNS only (or Proxied*) |

> \*Use **DNS only** while GitHub Pages provisions the TLS certificate, then switch to **Proxied** with SSL/TLS mode set to **Full (strict)** if desired.
