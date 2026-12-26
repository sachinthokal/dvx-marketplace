# Catalog, Version Manifests & Product Template

All store settings and product listings live in `data/products.json`. You do not need to edit `index.html` or `assets/app.js` to add or update products.

## 1. Store Configuration (`config`)

Update contact details in `data/products.json`:

```json
"config": {
  "brandName": "DevOpsVaultX Marketplace",
  "tagline": "Everything your tech team needs — ready-to-use software, crisp PDF notes & cheatsheets, custom websites, and hands-on DevOps support.",
  "email": "sachin.devops99@gmail.com",
  "whatsappNumber": "918804171399",
  "callNumber": "+918804171399",
  "instagramUrl": "https://www.instagram.com/devopsvaultx/",
  "githubUrl": "https://github.com/sachinthokal"
}
```

- `whatsappNumber`: International format without `+` or spaces (e.g., `918804171399`).

## 2. Add or Update a Product Listing

Add a new object inside `"products"` in `data/products.json`:

```json
{
  "id": "my-new-product",
  "title": "My New Product",
  "category": "Software & Tools",
  "badge": "New",
  "createdAt": "2026-12-26",
  "description": "Clear 1-2 line summary of what this product or service does.",
  "price": "₹999",
  "billing": "One-time",
  "features": [
    "Key feature one",
    "Key feature two",
    "Key feature three"
  ]
}
```

- **Supported categories**: `Business & Retail`, `Software & Tools`, `Websites`, `PDF & Notes`, `Cheatsheets`, `Digital Products`, `DevOps Support`.
- **Optional fields**:
  - `badge`: `"New"`, `"Popular"`, or custom label (`"New"` auto-expires 15 days after `createdAt`).
  - `plans`: Array of `{ "code": "...", "name": "...", "price": "...", "note": "...", "popular": true/false }` to enable the **Plans** modal.
  - `releaseManifest`: URL to a metadata-only manifest in `releases/`.

## 3. Version Manifests (`releases/`)

Metadata-only update manifests for paid desktop apps live in `releases/` (for example, `releases/retail-management-system.json`) and are packaged into `dist/releases/` during build:

- Live endpoint: `https://marketplace.devopsvaultx.com/releases/retail-management-system.json`
- No `.exe` installers or source archives are hosted in this repository; `downloadUrl` must remain `""`.

## 4. New Product Submission Template

Share this template with users/sellers who want to list a product:

```text
=== NEW PRODUCT LISTING DETAILS ===
1. Product Title        :
2. Short ID / Slug      : (lowercase, e.g., my-tool-name)
3. Category             : (Business & Retail / Software & Tools / Websites / PDF & Notes / Cheatsheets / Digital Products / DevOps Support)
4. Badge (Optional)     : (New / Popular / None)
5. Short Description    : (2-3 lines explaining what it does & who it is for)
6. Price                : (e.g., ₹999 or ₹2,500+)
7. Billing Type         : (One-time / Monthly / Yearly / Plan-based)
8. Key Features (3-5)   :
   - Feature 1:
   - Feature 2:
   - Feature 3:
9. Multiple Plans?      : (Yes / No — if Yes, list Plan Name, Price, Duration/Note)
10. Release Manifest?   : (Yes / No — only if desktop app needs update-check JSON)
====================================
```
